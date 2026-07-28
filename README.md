# Benchmarking SBI runs

This repository contains raw results for the manuscript ["Benchmarking Simulation-Based Inference"](https://sbi-benchmark.github.io). For dataframes compiled from these results and explanations please see:

> https://github.com/sbi-benchmark/results/tree/main/benchmarking_sbi

## Downloading the data

The raw run data (~17.5 GB, ~148k files) has moved to the Hugging Face Hub:

> https://huggingface.co/datasets/mackelab/benchmarking_sbi_runs

Download it with a single command using the [`hf` CLI](https://huggingface.co/docs/huggingface_hub/guides/cli) (`pip install -U huggingface_hub`):

```bash
hf download mackelab/benchmarking_sbi_runs --repo-type dataset --local-dir .
```

