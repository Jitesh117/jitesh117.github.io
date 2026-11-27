+++
title = 'Clickhouse Is Interesting'
date = 2026-11-27T14:00:00+05:30
draft = false
cover.image = '/images/clickhouse_cover.png'
showToc = true
tags = ['tech', 'database']
+++

Postgres has been my go-to database for almost all of my personal projects. Things changed when I joined my current workplace. We use a mix of data stores there, and ClickHouse is one of them. Luckily I've got to work on it a lot. It was my first time with a columnar database; before this I'd mostly used either an RDBMS or NoSQL databases.

ClickHouse is ridiculously fast at what it's built for, i.e. Data aggregations. But it also has a bunch of behaviours that surprised me coming from Postgres. Some of them cost us real money before I understood them. These are the ones that stood out:

1. Delete doesn't actually delete until the parts get merged
2. The query cache is not transactionally consistent
3. With vertical scaling, all replicas scale up together, even if only one of them is under load
4. `FINAL` is a trap
5. The sort key decides almost everything
6. "Separate compute" isn't fully separate

Before getting into them, here's the one idea that explains most of this post.

## The one thing to understand first: parts never change

In Postgres, an `UPDATE` or `DELETE` changes rows more or less in place. Old row versions get cleaned up later by vacuum, but the table you query is the table you changed.

ClickHouse (the MergeTree family of engines, which is what almost everyone uses) works differently:

- Every `INSERT` writes a new, **immutable** chunk of data on disk called a **part**.
- Inside a part, rows are sorted by the table's `ORDER BY` key and stored column by column.
- Rows are grouped into **granules** of 8,192 rows. The primary index stores one entry per granule, not one per row.
- In the background, ClickHouse keeps **merging** small parts into bigger ones, and it decides when that happens.

So a part is never edited. If something needs to change, ClickHouse writes a new part and throws the old one away later. Keep that in mind, because quirks 1, 2 and 4 all come from it.

## 1. Delete doesn't delete (until the parts are merged)

We had a big table holding many copies of each row, one for every version of a tenant's data. Most of it was old versions that nobody read anymore. I wanted to delete them. In Postgres that's a `DELETE` and a vacuum. In ClickHouse it turned into a week-long rabbit hole.

### Lightweight deletes are just masks

The normal `DELETE FROM` in ClickHouse is a **lightweight delete**:

```sql
DELETE FROM events
WHERE tenant_id = 42 AND version_id < 230;
```

It doesn't remove anything. It writes a small hidden column (`_row_exists`) that marks those rows as deleted, and every later query filters them out. The rows only physically disappear when the part they live in gets rewritten, through a merge or a mutation.

I assumed it would at least make queries faster, since there was less data to read. So I measured it. We had two tenants copied from the same source, holding the same ~4.36M rows. On one of them I deleted about 18% of the rows (788k) with a lightweight delete, and left the other alone. Then I ran the same queries on both, before any merge happened:

| Query              | Untouched | Deleted, not merged yet |
| ------------------ | --------- | ----------------------- |
| Totals by category | 68.4 ms   | 72.8 ms (+6%)           |
| Daily trend        | 68.9 ms   | 82.2 ms (+19%)          |
| Source breakdown   | 68.4 ms   | 80.9 ms (+18%)          |
| Top users          | 118.1 ms  | 127.7 ms (+8%)          |
| Latest items list  | 60.5 ms   | 76.4 ms (+26%)          |

The deleted version was **slower**. Rows read were the same on both (~4.36M), and bytes read were about 2% *higher*, because ClickHouse now also has to read the deletion mask and apply it. A granule can only be skipped if every row in it is deleted, and our deleted rows were spread among the live ones.

### So when does the merge happen?

Whenever ClickHouse feels like it. Merges aren't scheduled. The merge selector picks runs of **similar-sized parts in the same partition**, and a few settings made it worse for us:

| Setting                                         | Our value | What it meant                                                         |
| ----------------------------------------------- | --------- | --------------------------------------------------------------------- |
| `max_bytes_to_merge_at_max_space_in_pool`       | 150 GiB   | A part near or above this size never gets merged again                |
| `exclude_deleted_rows_for_part_size_in_merge`   | 0         | A part that's 90% deleted still counts at full size for merge choices |
| `min_age_to_force_merge_seconds`                | 0         | Nothing forces old parts to merge, ever                               |

Most of our old data sat in 50–150 GiB parts. Small recent parts merged quickly and dropped their deleted rows. The big old ones stayed masked more or less **indefinitely**. Deleted, still on disk, still billed.

### Your options for actually deleting

It's not that ClickHouse has no hard delete. It's that every option has a very different cost:

| Method                                       | What it does                                   | When disk is freed | Cost                                                                         |
| -------------------------------------------- | ---------------------------------------------- | ------------------ | ---------------------------------------------------------------------------- |
| `DELETE FROM ... WHERE` (lightweight)        | Marks rows as deleted                          | After a merge      | Cheap now; the rewrite comes later, or never                                 |
| `ALTER TABLE ... DELETE WHERE` (mutation)    | Rewrites every affected part without the rows  | When it finishes   | Rewrites every part containing a matching row. For us, nearly the whole table |
| `ALTER TABLE ... APPLY DELETED MASK`         | Rewrites parts that carry a deletion mask      | When it finishes   | Same rewrite, but only for masked parts                                      |
| `ALTER TABLE ... DROP PARTITION`             | Removes a whole partition (metadata operation) | Instantly          | Almost free, but only if the whole partition is garbage                      |
| TTL                                          | Deletes rows by age during merges              | As merges happen   | Based on time, not "keep the latest 3 versions"                              |

`DROP PARTITION` is the dream, and our partitioning ruled it out. The table was partitioned by a hash of the tenant ID, so every partition mixed live and dead versions from a slice of all tenants. Dropping one would take live data down with it.

Mutations had their own surprises:

- The table allowed **one mutation per replica at a time** (`max_number_of_mutations_for_replica = 1`), so everything queued behind whatever was already running.
- A `DELETE` without a partition filter walks **every part of the table**, even the ones that can't contain matching rows. One of ours was on track for ~90 minutes, almost all of it spent checking parts that had nothing to delete. Adding `IN PARTITION` brought that down to a few minutes.
- `KILL MUTATION` **doesn't roll back**. The parts it already rewrote stay rewritten.

### What we did instead: copy and swap

What worked was flipping the problem around. Instead of deleting the 90%+ we didn't want, copy the small share we *did* want and swap it in:

```sql
-- 1. copy only the versions we keep into a staging table with the same structure
INSERT INTO events_staging
SELECT * FROM events
WHERE _partition_id = '16' AND (tenant_id, version_id) IN (SELECT ... FROM versions_to_keep);

-- 2. verify row counts and checksums per version, then atomically swap the partition
ALTER TABLE events
REPLACE PARTITION ID '16' FROM events_staging;
```

`REPLACE PARTITION` throws away the old parts whole, so the disk comes back a few minutes later (after `old_parts_lifetime`). You read and write only the 3–10% you keep, instead of rewriting everything. The catch: you have to lock writers for that partition while copying. A write that lands during the copy is lost, which our local test caught.

The real lesson is to **design for `DROP PARTITION` from day one**. If old data lands in its own partitions (by date, or by version), retention becomes a metadata operation instead of a multi-day background job. And better still, don't write data you'll need to delete: our final fix was to stop copying unchanged rows into every new version.

## 2. Caching is not transactionally consistent

ClickHouse has a query cache that stores the **final result** of a `SELECT`. Turn it on with `use_query_cache = 1`, and if the same query arrives again it returns the stored result without reading any data.

The part that surprised me: **it never invalidates on data changes**. Inserts, merges, deletes, even replacing the table's data: none of them touch the cache. ClickHouse's own docs describe it as "transactionally inconsistent". An entry stops being served only when:

1. its TTL runs out (`query_cache_ttl`, 60 seconds by default),
2. it gets evicted because the cache is full,
3. someone runs `SYSTEM DROP QUERY CACHE` (or `... TAG 'x'`), on **each** server, since the cache is per server,
4. a query bypasses it with `enable_reads_from_query_cache = 0`, which recomputes the result and overwrites the entry,
5. the server restarts.

That's it.

### Why would anyone build it like this?

My first reaction was "what's even the point of an inconsistent cache?" But it's a deliberate trade-off. Analytical tables change constantly, with pipelines inserting every few seconds and parts merging all the time. If every write invalidated the results for its table, a busy table's cache would almost never hit, and tracking exactly which results an insert affects would make every write more expensive. MySQL's old query cache did invalidate on every write. Under heavy writes it caused so much contention that it was deprecated and eventually removed. ClickHouse took the other side of that trade.

And for analytics, slightly stale is usually fine. A total over millions of rows barely moves in a minute. Getting the number from 30 seconds ago in 2 ms beats recomputing it in 1.5 s.

### The other caches are always correct, and that's because of immutability

This is where the "parts never change" thing pays off. ClickHouse has a whole stack of caches, and the query cache is the only one with a staleness problem:

| Cache                    | What it stores                                     |
| ------------------------ | -------------------------------------------------- |
| Primary index cache      | The sparse sort-key index                          |
| Mark cache               | Where each granule sits inside the column files    |
| Query condition cache    | Which granules a `WHERE` condition matched before  |
| Filesystem cache         | Data from object storage, kept on local SSD        |
| Uncompressed cache       | Decompressed blocks                                |
| **Query cache**          | **Final query results**                            |

Every cache except the last one stores **data, keyed by part**. A part never changes, so its cached data can never be wrong. When data changes, new parts appear, and cache entries for the old parts just stop being used and get evicted. Only the query cache stores a *result*, and a result depends on whichever parts existed when it was computed.

### Other gotchas we hit while evaluating it

- **It's per replica.** With N replicas behind a load balancer, a repeat query hits the cache only if it lands on the same server as the first one. That's roughly 1/N of the time for scattered traffic.
- **Default limits are small:** 1 GiB, 1,024 entries, and 1 MiB per result per server. They're server settings, so you can raise them.
- **Non-deterministic functions throw.** A query using `now()` or `today()` with the cache on fails by default (`query_cache_nondeterministic_function_handling = 'throw'`).

### How you'd build "invalidation" yourself

You don't delete entries. You change the key. `query_cache_tag` is part of what makes two queries "the same", so if you put the data version in the tag, new data gets new entries and the old ones simply expire unused:

```sql
SELECT source, count()
FROM events
WHERE tenant_id = 42 AND version_id = 241
GROUP BY source
SETTINGS
    use_query_cache = 1,
    query_cache_tag = 'tenant:42:rev:57',  -- bump the revision when data changes
    query_cache_ttl = 600;                 -- the backstop
```

In the end we parked it. Our app already had its own versioned cache in front of ClickHouse, and a second, transactionally inconsistent layer underneath wasn't worth the risk of showing someone stale numbers right after they hit "refresh".

## 3. Vertical scaling scales every replica, and keeps them scaled

This one cost us the most.

We run ClickHouse Cloud with a few replicas and vertical autoscaling. Our load is very spiky: say 20% at 10:00, 100% for a few minutes at 10:30, then back down. What I expected was the busy replica getting bigger. What actually happens:

- **Autoscaling resizes all replicas together.** One replica being hot is enough to scale all of them.
- **Scaling up replaces the replicas.** New, bigger replicas come up next to the old ones, then the old ones go away. Over a month, the whole set got swapped out again and again. Every swap starts with **cold caches** (the local SSD cache starts empty), so queries get *slower* right after scaling up, exactly when you need them fast.
- **It holds the bigger size for hours.** After a short burst, our logs showed the cluster staying at the larger size for hours before scaling down.

Over a month, it added up:

| Metric                                    | Value                                   |
| ----------------------------------------- | --------------------------------------- |
| vCPU actually used vs provisioned         | Under a third of what we paid for       |
| Time spent at maximum size                | Most of the month                       |
| Time at maximum size while mostly idle    | Close to half the month                 |
| Scale-ups                                 | Several per day                         |

So for almost half the month we were paying for the biggest cluster while using well under half of it. Even weirder: cutting our *average* load barely changed the bill, because the long hold meant **only the peaks set the price**.

### Bigger machines didn't even make queries faster

The cherry on top: a `max_threads = 4` limit on the database user capped every query at 4 threads, no matter how big the replica was. Scaling a replica up to its biggest size didn't make any single query faster. It only added room for more queries to run at the same time.

That's an argument for **scaling out instead of up**. ClickHouse Cloud's horizontal autoscaling (still in beta when we looked at it) adds and removes whole replicas of a fixed size, and it can't run alongside vertical autoscaling. Replaying a month of our real CPU usage through a model of both, fixed-size replicas that scale by count came out **noticeably cheaper**, *and* spent less time saturated at peaks, because the count could go past our old vertical ceiling.

Another option we looked at, compute-compute separation (separate services for dashboards, ad-hoc analysis, ingestion pipelines and so on, all on shared storage), actually came out **more expensive** on its own. Each service keeps its own minimum size, and each one holds its own spikes for hours. It's great for isolation, but it doesn't save money by itself.

## 4. FINAL is a trap

`ReplacingMergeTree` is the go-to for "keep only the latest version of each row". But because parts are immutable, deduplication only happens **during merges**. Until then, several versions of the same row live side by side, and a plain `SELECT` returns all of them.

The easy fix is `FINAL`:

```sql
SELECT * FROM accounts FINAL WHERE account_id IN (...);
```

`FINAL` deduplicates at read time, which means merging the matching data in memory on every query. On a wide table that's brutal. Our top `FINAL` query, an account lookup that read big map columns, was our most frequent cause of memory-limit failures. CPU spiked every time it ran.

What worked better was picking the latest version ourselves, using only the narrow columns, then fetching the wide columns for just those rows:

```sql
-- tie-break same-second versions by insert block (from the part name), then row position
SELECT account_id,
       argMax(revision_id, (updated_at, toUInt64(splitByChar('_', _part)[3]), _part_offset)) AS latest
FROM accounts
WHERE account_id IN (...)
GROUP BY account_id;
```

It returned exactly the same rows as `FINAL` on real lookups, and ran in about 135 ms instead of 240 ms with less CPU. The extra tie-breakers matter: two versions written in the same second need a deterministic winner, and `FINAL` picks the one inserted last.

## 5. The sort key decides almost everything

In Postgres you can add an index later for almost any query pattern. In ClickHouse the `ORDER BY` key *is* the primary index, and it's sparse: one entry per 8,192-row granule. If your `WHERE` doesn't line up with the start of the sort key, ClickHouse reads everything.

A few things I learned the hard way:

- **Forgetting one filter is catastrophic.** Our big table was sorted by `(tenant_id, version_id, ...)`. Once, I forgot the version filter in a query and it read every stored version of that tenant's data: **292 GiB for one query**.
- **Push every filter you can into `PREWHERE`.** Adding the date range to the inner `PREWHERE` (date was in the sort key) on our biggest dashboard took data read from 213 GiB to 16 GiB across its views, and CPU from 626 s to 137 s, with identical results.
- **An `OR` can switch off index skipping.** One branch of a condition couldn't use the date filter, and the `OR` stopped ClickHouse from skipping on either branch. Splitting it into a `UNION ALL` of two well-filtered reads fixed it.
- **Scan once, aggregate many ways.** Three charts reading the same rows became one query with `GROUPING SETS ((region, source), (region, device), (region, browser))`. The p90 wait went from 31 s to 3.2 s.
- **Column width matters more than row count.** A `SELECT *` over wide text columns doesn't just slow down its own query. It fills the disk and mark caches with data nobody else needs, pushing out what other queries were using.

## 6. "Separate compute" isn't fully separate

At one point I was running a big cleanup and didn't want it slowing down dashboards. Coming from MongoDB, my instinct was "just run it on a separate node". ClickHouse Cloud has compute-compute separation, so I thought that was the answer.

Mostly, but not for writes. A `DELETE` can be *sent* from a second service, but the background work it triggers (mutations, merges) can run on **any read-write service** sharing the storage, including the one serving customers. Read-only services don't do background work at all. Truly fencing it off would mean turning off background merges on the main service, which is a much bigger change than one cleanup justifies.

What does help is workload scheduling: tag queries with a `workload` setting, give each workload a CPU weight, and route background mutations into their own workload with `mutation_workload`. That plus small, partition-scoped deletes run off-peak got us most of the way there.

## Things I'd tell myself on day one

- **Design partitions around how you'll delete data.** If retention can't be a `DROP PARTITION`, it will be a background rewrite of your whole table.
- **Don't store what you don't need.** Every row you write you'll eventually pay to read, merge and delete.
- **Tag every query** with `log_comment`, and give each service its own user. If every service shares one user and nothing is tagged, "who is using all the CPU?" turns into an archaeology project.
- **Query `system.query_log`** (including the rotated `query_log_N` tables, through `merge('system', '^query_log')`). It tells you rows read, bytes read, memory and CPU for every query. Almost every finding in this post started there.
- **Watch the peaks, not the averages**, especially on autoscaling.
- **Rate-limit your own fan-out.** Our worst overload wasn't a bad query. It was one dashboard firing 60 requests at once, each split into ~25 monthly queries, taking the cluster from ~5 busy cores to ~68 in under a minute.

ClickHouse is still one of the most impressive pieces of software I've worked with. Once you accept that parts never change and that merges happen on ClickHouse's schedule, not yours, most of the quirks start to make sense. They just make sense *after* the bill arrives haha.
