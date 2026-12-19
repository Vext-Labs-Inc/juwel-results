# A learning-rate decay's gain on raw weights did not reach the EMA weights

**Setup.** JUWEL One, two arms from the same checkpoint on identical batches (same seed, same data order):
- **A:** a constant learning rate.
- **B:** a linear decay to one tenth of that rate over a short probe.

Both keep an exponential moving average (EMA) of the weights. Evaluation used the full held-out protocol on five text streams, on raw and on EMA weights.

**Result (bits per byte; lower is better):**

| Stream | A raw | B raw | B − A raw | A EMA | B EMA | B − A EMA |
|---|---|---|---|---|---|---|
| stream 1 | 1.39490 | 1.37445 | −0.0205 | 1.35241 | 1.35273 | +0.0003 |
| stream 2 | 1.38401 | 1.36503 | −0.0190 | 1.34435 | 1.34453 | +0.0002 |
| stream 3 | 1.63696 | 1.61629 | −0.0207 | 1.59567 | 1.59582 | +0.0002 |
| stream 4 | 1.47910 | 1.46259 | −0.0165 | 1.44251 | 1.44293 | +0.0004 |
| stream 5 | 0.96322 | 0.94751 | −0.0157 | 0.92939 | 0.92968 | +0.0003 |

- On **raw** weights the decay looks like a 0.016–0.021 bpb win on every stream.
- On the **EMA** weights (the ones evaluated and served) it gives nothing (+0.0002 to +0.0004).
- Both EMAs beat the decayed raw weights by about 0.022 bpb.

**Corroboration.** Two earlier controls from the same start with equal compute showed the same pattern: a lower constant rate beat the baseline rate by 0.019–0.020 bpb on raw weights, and +0.0001 to +0.0003 on the EMA.

**Lesson.** Compare learning-rate schedules on the weights you will actually use. A raw-weights comparison can show a gain the EMA already delivers.

**What this does not show.**
- That decay is useless. The EMA's half-life is longer than the probe, so the EMA still holds mostly pre-branch weights. Whether a long warmup–stable–decay phase beats the constant-rate EMA is untested.
- Results beyond this model and this short horizon.

Reviewed by an independent second model (Sonnet): the results file matches the step and result receipts.
