# Benchmarks against the R ecosystem

How does annsearchR stack up against the nearest neighbour packages R
users actually reach for? We ran the
[ann-benchmarks](https://ann-benchmarks.com) protocol on two of its
standard datasets, plus single cell PCA data, and compared every library
at **equal recall**, not at equal settings. Two libraries with the same
`ef_search` can land at different recall, so “faster at the same
parameters” says little. Instead each library’s search-time knob is
swept, and we read off the best queries per second (QPS) it reaches at
recall@10 of 0.90, 0.95 and 0.99.

These are numbers from one machine on one day with annsearchR 0.5.0
(ann-search-rs 0.15.0), frozen here rather than rebuilt with the
package. Everything needed to rerun them is in

[`inst/benchmarks/`](https://github.com/bixverse/annsearchR/tree/main/inst/benchmarks).

## Setup

- **Machine:** Apple M1 Max, 10 cores (8 performance, 2 efficiency),
  macOS.
- **Datasets:**
  [Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist),
  60,000 x 784 (28 x 28 greyscale product photos), and SIFT-128,
  1,000,000 x 128 (local image descriptors). Both use 10,000 held-out
  queries, k = 10, Euclidean distance and the ground truth that ships
  with the HDF5 files.
- **Matched build parameters:** HNSW at M = 16 and ef_construction =
  200; Annoy at 50 trees; NN-Descent graphs of degree 30. PiPNN at the
  crate defaults (out-degree 32).
- **Swept at query time:** HNSW and PiPNN `ef_search` from 10 to 640;
  Annoy `search_k` from 500 to 50,000; IVF `nprobe` from 2 to 128; both
  NN-Descent libraries `epsilon` from 0 to 1. BiocNeighbors bakes the
  knob into the index, so its HNSW and Annoy get a fresh build per
  point. The tables show the time for one.
- **Libraries:** annsearchR (Rust, via ann-search-rs), RcppHNSW
  (hnswlib), RcppAnnoy (Spotify’s Annoy), BiocNeighbors (KMKNN, plus
  hnswlib and Annoy), rnndescent (NN-Descent), FNN and RANN (exact
  kd-trees).

Each point is a single timed run over all 10,000 queries. Two repeat
runs of the Fashion-MNIST sweep agreed within about 5% for most points,
but one rnndescent point moved 1.5x between runs. Two SIFT runs put HNSW
and IVF within 10% of each other and PiPNN within 16%. annsearchR’s
Annoy on SIFT came out 3 to 15% slower in this run than in separate
repeats, so its row there is on the low side. Read gaps that small as
ties.

## Results

Each panel is one algorithm family. Up and to the right is better. The
dashed line is annsearchR’s exact brute-force search: an approximate
index below it isn’t worth building on that data.

### Fashion-MNIST, 10 threads

![](figures/fashion-mnist-784-euclidean_t10.png)

Recall vs queries per second on Fashion-MNIST with 10 threads, one panel
per algorithm family

| Method     | Library              | Build (s) | QPS @ 0.90 | QPS @ 0.95 | QPS @ 0.99 |
|------------|----------------------|----------:|-----------:|-----------:|-----------:|
| hnsw       | **annsearchR**       |       3.4 |     90,909 |     66,225 |     44,643 |
| hnsw       | RcppHNSW             |       8.2 |     45,662 |     32,895 |     21,978 |
| hnsw       | BiocNeighbors        |      66.1 |     42,373 |     31,447 |     20,576 |
| nndescent  | **annsearchR**       |       2.0 |     94,340 |     79,365 |     33,223 |
| nndescent  | rnndescent           |      14.4 |     15,244 |     15,198 |     11,947 |
| pipnn      | **annsearchR**       |       0.6 |     78,125 |     57,143 |     38,911 |
| ivf        | **annsearchR**       |       0.4 |    123,457 |    123,457 |    104,167 |
| annoy      | **annsearchR**       |       1.8 |     21,459 |     21,459 |      9,690 |
| annoy      | RcppAnnoy (threaded) |      16.7 |     11,834 |      6,402 |      3,550 |
| annoy      | BiocNeighbors        |      15.6 |     11,905 |      6,258 |      3,358 |
| exhaustive | **annsearchR**       |       0.1 |     16,920 |     16,920 |     16,920 |
| kmknn      | **annsearchR**       |       0.6 |     26,316 |     26,316 |     26,316 |
| kmknn      | BiocNeighbors        |     118.1 |        831 |        831 |        831 |
| kd_tree    | RANN                 |        \- |         31 |         31 |         31 |
| kd_tree    | FNN                  |        \- |         30 |         30 |         30 |

### SIFT-128, 10 threads

![](figures/sift-128-euclidean_t10.png)

Recall vs queries per second on SIFT-128 with 10 threads, one panel per
algorithm family

| Method     | Library              | Build (s) | QPS @ 0.90 | QPS @ 0.95 | QPS @ 0.99 |
|------------|----------------------|----------:|-----------:|-----------:|-----------:|
| hnsw       | **annsearchR**       |      43.5 |     78,125 |     46,083 |     27,248 |
| hnsw       | RcppHNSW             |      83.5 |     40,161 |     23,753 |     13,423 |
| hnsw       | BiocNeighbors        |     566.0 |     39,683 |     23,095 |     12,642 |
| nndescent  | **annsearchR**       |      18.7 |    105,263 |     52,632 |     13,680 |
| nndescent  | rnndescent           |     188.5 |      1,943 |      1,943 |      1,731 |
| pipnn      | **annsearchR**       |       4.7 |     75,758 |     40,323 |     26,042 |
| ivf        | **annsearchR**       |       1.1 |     76,336 |     63,291 |     48,077 |
| annoy      | **annsearchR**       |       8.0 |     10,277 |      6,361 |      3,221 |
| annoy      | RcppAnnoy (threaded) |      84.5 |      7,508 |      4,719 |      1,354 |
| annoy      | BiocNeighbors        |      80.0 |      7,794 |      5,030 |      1,377 |
| exhaustive | **annsearchR**       |       0.4 |      3,452 |      3,452 |      3,452 |
| kmknn      | **annsearchR**       |       1.0 |     10,627 |     10,627 |     10,627 |
| kmknn      | BiocNeighbors        |     858.6 |        272 |        272 |        272 |
| kd_tree    | RANN                 |        \- |          6 |          6 |          6 |
| kd_tree    | FNN                  |        \- |          6 |          6 |          6 |

### Fashion-MNIST, 1 thread

The ann-benchmarks convention, and the fair fight for the
single-threaded RcppAnnoy, FNN and RANN.

![](figures/fashion-mnist-784-euclidean_t1.png)

Recall vs queries per second on Fashion-MNIST with 1 thread, one panel
per algorithm family

| Method     | Library        | Build (s) | QPS @ 0.90 | QPS @ 0.95 | QPS @ 0.99 |
|------------|----------------|----------:|-----------:|-----------:|-----------:|
| hnsw       | **annsearchR** |      17.4 |     22,422 |     15,674 |     10,020 |
| hnsw       | RcppHNSW       |      67.0 |      5,609 |      4,021 |      2,710 |
| hnsw       | BiocNeighbors  |      67.7 |      5,631 |      4,010 |      2,722 |
| nndescent  | **annsearchR** |       9.3 |     25,445 |     21,459 |      7,943 |
| nndescent  | rnndescent     |      77.0 |      3,839 |      3,466 |      2,535 |
| pipnn      | **annsearchR** |       2.4 |     20,284 |     14,164 |      9,891 |
| ivf        | **annsearchR** |       0.6 |     33,784 |     33,784 |     29,762 |
| annoy      | **annsearchR** |       6.1 |      4,388 |      4,388 |      2,233 |
| annoy      | RcppAnnoy      |      15.8 |      1,530 |        811 |        440 |
| annoy      | BiocNeighbors  |      15.3 |      1,550 |        821 |        441 |
| exhaustive | **annsearchR** |       0.2 |      6,042 |      6,042 |      6,042 |
| kmknn      | **annsearchR** |       0.5 |      6,435 |      6,435 |      6,435 |
| kmknn      | BiocNeighbors  |     116.3 |         99 |         99 |         99 |
| kd_tree    | RANN           |        \- |         30 |         30 |         30 |
| kd_tree    | FNN            |        \- |         30 |         30 |         30 |

## What the numbers say

- **HNSW:** annsearchR runs about 2x the queries per second of RcppHNSW
  at every recall target on both datasets with 10 threads, and builds
  1.9 to 2.4x faster. Recall at the same `ef_search` is within about
  0.02 of RcppHNSW’s, so the graphs are of the same quality; the Rust
  search is just quicker. On one thread the gap widens to 3.7 to 4.0x:
  RcppHNSW gains more from extra threads than annsearchR does.
- **IVF:** builds in 0.4 s on Fashion-MNIST and 1.1 s on SIFT and, with
  10 threads, is the fastest index at every recall target on
  Fashion-MNIST and at 0.95 and 0.99 on SIFT. NN-Descent wins at recall
  0.90 on SIFT. No other R package ships IVF.
- **NN-Descent:** against rnndescent, 6x faster at recall 0.90 on
  Fashion-MNIST and 54x on SIFT, with builds 7 to 10x faster. At recall
  0.99 the gap closes to 3x and 8x.
- **PiPNN:** the fastest graph build here, 6x quicker than HNSW on
  Fashion-MNIST and 9x on SIFT, because it never runs a beam search
  while building. It gives up 3 to 14% of HNSW’s QPS at the same recall.
  No other R package ships it.
- **Annoy:** RcppAnnoy has no threaded query of its own. The
  “(threaded)” rows do what Seurat does: save the index to a temporary
  file and search it from C++ over a RcppThread pool (an idea from
  uwot), save cost included. annsearchR still does 1.4 to 3.3x the QPS
  and builds 9 to 11x faster.
- **Exact search:** annsearchR’s KMKNN is its fastest exact search on 10
  threads: 1.6x its own brute force on Fashion-MNIST and 3.1x on SIFT,
  and 32 to 39x BiocNeighbors’ KMKNN. On one thread the two are level.
  Both beat the single-threaded FNN and RANN kd-trees by a mile, about
  560x for brute force on Fashion-MNIST.
- **BiocNeighbors:** its HNSW and Annoy are the same C++ libraries
  RcppHNSW and RcppAnnoy wrap, and it shows: the query speeds are within
  7% of each other at every recall target. The difference is the build,
  which runs on one thread whatever `num.threads` says. That’s where its
  9.4 minute HNSW build on SIFT comes from, against 83 s for RcppHNSW.
  KMKNN is its own code, with a 14.3 minute build on SIFT.

## Single cell: Tahoe PCA

Queries per second on held-out points is the ann-benchmarks question.
Single cell asks a different one: how long until I have the kNN graph
over all my cells? Every UMAP and Leiden run starts from that graph. In
the big R frameworks it comes from Annoy: Seurat’s `FindNeighbors()`
builds it with RcppAnnoy, scrapper’s `buildSnnGraph()` with
BiocNeighbors’ Annoy. Both build the 50 trees on one thread. So here’s
the time to the graph on real data, followed by the usual sweep.

- **Data:** one plate of Tahoe-100M, 2,857,393 cells, 32 principal
  components. Random subsets of 500k and 1M cells, plus 10,000 held-out
  cells for the query sweep. Built by `prep_tahoe.R` in the same HDF5
  layout as the ann-benchmarks files.
- **Settings:** k = 15, Euclidean distance, 10 threads, same machine and
  same build parameters as above.

### Time to the full kNN graph

Each point is build plus self-query, from the raw matrix to the k = 15
graph over every cell, each cell counted as its own first neighbour.
Every index builds once and its search knob gets swept. NN-Descent has
no search step: the graph falls out of the descent, either read off the
index (`$extract_knn()`) or from
[`knn_graph_nndescent()`](https://bixverse.github.io/annsearchR/reference/knn_graph_nndescent.md),
which never keeps an index around. Recall comes from 10,000 random cells
against the exact graph.

Seconds to the full graph at each recall target:

| Method | Library | 500k @ 0.90 | 500k @ 0.95 | 500k @ 0.99 | 1M @ 0.90 | 1M @ 0.95 | 1M @ 0.99 |
|----|----|---:|---:|---:|---:|---:|---:|
| ivf | **annsearchR** | 1.1 | 1.1 | 1.3 | 2.7 | 2.7 | 3.1 |
| pipnn | **annsearchR** | 1.8 | 1.8 | 2.3 | 4.1 | 4.1 | 5.2 |
| nndescent, `$extract_knn()` | **annsearchR** | 2.0 | 2.0 | 2.0 | 4.8 | 4.8 | 4.8 |
| nndescent, [`knn_graph_nndescent()`](https://bixverse.github.io/annsearchR/reference/knn_graph_nndescent.md) | **annsearchR** | 2.0 | 2.0 | 2.0 | 4.9 | 4.9 | 4.9 |
| kmknn (exact) | **annsearchR** | 3.5 | 3.5 | 3.5 | 9.8 | 9.8 | 9.8 |
| annoy | **annsearchR** | 3.5 | 6.6 | 6.6 | 8.3 | 15.1 | 22.7 |
| hnsw | **annsearchR** | 7.8 | 7.8 | 8.7 | 17.9 | 18.3 | 23.4 |
| annoy | RcppAnnoy (threaded) | 24.7 | 27.9 | 34.5 | 61.5 | 77.8 | 100.0 |

- **Annoy is the slow part of the pipeline.** RcppAnnoy needs 61 s for
  the 1M graph at recall 0.90, most of it the single-threaded build.
  annsearchR’s own Annoy gets there in 8.3 s.
- **Exact beats approximate.** KMKNN gets the exact graph over 1M cells
  in 9.8 s, 6x faster than RcppAnnoy at recall 0.90.
- **NN-Descent is the no-brainer.** 0.995 recall in 4.8 s at 1M, nothing
  to tune.
  [`knn_graph_nndescent()`](https://bixverse.github.io/annsearchR/reference/knn_graph_nndescent.md)
  takes the same time as `$extract_knn()`, but it never holds the index,
  so it wins on peak memory.
- **PiPNN gets there first among the graph indices**, 4.1 s at recall
  0.96 on 1M cells: a 3.3 s build, then the self-query.
- **IVF is the fastest at every recall target**, 23x RcppAnnoy at 1M and
  recall 0.90.
- **HNSW is the wrong tool for this job.** Its query is nearly free, but
  the 15.8 s build dominates when you only want one graph.

### Queries per second, 1M cells

The ann-benchmarks protocol on the 1M subset, with 10,000 held-out cells
as queries and recall@15.

![](figures/tahoe-1m-32-euclidean_t10.png)

Recall vs queries per second on Tahoe 1M with 10 threads, one panel per
algorithm family

| Method     | Library              | Build (s) | QPS @ 0.90 | QPS @ 0.95 | QPS @ 0.99 |
|------------|----------------------|----------:|-----------:|-----------:|-----------:|
| hnsw       | **annsearchR**       |      15.2 |    344,828 |    212,766 |    125,000 |
| hnsw       | RcppHNSW             |      20.3 |    131,579 |    131,579 |     83,333 |
| hnsw       | BiocNeighbors        |     149.4 |    125,000 |    125,000 |     75,758 |
| nndescent  | **annsearchR**       |       8.1 |    400,000 |    277,778 |     95,238 |
| nndescent  | rnndescent           |     151.2 |      1,861 |      1,861 |      1,861 |
| pipnn      | **annsearchR**       |       3.1 |    238,095 |    163,934 |    104,167 |
| ivf        | **annsearchR**       |       0.4 |    263,158 |    263,158 |    208,333 |
| annoy      | **annsearchR**       |       2.2 |     83,333 |     44,053 |     29,240 |
| annoy      | RcppAnnoy (threaded) |      38.7 |     28,490 |     19,841 |     14,065 |
| annoy      | BiocNeighbors        |      34.4 |     39,062 |     25,063 |     15,798 |
| exhaustive | **annsearchR**       |       0.1 |      4,255 |      4,255 |      4,255 |
| kmknn      | **annsearchR**       |       0.4 |     72,993 |     72,993 |     72,993 |
| kmknn      | BiocNeighbors        |     125.3 |     16,234 |     16,234 |     16,234 |
| kd_tree    | RANN                 |        \- |        151 |        151 |        151 |
| kd_tree    | FNN                  |        \- |        142 |        142 |        142 |

Same picture as ann-benchmarks: annsearchR’s Annoy does 2 to 3x the QPS
of RcppAnnoy and builds 18x faster, HNSW is 1.5 to 2.6x RcppHNSW,
NN-Descent 51 to 215x rnndescent, and BiocNeighbors’ single-threaded
HNSW and KMKNN builds take 2 to 2.5 minutes at 1M. NN-Descent overtakes
HNSW at recall 0.90 and 0.95 here; PiPNN trails HNSW by 17 to 31% on QPS
but builds 5x faster.

BiocNeighbors has the quicker of the two C++ Annoys here, 1.1 to 1.4x
the threaded RcppAnnoy. It searches the index it already holds in
memory, while the RcppAnnoy rows include saving theirs to disk on every
call.

## Caveats

- **Brute force isn’t single-core even on “1 thread”.** On macOS the
  exhaustive index runs large batches through Apple Accelerate. At “1
  thread” it worked out to roughly 570 GFLOP/s on Fashion-MNIST, far
  more than one core can do, so read its 1-thread numbers as
  Accelerate’s. The approximate indices don’t use that path.
- **rnndescent spends its time per query, not in the search.** Its QPS
  stays flat from `epsilon` 0 to 0.3 while recall climbs from 0.59 to
  0.99 on SIFT; only beyond that does the search itself start to cost. A
  fixed cost per call is about 0.25 s, about 5% of a 10,000-query call;
  the rest is roughly 0.5 ms per query regardless of `epsilon`. Where
  exactly that goes is inside its C++ code and wasn’t profiled further.
- **SIFT ground truth:** annsearchR’s exhaustive search reaches recall
  0.9993 against the file’s own ground truth, not 1.0000. Ties between
  integer-valued descriptors are the likely reason; nothing in the
  tables depends on it.

## Rerunning

``` sh
# downloads the HDF5 files once into tools::R_user_dir("annsearchR", "cache")
Rscript inst/benchmarks/bench_ann_benchmarks.R fashion-mnist-784-euclidean 10
Rscript inst/benchmarks/bench_ann_benchmarks.R sift-128-euclidean 10

# Tahoe: build the HDF5 files from a cells x 32 PCA matrix, then sweep and
# time the full kNN graph
Rscript inst/benchmarks/prep_tahoe.R pca_data.qs2 <cache dir>
Rscript inst/benchmarks/bench_ann_benchmarks.R tahoe-1m-32-euclidean 10
Rscript inst/benchmarks/bench_knn_graph.R tahoe-1m-32-euclidean 10

# plots from inst/benchmarks/results/*_sweep.csv
Rscript inst/benchmarks/plot_results.R
```

On SIFT the index builds alone add up to about 97 minutes on the machine
above. BiocNeighbors takes 90 of them: one thread, and a rebuild for
every HNSW and Annoy point.
