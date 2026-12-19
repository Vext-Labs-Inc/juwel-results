# bf16 mixed-precision training on an Apple M2: 1.29× faster, 40% less memory, same quality

**Setup.** JUWEL One (a small byte-level research model) trained with MLX on one Apple M2 (16 GB). Both arms start from the same checkpoint and see identical batches:
- **A:** fp32 compute.
- **B:** bf16 compute with standard mixed-precision safeguards (fp32 master weights, fp32 evaluation).

Each arm ran three training cycles. A repeat of A's first cycle (A′) measured run-to-run noise. The pass rule (tolerances 0.002 bpb on EMA weights and 0.005 on raw weights per stream, no extra skipped or non-finite steps, ≥ 1.2× speed) was locked before the bf16 arm started.

**Result.**

| | fp32 (A) | bf16 (B) |
|---|---|---|
| Training throughput | 2,311 ids/s | **2,987 ids/s (1.29×)** |
| Including per-cycle eval and save | | 1.23× |
| Per-cycle speed ratio | | 1.25 / 1.29 / 1.34 |
| Peak GPU memory | 4.92 GB | **2.95 GB (−40%)** |
| Skipped / non-finite steps | 0 / 0 | 0 / 0 |

- **Quality:** after the three cycles, the held-out bits-per-byte difference was at most **0.00002** on the averaged (EMA) weights and **0.0005** on raw weights, across every held-out text set.
- **Noise:** A′ reproduced A to about 1e-8.
- **Load:** A′, run during the busiest part of the window, ran at 2,358.5 vs A's 2,338.1 ids/s (+0.9%), so machine load did not visibly drive the speed ratio.

**Limits.**
- **Short span:** three cycles from one checkpoint on one machine. This shows that nothing breaks and nothing measurable is lost over that span, not that a full training run is unchanged.
- **EMA lag:** over this short span the averaged weights still carry a large share of the starting weights, so the raw-weights result carries more of the quality claim.
- **Busy machine:** load average was about 85, other CPU-only jobs were running, and 8.5 GB of swap was in use; load was logged only for the second half. The speed ratio may differ on a quiet machine; an earlier, shorter interleaved test measured +38%.
- **Not yet adopted:** bf16 is not on the main training line. That needs its own pre-registered change, a code review of the flag path and a restart check.

Reviewed by an independent second model (Sonnet): every figure was recomputed from the step and result receipts.
