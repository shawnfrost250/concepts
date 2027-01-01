## Why this topic
- Well, we always need to know if our query/column requires an index or suffers from having one. `EXPLAIN` gives us much more valuable data than we'd ever expect, even if it seems like a foreign language at first. Also, never run `EXPLAIN ANALYZE` on `INSERT`, `UPDATE`, `DELETE`, or other commands that modify data — since `EXPLAIN ANALYZE` actually executes the command, you can accidentally end up deleting everything. Use `BEGIN` + `ROLLBACK` in these situations.

## Output explanation
- **Command we run:**
```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE)
SELECT *
FROM transactions
WHERE user_id = 42
ORDER BY created_at DESC
LIMIT 10;
```
- **Output we get:**
```sql
Limit  (cost=2180.14..2180.16 rows=10 width=39) (actual time=4.441..4.443 rows=10.00 loops=1)
  Output: id, user_id, status, amount, created_at
  Buffers: shared hit=928
  ->  Sort  (cost=2180.14..2180.39 rows=99 width=39) (actual time=4.440..4.441 rows=10.00 loops=1)
        Output: id, user_id, status, amount, created_at
        Sort Key: transactions.created_at DESC
        Sort Method: top-N heapsort  Memory: 25kB
        Buffers: shared hit=928
        ->  Seq Scan on public.transactions  (cost=0.00..2178.00 rows=99 width=39) (actual time=0.226..4.424 rows=83.00 loops=1)
              Output: id, user_id, status, amount, created_at
              Filter: (transactions.user_id = 42)
              Rows Removed by Filter: 99917
              Buffers: shared hit=928
Query Identifier: -6081703853188796891
Planning Time: 0.086 ms
Execution Time: 4.503 ms
```
- **What can we understand about it:**
  - **cost** -> This query has an estimated total cost of 2180.16 units in Postgres. There is no universal way of saying "if it's above `x`, it's bad" — for example, 2180.16 can be perfectly normal for a query like this, but unacceptable for a simple query that runs every 5 seconds.
  - **rows (expected - left side)** -> Shows that the planner expects a total of 10 rows in the end (which matches what we actually got).
  - **width** -> Each row has an estimated average width of 39 bytes.
  - **time** -> It took a total of 4.443 ms up through this node.
  - **rows (returned - right side)** -> How many rows it actually returned.
  - **Buffers (top)** -> Think of it as "where Postgres got those pages from." If it's `hit`, the pages were already lying on its desk (`shared_buffers`); if it says `read`, they weren't on its desk, so Postgres had to request them from the OS cache or disk (extra I/O overhead). For example, Postgres may have a "cold start" the first time, showing all `read` instead of `hit`, and then flip to `hit` on the second run.
    - **Output** -> Simply tells us what this node outputs. If we had written `SELECT id FROM transactions`, it would have just printed `id`.
    - **Sort Method** -> We got `top-N heapsort` (ideal for `ORDER BY ... LIMIT N`). Instead of using `quicksort` (which sorts all matching rows in RAM before handing you what you need — still fine, while `external merge` spilling to disk is the slowest), it kept only a tiny top-10 heap in memory and sorted just those 10 rows. We usually get `quicksort` in cases like an `ORDER BY` without `LIMIT`.
      - **Seq Scan on ...** -> See? This tells us that Postgres ended up scanning the entire table from the first page to the last, checking every row.
      - **Rows Removed by Filter** -> Tells us how many rows our filter (`WHERE user_id = 42`) removed because they didn't match the condition.
  - **Planning Time** -> How many milliseconds the query planner spent figuring out the best way to execute our SQL query before actually running it.
  - **Execution Time** -> The total time it took to actually execute the query (separate from Planning Time).
- **Is it bad?** -> Not necessarily for something niche, but suppose this query runs every time a user opens the app so analysts can see the last 10 transactions — that would be catastrophic. The best way to fix it is to add an index so Postgres doesn't have to scan desperately across all the pages to find what satisfies the condition.

## How we can fix it
- By adding an index, we drastically lower the cost, buffer usage, and execution time:
```sql
CREATE INDEX idx_transactions_user
ON transactions(user_id, created_at DESC);
```
- **Command we run:**
```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE)
SELECT *
FROM transactions
WHERE user_id = 42
ORDER BY created_at DESC
LIMIT 10;
```
- **Output we get:**
```sql
Limit  (cost=0.42..17.85 rows=10 width=39) (actual time=0.052..0.056 rows=10.00 loops=1)
  Output: id, user_id, status, amount, created_at
  Buffers: shared hit=4
  ->  Index Scan using idx_transactions_user on public.transactions  (cost=0.42..172.98 rows=99 width=39) (actual time=0.051..0.054 rows=10.00 loops=1)
        Output: id, user_id, status, amount, created_at
        Index Cond: (transactions.user_id = 42)
        Index Searches: 1
        Buffers: shared hit=4
Query Identifier: -6081703853188796891
Planning Time: 0.091 ms
Execution Time: 0.080 ms
```
- **What can we understand about it** -> Simple: it became drastically better. Now execution takes just 0.080 ms in total, and buffers hit only 4 pages instead of 928. See? Adding an index improved everything drastically — which is great.