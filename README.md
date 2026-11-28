# The PORT Ecosystem and ACRE Architecture
**Structural Radiography, Predictive Streaming, and Modular Cartridge Specialization in Language Models**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24517905.svg)](https://doi.org/10.5281/zenodo.24517905)
[![Dataset](https://img.shields.io/badge/🤗%20Hugging%20Face-Benchmarks-yellow)](https://huggingface.co/datasets/JonthNunnes/port-acre-radiography-benchmarks)

## Overview
This repository hosts the technical architecture report and empirical radiography benchmarks for the **PORT** runtime engine and **ACRE** control architecture, enabling multi-domain functional radiography, deterministic Dual-SSD streaming, stateless distributed inference, and modular specialization via hot-pluggable FFN cartridges on commodity hardware.

### Key Validated Results
- **NVIDIA Nemotron-3.5-Lightning-30B-A3B (15W APU):** Profiling 216,232,632 co-activation events across 18 domains yielded an average inter-layer transition perplexity of 3.18 (vs. 128.0 uniform), sustaining a **98.91% live hit rate** (286,140 hits vs. 3,166 misses), **0.00 ms I/O join latency**, **-62.8% RAM working set**, and **+421% generation speed** (up to 5.19 tok/s) via Dual-SSD parity striping and Markov predictive prefetching.
- **LFM2.5-24B-A2B:** 98-domain radiography auditing 2,432 experts and 589,824 neurons showed that only **7.3% of experts (178 units)** account for **62.8% of all activations**, enabling a stateless Edge-Hub topology between notebook and desktop over LAN while keeping the backbone and KV Cache 100% on the edge.
- **LFM3-Omni-2B:** 98-domain radiography (184,320 neurons) guided parallel **Blank Experts** with configurable frozen/plastic partitioning. Proprietary 8-bit packing compressed **116 cartridges** from 32.63 GB down to **7.88 GB** (4.14x reduction, ~70 MB per specialty) with character-exact output parity over 101,282 sanitized records across 118 domains.

## Intellectual Property Notice
Source code, internal prediction and normalization equations, proprietary binary schemas, and implementation routines are deliberately omitted in respect of trade secrecy and Brazilian patent applications filed with INPI: **BR 10 2026 027794-0**, **BR 10 2026 027795-9**, **BR 10 2026 029919-7**, and **BR 10 2026 029920-0**.

## Citation
```bibtex
@techreport{silva2026portacre,
  author      = {da Silva, Jonathan Nunes},
  title       = {The PORT Ecosystem and ACRE Architecture: Structural Radiography, Predictive Streaming, and Modular Cartridge Specialization in Language Models},
  year        = {2026},
  institution = {Zenodo},
  doi         = {10.5281/zenodo.24517905},
  url         = {[https://doi.org/10.5281/zenodo.24517905](https://doi.org/10.5281/zenodo.24517905)}
}
