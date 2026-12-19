# Deep supervision of recursion helps on hard mazes: a pre-registered reproduction

**Question.** In a tiny recursive reasoning model, does supervising *every* recursion step ("deep supervision", as in [Less is More: Recursive Reasoning with Tiny Networks](https://arxiv.org/abs/2510.04871), Jolicoeur-Martineau 2025) beat supervising only the final step, at equal counted compute?

**Design.** Pre-registered, with the scoring script and its hash frozen before any run.
- Two arms at equal compute: `ds_acc` supervises every recursion step; `final` supervises the last step only.
- Synthetic mazes; whole-grid exact match after 8 recursion steps.
- Three training seeds, derived mechanically from the frozen plan's hash.
- 1,024 freshly generated held-out mazes, from an eval seed also derived from that hash. These are not the mazes of an earlier pilot.
- Read on EMA (averaged) weights, declared as the primary read up front; raw weights serve as a sign check.
- A KILL could only be declared on evidence of *no* effect.
- 13×13 mazes are the primary plan; 9×9 mazes are supporting only.

**Result (13×13 mazes, primary).**

| | `final` only | `ds_acc` (every step) |
|---|---|---|
| Exact match at 8 steps (EMA) | 0.702 | **0.868** |
| Difference | | **+16.6 points** |
| Per training seed | | +17.3 / +21.9 / +10.6 (ahead in all three) |

- **Depth matters:** with deep supervision, accuracy rose from **0.029 at one step to 0.868 at eight**.
- **Raw weights point the same way:** +31.5 points.
- **Odds favoured the control:** at equal compute, `final` got 1.78× more optimizer steps (3,938 vs 2,216).

**Limits.**
- **The effect is task-specific:** on easier 9×9 mazes both arms were near ceiling (0.90–0.92), and deep supervision showed no advantage (−2.0 points). It helps where the task needs depth.
- **This is a screen, not a confirmation:** three pre-derived seeds. Confirmation on an independent seed draw is pending.
- **How strong the evidence is:** the seed-level evidence is "ahead in 3 of 3 seeds". A maze-level test across the shared 1,024 eval mazes (503 vs 116) measures eval-set noise, not run-to-run variation, so it isn't a generalisation claim.
- **Raw weights are noisy:** raw `final` swings 0.10–0.73 across seeds, and the verdict rests on EMA weights.

Reviewed by an independent second model (Sonnet): the reviewer re-ran the pinned scorer (byte-identical output), re-derived the seeds, and recomputed every headline number from the per-item results.
