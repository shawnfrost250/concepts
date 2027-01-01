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

## Practical Exercise
### EASY
* **Exercise:**
```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE)
SELECT *
FROM transactions
WHERE status = 'PENDING';
```
* **Output:**
```sql
Index Scan using idx_transactions_status on public.transactions  (cost=0.29..466.52 rows=947 width=39) (actual time=0.333..1.013 rows=1000.00 loops=1)
  Output: id, user_id, status, amount, created_at
  Index Cond: ((transactions.status)::text = 'PENDING'::text)
  Index Searches: 1
  Buffers: shared hit=624 read=3
Query Identifier: 9010803076311151074
Planning:
  Buffers: shared hit=57 read=5 dirtied=2
Planning Time: 2.523 ms
Execution Time: 1.113 ms
```
* **Evaluation:**
* For further information, we may run different commands (as a query to `pg_stats`) - we may get an output as `{COMPLETED,REJECTED,PENDING}	{0.95053333,0.04,0.009466667}` - which means that the `PENDING` status is only 0.9% of the total rows. This is why Postgres decided to use an index scan instead of a sequential scan (which would have been slower). It initially expected 947 rows, but it actually got 1000 rows. The total execution time was 1.113 ms, which is acceptable for this query. It ended up hiting 624 and reading 3 buffers - not bad, and in finale we got the output we needed - everything is healthy.

### MEDIUM (+FIX)
* **Exercise-1:**
```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE)
SELECT *
FROM payments
WHERE customer_id = 125
ORDER BY created_at DESC
LIMIT 15;
```
* **Output:**
```sql
Limit  (cost=2283.45..2283.49 rows=15 width=51) (actual time=3.685..3.689 rows=15.00 loops=1)
  Output: id, customer_id, merchant_id, amount, status, currency, created_at
  Buffers: shared hit=1031
  ->  Sort  (cost=2283.45..2283.70 rows=100 width=51) (actual time=3.684..3.686 rows=15.00 loops=1)
        Output: id, customer_id, merchant_id, amount, status, currency, created_at
        Sort Key: payments.created_at DESC
        Sort Method: top-N heapsort  Memory: 26kB
        Buffers: shared hit=1031
        ->  Seq Scan on public.payments  (cost=0.00..2281.00 rows=100 width=51) (actual time=0.010..3.668 rows=100.00 loops=1)
              Output: id, customer_id, merchant_id, amount, status, currency, created_at
              Filter: (payments.customer_id = 125)
              Rows Removed by Filter: 99900
              Buffers: shared hit=1031
Query Identifier: -934017660036894156
Planning:
  Buffers: shared hit=4
Planning Time: 0.077 ms
Execution Time: 3.728 ms
```
* **Evaluation:**
* We can clearly notice the same pattern as before, Postgres is doing a Seq Scan, also the shared buffer hits is pretty big for such easy query, the easiest way to fix it is adding an index, but we need to hold back and see the other queries too - to don't add ripetitive indexes.
* **Exercise-2:**
```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE)
SELECT *
FROM payments
WHERE merchant_id = 500
  AND status = 'SUSPICIOUS'
ORDER BY amount DESC
LIMIT 20;
```
* **Output:**
```sql
Limit  (cost=2531.01..2531.02 rows=2 width=51) (actual time=168.930..168.934 rows=20.00 loops=1)
  Output: id, customer_id, merchant_id, amount, status, currency, created_at
  -- Worry not about the read - it's because a cold start
  Buffers: shared hit=3 read=1031
  ->  Sort  (cost=2531.01..2531.02 rows=2 width=51) (actual time=168.929..168.930 rows=20.00 loops=1)
        Output: id, customer_id, merchant_id, amount, status, currency, created_at
        Sort Key: payments.amount DESC
        Sort Method: top-N heapsort  Memory: 30kB
        Buffers: shared hit=3 read=1031
        ->  Seq Scan on public.payments  (cost=0.00..2531.00 rows=2 width=51) (actual time=2.866..168.796 rows=50.00 loops=1)
              Output: id, customer_id, merchant_id, amount, status, currency, created_at
              Filter: ((payments.merchant_id = 500) AND ((payments.status)::text = 'SUSPICIOUS'::text))
              -- See? It's missing an index too, forcing it to query through all the fields
              Rows Removed by Filter: 99950
              Buffers: shared read=1031
Query Identifier: -4064284663406603889
Planning:
  Buffers: shared hit=73 read=3
Planning Time: 2.395 ms
Execution Time: 168.987 ms
```
* **Exercise-3:**
```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE)
SELECT *
FROM payments
WHERE status = 'COMPLETED';
```
* **Output:**
```sql
Seq Scan on public.payments  (cost=0.00..2281.00 rows=90190 width=51) (actual time=0.014..8.125 rows=90000.00 loops=1)
  Output: id, customer_id, merchant_id, amount, status, currency, created_at
  Filter: ((payments.status)::text = 'COMPLETED'::text)
  Rows Removed by Filter: 10000
  Buffers: shared hit=1031
Query Identifier: -1937238622062445242
Planning Time: 0.051 ms
Execution Time: 11.815 ms
```
* **Exercise-4:**
```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE)
SELECT customer_id, amount, created_at
FROM payments
WHERE customer_id = 125
ORDER BY created_at DESC
LIMIT 10;
```
* **Output:**
```sql
Limit  (cost=2283.16..2283.19 rows=10 width=22) (actual time=71.506..71.508 rows=10.00 loops=1)
  Output: customer_id, amount, created_at
  Buffers: shared hit=3 read=1031
  ->  Sort  (cost=2283.16..2283.41 rows=100 width=22) (actual time=71.505..71.506 rows=10.00 loops=1)
        Output: customer_id, amount, created_at
        Sort Key: payments.created_at DESC
        Sort Method: top-N heapsort  Memory: 25kB
        Buffers: shared hit=3 read=1031
        ->  Seq Scan on public.payments  (cost=0.00..2281.00 rows=100 width=22) (actual time=1.736..71.372 rows=100.00 loops=1)
              Output: customer_id, amount, created_at
              Filter: (payments.customer_id = 125)
              Rows Removed by Filter: 99900
              Buffers: shared read=1031
Query Identifier: -7524294706424419991
Planning:
  Buffers: shared hit=68 read=20 dirtied=1
Planning Time: 14.898 ms
Execution Time: 71.581 ms
```
* **Final evaluation:**
* Now that we see all the queries, we can clearly say - it's missing the indexes, since all hit the same wall - forced Seq Scan. the fix is simple (firstly check `pg_stats` to be sure on which conditions to add on the `status` index - here is the output: `{COMPLETED,FAILED,PENDING,SUSPICIOUS}	{0.9019,0.05906667,0.029666666,0.009366667}`), now that we know this, we can simply add the index:
```sql
CREATE INDEX idx_payments_customer
ON payments(customer_id, created_at DESC);

CREATE INDEX idx_payments_merchant
ON payments(merchant_id, amount DESC)
WHERE status IN ('PENDING', 'SUSPICIOUS')
```
* **Choice explanation** -> Now that we know the `status` percentage, the fact that `customer_id` uses `created_at DESC` and `merchant_id` uses `amount DESC` make us automatically use both. Answer to the question "Why didn't we add `COMPLETED` too?" - because 90% of `status` uses it, and it will likely fallback to Seq Scan.
* **How it improved:**
* **Exercise:**
```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE)
SELECT *
FROM payments
WHERE customer_id = 125
ORDER BY created_at DESC
LIMIT 15;
```
* **Output:**
```sql
Limit  (cost=0.42..58.88 rows=15 width=51) (actual time=0.022..0.046 rows=15.00 loops=1)
  Output: id, customer_id, merchant_id, amount, status, currency, created_at
  Buffers: shared hit=18
  ->  Index Scan using idx_payments_customer on public.payments  (cost=0.42..390.17 rows=100 width=51) (actual time=0.021..0.044 rows=15.00 loops=1)
        Output: id, customer_id, merchant_id, amount, status, currency, created_at
        Index Cond: (payments.customer_id = 125)
        Index Searches: 1
        Buffers: shared hit=18
Query Identifier: -934017660036894156
Planning Time: 0.083 ms
Execution Time: 0.068 ms
```
* **Exercise:**
```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE)
SELECT *
FROM payments
WHERE merchant_id = 500
  AND status = 'SUSPICIOUS'
ORDER BY amount DESC
LIMIT 20;
```
* **Output:**
```sql
Limit  (cost=0.28..24.29 rows=2 width=51) (actual time=0.029..0.059 rows=20.00 loops=1)
  Output: id, customer_id, merchant_id, amount, status, currency, created_at
  Buffers: shared hit=24
  ->  Index Scan using idx_payments_merchant on public.payments  (cost=0.28..24.29 rows=2 width=51) (actual time=0.029..0.057 rows=20.00 loops=1)
        Output: id, customer_id, merchant_id, amount, status, currency, created_at
        Index Cond: (payments.merchant_id = 500)
        Filter: ((payments.status)::text = 'SUSPICIOUS'::text)
        Rows Removed by Filter: 5
        Index Searches: 1
        Buffers: shared hit=24
Query Identifier: -4064284663406603889
Planning Time: 0.094 ms
Execution Time: 0.080 ms
```

### HARD
* **Scenario + Exercise:**
A fraud monitoring endpoint retrieves the five highest-value rejected transactions. The endpoint executes frequently and has a database execution budget of 2 ms.
```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE)
SELECT
    id,
    user_id,
    amount,
    created_at
FROM transactions
WHERE status = 'REJECTED'
ORDER BY amount DESC
LIMIT 5;
```
* **Output:**
```sql
Limit  (cost=830.51..830.53 rows=5 width=30) (actual time=2.351..2.353 rows=5.00 loops=1)
  Output: id, user_id, amount, created_at
  Buffers: shared hit=923
  ->  Sort  (cost=830.51..840.51 rows=4000 width=30) (actual time=2.350..2.351 rows=5.00 loops=1)
        Output: id, user_id, amount, created_at
        Sort Key: transactions.amount DESC
        Sort Method: top-N heapsort  Memory: 25kB
        Buffers: shared hit=923
        ->  Index Scan using idx_transactions_status on public.transactions  (cost=0.29..764.08 rows=4000 width=30) (actual time=0.028..1.698 rows=4000.00 loops=1)
              Output: id, user_id, amount, created_at
              Index Cond: ((transactions.status)::text = 'REJECTED'::text)
              Index Searches: 1
              Buffers: shared hit=923
Query Identifier: -9160419960640267531
Planning Time: 0.090 ms
Execution Time: 2.379 ms
```
* **Evaluation** -> Well, we can clearly see that it's over the threshold (2.379 ms), but it already has an index, we should check initially which index it uses:
* **Command:**
```sql
SELECT *
FROM pg_indexes
WHERE tablename = 'transactions';
```
* **Output:**
```sql
#	schemaname	tablename	indexname	tablespace	indexdef
1	public	transactions	transactions_pkey	NULL(no value)	CREATE UNIQUE INDEX transactions_pkey ON public.transactions USING btree (id)
2	public	transactions	idx_transactions_status	NULL(no value)	CREATE INDEX idx_transactions_status ON public.transactions USING btree (status)
3	public	transactions	idx_transactions_user	NULL(no value)	CREATE INDEX idx_transactions_user ON public.transactions USING btree (user_id, created_at DESC)
```
* **Final evaluation** -> We can clearly see that it points to the wrong index (where `created_at DESC` is unused and `status` is separated) - to fix this, it's suggested to drop the indexes and to create a specific index - since our goal is only 2.0 ms. Here is the new index (after we dropped the useless ones):
```sql
CREATE INDEX idx_transactions_amount
ON transactions(amount DESC)
WHERE status IN ('REJECTED', 'PENDING');
```
* **How it improved:**
```sql
Limit  (cost=0.28..0.53 rows=5 width=30) (actual time=0.024..0.029 rows=5.00 loops=1)
  Output: id, user_id, amount, created_at
  Buffers: shared hit=4
  ->  Index Scan using idx_transactions_amount on public.transactions  (cost=0.28..201.19 rows=4000 width=30) (actual time=0.023..0.027 rows=5.00 loops=1)
        Output: id, user_id, amount, created_at
        Filter: ((transactions.status)::text = 'REJECTED'::text)
        Index Searches: 1
        Buffers: shared hit=4
Query Identifier: -9160419960640267531
Planning Time: 0.090 ms
Execution Time: 0.051 ms
```