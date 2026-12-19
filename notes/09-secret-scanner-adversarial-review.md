# A secret scanner that missed base64-wrapped tokens: an adversarial review, and the fix

**Context.** Before we upload files to a third-party compute service, a pre-upload scanner refuses anything that looks like a credential. Our training text is stored as byte arrays, so the scanner reads those arrays as text. Version 2.3 added a mode for them. We asked a second model, which did not write the scanner, to try to get secrets past it.

**What was tested.** The reviewer planted one token per shape in test files, each of: GitHub, Slack, Stripe, AWS, OpenAI-style, JWT, PEM private keys and a few provider-specific shapes, plus "a secret word followed by 40 hex characters". Each was planted several ways: raw, wrapped in base64, straddling the scanner's read-chunk boundary, and in files of different types.

**The bar.** Every planted secret in any file in the upload must be refused. This was the review's acceptance rule.

**Result by version.**

| Version | Verdict | What happened |
|---|---|---|
| r2.3 | **FAIL** | Raw tokens, chunk-boundary straddles and non-array files were all refused. **Base64-wrapped Slack, Stripe and JWT tokens passed**, and so did a base64-encoded "secret word + 40 hex" string, because the base64 decoder ran only part of the rule set. A required evidence file was also empty (0 bytes), so nothing recorded that the scan had passed. |
| r2.4 | **PASS** (code) | Fixes applied: 9 of 9 tests pass, and 3 of them fail on r2.3. Every case above refused. Evidence file written with the scanner's hash, the data's hash and a verdict. Residual found: some token shapes were only checked in the byte-array files, so a Slack-style token in another file type still passed. |
| r2.5 | **PASS** (code) | A **244-case matrix** (each token shape × raw/base64 × file type × chunk-boundary position): **244 of 244 refused. The same matrix on r2.4 misses 54 cases**, including base64-wrapped AWS-style keys, caused by a bug that trimmed the tail of a base64 run and dropped the last bytes of a token. 13 of 13 unit tests pass; the author's cross-run: 4 new tests fail on r2.4 (92 sub-test failures). The extra token shapes now apply to every file type. |

**Rescan of the data.** The real upload set was rescanned with r2.5: verdict pass, 0 refusals, recorded with the scanner's hash and the data's hash (run by the operator after the review; the reviewer did not re-run it). The r2.3 and r2.4 scans of the same data had also passed, so the base64 hole did not hide a secret in this dataset. An earlier private upload of the training text was made before this scanner mode existed. It held the unredacted source-code data, including 40 credential-shaped literals from public repositories (liveness not tested), described in [note 10](10-training-corpus-secret-scan.md); the uploads described here use the redacted copy.

**Lessons.**
1. Decoders must apply the *same* rules as the raw path. Ours ran a subset.
2. Test negatives by construction: plant each shape each way, and run the same matrix on the previous version to confirm the tests can fail.
3. A scan with no recorded evidence did not happen. Require the scanner to write its own hash, the data hash and a verdict.

**What this does not show.**
- That the scanner catches secrets of an unknown shape or an unrecognised encoding (hex, gzip, double base64, split across lines). It targets known shapes plus entropy and keyword rules; random high-entropy secrets without a known shape remain an accepted residual risk.
- That the uploaded data held no secret: the rescan found none, but it is only as good as the scanner. That earlier uploads were clean: one was not (see above).
- Performance, false-positive rate on other corpora (the scanner's false-positive count on this dataset, 102 files, was not re-verified by the reviewer), or behaviour on other platforms.

Reviewed by an independent second model (Haiku), which wrote and ran the adversarial matrix itself, cross-ran the new tests against the old code to confirm they fail there, and confirmed hashes of the released code and tests.
