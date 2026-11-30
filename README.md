# [NeurIPS 2026 Poster] Graph-Based Stochastic Power-UCT: Monte-Carlo Graph Search with Power Mean Estimation

Tung Tran · Viet Bao Mai · Hoang Ta · Tuan Dam

[Paper (PDF)](./Paper.pdf) · [NeurIPS Poster Page](https://neurips.cc/virtual/2026/loc/sydney/poster/154641) · [arXiv](https://arxiv.org/abs/2609.19956) · [Experiments](./experiments/BENCHMARKS.md)

## Overview

In Monte Carlo tree search, different trajectories can reach the same state, spreading simulations across separate copies of that state. GS-Power-UCT uses power-mean backups and pools statistics across visits to the same state at the same search depth, achieving an $O(n^{-1/2})$ root-value convergence rate for a fixed planning horizon and finite power under the paper's assumptions. The paper also studies variants that share statistics across depths and evaluates the methods on five stochastic planning benchmarks, where GS-Power-UCT shows gains in sample efficiency at small and moderate simulation budgets.

## Contact

- Tung Tran — <tung.td235240@sis.hust.edu.vn>
- Viet Bao Mai — <bao.mv225474@sis.hust.edu.vn>
- Hoang Ta — <hoang.taduy@hust.edu.vn>
- Tuan Dam (corresponding author) — <tuan.dam@hust.edu.vn>

## Citation

```bibtex
@inproceedings{tran2026graph,
  title     = {Graph-Based Stochastic {Power-UCT}: Monte-Carlo Graph Search with Power Mean Estimation},
  author    = {Tran, Tung and Mai, Viet Bao and Ta, Hoang and Dam, Tuan},
  booktitle = {40th Conference on Neural Information Processing Systems},
  year      = {2026},
  url       = {https://neurips.cc/virtual/2026/loc/sydney/poster/154641}
}
```
