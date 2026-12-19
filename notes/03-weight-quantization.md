# Weight quantization: bf16 and int8 are behaviour-safe; int4 is not (strictly)

**Model.** JUWEL One, one fp32 research checkpoint (89,472,412 bytes).

**Behaviour vs fp32** (frozen criteria: macro bpb delta ≤ +0.02, token agreement ≥ 98%, and every stream's delta ≤ +0.04; held-out light dev eval over 5 text streams, 2,000 fixed positions):

| Weights | Macro bpb | Δ vs fp32 | Token agreement | Verdict |
|---|---|---|---|---|
| bf16 | 1.4711 | −0.0001 | 99.85% | **PASS** |
| int8 (q8) | 1.4712 | +0.0000 | 99.75% | **PASS** |
| int4 (q4) | 1.4794 | +0.0082 | 96.15% | strict FAIL; proposed relaxed tier (≤ +0.05, ≥ 95%) PASS |

**Storage:**

| File | Bytes | vs fp32 |
|---|---|---|
| fp32 | 89,472,412 | — |
| fp32 + gzip -9 | 82,924,688 | −7.3% (float weights barely compress losslessly) |
| bf16 | 44,741,794 | −50.0% |
| int8 | 25,771,292 | −71.2% |
| int4 | 14,690,658 | −83.6% |

**What this does not show.**
- **Speed.** On the MLX CPU backend the quantized path was **12–18× slower** for batched work (a 1×128-id forward pass and a 256-id prefill), and single-row decode was about 0.6× fp32. Quantization here saves storage and memory, not time.
- Task quality beyond next-byte prediction, which is still at floor for this model.

Reviewed by an independent second model (Opus): PASS, every scored artifact post-dates the frozen prereg.
