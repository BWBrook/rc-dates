# Radiocarbon dates

Start with [the agent guide](manuscript/text/for-agents.md) and
[estimands](manuscript/estimands.md). The root `Makefile` defines the workflow.
Use R 4.5.3 and the recorded `renv.lock`. Environment changes require approval.

Protect selection and retention semantics, likelihoods, deterministic seeds,
common-random-number pairing and validated atomic checkpoints. Run heavy
simulations as resumable jobs in the documented runtime. Prespecify each
scientific decision gate and independently verify the emitted evidence.
Never revise a failed gate after unblinding. Preserve the observation-noise
v1 decision separately from the v2 diagnostic.

Keep `provenance/production-20260710/` and `provenance/observation-noise-20260726/`
immutable. Change accepted figures, tables, source snapshots and checksums only
in an explicit analysis revision. Sample large inputs selectively. Check
licensing, sensitivity and Indigenous data governance before sharing data.

Change reported results in `manuscript/claims.csv` first. Update article,
supplement, brief and agent guide together in the same commit. Run
`make manuscript-check`. Barry reviews the final research output and approves
release, submission, visibility changes and external contact.
