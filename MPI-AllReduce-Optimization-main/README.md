# MPI All-Reduce Optimization for AI Training

## Project Overview
This project evaluates MPI All-Reduce algorithms for parallel computing and AI training workloads.

## Algorithms Compared
- MPI Built-in Allreduce
- Ring All-Reduce
- Recursive Doubling All-Reduce

## Team Members
- Bhakti Thane
- Soumya Patil
- Shifa Saravanavar

**Project Guide:** Srushti Goni

**Institution:** KLE Technological University, Hubballi

## Experimental Configuration

| Parameter | Configuration |
|---|---|
| Message sizes | 1 KB, 10 KB, 100 KB, 1 MB |
| Process counts | 2, 4, 8 |
| Warm-up iterations | 10 |
| Measured iterations | 100 |
| Timing | MPI_Wtime |

## Performance Graphs

### Execution Time

![2 Processes](graphs/execution_time_2_processes.png)

![4 Processes](graphs/execution_time_4_processes.png)

![8 Processes](graphs/execution_time_8_processes.png)

### Process Scaling

![1 KB](graphs/process_scaling_1KB.png)

![10 KB](graphs/process_scaling_10KB.png)

![100 KB](graphs/process_scaling_100KB.png)

![1024 KB](graphs/process_scaling_1024KB.png)

## Benchmark Results

See the `results/` directory for all benchmark CSV files and performance analysis.

All 36 benchmark configurations passed correctness validation.

## Key Observations
- MPI built-in Allreduce generally delivered the best performance.
- Ring All-Reduce performed competitively for selected message sizes.
- Recursive Doubling performance varied with process count and message size.

## Repository Structure

- `graphs/` – Performance graphs
- `results/` – Benchmark and analysis CSV files
- `screenshots/` – Implementation evidence
