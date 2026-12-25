<div align="center">

<img src="assets/header.svg" width="100%"/>

</div>

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-toniadreal-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/toniadreal)
[![GitHub](https://img.shields.io/badge/GitHub-ToniAdreal-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ToniAdreal)
[![MIT Blockchain](https://img.shields.io/badge/MIT%2015.S12-Blockchain%20%26%20Money-a31f34?style=flat-square)](https://ocw.mit.edu/courses/15-s12-blockchain-and-money-fall-2018/)
[![Patents](https://img.shields.io/badge/Patents-2-334155?style=flat-square&logo=googlepatents&logoColor=white)]()
[![Papers](https://img.shields.io/badge/Publications-3%20Papers-334155?style=flat-square&logo=arxiv&logoColor=white)]()

</div>

---

## About

Senior Software Engineer (backend/systems), 5+ years production, with a track record spanning verifiable AI asset protocols, on-chain trust infrastructure, and high-stakes trading products. I design systems where proof comes before liquidity — combining systems-engineering rigor with hands-on full-stack delivery.

Previously **WeBank** (Federated Learning Intern, ML Platform & Explainable Risk Systems), **Sony** (AI Product Design), **All Way Success** (Senior PM on the AllWeb3 platform), and **SUSTech** (Research Assistant, Digital Twin Systems). Currently building **Tokenta**, a verifiable AI asset exchange.

Academic background in systems engineering, with 3 published papers and 2 patent applications in AI, digital twin, and ergonomic systems.

---

## Core Competencies

<div align="center">

| Domain | Capabilities |
|---|---|
| **Blockchain Product** | Smart contract escrow, tokenomics design, PRFi/SocialFi mechanics, on-chain reputation systems, DAO governance |
| **AI Infrastructure** | Federated learning (FATE/PyTorch), verification pipelines, oracle-compatible workflows, proof-of-task systems |
| **Full Stack** | Next.js 15, React 19, TypeScript, NestJS, PostgreSQL (Prisma), Docker, GitHub Actions |
| **Web3 Stack** | Wagmi 2, Ethers.js 6, RainbowKit, Viem, multi-wallet authentication, Privy |
| **3D / Creative** | React Three Fiber, Rapier physics simulation, WebGL, interactive badge generators |
| **Data & Analytics** | A/B testing, cohort analysis, KPI modeling, attribution modeling, tokenomics simulations |

</div>

---

## Open Source Engineering

Small, honest, executable projects — full test suites, no inflated claims:

- **[verifygate](https://github.com/ToniAdreal/verifygate)** — Pre-delivery verification harness for coding agents ([live demo](https://toniadreal.github.io/verifygate/)): the LLM (NVIDIA Nemotron via Nebius Token Factory) proposes patches, deterministic checks decide PASS/FAIL, and every verdict ships as a hash-chained, HMAC-signed, replayable evidence record. FAIL → repair → PASS loop, Python and JS samples, ~2.9k tests, self-verifying CI.
- **[campus-secondhand-marketplace](https://github.com/ToniAdreal/campus-secondhand-marketplace)** — Spring Boot 3.2 + React 18 full-stack portfolio reconstruction (monorepo): JPA/Hibernate 6, Flyway, Testcontainers MySQL 8 integration tests, Axios 401 single-flight refresh. Actively built in the open, roadmap tracked as GitHub issues.
- **[rfc9421-signing-demo](https://github.com/ToniAdreal/rfc9421-signing-demo)** — Executable subset of RFC 9421 HTTP Message Signatures (ed25519 / hmac-sha256, RFC 9530 `Content-Digest` binding), with negative verification tests, typed error codes, real benchmarks, and an honest `SECURITY.md`.
- **[escrow-state-machine-ts](https://github.com/ToniAdreal/escrow-state-machine-ts)** — Rule-level reconstruction of an escrow settlement flow from a portfolio case study: state machine with golden fixtures, settlement reports, fund-flow conservation checks, and invariant tests.
- **[federated-learning-dp-sim](https://github.com/ToniAdreal/federated-learning-dp-sim)** — Horizontal federated learning with differential privacy in pure Python (FedAvg, update clipping + Gaussian noise, simplified privacy accounting) on synthetic risk data — an independent reproduction of FATE-style federated workflows, with a centralized/FedAvg/FedAvg+DP comparison experiment and 17 tests.
- **[predictive-maintenance-rul](https://github.com/ToniAdreal/predictive-maintenance-rul)** — Remaining-useful-life prediction mini-system for digital-twin predictive maintenance: synthetic run-to-failure generator, health index, degradation-model estimator, honestly benchmarked against a naive baseline (pooled RMSE 29.4 vs 39.9 cycles), 17 tests.
- **[dataquest-task-lifecycle](https://github.com/ToniAdreal/dataquest-task-lifecycle)** — Reconstruction of a task-lifecycle state machine (13 states, 19 transitions, incl. abandonment/expiration/dispute/resubmit) from a case study: Mermaid diagram generation, SLA deadlines, and a runnable CLI demo.

### Embodied AI / Physical AI

Robot-policy safety and verifiable autonomy, built through global competitions since Oct 2026 — deterministic verdicts and replayable evidence, never model self-report:

- **[twin-teleop](https://github.com/ToniAdreal/twin-teleop)** — Robot-teleoperation digital twin: binary telemetry codec (joint poses/torques + CRC16), deterministic replay, VerifyGate-style trajectory evaluation with PASS/FAIL evidence, Three.js twin viewer. Submitted to the Nebius × NVIDIA Global AI Hackathon (Physical AI track, [public project page](https://devpost.com/software/twinteleop)).
- **[phail-policy](https://github.com/ToniAdreal/phail-policy)** — Nebius × Positronic Physical AI Competition entry: wrist-camera visual-servo pick policy with deterministic grasp verification, evaluated in MolmoSpaces + RoboLab with a full write-up.
- **[twinguard-genhacks](https://github.com/ToniAdreal/twinguard-genhacks)** — Bounded-authority robot policy simulator: every motion checked against an explicit authority envelope before execution, refusals hand control back to the human, all decisions in a SHA-256 hash-chained evidence log; demo video rendered by replaying the evidence records. 20 checks.
- **[gaia-sophia-wisdom-layer](https://github.com/ToniAdreal/gaia-sophia-wisdom-layer)** — GAIA-AI Co-Creating with Sophia: six testable wisdom-and-responsibility laws for social humanoids, a deterministic release-gate validator, and a virtual-robot runtime that enforces gate-validated rule cards per action (handover, harm stop, review-gated resume); Challenge 1 values charter packaged with evidence/risk/impact frameworks and release gates. 56 checks.
- **[guarded-sight](https://github.com/ToniAdreal/guarded-sight)** — Offline VLM safety monitor for robot workcells (DEEPX NPU Physical AI Challenge 2027 prototype): the model proposes, a deterministic authority envelope disposes (zone speed caps, hazard stop thresholds, refusal-budget handover), and every decision lands in a hash-chained evidence log with verdict replay. 20 tests.
- **[pushplan-rgmc2027](https://github.com/ToniAdreal/pushplan-rgmc2027)** — Deterministic planar-pushing planner for the RGMC 2027 Cloud Robotics track (ICRA 2027): quasi-static push model, envelope-checked pushes with a fixed detour ladder, and a hash-chained evidence log with exact replay. 16 checks. Application submitted Dec 2026.
- **[wardguard-healthcare](https://github.com/ToniAdreal/wardguard-healthcare)** — Bounded-authority mission layer for hospital robots (Healthcare Challenge @ RoboCup 2027): deterministic envelope over the Hospital Controller device state machines (doors, CT, lab, OR), refusal budget with staff handover, hash-chained evidence. 16-scenario fault-injection suite with envelope on/off comparison: 0 vs 12 unsafe executions, refusal correctness 1.000. 85 checks.
- **[robosite-amap](https://github.com/ToniAdreal/robosite-amap)** — Spatial-intelligence assessment for robot deployment sites (2026 Amap Spatial Intelligence Developer Competition): deterministic scoring over Amap POI/route data with sensitive-site constraints and hash-chained evidence. 18 checks. [Live demo](https://toniadreal.github.io/robosite-amap/)

---

## Merged Upstream Contributions

Pull requests I authored that were merged into the official upstream repositories:

- **[open-telemetry/opentelemetry-go](https://github.com/open-telemetry/opentelemetry-go/pull/9238)** (CNCF) — Fixed span snapshots reporting zero dropped events and links when span limits are set to 0. Issue #9237, PR #9238, approved by two maintainers and merged on 2026-10-19.
- **[svix/openapi-codegen](https://github.com/svix/openapi-codegen/pull/193)** — Added support for the OpenAPI 3.1 forms of nullability (type arrays and anyOf/oneOf null unions), so the code generator no longer silently drops types and operations. Approved and merged by the maintainer on 2026-10-26.
- **[FOSSBilling/FOSSBilling](https://github.com/FOSSBilling/FOSSBilling/pull/4521)** — Fixed the services list pagination linking to the wrong route. Merged on 2026-10-15.
- **[FOSSBilling/FOSSBilling](https://github.com/FOSSBilling/FOSSBilling/pull/4626)** — Send GET-only DirectAdmin API commands as GET requests (Directadmin.php plus unit test). Merged on 2026-11-03.
- **[FOSSBilling/FOSSBilling](https://github.com/FOSSBilling/FOSSBilling/pull/4657)** — Fixed syncWhois() clearing the stored registration date and skipping nameserver sync when the registrar returns no valid expiry or non-string nameserver values. Approved by admdly and merged on 2026-11-07.
- **[go-gitea/gitea](https://github.com/go-gitea/gitea/pull/40289)** — Fixed stale Markdown preview and diff responses rendering when an earlier preview request finished after a later one (fixes #40223; approach reworked to ExclusiveFetch with the maintainer during review). Approved by wxiaoguang and silverwind, merged by wxiaoguang on 2026-11-10.
- **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent/pull/152843)** — Added the DeliveryGate plugin to the plugin catalog (plugin-catalog/delivery-gate.yaml, pinned to commit 9665a67). Approved by teknium1 and merged on 2026-11-11.
- **[perses/common](https://github.com/perses/common/pull/382)** — Fixed the taskhelper cron runner busy-looping when a cron schedule has no next execution date (IsZero guard in cron_runner.go plus regression test). Merged by Nexucis on 2026-11-12.
- **[FOSSBilling/FOSSBilling](https://github.com/FOSSBilling/FOSSBilling/pull/4665)** — Added two regression tests for the sanitizer's long-input truncation (inputs over Symfony's 20,000-byte limit keep their tail content instead of rendering empty; refs #4664, functional fix already on main in #4210). Approved and merged by admdly on 2026-11-12.
- **[FOSSBilling/FOSSBilling](https://github.com/FOSSBilling/FOSSBilling/pull/4625)** — Fixed getCurrencyLayerRates calling the retired currencylayer endpoint (api.apilayer.com/currency_data/live): moved the request to api.currencylayer.com/live per the official API spec, with no change to response parsing, plus regression tests for the currency API. Fixes #4624. Merged by admdly on 2026-11-16.
- **[Primly/hermes-agent](https://github.com/Primly/hermes-agent/pull/1)** — Required a newline boundary for the buffered-steer suffix match, so a mid-line suffix no longer silently retires a distinct live steer (fixes the reported repro in NousResearch/hermes-agent#156975). Merged by Primly on 2026-11-18.
- **[apache/storm](https://github.com/apache/storm/pull/9296)** (Apache Software Foundation) — Fixed Python 3 incompatibilities in bin/docker-to-squash.py (fixes #9291). Approved by rzo1 and reiabreu and merged by rzo1 on 2026-11-30.
- **[Adyen/agent-marketplace](https://github.com/Adyen/agent-marketplace/pull/1134)** — Documented pinning a release with `go install @<commit>` in the install docs (fixes #922; Go module major-version semantics: go.mod has no /v5 suffix, so v5.x tags are rejected and pinning must use the tag's commit). Approved and merged by AlexanderGrooff on 2026-12-01.
- **[podman-container-tools/container-libs](https://github.com/podman-container-tools/container-libs/pull/1375)** (Podman container image libraries) — Fixed reused image layers keeping stale `zstd:chunked` annotations when the reused blob's final compression is no longer zstd:chunked, so a gzip layer no longer carries chunked annotations describing the original blob's TOC (fixes #123; strips via the existing annotationsAfterCompressionChange helper before fresh compression annotations merge, with regression tests). Approved and merged by mtrmac on 2026-12-12.
- **[FOSSBilling/FOSSBilling](https://github.com/FOSSBilling/FOSSBilling/pull/4795)** — Normalized registrar lock and privacy flags to `?bool` in `Registrar_Domain`, so integer and string adapter values (such as `1` and `'true'`) no longer throw a `TypeError` during WHOIS synchronisation and the string `'false'` is no longer cast to privacy-enabled (fixes #4792; `filter_var` with `FILTER_NULL_ON_FAILURE`, unrecognized values become `null` and are skipped by the existing guards, with a 15-case dataset run against both setters). Approved and merged by admdly on 2026-12-14.
- **[FOSSBilling/FOSSBilling](https://github.com/FOSSBilling/FOSSBilling/pull/4801)** — Fixed marking an invoice as paid failing with "Payment gateway is required" when neither the request nor the invoice names a gateway: `validateAdminMarkAsPaidRequest` now falls back to the sole enabled gateway when exactly one is enabled, and keeps the explicit error with zero or several enabled gateways (fixes #4718; disabled-gateway and Custom-gateway transaction-id checks run unchanged after the fallback, and an explicit `gateway_id` still wins, with regression tests for the sole-gateway, zero-gateway, and two-gateway cases). Approved and merged by admdly on 2026-12-16.
- **[libtom/libtomcrypt](https://github.com/libtom/libtomcrypt/pull/839)** — Required the DER UTCTime and GeneralizedTime decoders to consume the whole content, so trailing bytes after the terminal `Z` or a complete `±hhmm` offset are no longer silently dropped (follow-up to #812/#822: the gap also let a no-seconds UTCTime plus 2 trailing bytes pass the flexi decoder's length check added in #822, with regression tests in `tests/der_test.c`). Approved and merged by sjaeckel on 2026-12-16.
- **[dagucloud/dagu](https://github.com/dagucloud/dagu/pull/5470)** — Fixed the execution/step log viewers treating a total one past the shown lines as a trailing-newline artifact even when the API reported more lines available, which hid pagination on a full first page and misnumbered tail views (fixes #5466; the correction now applies only when `hasMore` is false, with a regression test per viewer). Merged by yohamta0 on 2026-12-22.
- **[vanwayplus/open_solved_jepa](https://github.com/vanwayplus/open_solved_jepa/pull/7)** — Loaded checkpoints with `weights_only=True` in both externally-fed checkpoint paths, removing pickle deserialization of untrusted checkpoint files. Merged by vanwayplus on 2026-12-24.
- **[tensorpass/aiconnect](https://github.com/tensorpass/aiconnect/pull/1264)** — Listed every public subpath exported by `packages/core` in its README: the paragraph named only four of the seven exports, omitting `./mcp`, `./approval-token` and `./attachments`, so npm readers would not learn those ship in the package. Merged by ilanoh on 2026-12-25.

Further contributions landed through issues and reviews rather than my own pull requests:

- **[seaweedfs/seaweedfs](https://github.com/seaweedfs/seaweedfs/issues/11573)** — Reported a Helm chart string-comparison bug that broke volume expansion from 9Gi to 10Gi, together with the fix approach. The upstream fix (PR #11575) followed the same approach and was merged.
- **[taskdeskdev/taskdesk](https://github.com/taskdeskdev/taskdesk/pull/1458)** — Two commits I authored (rendering absolute server paths as Markdown links in the Android app, plus tests) were merged upstream via maintainer PR #1458 on 2026-12-11, closing issue #1428.
- **[getsops/sops](https://github.com/getsops/sops/pull/2315)** — Review contribution: independently verified the repeated-INI-keys fix and found that a comment placed before the last occurrence of a repeated key was duplicated once per value in the parsed tree, with a minimal repro (`driver = a` / `; note mid` / `driver = b`). The author applied the fix (the comment append hoisted out of the shadow-value loop) and added a regression test built on that repro; maintainer felixfontein approved and merged PR #2315 on 2026-12-12.
- **[temporalio/ui](https://github.com/temporalio/ui/pull/4295)** — Review contribution: the maintainer opened this PR after adopting my three-layer analysis on temporalio/temporal#12568. I independently verified the pending-workflow-task reset-point model against the real source and test file (9/9 cases plus five extra gap shapes), confirmed server-side why `WorkflowTaskScheduled` must be excluded as a reset point (history rebuild targets must land on a batch boundary), and suggested two coverage cases (a TimedOut-first window and a Completed-then-signal tail) that the author added before merging PR #4295 on 2026-12-16.

Open pull requests currently under review upstream: [IBM/mcp-context-forge #7129](https://github.com/IBM/mcp-context-forge/pull/7129), [gitleaks/gitleaks #2300](https://github.com/gitleaks/gitleaks/pull/2300), [activemerchant/active_merchant #5599](https://github.com/activemerchant/active_merchant/pull/5599) (Shopify's Active Merchant), [activemerchant/active_merchant #5605](https://github.com/activemerchant/active_merchant/pull/5605), [moby/buildkit #7422](https://github.com/moby/buildkit/pull/7422), [open-policy-agent/conftest #1485](https://github.com/open-policy-agent/conftest/pull/1485), [runatlantis/atlantis #7116](https://github.com/runatlantis/atlantis/pull/7116), [mitmproxy/mitmproxy #8628](https://github.com/mitmproxy/mitmproxy/pull/8628), [openmeterio/openmeter #5606](https://github.com/openmeterio/openmeter/pull/5606), [openmeterio/openmeter #5607](https://github.com/openmeterio/openmeter/pull/5607), [mitmproxy/mitmproxy #8637](https://github.com/mitmproxy/mitmproxy/pull/8637), [mitmproxy/mitmproxy #8641](https://github.com/mitmproxy/mitmproxy/pull/8641), [FOSSBilling/FOSSBilling #4715](https://github.com/FOSSBilling/FOSSBilling/pull/4715), [runatlantis/atlantis #7135](https://github.com/runatlantis/atlantis/pull/7135), [runatlantis/atlantis #7141](https://github.com/runatlantis/atlantis/pull/7141), [kubernetes-sigs/headlamp #8894](https://github.com/kubernetes-sigs/headlamp/pull/8894), [cel-expr/cel-go #1695](https://github.com/cel-expr/cel-go/pull/1695), [runatlantis/atlantis #7169](https://github.com/runatlantis/atlantis/pull/7169), [runatlantis/atlantis #7179](https://github.com/runatlantis/atlantis/pull/7179), [runatlantis/atlantis #7203](https://github.com/runatlantis/atlantis/pull/7203), [runatlantis/atlantis #7217](https://github.com/runatlantis/atlantis/pull/7217), [kubernetes-sigs/headlamp #9347](https://github.com/kubernetes-sigs/headlamp/pull/9347), [GMWalletApp/epusdt #183](https://github.com/GMWalletApp/epusdt/pull/183), [cloudflare/quiche #2953](https://github.com/cloudflare/quiche/pull/2953), [perses/shared #492](https://github.com/perses/shared/pull/492), [perses/shared #502](https://github.com/perses/shared/pull/502), [wazero/wazero #2613](https://github.com/wazero/wazero/pull/2613), [Azure/azure-sdk-for-go #28240](https://github.com/Azure/azure-sdk-for-go/pull/28240), [cloudflare/circl #748](https://github.com/cloudflare/circl/pull/748), [IBM/mcp-context-forge #7940](https://github.com/IBM/mcp-context-forge/pull/7940), [aws/aws-sdk-go-v2 #3701](https://github.com/aws/aws-sdk-go-v2/pull/3701), [temporalio/ui #4297](https://github.com/temporalio/ui/pull/4297), [BYTEX-TRADE/bytex #1881](https://github.com/BYTEX-TRADE/bytex/pull/1881), [letsencrypt/pebble #587](https://github.com/letsencrypt/pebble/pull/587), [temporalio/ui #4298](https://github.com/temporalio/ui/pull/4298), [wazero/wazero #2616](https://github.com/wazero/wazero/pull/2616), [runatlantis/atlantis #7314](https://github.com/runatlantis/atlantis/pull/7314), [galilai-group/lejepa #54](https://github.com/galilai-group/lejepa/pull/54), [kubernetes-sigs/headlamp #9779](https://github.com/kubernetes-sigs/headlamp/pull/9779), [kubernetes-sigs/headlamp #9878](https://github.com/kubernetes-sigs/headlamp/pull/9878), [moby/buildkit #7576](https://github.com/moby/buildkit/pull/7576), [IBM/mcp-context-forge #8042](https://github.com/IBM/mcp-context-forge/pull/8042), [wormholelabs-xyz/executor-explorer #52](https://github.com/wormholelabs-xyz/executor-explorer/pull/52), [thoughtworks/build-your-own-radar #423](https://github.com/thoughtworks/build-your-own-radar/pull/423), [apptweak/apptweak-api-python-library #6](https://github.com/apptweak/apptweak-api-python-library/pull/6), [camplight/knowledgeplane #13](https://github.com/camplight/knowledgeplane/pull/13).

[moby/buildkit #7417](https://github.com/moby/buildkit/pull/7417) was closed unmerged on 2026-11-13 after the maintainer merged the equivalent fix in [#7419](https://github.com/moby/buildkit/pull/7419).

[kubearmor/KubeArmor #3039](https://github.com/kubearmor/KubeArmor/pull/3039) was closed unmerged on 2026-12-02 by the maintainer.

[mitmproxy/mitmproxy #8657](https://github.com/mitmproxy/mitmproxy/pull/8657) was closed unmerged on 2026-12-04.

[juspay/hyperswitch #15078](https://github.com/juspay/hyperswitch/pull/15078) was closed unmerged on 2026-12-13.

[spiffe/go-spiffe #470](https://github.com/spiffe/go-spiffe/pull/470) was closed unmerged on 2026-12-13.

[kubernetes-sigs/headlamp #8454](https://github.com/kubernetes-sigs/headlamp/pull/8454) was closed unmerged on 2026-12-14.

---

## Hackathon Builds

- **[ledgerpilot](https://github.com/ToniAdreal/ledgerpilot)** — PayPal AI Hackathon entry, submitted 2026-10-29 ([Devpost page](https://devpost.com/software/ledgerpilot-t0a2w5)); submissions closed 2026-11-12.
- **[tastepilot](https://github.com/ToniAdreal/tastepilot)** — A taste-aware planning agent built on the Qloo Taste AI API (Qloo Agentic Hackathon 2026), submitted 2026-10-26 ([Devpost page](https://devpost.com/software/tastepilot)).
- **[receipts-not-reports](https://github.com/ToniAdreal/receipts-not-reports)** — Evidence-gated oversight for multi-agent swarms that can edit or delete their own logs (Apart Research Swarm Alignment sprint, submitted 2026-11-06).
- **[twin-teleop](https://github.com/ToniAdreal/twin-teleop)** — Robot teleoperation telemetry codec, replay utilities and a deterministic trajectory evaluation harness for digital-twin and embodied AI. Team TwinTeleop's NeurIPS AV Causal challenge registration was submitted in October 2026.
- **[phail-policy](https://github.com/ToniAdreal/phail-policy)** — Scripted robot pick policy for the Nebius × Positronic Physical AI Competition (PhAIL): wrist-camera probe-Jacobian visual servo with deterministic grasp verification and a full fallback search tour. Final entry scored across MolmoSpaces and RoboLab simulation (Total 0.016); the repo carries the complete M1–M8.1 evaluation write-up, including what did not work.
- **[verifypay-arc](https://github.com/ToniAdreal/verifypay-arc)** — Verifier-gated USDC escrow for AI-agent work on Arc, built with Arc Studio for the Arc ecosystem (DoraHacks Arc Microgrants).
- **[verifygate](https://github.com/ToniAdreal/verifygate)** — Built for the Nebius Token Factory × NVIDIA hackathon. Details in Open Source Engineering above.
- **[proofgate](https://github.com/ToniAdreal/proofgate)** — Verify-first hybrid AI assistant (on-device + cloud) built with Firebase AI Logic for #BuildHybridAI 2026, submitted 2026-11-26 ([Devpost page](https://devpost.com/software/proofgate-k0nzay)).
- **[dead-stack-resurrector](https://github.com/ToniAdreal/dead-stack-resurrector)** — Brings dead-stack projects back to life with auditable Kiro specs (Kiroween 2026, Resurrection track), submitted 2026-11-26 ([Devpost page](https://devpost.com/software/dead-stack-resurrector)).
- **[qnx-build-doctor](https://github.com/ToniAdreal/qnx-build-doctor)** — Developer tooling for QNX builds (QNX Global Hackathon, Developer Tooling & Host Tools category), submitted 2026-11-26 ([Devpost page](https://devpost.com/software/qnx-build-doctor)).
- **[repoproof](https://github.com/ToniAdreal/repoproof)** — Provenance reports for GitHub repos and npm packages, every fact backed by source evidence and sealed with a SHA-256 hash chain (Arbiter Hacks V1), submitted 2026-11-26 ([Devpost page](https://devpost.com/software/repoproof)).
- **[longtail-scout](https://github.com/ToniAdreal/longtail-scout)** — Autonomous scouting agent for Solana long-tail assets beyond CoinGecko's top 100: liquidity-authenticity, volatility-anomaly and onchain-activity scoring with every number traceable to a raw upstream value (Superteam LongTail, submission confirmed 2026-12-14).
- **[studyreceipt](https://github.com/ToniAdreal/studyreceipt)** — Evidence-backed study mastery receipts: every claimed level points at the practice evidence behind it, so progress can be replayed instead of self-reported (ConstructEd 2026, submitted 2026-12-16, [Devpost page](https://devpost.com/software/studyreceipt)).
- **[fitmirror](https://github.com/ToniAdreal/fitmirror)** — Virtual try-on fit assistant pairing the try-on with a deterministic size decision: per-point fit verdicts, a return-risk hint and a sealed, verifiable fit receipt (HackTheFashion Global 2026, Try-On Commerce track, submitted 2026-12-16, [Devpost page](https://devpost.com/software/fitmirror-ls2yt7); submitted with a mock try-on adapter disclosed while the Clothsy API key is pending).
- **[twinguard](https://github.com/ToniAdreal/twinguard)** — Bounded-authority AI-use auditing for student work: per-section AI-use disclosure, a timestamped prompt-to-output process receipt, and deterministic evidence-backed risk flags with an evidence-completeness score (GenHacks 2026, submitted with companion entry ReceiptLint).
- **[orbitreceipt](https://github.com/ToniAdreal/orbitreceipt)** — Deterministic payment guardrail for AI agents on Stellar testnet: structured payment intents judged against policy (limits, allowlists, memo-hash binding, duplicate detection) with APPROVE/DENY reason codes and a hash-sealed receipt for every verdict ([Stellar Hacks: Full Orbit](https://dorahacks.io/hackathon/stellar-hacks-full-orbit), submitted as BUIDL 54900 with an on-chain testnet transaction).
- **[evidencegate](https://github.com/ToniAdreal/evidencegate)** — Forge app for Jira that makes issue-completion claims verifiable: an evidence checklist per issue, a rule-derived verification state, and the checklist sealed into a SHA-256 hash chain so out-of-app edits are detectable (Codegeist 2026, submitted 2026-12-16 with Devpost confirmation).

---

## Featured Projects

### Tokenta — Verifiable AI Asset Exchange

> Institutional-grade terminal for trading, verifying, and escrowing AI compute capacity and API access rights. Core thesis: **Proof Before Liquidity**.

A full-stack protocol platform where AI quotas and API access rights are verified, tokenized, and traded through non-custodial smart escrow. Every asset must pass a multi-step verification pipeline before it can be listed. On-chain reputation anchors each participant's history to their wallet identity.

**Architecture:**
- Verification Pipeline: automated endpoint testing, quota validation, proof-hash minting
- Smart Escrow Contracts: non-custodial, condition-based fund release with dispute resolution
- On-Chain Reputation: SBT-anchored trust scores, staking collateral, slashing mechanics
- Tokenta Terminal UI: Bloomberg-inspired monochrome interface, buyer/seller mode toggle, live escrow panel

**Stack:** Next.js · TypeScript · NestJS · PostgreSQL · Prisma · Docker · Smart Contracts · Wagmi · Ethers.js · RainbowKit

**Whitepaper available on request.**

---

### AllWeb3 — Decentralized Web3 Trust Platform

> A multi-portal platform solving the transparency and KOL accountability crisis in Web3 marketing and PR.

Built the complete frontend architecture and product specification for a platform that aggregates on-chain KOL behavior, computes multi-dimensional trust scores, and provides project teams with verifiable marketing intelligence.

**Key Modules:**
- Trust Verification Center: multi-factor KOL wallet analysis, risk scoring, evidence chains
- Blockchain Tracker: interactive timeline of on-chain KOL activity across multiple chains
- KOL Assessment Center: ranked pool with verified badges, investment performance data
- Strategy Builder: smart-contract milestone tools, budget allocation, performance dashboards
- Transparency Monitor: real-time project transparency scoring, on-chain data integrity tracking

**Stack:** Next.js 15 · React 19 · TypeScript · Wagmi 2 · RainbowKit · Ethers.js 6 · Viem · Radix UI · TailwindCSS 4 · React Query 5

**Technical SEO uplift from 38% to 83% site health through structured implementation.**

---

### AW3 PRFi — On-Chain PR Collaboration Protocol

> Product architecture for a trust-minimized PR collaboration and effect verification system on-chain.

Designed the complete product model for a three-portal Web3 platform with smart contract escrow integration, oracle-based verification, and blockchain transaction management across Creator Portal, Project Portal, and Admin Portal.

**Deliverables produced:**
- Full PRD with 500+ Linear task items across 12 workstreams
- Smart contract escrow staking and phased settlement mechanism specifications
- Multi-KOL attribution and incentive distribution modeling (with numerical simulation)
- Database schema design (DrawSQL): users, wallets, campaigns, on-chain transactions, deliverables, KPIs
- Custom admin authentication architecture separate from Privy wallet-based portal auth
- NestJS + PostgreSQL + Prisma + Swagger + Docker + GitHub Actions backend specifications

---

### v0 IRL Event Landing — 3D Interactive Badge System

> Open-source event landing page template with real-time 3D lanyard physics, personalized badge generation, and shareable encrypted URLs.

Built as a production-grade template for global Web3 developer events. Features a fully interactive 3D lanyard with real-time physics simulation, a personalized badge generator with dark/light variants, PNG export, and dynamic Open Graph image generation for social sharing.

[![Built with Next.js](https://img.shields.io/badge/Next.js-black?style=flat-square&logo=nextdotjs)](https://nextjs.org)
[![React Three Fiber](https://img.shields.io/badge/React%20Three%20Fiber-black?style=flat-square&logo=threedotjs)](https://r3f.docs.pmnd.rs/)

**Stack:** Next.js · React Three Fiber · Rapier Physics · TypeScript · TailwindCSS · WebGL · Canvas API

**Features:**
- Physics-simulated 3D lanyard with real-time interaction
- Canvas-based badge texture rendering with user name input
- Encrypted shareable URLs with per-user lanyard state
- Dynamic OG image generation via Edge API routes
- Dithered animated background, decrypted text reveal animations

---

### CyberOrigin PRFi — Growth & Incentive Systems

> Led 0-to-1 product build and two fast iterations for a proof-of-reputation-based marketing platform.

**Outcomes:**
- Scaled early user base from 500 to 15,000 in two weeks via referral quest design
- Top campaign exceeded 1 million views
- IA and onboarding redesign delivered +30% retention and conversion uplift
- Designed Sybil-resistant reward mechanics, dispute resolution flows, and slashing rules

---

## Research and Patents

**Published Papers**

- Phase-Aware Mixture-of-Experts and Geometry-Guided SAM for HMER — Springer, 2026 ([link](https://link.springer.com/chapter/10.1007/978-3-032-18631-7_18#citeas))
- Satellite Mission Operations and Application of Artificial Intelligence Large Language Model Technology Driven by Model-Based Systems Engineering (MBSE) — *Systems Engineering and Electronics*, 2025 ([link](https://www.spacejournal.cn/xtgcydzjs/article/doi/10.12305/j.issn.1001-506X.2025.12.21))
- GNSS Denied Pose Estimation Based on Improved Point Prompt in Digital Twin Environments — IEEE, 2024 ([link](https://ieeexplore.ieee.org/abstract/document/10795929/))

**Patents** (as listed on LinkedIn)

- Multi-source heterogeneous data acquisition method, device, and storage medium for unmanned systems — CN119129697A, issued 2025-06-17
- Unmanned-system task-planning method based on reinforcement learning, and related devices — CN118520197A, filed 2024-06-29, pending

---

## Education

- **WorldQuant University** — MSc in Financial Engineering (in progress)
- **The Chinese University of Hong Kong, Shenzhen** — Information Management and Business Analysis (visiting)
- **Southern University of Science and Technology** — Research Associate, Model-Based Systems Engineering
- **Guangdong Technology College** — B.Eng. Network Engineering, 2024

---

## Professional Timeline

```
2026 — Present   Tokenta                         Product Manager / Full-Stack Engineer
                 Remote
                 Verifiable AI asset exchange: wallet identity, escrow/settlement/dispute workflows, state machines

2025 — 2026      All Way Success (AllWeb3)     Senior Product Manager, Platform & APIs
                 Hong Kong SAR · Remote
                 Three-portal Web3 platform, RBAC, oracle verification, smart-contract settlement

2025             CyberOrigin                   Product Manager (Internship)
                 Shenzhen, China
                 Robotics/teleoperation data platform + wallet-connected Web3 workflows (Next.js/Three.js)

2024             WeBank                        Federated Learning Intern — ML Platform & Explainable Risk
                 Shenzhen, China · Remote
                 FATE federated learning with differential privacy and homomorphic encryption;
                 Flask monitoring prototype; Global Top 10, Shenzhen International FinTech Competition

2023 — 2025      SUSTech                       Research Assistant, Systems Engineering
                 Shenzhen, China
                 National Innovation Program advisor, 2 patents, 3 papers, 2x national competition prizes

2023 — 2024      Sony (China)                  AI Product Designer
                 Shanghai, China
                 0-to-1 PRD for AurionX; NLP+CV video editing, voice interaction, cross-language media translation
```

---

## Technology Stack

<div align="center">

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Ethereum](https://img.shields.io/badge/Ethereum-3C3C3D?style=flat-square&logo=ethereum&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white)

</div>

## Certifications

- HCIA-AI V3.5 — Huawei (2024)
- Business English Certificate — Cambridge Assessment English (2023)
- IELTS — IELTS Official (2023)
- MIT 15.S12 — Blockchain and Money (Gary Gensler, OCW)

---

<div align="center">

**Open to: Senior Software Engineer roles — backend/systems, Web3 protocol engineering, AI infrastructure**

`toniadreal11@gmail.com` · [linkedin.com/in/toniadreal](https://www.linkedin.com/in/toniadreal)

<img src="assets/footer.svg" width="100%"/>

</div>
