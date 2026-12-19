# Reduced-depth serving: 1.64× faster generation, identical output

**Model.** JUWEL One, a small byte-level research model.

**Question.** Does serving at a reduced depth setting instead of the full trained depth lose anything?

**Result (preregistered gate):**

| Measure | reduced | full |
|---|---|---|
| Decode speed, CPU (ids/s) | 108.7 | 66.5 (**1.635×**) |
| Decode speed, wall clock (ids/s) | 152.4 | 93.3 (1.633×) |
| Prefill speed, wall clock | 1.644× faster | — |
| Output text on the gate prompt (160 prompt ids, 96 new ids) | identical | identical |
| STOP compliance | 21/21 | 21/21 |

Held-out next-byte loss from the training logs: moving from the shallowest setting up to the reduced one gains about 0.010–0.015 nats per byte, while going on from the reduced to the full setting adds only 0.0004–0.002.

**Decision.** The reduced setting is the serving default.

**What this does not show.**
- Task quality. The model's native task scores are still at floor, so the behaviour suite cannot show quality gained or lost; the decision rests on speed, identical output and STOP.
- Choosing the setting per input. A learned predictor scored at chance (AUROC 0.52) and a training-free one 0.813; neither is in use.
- One prompt and one machine (Apple M2, MLX CPU stream, batch 1).

Reviewed by an independent second model (Opus), with its fixes applied before publication.
