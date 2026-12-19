# We scanned our own training corpus for credentials: 2,111 hits, 40 plausible, and a redaction we verified

**Question.** Our JUWEL One is trained from scratch on public text, public source code and program-generated synthetic data. That kind of data contains accidentally committed credentials. How many are in ours, what are they, and can we remove them without disturbing the data?

**Method.** We ran our pre-upload scanner's two rules over the training and held-out files of the text portion of the training corpus: a high-entropy run rule, and a "secret-sounding word followed by 40 hex characters" rule. Every hit was classified by hand from its shape and surrounding context, with values masked in all notes (first four characters plus a hash). No credential was tested for liveness: using a found secret would itself be misuse.

**Result.**

| | Count |
|---|---|
| Hits (entropy rule 2,087; hex rule 24) | **2,111** |
| Benign | 2,071 |
| **Plausible credential literals** (classified by the scan's author) | **40** (39 train, 1 held-out) |
| Judged live | None (liveness not tested) |

- **All 40 plausible literals are in the source code.** The prose has only benign hits.
- Plausible kinds: browser-type API keys (7), wallet private-key literals, mostly test fixtures (9), OAuth app secrets (3), application-id/client-key pairs for a mobile backend (6), a captcha private key, a consumer secret, an HMAC key, an exchange client key, and 11 other key-like literals found by hand.
- Benign hits, by reason: base64/data blobs 764; identifier-like word strings 470; URL or path ids 211; math or markup 204; public cryptocurrency addresses 121; CamelCase words 120; code-signing signature blocks 55 and 37 more base64 certificate blobs; test vectors and public client ids 36; hex near a generic noun ("key", "token") 14; demo tokens 14; plus smaller classes.
- **None belongs to us.** All 40 are third-party literals from public repositories, so no rotation of our own credentials was needed.

**Remediation and its verification.**
1. *First pass: the 40 plausible spans.* We made redacted copies (equal-length overwrite with a filler byte, so offsets and counts do not move) and pinned the training mix to them. Byte-diff, independently re-derived from the raw arrays: **1,705 training ids changed across 39 spans, 0 changed outside the planned spans; 51 held-out ids changed across 1 span, outside every evaluation window.**
2. *Second pass: every hit the stricter pre-upload scanner still raised on the cloud-bound copy.* **32 further spans** (28 in source code, 4 in prose), blanked for gate compatibility. A reviewer re-diffed every training file against the previous version: 1,466 + 80 + 214 = **1,760 ids changed, 0 outside the plan**, held-out and evaluation bytes unchanged (same files), the data-pin verification passed, and only the data pin changed in the configuration.
3. The reviewer re-read all 32 hits. Eight were credential-shaped (all blanked); 24 were non-credentials (merge hashes, key fingerprints, public-key hashes, demo tokens such as a JWT that verifies only with the public sample secret). None was judged a live credential (liveness was not tested).

**What this does not show.**
- That any of the 40 were live. Classification is by shape and context; the 2,071 "benign" and the 40 "plausible" labels were assigned by the scan's author and not independently re-audited item by item.
- That the corpus is clean. Two detector rules will miss credentials of unknown shape, in other encodings, or in data we did not scan.
- That the trained model forgets them. Redaction changes data going forward; checkpoints already trained on the original text have seen those spans. Whether a model reproduces a credential from memory is a separate measurement.
- The scan ran on a copy; byte identity with the training files was verified for the flagged source-code spans only.
- Anything about data outside the text scanned (the program-generated synthetic data was not scanned).

Reviewed by an independent second model (Sonnet): it re-checked the second-pass redaction end to end (changed-id counts per file, nothing outside the plan, held-out files unchanged, data-pin verification, all 32 hits re-read), and the first pass was reviewed (Sonnet, PASS, held-out windows re-checked). The classification of the original 2,111 hits is the author's.
