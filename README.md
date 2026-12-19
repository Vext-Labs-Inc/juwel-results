# JUWEL results

Measured results from the JUWEL research program at Vext Labs, mostly on **JUWEL One**, a small byte-level research model.

Every result here was preregistered or has a frozen decision rule, has locked receipts, and passed an independent second-model review before publication. Each note says what the result does **not** show. Model code and weights are not published.

| # | Result | Headline | Note |
|---|---|---|---|
| 1 | JUWEL-zip | Lossless compressor driven by JUWEL One: 35.8–52.3% smaller than `xz -9e` on 3 of 3 test files (model not counted) | [juwel-zip repo](https://github.com/Vext-Labs-Inc/juwel-zip) |
| 2 | Reduced-depth serving | Serving at a reduced inference-depth setting: **1.64× faster** generation with identical output text | [notes/02-reduced-depth-serving.md](notes/02-reduced-depth-serving.md) |
| 3 | Weight quantization | bf16 and int8 weights are behaviour-safe: held-out bpb within ±0.0001 of fp32, 99.75–99.85% token agreement, at 50% and 71% less storage | [notes/03-weight-quantization.md](notes/03-weight-quantization.md) |
| 4 | Learning-rate decay, raw vs EMA | A decay's 0.016–0.021 bpb gain on raw weights is **+0.0002 to +0.0004** on the EMA weights actually used; compare schedules on the weights you serve | [notes/04-lr-decay-raw-vs-ema.md](notes/04-lr-decay-raw-vs-ema.md) |
| 5 | bf16 training on Apple M2 | **1.29× faster** training, **40% less** peak GPU memory, held-out bpb within 0.00002 (EMA) / 0.0005 (raw) over three training cycles | [notes/05-bf16-training-on-m2.md](notes/05-bf16-training-on-m2.md) |
| 6 | Deep supervision of recursion | Supervising every recursion step beat final-only on 13×13 mazes: **0.868 vs 0.702** exact match (+16.6 pts, 3/3 seeds, fresh mazes); no gain on easy 9×9 mazes; a pre-registered screen, confirm pending | [notes/06-deep-supervision-recursion-mazes.md](notes/06-deep-supervision-recursion-mazes.md) |

**Safety and engineering**

| # | Result | Headline | Note |
|---|---|---|---|
| 7 | STOP on a cloud GPU | GPU process gone **7.42 s** after STOP and **30.47 s** after the local signaller died, against a 45 s bound; 13 restart attempts refused until re-authorised | [notes/07-cloud-stop-drills.md](notes/07-cloud-stop-drills.md) |
| 8 | MLX–PyTorch training parity | The cloud PyTorch trainer matches the MLX trainer's evaluation to **5.6e-8** bpb and its training to about **1e-7** per cycle (worst 1.8e-6) over 3 + 5 cycles | [notes/08-mlx-torch-training-parity.md](notes/08-mlx-torch-training-parity.md) |
| 9 | Secret-scanner adversarial review | r2.3 **FAILED** (base64-wrapped tokens passed); r2.5 refuses **244 of 244** planted cases, where r2.4 missed 54 | [notes/09-secret-scanner-adversarial-review.md](notes/09-secret-scanner-adversarial-review.md) |
| 10 | Credential scan of our training corpus | **2,111** hits, **40** plausible third-party literals, all in source code; redaction changed 1,705 training and 51 held-out ids, **0** outside the planned spans | [notes/10-training-corpus-secret-scan.md](notes/10-training-corpus-secret-scan.md) |

More results are added only after they pass review.
