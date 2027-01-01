## Why this topic
* Well, this topic is actually EXTREMELY important in Postgres. Nobody wants to randomly end up with this: *"Hmmm, let's query this `user_id` from `customers` (a foreign key)"* — Postgres does what you asked, but it first inspects all 100,000,000 rows you have, finds the key, and shows it to you. Congrats, you just wasted a "little bit" of time. To fix it, we add indexes. Let me explain.

## Utility
- Why are indexes needed? To avoid situations like the one above. But how do they help Postgres avoid them? Let me explain a normal sequential scan vs. a B-Tree index (simplified):
  - **Sequential Scan** -> Instead of using a separate lookup structure, Postgres checks every row. For example, say you run this (skipping the redundant parts): `WHERE user_id = 84214` — it starts scanning through all the rows, and it actually won't stop even after finding a match (since Postgres assumes there might be another one) unless you add a `LIMIT 1` or make the column `UNIQUE`. Since Postgres stores data in pages (8 KB per page), it reads from the first page to the last.
  - **Index (B-Tree Index)** -> Instead of sequentially scanning every row, it follows a few quick steps: check the **Root / Internal Page** -> follow the pointer to the **Leaf Page** -> jump to the **Heap**:
    * **Internal Page** -> Instead of reading from the first page to the last, Postgres checks the internal pages, which store sorted separator keys and pointers (conceptually like ranges such as `1–300`, etc.). Here Postgres sees which branch our value falls into (and if it's a string, it searches in alphabetical order based on collation).
    * **Leaf Page** -> Holds the entry it needs: our `user_id` value + **CTID** (a physical address written as `(page x, slot x)` so Postgres knows exactly where to find the full row).
    * **Heap** *(separate table file)* -> Stores all the actual rows, columns, etc. (Postgres reads directly from here during a Seq Scan too).

## Benchmarking Difference
[See inside postgres/explain_analyze.go](https://github.com/shawnfrost250/concepts/blob/main/postgres/explain_analyze.md)
