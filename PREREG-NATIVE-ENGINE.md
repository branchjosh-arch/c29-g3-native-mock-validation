# C29 / Round 53 G3 — matched GCC native real-engine preregistration (unrun)

## Scope and prior evidence

Coordinator acceptance: https://github.com/Dukotah/cicada3301/issues/83#issuecomment-8240304490 (December 31, 2026 01:14:44 UTC). The coordinator independently recomputed all 34 historical pairs and accepted the fixed cap of 16 for bounded retrospective G3 comparison. The earlier held-out-ID historical report comparison passed 17/17 S2-020..036; this was not prospective blind validation, not a native engine run, and not exact proof. Earlier native mock validation and revised synthetic controls are also separate.

This phase verifies one existing, completed public S2 shard, S2-003, selected as the first calibration ID before native results. Range [486447669, 543792722), 57,345,053 scored entries per architecture (114,690,106 across two full replay jobs, plus fixed verification probes/gates). No additional shard, search interval, candidate method, engine modification, new key or plaintext claim. We know the historical report and retrospective comparators; this is prospective reproducibility of an existing published shard, not blind discovery.

## Freeze and sources

Baseline: Dukotah/cicada3301 PR #66 merge commit 877c95e80f25420e5821024f0a940f616f54c407. Revised verifier and classifier: branchjosh-arch/cicada3301 commit 6d056cb4f4561ab16c5de3ab8d211e10ce065c17, directory Round53-G3-Revision-Prereg. Original exact verifier remains unchanged upstream; revised bounded option remains opt-in.

All following SHA-256 hashes were checked against actual pinned raw bytes before this plan. This was read-only hashing, no engine executed. The input engine is the frozen upstream instrument; no substitution from another transcription, alternative dataset, or Round 60 materials.

- liber-primus/volunteer/run_shard.py: 1cc8cc778609fdd12885f866fa03aec13498521cb670c92a275e50fa61baf2c3 (Git blob ad55207240836992f419fc8609c46695598d3877)
- liber-primus/volunteer/_kit.py: 76e54d886d84c00a6207b239a2e16a9774fa2a43c4b33126ca3dde3a0b797229 (Git blob 789550a025c32dc6d52974ad9d8499b92946dd16)
- liber-primus/volunteer/shards.json: 5b296f5b31501f82ded9048847d2b063968ef1a277525ca2846cea8bd296205c (Git blob c0f473d108092740cd055391279b0db3f54fef79)
- liber-primus/volunteer/results/S2-003.json: c19ed0455bfdf3453711358091ea0e7b164fbd44ace4cbbfaf27eb37cd8a3a21 (Git blob 6e912e3aab15fd6b2d0d8276d31f3fd84d6e3469)
- liber-primus/analysis/round38/S1-s2-windows/ctl_cipher_1234567891.json: 6a4653627f3e87d6f82ca322ef3fd72f7bb64aaa703ab994a7f62c08b2aee44e (Git blob 0511bf7b97759d27dd20c781de42e4718da92655)
- liber-primus/analysis/round36/P1-panel-r36/engine_inputs_copy/grind27.c: 5add8ba8fdd430c8e514543f354d2b1066065a1940031e43e5d9f55cb6025dca
- liber-primus/analysis/round36/P1-panel-r36/engine_inputs_copy/engine.dat: 2b2335420c8a419dfcb58a640cccadc45518bf4a342e8060b81432e69558efef
- liber-primus/analysis/round36/P1-panel-r36/engine_inputs_copy/panel_lm.f32: e46d4bb73d16adeb02262361325b2a6ff578ae436b1374a7725a0a240f7e9928
- liber-primus/analysis/round36/P1-panel-r36/engine_inputs_copy/english_quadgrams.txt: fb82963d1fc4a64b9fc6121f8ca88139fd5b15083dddc9a59f8b14bdb8fe4062
- liber-primus/analysis/round36/P1-panel-r36/engine_inputs_copy/check_panel_gate.py: 1ff1204b8c0567153b550debebf5bed93e724170c7dacee36cd1311296018e74
- revised verify_shard.py: aa7df3c8e5515f07b8be365ef5ff5f10fe04d97d71b0d8727233ea167d7a76cd
- revised histogram_compare.py: 85e1f2374815683159d0ca21bfe099931d282586c8da19e16254c652f7fdd4bc
- inactive workflow native-engine.yml SHA-256: 148C24BC5EA1267A765A7DB5E26B4E734F26121B1E2EFBD936D5E50559F44F6B
- Existing isolated public test repository: branchjosh-arch/c29-g3-native-mock-validation; base main commit 1003a96d616444b8276d198e88fe02fb524c9cb7 contains one mock preregistration document and no workflow. New dedicated branch native-engine-run-once only. The old mock run branch is not involved. The Cicada fork's Actions setting remains unchanged. No upstream modifications.

## Matched execution and budget

One GitHub standard public repository native runner per architecture: ubuntu-24.04 / x86_64 / X64 and ubuntu-24.04-arm / aarch64 / ARM64. Preinstalled GNU GCC exact release 13.3.0 and /usr/bin/python3 CPython 3.12.3, Ubuntu VERSION_ID 24.04 required on each, verified at runtime before input acquisition. Pin PATH=/usr/bin:/bin and CC=gcc. Record full GCC version and target, OS, arch, Python, runner job URL and UTC. ABI target, hardware, runner image patch level and libc may differ, therefore results are not a fully controlled hardware experiment. Historical S2-003 used GCC 15.2.0; both native replays use GCC 13.3.0, and historical comparison is a separate comparison.

GitHub standard public runners are free; no paid runner, third-party actions, secrets, dependency installation, self-hosted runners, remote login, or native emulation. Empty workflow token permissions. Two independent jobs, fail-fast false so both outcomes are visible, 60 minutes maximum per job. Workflow fires only when its exact path is added on dedicated branch; first run attempt only; no automatic rerun, no extra jobs. If a runner is unavailable, versions differ, inputs fail hash checks, or any gate fails, record the failure and stop rather than adapting the plan. Aim to report by January 3 Pacific; if runner availability prevents this, ask coordinator for extension.

From isolated volunteer tree, both jobs first run:
    CC=gcc /usr/bin/python3 run_shard.py --gates-only --threads 2

Record exit status, panel gate, stock V1/V2 self-test, exact planted control and anchor seed. Only if exit 0 and gates pass, record built stock and control binary SHA-256; then exactly once:
    CC=gcc /usr/bin/python3 verify_shard.py results/S2-003.json --full --allow-bounded-histogram-drift --threads 2 --k 32 --kc 16 --windows 8 --window-size 32768 --rng-seed 5303

The unmodified engine CFLAGS are -O2 -std=gnu17 -fopenmp -ffp-contract=off. Preserve source checks, compile results, all outputs, exit code, candidate equality, re-score and missing-window/empty-bin checks, binary hashes and full logs. The verifier repeats gates internally; do not run a second full sweep in exact mode. If either native job fails, report failure, no cap adjustment, no substitutions or silent retries.

## Fixed evaluation

For equal-mass nonnegative integer histograms, D = sum_b abs(reported_b - replay_b)/2, the minimum count transfers between margins (not individual-seed drift). Fixed D<=16 cap from previously accepted calibration. Each native full run must pass all strict exact candidate/score/rank/count/static/sampling checks with the same report, and histogram exact or bounded. No tolerance on strict fields. The logged signed deltas are replay minus reported. For native-vs-native comparison, reconstruct each histogram from the common baseline using its signed delta list (or all-zero deltas only upon confirmed exact pass); validate exact totals and no negative bins; compute D_x86_arm as half the sum of absolute delta differences. Require D_x86_arm<=16 for a matched pair bounded conclusion. Passing against the baseline alone does not imply the pair bound. If missing deltas or either job fails, pair classification unavailable/fail; do not infer results. Report all distances, gate outcomes, job URLs, environment and binary hashes. D=0 on a completed run means exact histogram match for that run, not proof of wider cipher conclusions. A bounded result explicitly is NOT exact proof. This is G3 native validation on one previously completed shard, not all of Round 53.

## Publication gate

Before creating any active workflow, stage this plan and exact workflow as inactive files in the dedicated public branch, verify their commit-pinned bytes, and post the SHA-256 of this file and immutable plan link to issue #83 after Josh's approval. Verify the comment and timestamp. Only then activate the same workflow bytes at .github/workflows/native-engine.yml on that branch, never in upstream or any other branch. Check actual public standard runner repository status before activation. No code submission to upstream or separate result publication without Josh's approval. A syntax-only Bash check passed; no native engine or gate execution performed for this plan. No other data or Round 60 reserved pages/control inspected.

GitHub runner references: https://docs.github.com/en/actions/reference/runners/github-hosted-runners ; https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2404-Readme.md ; https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2404-Arm64-Readme.md.

AI assistance: ChatGPT. Coordinator review generated with Claude Code.
