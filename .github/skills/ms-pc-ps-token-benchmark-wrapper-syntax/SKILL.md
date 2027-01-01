---
name: ms-pc-ps-token-benchmark-wrapper-syntax
description: Maintain and interpret this repository’s syntax-only consumer validation for the upstream PowerShell token-generation benchmark utility. Use when changing its validation workflow or pins, or assessing validation results.
---

# Token-benchmark wrapper syntax consumer

Use this skill for `photon-atom-bot/ms-pc-ps-token-benchmark-wrapper-syntax`. The repository is a consumer of one upstream validator; it does not contain or duplicate the benchmark implementation. Its validator ID is `ps-token-benchmark-wrapper-syntax`, and its stated purpose is to check that the upstream token-generation benchmark PowerShell file parses.

## Workflow

1. Read `README.md` and `.github/workflows/validate-upstream.yml` before changing wrapper behavior. Treat the README’s pinned upstream suite and source revision as the documented contract.
2. Keep changes limited to this consumer’s workflow, validator selection, and documented pins unless the request explicitly authorizes work in the upstream repository. If intentionally upgrading the upstream revision, update both suite/source pins together and verify the resulting workflow still passes the documented validator ID.
3. For validation, prefer the repository workflow on its configured push, pull-request, or manual-dispatch paths and inspect its result. The README documents PowerShell 7 (`pwsh`) parsing as the syntax check; only attempt an equivalent local parse when the exact pinned upstream source is available. Do not substitute a benchmark run for syntax validation.
4. Report the exact workflow/result or static check performed, the revision/validator context if available, and any missing evidence. Distinguish “PowerShell syntax parsed” from runtime correctness, token throughput, accuracy, or hardware performance; this consumer does not establish those claims.

## Boundaries and safe verification

- Do not add or imply a local benchmark implementation or a dedicated test file; the README says this consumer delegates validation upstream and has no dedicated test.
- Keep syntax-only verification static and parsing-focused. Do not describe it as runtime, integration, hardware, throughput, or accuracy validation.
- Do not launch token-generation benchmarks or other expensive or hardware-affecting workloads unless the user explicitly asks. If asked, clarify that such a workload is outside this wrapper’s syntax check; obtain the necessary scope and environment details before running it.
- Do not conceal or patch over upstream failures from this consumer. State when source, workflow, or result evidence was not inspected or unavailable, and avoid claims beyond that evidence.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
