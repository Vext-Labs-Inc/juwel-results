# Continuing a training run on a different framework: parity to about 1e-7 bits per byte

**Question.** We train JUWEL One on an Apple M2 with MLX. To use free cloud GPUs we wrote a PyTorch trainer for NVIDIA T4s. Before trusting it with the real run, does it reproduce the MLX trainer's evaluations, and the MLX trainer's training trajectory, from the same checkpoint?

**Design.** Two admission forks, each from a saved checkpoint of the real run, run on a cloud T4 in fp32. Forks can never be written back to the run's lineage; they exist only to be compared.
- **X0 (evaluation parity).** The cloud evaluates the checkpoint with the full held-out protocol; compare against the local machine's own recorded full evaluation of the same checkpoint.
- **Shadow cycles (training parity).** From the same parent, the cloud trains consecutive cycles on the same batches (the data sampler is seeded by seed and cycle number); compare each cycle's held-out bits per byte to what the MLX trainer produced from the same parent over the same cycles.
- For fork 1 the run configuration was diffed: only paths, cycle count and safety plumbing differed, no training-math setting.

**Bars (the comparison tools' fixed tolerances).** X0: every evaluation key within 0.002 bpb. Shadow cycles: within 0.03 per cycle.

**Result.**

| Gate | X0 worst difference | Shadow cycles | Worst difference per cycle |
|---|---|---|---|
| Fork 1 (3 cycles) | 4.3e-8 (8 rule keys); 5.6e-8 over all 35 shared keys | 3 | 3.0e-7, 1.3e-7, 1.8e-6 |
| Fork 2 (5 cycles) | 4.3e-8 (8 keys) | 5 | 1.3e-7, 1.1e-7, 1.5e-7, 1.7e-7, 1.7e-7 |

The shadow differences are on held-out bits per byte over the text streams (plus three auxiliary negative log-likelihoods in fork 1), the observed differences go in both directions, and they are 4–5 orders of magnitude inside the bars. Fork 2 was run after a decoder-index fix to the PyTorch trainer, and confirms the fix holds through a full gate cycle (full evaluation, checkpoint save).

**Reading.** The two backends agree on evaluation to the 8th decimal and on training metrics to about 1e-7 over several cycles. Parents diverge after the first cycle: the checkpoint files differ in their low bits because the two frameworks round differently, so the claim is metric agreement, not bit-equality.

**What this does not show.**
- Bit-exact equivalence. Weights differ at the rounding level and the differences accumulate; we checked three cycles (fork 1) and five cycles (fork 2), each from one parent, not a long continuation.
- fp32 only. A half-precision cloud run is a separate comparison with its own bars.
- That training loss matches beyond five decimals: per-stream train loss is stored to five decimals, so "equal" there is weak evidence; the 1e-7 held-out numbers are the meaningful signal.
- Single checkpoints and two forks. The shadow rule was one-sided (a large negative difference would also have passed); the observed differences are tiny in both directions, so it did not matter here.
- Speed. Throughput numbers are not part of this note.

Reviewed by an independent second model (Sonnet), which recomputed the X0 and shadow-cycle numbers of fork 2 directly from the raw evaluation records rather than from the comparison script, verified the trained-byte total (7,742,747) and that all cloud rows were produced by the PyTorch backend, and verified the trainer version from file hashes. A second agent that did not run the fork (the trainer's owner) re-derived fork 1's X0 and shadow numbers and diffed the two run configurations (no training-math key differed).
