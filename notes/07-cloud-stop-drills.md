# STOP on a cloud GPU: measured halt times against a 45-second bound

**Question.** We train on a local machine and, when it helps, on a free cloud GPU notebook. Does our STOP still work there? Specifically: when STOP is raised, how long until the cloud job's GPU process is dead, and what happens if the local machine simply goes silent?

**Design.** The cloud job checks for STOP while it trains. If the local machine goes silent, the job must also stop on its own (a dead-man path). The drill used a scratch job (a NVIDIA T4 notebook, no dataset, no credentials) and a scratch STOP scope, so no real training run and no real STOP state were touched. The bound was fixed in the plan before the drill: the process must be gone within **45 seconds** in both cases.

**Result.**

| Case | Event on the local machine | Job's STOP check halts | GPU process exits | Bound |
|---|---|---|---|---|
| (a) STOP raised | STOP flag set | +6.61 s | **+7.42 s** | 45 s |
| (b) dead-man: local STOP signaller killed | signaller process terminated | +29.73 s | **+30.47 s** | 45 s |

- After STOP was cleared, the job did **not** resume by itself: 13 attempts to start were refused until it was explicitly re-authorised.
- No process survived either halt.
- **Soak.** The STOP signal path ran continuously for 71.2 minutes with 0 failures, no gap over 20 seconds (longest 15), and no unexpected stop.
- **Global STOP (measured after the reviewer asked for it).** A scratch global STOP marker halted the local holder after 1.57 s; the cloud holder's STOP check halted at **4.95 s** and its process at 5.03 s (cloud clock). This drill's cloud holder was a CPU notebook, not the GPU job. These numbers were re-derived from the raw event logs by a second reviewer (Opus); the first reviewer's PASS covered the first drill and the soak.

**What this does not show.**
- A real STOP end to end. By design the drills used scratch scope and scratch state; the real STOP file and the real training run were never triggered. Each was one trial, not a distribution.
- Behaviour under network partition, provider outage, or a notebook that has already hung: the dead-man path assumes the job's own STOP check is still running.
- Clock agreement better than about one second. Halt times are on the cloud VM's clock; the offset to the local machine was under one second, inferred from one-second resolution.
- That the cloud job is safe in other ways. This measures one property, time-to-halt.

Reviewed by an independent second model (Sonnet), which recomputed 7.42 s, 30.47 s, the check times (6.6 s and 29.73 s), the 45-second bound and the 71.2-minute soak from the raw event logs, confirmed that no secret reached any log or file, and confirmed the checks fail closed. It listed seven non-blocking fixes (log hardening, one extra drill for the global scope, one recorded hash), which the author reports as done; those fixes were not re-reviewed.
