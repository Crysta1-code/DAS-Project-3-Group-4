# Sorting Performance Analyzer

**University of Florida | COP3530 - Data Structures and Algorithms**  
**Project 3 | Group 4 | Fall 2026**

## Project Overview

The Sorting Performance Analyzer is a C++ application designed to compare the performance of Merge Sort and Quick Sort across different dataset sizes and distributions.

The application evaluates execution time, element comparisons, auxiliary memory estimates, and sorting correctness to demonstrate how different input characteristics affect algorithm performance.

## Features

- Custom implementations of Merge Sort and Quick Sort.
- Four different dataset distributions.
- Dataset sizes of 100,000, 250,000, and 500,000 elements.
- Individual algorithm execution and side-by-side comparisons.
- Configurable benchmarking with 1–20 trials.
- Execution timing using `std::chrono::steady_clock`.
- Comparison counting and auxiliary memory estimates.
- Automatic sorting correctness verification.
- Full benchmark across all dataset configurations.
- CSV export for performance analysis and visualization.
- Interactive command-line interface with input validation.

## Dataset Configurations

| Dataset Type | Description |
|---|---|
| Random | Randomly generated integers |
| Many Duplicates | Random integers with repeated values |
| Ascending | Integers arranged in increasing order |
| Descending | Integers arranged in decreasing order |

Each distribution supports the following sizes:

- 100,000 elements
- 250,000 elements
- 500,000 elements

## Algorithm Complexity

| Complexity | Merge Sort | Quick Sort |
|---|---|---|
| Best Time | O(n log n) | O(n log n) |
| Average Time | O(n log n) | O(n log n) |
| Worst Time | O(n log n) | O(n²) |
| Average Auxiliary Space | O(n) | O(log n) |
| Worst Auxiliary Space | O(n) | O(n) |
| Stable | Yes | No |
| In-place | No | Yes |

Quick Sort uses randomized pivot selection to reduce the likelihood of unbalanced partitions. However, duplicate-heavy datasets can still negatively affect its performance.

## Project Structure

```text
DAS-Project-3-Group-4/
├── DSAProject3.cpp
├── DataSet.cpp
├── DataSet.h
├── MergeSort.cpp
├── MergeSort.h
├── QuickSort.cpp
├── QuickSort.h
├── Benchmark.cpp
├── Benchmark.h
├── test_merge_sort.cpp
├── resources/
├── .gitignore
└── README.md
```

| File | Purpose |
|---|---|
| DSAProject3.cpp | Main application and interactive menu |
| DataSet.cpp / .h | Dataset generation and sorted answer keys |
| MergeSort.cpp / .h | Merge Sort implementation and statistics |
| QuickSort.cpp / .h | Quick Sort implementation and statistics |
| Benchmark.cpp / .h | Timing, trials, validation, and CSV export |
| test_merge_sort.cpp | Independent Merge Sort correctness tests |

## Getting Started

### Requirements

- C++17 compatible compiler
- GCC / g++
- Git
- Terminal or command prompt

### Clone the Repository

```bash
git clone https://github.com/Crysta1-code/DAS-Project-3-Group-4.git
cd DAS-Project-3-Group-4
```

### Compile the Application

```bash
g++ -std=c++17 -O2 -Wall -Wextra DSAProject3.cpp DataSet.cpp MergeSort.cpp QuickSort.cpp Benchmark.cpp -o SortingAnalyzer.exe
```

### Run on Windows

```powershell
.\SortingAnalyzer.exe
```

### Run on macOS or Linux

```bash
./SortingAnalyzer.exe
```

## Application Menu

```text
================================
 SORTING PERFORMANCE ANALYZER
================================
1. Generate Dataset
2. Run Merge Sort
3. Run Quick Sort
4. Compare Algorithms
5. View Results
6. Run Full Benchmark
0. Exit
```

| Option | Function |
|---|---|
| 1 | Select a dataset distribution and size |
| 2 | Execute Merge Sort |
| 3 | Execute Quick Sort |
| 4 | Compare both algorithms over multiple trials |
| 5 | Display accumulated results from the current session |
| 6 | Benchmark all dataset types and sizes |
| 0 | Exit the application |

## Benchmark Methodology

Each algorithm receives a copy of the same original dataset to ensure a fair comparison. Dataset copying occurs before the timer starts, and correctness verification occurs after the timer stops.

The full benchmark evaluates:

- 2 sorting algorithms
- 4 dataset distributions
- 3 dataset sizes
- 5 recommended trials per configuration

This produces 120 individual sorting runs when five trials are selected.

### Performance Metrics

| Metric | Description |
|---|---|
| Execution Time | Sorting duration in milliseconds |
| Comparisons | Comparisons counted during sorting |
| Auxiliary Bytes | Tracked additional working storage |
| Correctness | Verification against the expected sorted dataset |

Auxiliary byte estimates exclude the original input vector and recursion stack. They do not represent total memory consumption.

## CSV Export

Benchmark results are automatically appended to `results.csv`.

The exported columns are:

```csv
algorithm,data_type,size,trial,time_ms,comparisons,auxiliary_bytes,sorted_correctly
```

The CSV file can be imported into Microsoft Excel or other data analysis tools to create performance charts.

For a fresh experiment, rename or remove the previous results.csv file before running another full benchmark.

## Testing

The Merge Sort module includes independent correctness tests that compare its output against `std::sort`.

Compile the test separately:

```bash
g++ -std=c++17 -O2 -Wall -Wextra -pedantic MergeSort.cpp test_merge_sort.cpp -o test_merge_sort.exe
```

Run on Windows:

```powershell
.\test_merge_sort.exe
```

Run on macOS or Linux:

```bash
./test_merge_sort.exe
```

The integrated application also verifies the correctness of both algorithms after every benchmark trial.

## Key Findings

- Quick Sort demonstrated faster execution on randomly generated datasets in our benchmarks.
- Merge Sort performed significantly better on duplicate-heavy datasets.
- Merge Sort demonstrated more predictable comparison growth across different input distributions.
- Quick Sort requires less additional array storage because it partitions the input in place.
- Execution times may vary depending on hardware, compiler optimizations, and system conditions.

## Team Contributions

| Team Member | Contributions |
|---|---|
| Andres Arvelo | Merge Sort implementation, performance statistics, correctness testing, integration review, and documentation |
| Crystal Schmitt | Quick Sort implementation, randomized pivot selection, dataset generation, and integration testing |
| Katie Wong | Benchmarking framework, execution timing, CSV reporting, menu integration, performance visualization, and report development |

## Technologies Used

- C++17
- Standard Template Library (STL)
- std::vector
- std::chrono
- Git and GitHub
- Microsoft Excel

## Academic Information

Developed as a collaborative academic project for COP3530 - Data Structures and Algorithms at the University of Florida during Fall 2026.
