# C29 / Round 53 G3 — matched-environment native architecture mock validation (unrun)

## Scope
The previous synthetic integration suite passed 10/10 on Ubuntu 26.04.1 WSL2 x86_64 Python 3.14.4. The binding integrated preregistration was posted at 2026-12-29T02:24:28Z (https://github.com/Dukotah/cicada3301/issues/83#issuecomment-8171658681), before the synthetic-only run at 02:25:13Z; exit 0. This new test concerns the same FAKE-001 mocked controls on matched Ubuntu 24.04 / system CPython 3.12.3 environments, one native x86_64 runner and one native aarch64 runner. It does not validate a real scoring engine, actual shards, full cross-platform result reproducibility, or completion of the C29 round.

## Frozen inputs (unchanged)
Public fork commit 903e62d213539f9c43664b3c4745886e23afb461, directory Round53-G3-Integrated-Prereg:
- verify_shard.py: 4474CCF29E3912985725C9FA8463344B0010C3EBE592DA99321DEA095A914C9C
- histogram_compare.py: F572CB1D7BEE01B77B38C8FB5AF457B4094C05F7C2D785FE47B19FF697E46CCC
- test_histogram_integration.py: C70EC87B5F5A5C1ACE73500D64C583E4A2BEB5BFF03AEA658A5F7DD315A8CAAA
- _kit.py: 76E54D886D84C00A6207B239A2E16A9774FA2A43C4B33126CA3DDE3A0B797229
- Native runner workflow native-mock.yml SHA-256: 1B21090F7C141B1A4F5E145CD9DBE1C9953E8ECA0247BD40B57B195092D8F66F

## Execution controls
GitHub's standard public repository runners ubuntu-24.04 (X64, x86_64) and ubuntu-24.04-arm (ARM64, aarch64) are documented as free. Both images list system Python 3.12.3. The actual runner must confirm expected host OS version ID, runner architecture and uname machine, CPython exact version, before fetching the four public immutable file bytes and checking all hashes. No installed dependencies, secrets, checkout of upstream project, real scoring engine, puzzle data, GPU work, emulation, or third-party actions. The public file download and checksum validation happen before tests. The workflow has empty token permissions, a five-minute job timeout, independent jobs, and allows only the initial run attempt on a dedicated repository branch.

The existing Cicada fork has Actions disabled; do not enable its inherited workflows. With explicit owner approval, create only a new public test repository branchjosh-arch/c29-g3-native-mock-validation. Put this unrun plan and the frozen YAML as an inactive text file in its native-run-once branch (outside .github/workflows). Verify commit-pinned plan and workflow SHA-256. Post the plan hash and permalink on Dukotah issue #83 before any executable workflow is created. Verify the posted comment timestamp and wording. Only then add the exact same YAML bytes at .github/workflows/native-mock.yml on native-run-once, which initiates one two-job run. No other workflow, permissions, repository changes, paid runner, or reruns. If unable to create the exact isolated public repo with standard free runners, or if any expected environment/input differs, stop and report; do not revise or rerun without a new plan.

## Predetermined result
Each job runs exactly: /usr/bin/python3 -m unittest -v test_histogram_integration.
All ten named methods and their subtests must pass on both runners, with exit 0 and the same outcome classes. Capture actual OS, runner label and architecture metadata, full Python version, file checksums, start/end UTC, full output and exit codes. Record both public job URLs and log evidence. Report any failure or mismatch unchanged; no silent retry. This experiment is matched interpreter/OS-base mock validation, not proof of identical engine output. Runner image revisions or patch levels may still differ; report them as environment limitations. Real engine/native shard validation remains separate.

Sources: https://docs.github.com/en/actions/reference/runners/github-hosted-runners ; https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2404-Readme.md ; https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2404-Arm64-Readme.md .

AI assistance: ChatGPT. No experiments run before publication.
