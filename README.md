# Knapsack Genetic Algorithm with DEAP

## Overview

This project contains a DEAP-based Genetic Algorithm implementation for the **single-constraint 0/1 knapsack problem**.

- [knapsack-ga.py](/knapsack-ga.py)
  - solves the **single-constraint 0/1 knapsack problem**
  - uses the dataset [knap1.txt](/knap1.txt)
  - uses one weight per item and one capacity value

The program:
- uses binary chromosomes
- uses DEAP for the GA implementation
- supports baseline and comparison runs
- generates PNG plots automatically

## The Dataset

### `knap1.txt` — Single-constraint knapsack

This dataset contains **one constraint per instance**.

Each instance includes:
- number of items
- number of constraints (always 1)
- known optimal value
- profit values
- a single weight row
- a single capacity value

**Instance 0 used in this project:**

| Parameter | Value |
|-----------|-------|
| Items (n) | 20 |
| Constraints | 1 |
| Known optimal | 6120 |
| Capacity | 550 |

## Project Files

- [knapsack-ga.py](/knapsack-ga.py): single-constraint knapsack GA
- [knap1.txt](/knap1.txt): single-constraint dataset

## Requirements

- Python 3.10 or newer
- `deap`
- `matplotlib`

## Setup

### 1. Open the project folder

```bash
cd "/path/to/Knapsack"
```

### 2. Create a virtual environment

```powershell
python -m venv .venv
```

### 3. Activate the virtual environment


```powershell
.venv\Scripts\activate
```



### 4. Install dependencies


```powershell
pip install deap matplotlib
```


## Running the Script

### Baseline run

```powershell
python knapsack-ga.py --dataset knap1.txt --instance 0 --mode baseline
```

### Comparison run


```powershell
python knapsack-ga.py --dataset knap1.txt --instance 0 --mode compare
```


### PNG output folder

The script saves PNG files under:

```text
plots_single/
```

Example run folders:

```text
plots_single/instance_0_baseline_seed_42/
plots_single/instance_0_compare_seed_42/
```

Inside a comparison folder you will typically see:

```text
baseline.png
tournament_k_2.png
tournament_k_4.png
roulette.png
rank.png
crossover_one_point.png
crossover_uniform.png
mutation_0_01.png
mutation_0_05.png
mutation_0_10.png
comparison.png
```

## Common Command Arguments

- `--dataset`
  - path to the dataset file

- `--instance`
  - zero-based index of the instance in the dataset

- `--mode`
  - `baseline` for one run using the default settings
  - `compare` for running all operator and mutation comparisons

- `--seed`
  - random seed for reproducibility
  - default: `42`

- `--output`
  - custom root folder for generated PNG files
  - default: `plots_single`

## What the Script Does

The script:
- loads the selected dataset instance
- creates a binary GA representation
- evaluates each solution using a penalty-based fitness function
- runs the baseline or comparison experiments
- saves plots as PNG files

## Plot Types

For each run, the script generates:

- an individual plot for each variant
  - best fitness curve
  - average fitness curve
  - optimal reference line

- one `comparison.png`
  - compares the best-fitness curves of all variants on one graph

## GA Variants Compared

| Variant | Parameter changed | Notes |
|---------|------------------|-------|
| Baseline | k=3, 2-point crossover, pm=0.02 | Reference run |
| tournament_k_2 | Tournament size k=2 | Less selection pressure |
| tournament_k_4 | Tournament size k=4 | Higher selection pressure |
| roulette | Fitness-proportional selection | — |
| rank | Rank-based selection | — |
| crossover_one_point | Single cut-point crossover | — |
| crossover_uniform | Gene-by-gene crossover | — |
| mutation_0_01 | Mutation rate pm=0.01 | Conservative |
| mutation_0_05 | Mutation rate pm=0.05 | Moderate |
| mutation_0_10 | Mutation rate pm=0.10 | Aggressive |

## Notes

- The dataset loader uses whitespace splitting, so wrapped lines in the text file do not cause parsing issues.
- Very negative average fitness values can occur because infeasible solutions receive heavy penalties.
- The known optimal value (6120) is used as a reference line in individual plots, not as a termination condition.

## Example Plots

### Baseline plot

![Baseline plot](plots_single/instance_0_baseline_seed_42/baseline.png)

### Comparison plot

![Comparison plot](plots_single/instance_0_compare_seed_42/comparison.png)
