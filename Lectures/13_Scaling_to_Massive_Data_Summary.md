# ADA — Lecture 13: Scaling to Massive Data

**Course:** Applied Data Analysis (CS-401), EPFL  
**Lecturers on the supplied slides:** Clément Pit-Claudel and Robert West  
**2026 course slot:** 9 December 2026 (the final two topics were swapped)  
**Source:** *Scaling to Massive Data*, 84-slide deck labeled **Lecture 12, 3 December 2025**.

> **Central idea:** When data no longer fits comfortably on one computer, the challenge is not simply writing faster Python. We must **distribute storage, parallelize work, and stream data**, while minimizing communication and recovering from failures. MapReduce and Spark provide progressively higher-level ways to do this.

*Scope: Main concepts and selected examples from the supplied PDF, rather than a slide-by-slide transcription. The linked Google Slides speaker notes could not be accessed.*

---

## 1. Why does big data require a different approach?

Earlier ADA exercises largely assumed that the data could be loaded into memory on a single machine (e.g., with pandas). For large logs or scientific datasets, this may no longer be possible.

Three bottlenecks motivate distributed systems:

| Bottleneck | Consequence | Main response |
|---|---|---|
| **Disk / storage throughput** | Reading terabytes on one disk takes a long time | **Distribute** data across machines and disks |
| **CPU throughput** | A single processor cannot complete the computation quickly | **Parallelize** computations |
| **RAM capacity** | Data cannot all be loaded into memory | **Stream** or process it in partitions |

The slides illustrate this with a rough estimate of **5,500 GB of Moodle logs per year**. Even reading that much data on one machine can take hours before any real analysis begins.

### Why not buy one giant computer?

Clusters of **commodity machines** are relatively easy to expand, but create new engineering challenges:

- **Failures are routine:** with thousands of machines, some disks or workers will fail during a job.
- **Network communication is expensive** compared with accessing local RAM.
- **Machines differ in speed:** some are overloaded or slow (*stragglers*).

The two recurring questions are therefore:

1. **How should work and data be split across machines?**
2. **How should computation continue if some machines fail or run slowly?**

A good algorithm for one machine is not necessarily a good *distributed* algorithm: transferring data across a network may cost more than computing on it locally.

---

## 2. Distributed aggregation: divide, count locally, combine

The lecture builds intuition using **counting votes**. Imagine that votes are collected in several municipalities.

**Inefficient strategy:** Move every individual ballot to a central location and count everything there.

**Better strategy:** Count locally, send only partial totals, then combine those totals hierarchically.

For example:

```text
Worker A: YES = 2, NO = 3  ──┐
                              ├──> YES = 6, NO = 7
Worker B: YES = 4, NO = 4  ──┘
```

For a collection split into partitions $P_1,\ldots,P_m$, a sum can be computed as:

$$
\sum_{x\in P_1\cup\cdots\cup P_m} x
= \sum_{j=1}^{m}\left(\sum_{x\in P_j}x\right).
$$

This works because addition is **associative** (and commutative): partial sums can be combined without changing the final answer, ignoring floating-point roundoff.

The lecture distinguishes:

- **`seq` (local accumulation):** incorporate records into a partial result on one worker.
- **`comb` (combine):** merge partial results produced by different workers.

**Why this matters:** Send small aggregated summaries instead of transferring all raw records. Not every computation can be parallelized in this simple way; the aggregation must admit a valid combination operation.

---

## 3. MapReduce: map → shuffle → reduce

The Hadoop/MapReduce model formalizes a distributed workflow. The classic example is **counting words in a very large document collection**.

### The three steps

1. **Map:** Independently process input partitions and emit `(key, value)` pairs. For word counting, emit `(word, 1)` for every word.
2. **Shuffle:** Group all emitted values with the same key, potentially moving data between machines.
3. **Reduce:** Aggregate the values for each key, producing the final count.

```text
Input lines              MAP                 SHUFFLE           REDUCE

"cat dog"          (cat,1), (dog,1)       cat: [1,1]       (cat,2)
"cat bird"         (cat,1), (bird,1)      dog: [1]         (dog,1)
                                          bird: [1]        (bird,1)
```

**Important:** MapReduce is **not merely Python's `map()` followed by `reduce()`**. The key ingredient is a distributed system that manages shuffling, storage, execution, and failures.

### Combiners and data movement

For operations such as summation, a **local combiner** can aggregate repeated keys before the shuffle:

```text
Mapper outputs: (cat,1), (cat,1), (cat,1)
Local combine:  (cat,3)
Send across network: only (cat,3)
```

This reduces network traffic. A combiner is only valid when partial aggregation can be merged correctly; it is not automatically safe for arbitrary operations (e.g., averaging raw averages without their counts).

### Why Hadoop/MapReduce was useful

The framework handles infrastructure concerns such as task scheduling, distributed file systems, monitoring, and fault tolerance. If a worker fails, the system can rerun its task elsewhere. If a worker is unusually slow, it may launch a duplicate task (*speculative execution*).

**Limitation:** Multi-stage analyses (filter → join → group → sort → top 5) can require chaining many MapReduce jobs, with substantial boilerplate and intermediate disk/network traffic.

---

## 4. Apache Spark: a higher-level distributed interface

**Spark** lets programmers express operations on large datasets using a familiar, functional style. It manages their distributed execution across a cluster.

### RDD = Resilient Distributed Dataset

An **RDD** is a collection of records that *looks* like one dataset in the program but is **partitioned across machines**.

- **Driver:** Runs your main Python program and coordinates the computation.
- **Executors:** Run tasks on the data partitions, usually on worker machines.
- **Resilience:** Spark can recover lost RDD partitions using their computation history (*lineage*).

The key rule is to avoid needlessly bringing a massive dataset back to the driver.

### Transformations vs. actions

| | Transformation | Action |
|---|---|---|
| Meaning | Defines a new dataset based on an existing one | Triggers work to produce/output a result |
| Examples | `map`, `filter`, `flatMap`, `reduceByKey`, `join` | `count`, `collect`, `take`, `reduce`, `saveAsTextFile` |
| Execution | **Lazy**: builds a plan | **Triggers execution** of the plan |

A typical chain:

```python
result = (rdd
    .map(lambda x: x * 2)
    .filter(lambda x: x > 10))  # No full computation yet

n = result.count()             # Action: triggers computation
```

**Lazy execution** allows Spark to combine steps without materializing every intermediate dataset. It also means defining an RDD is not the same as executing it.

---

## 5. The most useful RDD operations

| Operation | What it does | Example idea |
|---|---|---|
| `map(f)` | Exactly one output per input | Convert strings to numbers |
| `filter(f)` | Keep inputs satisfying a condition | Keep adult users |
| `flatMap(f)` | Zero, one, or many outputs per input | Split lines into words |
| `reduce(f)` | Combine all elements into one result (*action*) | Sum numbers |
| `reduceByKey(f)` | Combine values **separately for each key** | Count visits by URL |
| `groupByKey()` | Group values for each key into collections | Gather all values for a user |
| `join(other)` | Match two keyed datasets | Link users with pageviews |
| `collect()` | Return **all** results to the driver | Only when result is small |

### Worked example: word count in PySpark

```python
lines = sc.parallelize(["cat dog", "cat bird"])

counts = (lines
    .flatMap(lambda line: line.split())
    .map(lambda word: (word, 1))
    .reduceByKey(lambda a, b: a + b))

print(counts.collect())
# e.g. [('cat', 2), ('dog', 1), ('bird', 1)]
```

Why these operations?

- `flatMap` creates **several words** from each line. `map` would instead produce one list per line.
- `map` turns each word into a key–value pair.
- `reduceByKey` adds counts for the same word. It can combine counts locally, reducing communication.
- `collect` transfers the result to the driver; safe here because the vocabulary is tiny.

**Typical trap:** `groupByKey()` can move and store all values for a key; when you only need a sum or count, prefer `reduceByKey()` because it can perform partial aggregation.

### Small algebraic simplifications

```python
rdd.sortBy(lambda x: x).first()  # Usually unnecessary full sorting
rdd.min()                        # Better for finding only the minimum
```

Similarly, two maps can be composed into one: `rdd.map(f).map(g)` is equivalent to `rdd.map(lambda x: g(f(x)))` for pure functions. These transformations encourage thinking about **how much work and communication is actually needed**.

---

## 6. Broadcasts, accumulators, caching, and data locality

Three ideas from the second half of the lecture are particularly useful in practice.

### Broadcast variables: share read-only data efficiently

Suppose every worker needs a lookup set. Passing the whole set with every task is wasteful.

```python
allowed = sc.broadcast({"CH", "FR", "DE"})
filtered = rdd.filter(lambda country: country in allowed.value)
```

The broadcast value is distributed efficiently and reused by tasks on an executor. **Broadcasts are read-only.**

### Accumulators: collect side-effect information

Accumulators let tasks add to a shared counter that the driver can read:

```python
counter = sc.accumulator(0)

def process(x):
    counter.add(1)
    return x * 2

processed = rdd.map(process)
processed.count()       # Trigger execution
print(counter.value)
```

They are useful for monitoring/debugging, but not a reliable replacement for a deliberate aggregation if exact counts matter: Spark may rerun tasks, and transformations may be recomputed.

### `persist()` / `cache()`: reuse expensive intermediates

Without caching, reusing an RDD in multiple actions may cause its transformations to run repeatedly:

```python
prepared = rdd.map(expensive_function)
prepared.persist()

n1 = prepared.filter(condition_a).count()
n2 = prepared.filter(condition_b).count()
```

After the first action materializes it, Spark can **reuse cached partitions** for the second action (depending on storage availability). Caching trades memory/disk space for less recomputation.

**General principle:** Data transfer, repeated computation, and storing intermediate results all have costs. Choose the tradeoff based on how frequently a result is reused.

---

## 7. Higher-level Spark: DataFrames and SQL

The lecture ends by moving away from explicit RDD operations.

**RDDs** are general collections of records; **Spark DataFrames** are distributed tables with named, typed columns. They let Spark optimize operations such as filtering, joining, grouping, and sorting. Spark also supports SQL queries over registered tables.

### Example: popular pages among users aged 18–25

Assume two datasets:

- `users(name, age)`
- `views(name, url)`

We want the **five URLs with the most visits from users aged 18–25**. In Spark SQL:

```sql
SELECT v.url, COUNT(*) AS visits
FROM users AS u
JOIN views AS v ON u.name = v.name
WHERE u.age BETWEEN 18 AND 25
GROUP BY v.url
ORDER BY visits DESC
LIMIT 5;
```

This expresses the same logical workflow as a longer RDD program:

```text
Load users + views
       ↓
Filter users by age
       ↓
Join on user name
       ↓
Group by URL and count
       ↓
Sort descending, keep top 5
```

The **DataFrame and SQL APIs** are usually preferable for relational-style analysis: less code, clearer intent, and more opportunities for execution-plan optimization.

The slides also mention **MLlib**, Spark's library for distributed machine-learning tasks such as logistic regression, decision trees, k-means, and topic modeling.

---

## 8. When should you actually use Spark?

**Not every large dataset needs a cluster.** The point of the lecture is to recognize when a single-machine workflow becomes impractical, not to replace pandas automatically.

Ask:

- Does the data fit in RAM after filtering and choosing only needed columns?
- Could an efficient single-machine tool process it in chunks?
- Is the computation CPU-heavy, or mostly limited by reading data?
- Would parallelism outweigh cluster startup and network/shuffle costs?
- Is the work a one-off analysis or a repeatedly executed pipeline?

The slides offer rough intuition: **20 GB depends on the task; more than 1 TB is a strong reason to consider distributed processing**. These are not universal technical cutoffs.

---

## Quick revision checklist

1. **Why** do storage throughput, CPU speed, and RAM produce different scaling problems?
2. Why is shipping local **partial totals** better than shipping all raw records?
3. What happens during **map → shuffle → reduce**, and why can the shuffle be expensive?
4. What is the difference between a **combiner** and a final reducer?
5. What are the roles of Spark's **driver**, **executors**, and **RDD partitions**?
6. Which operations are **lazy transformations** and which are **actions**?
7. When should you use `flatMap` rather than `map`? `reduceByKey` rather than `groupByKey`?
8. Why can `collect()` crash the driver on a massive RDD?
9. What problems do **broadcast variables**, **accumulators**, and **caching** solve?
10. Why might a Spark **DataFrame/SQL** solution be easier and faster than writing the same pipeline manually with RDDs?

### Five things to remember

1. **Big-data processing is about distributing, parallelizing, and streaming**, not just faster code.
2. **Minimize data movement.** Local aggregation and data locality can matter more than raw computation speed.
3. **MapReduce = map + shuffle + reduce + fault-tolerant execution**, not simply ordinary functional `map` and `reduce`.
4. **Spark RDD transformations are lazy; actions trigger execution.** Keep results distributed unless they are genuinely small.
5. **Use the highest-level suitable abstraction:** RDDs to understand the mechanics, and DataFrames/SQL for most table-like analyses.

---

*Source: uploaded 84-page *Scaling to Massive Data* slide deck (Clément Pit-Claudel / Robert West, dated 3 Dec 2025). This summary follows the **2026 ADA lecture order**, where network data and massive-data topics were swapped. The linked Google Slides speaker notes were not available; code examples above are adapted for clarity rather than literal transcripts of slide code.*
