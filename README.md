# Skip list vs. treap

A C++ benchmark that compares insert, search, and delete operations on a skip list and a treap. It measures each structure on increasing, decreasing, random, and repeated values.

## Sample results

![Recorded total times for skip-list and treap workloads](charts/summary_total_comparison.png)

The chart compares total time across four input patterns and three workload sizes. See the [underlying CSV](results/summary.csv) and [benchmark report](docs/benchmark-report.pdf).

## Build and run

Use CMake 3.31 or newer and GCC with C++20 support. Run from the repository root.

```sh
cmake -S . -B build -DCMAKE_CXX_COMPILER=g++
cmake --build build
./analizaHeap
```

The repository includes small and medium workloads in `teste/`. Run `./simple_test_generator` before the benchmark to generate all workloads, including the large cases. It overwrites existing inputs and can use substantial disk space and memory. The benchmark writes CSV files to `results/`.

## Generate charts

Install the plotting dependencies and run the script from the repository root. See [charts/](charts/) for the recorded per-workload plots.

```sh
python3 -m pip install -r requirements.txt
python3 graph.py
```
