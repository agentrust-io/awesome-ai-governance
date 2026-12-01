# Awesome AI Agent Governance

Community updates and contributor highlights: [AgenTrust on LinkedIn](https://www.linkedin.com/company/agentrust-io/).

> A curated list of tools, frameworks, standards and resources for governing AI agents: keeping them safe, knowing who they are, seeing what they do, and showing that they followed the rules.

An AI agent is an AI system that takes actions on its own, such as sending email or updating a database, instead of only answering questions. Agents now reach email, CRMs, databases and financial systems. Content filters catch a lot of bad output, yet a company that lets agents act also needs a record it can check of what each agent did. This list collects the tools and practices that help make agents safe, checkable and trustworthy in real use. New to the terms? The [AgenTrust plain-terms list](https://agentrust-io.com/#plain-terms) explains the common ones in a line each.

AgenTrust is an independent open-source project. No company funds, owns or directs it; contributions are voluntary. Past sponsorship is credited in [SPONSORS.md](https://governance.agentrust-io.com/SPONSORS/index.md). Every entry is judged by the same published contribution rules.

## Contents

- [Governance Frameworks](#governance-frameworks)
- [End-to-End Governance: Software and Hardware](#end-to-end-governance-software-and-hardware)
- [Policy as Code](#policy-as-code)
- [LLM Safety & Guardrails](#llm-safety--guardrails)
- [Agent Frameworks with Governance Features](#agent-frameworks-with-governance-features)
- [Agent Identity & Attestation](#agent-identity--attestation)
- [Agent Action Records](#agent-action-records)
- [Observability & Monitoring](#observability--monitoring)
- [Security Testing](#security-testing)
- [Fairness & Bias Auditing](#fairness--bias-auditing)
- [Standards & Specifications](#standards--specifications)
- [Research Papers](#research-papers)
- [Industry Reports & Guidance](#industry-reports--guidance)
- [Talks & Videos](#talks--videos)
- [Conferences & Communities](#conferences--communities)

## Governance Frameworks

*Platforms that sit between an agent and the systems it uses, check each action against your rules while the agent runs, and keep a record of what was allowed or refused.*

- [AAES Govern](https://aaes.ai/products/govern.html) - Self-hosted governance for supported agent actions routed through controlled credential paths, with permissions, human approvals, spending commitments, and offline integrity checks of exported records; pre-launch, with a separate Apache-2.0 verifier and documented coverage limits.
- [A-FORGE](https://github.com/ariffazil/A-FORGE) - AGPL-3.0 executor for agent file, service, and git changes, limited by per-action-class budgets, accepting only HMAC-signed requests, and writing a receipt per run.
- [Agent Governance Toolkit (AGT)](https://github.com/microsoft/agent-governance-toolkit) - Production governance layer for autonomous agents with a policy enforcement kernel (\<0.1ms p99), execution rings (Ring 0-3), cryptographic Merkle audit logs, and integrations across LangChain, CrewAI, AutoGen, Google ADK, and more. Python + .NET + Rust. Provides the software governance layer that integrates with hardware-attested enforcement via cMCP. ★4000+
- [Agenthof](https://github.com/agenthof/agenthof) - Config-driven control plane that governs external agents at the model, tool/MCP, and exec boundaries, injecting each credential per call so the agent never holds it, enforcing per-agent least-privilege (per-tool allowlists, read-only grants), and recording every action and refusal in a hash-chained, tamper-evident audit ledger. Apache-2.0, Go.
- [Allowly](https://allowly.ai/) - Hosted policy decisions and signed receipts for AI-agent actions; the caller enforces, and receipts verify offline with workspace Ed25519 keys using open-source Python (`allowly-receipt-format`) and TypeScript (`@allowly/verifier`) verifiers, with a [CC BY 4.0 specification and interoperability map](https://github.com/Allowly-AI/allowly-receipt-format/blob/main/INTEROP.md).
- [arifOS](https://github.com/ariffazil/arifOS) - AGPL-3.0 governance kernel for MCP agents that evaluates proposed actions against policy floors F1-F13, answers one of seven wire verdicts (SEAL, HOLD, SABAR, PARTIAL, PROVISIONAL, HOLD_888, VOID), and keeps a hash-chained decision ledger. `pip install arifos`.
- [Bifrost](https://github.com/maximhq/bifrost) - Go-native, OpenAI-compatible gateway for runtime AI governance at the model and tool boundary, enforcing guardrails, rate limits, fine-grained access controls, and usage tracking while supporting MCP gateway flows with logs, metrics, and tracing.
- [ByMorning](https://github.com/bymorning/bymorning) - MIT-licensed, self-hosted gateway and remote MCP server: Tools run under each signed-in person's permissions, spend limits apply per workspace, member and service account, an audit log records security-relevant changes, and a separate request log records Tool requests. Maintainer-submitted.
- [centrol](https://github.com/baitelmal/centrol) - Local flight recorder for AI coding agents, with a hash-chained ledger of tool calls and file mutations, rollback with provenance, and offline verification. Zero Dependency Go binaries (core tool and separate standalone verifier), no daemon. Apache-2.0.
- [Conarium](https://github.com/dogrucanemek-alt/conarium) - Self-hosted governance layer between AI assistants and a database: deterministic PII masking, allow/deny policy, a hash-chained audit log, and offline-verifiable Ed25519 receipts per access when a receipt sink is configured. MIT.
- [Coral Server](https://github.com/Coral-Protocol/coral-server) - Agent coordination and trust server enabling safe multi-agent collaboration with structured communication protocols.
- [CIRVIX AgentControl](https://github.com/CIRVIX/agent-control) - Apache-2.0 local runtime authorization for tool calls explicitly routed through its MCP gateway or returned SDK wrappers.
- [Cordum](https://github.com/cordum-io/cordum) - Agent control plane providing governance, lifecycle management, and policy enforcement for autonomous agents.
- [CCS (Correctover Conformance Shape)](https://github.com/DSHCorrectover/ccs-conformance-vectors) - Cryptographic runtime-verification receipts for agent tool calls: Ed25519 (RFC 8032) over RFC 8785 JCS canonical JSON, with prev-receipt hash chaining. MIT-licensed, language-neutral conformance vectors (10 vectors covering valid, tampered, algorithm-substitution, key-substitution, and chain-linked cases) let any implementation verify receipt signing and verification without a dependency on the reference implementation.
- [Dome Systems](https://www.domesystems.ai) - Hosted control plane for AI agents: per-agent identity and revocable credentials, Cedar authorization rules evaluated on every tool and model call (including rules on tool arguments), and an exportable audit trail of each decision. Free tier.
- [Enterprise Agentic AI](https://github.com/Poochaman/enterprise-agentic-ai) - Runnable Python reference for bounded agent actions: separates requester and approver roles, binds approval to an action digest, enforces expiry, revocation, tenant and batch limits, and reconciles a committed CRM write after response loss.
- [ExecLayer](https://www.execlayer.io) - Deterministic execution governance kernel that evaluates AI-proposed actions against policy before execution, refuses out-of-bounds actions, and emits an Ed25519-signed receipt for every decision. Closed-source kernel; public live kernel at [kernel.execlayer.io](https://kernel.execlayer.io) and DOI-registered architecture papers including the Governed Execution Artifact Standard ([10.5281/zenodo.18749299](https://doi.org/10.5281/zenodo.18749299)).
- [Farna Control](https://github.com/farnalabs/farna-control) - Self-hosted, air-gap capable Delivery Governance Platform: pipelines of agent, manual and human approval nodes with optional eval gates, run snapshots, and hash-chained audit events for governance decisions. Source-available (BUSL 1.1), free Community edition, alpha.
- [Gate22](https://github.com/aipotheosis-labs/gate22) - MCP gateway with role-based access control, audit logging, and fine-grained permission management for tool access.
- [HOL Guard](https://hol.org/guard) - Apache-2.0 local-first runtime control for AI coding agents that evaluates supported shell, file, MCP, plugin/skill, and package actions before side effects, applies allow/block/approval policy, and records local security receipts; optional cloud adds shared policy and evidence sync.
- [IBM mcp-context-forge](https://github.com/IBM/mcp-context-forge) - Enterprise MCP gateway with context-aware guardrails, request routing, and compliance controls.
- [Impri](https://github.com/sekera-radim/impri) - Approval inbox for AI agents: agents propose actions via MCP or REST, a human approves/edits/rejects from web, Slack, Telegram or phone, then the agent executes. MIT-licensed open-core, self-hostable, free tier.
- [Invariant Guardrails](https://github.com/invariantlabs-ai/invariant) - Rule-based guardrails engine with policy-as-code, trace analysis, and real-time intervention for agentic applications.
- [LedgerGuard](https://github.com/Val1-IT/Arvanta-Ledgerguard) - Apache-2.0 TypeScript runtime that sits between an AI agent and a PostgreSQL system of record: deterministic allow/deny/require-approval policy, approvals bound to a plan id and version that agents cannot grant themselves, typed allowlisted corrections instead of free SQL, and execute, verify and commit in one transaction with a persisted idempotency key. Pre-1.0, Postgres only, synthetic demo scenarios.
- [LiteLLM](https://github.com/BerriAI/litellm) - Unified LLM gateway with spend tracking, rate limiting, guardrails, and access controls across 100+ LLM providers.
- [Liyagent](https://liyagent.com) - Agent platform, hosted or self-hosted, where agents can run as the requesting user (each tool call checked against both the agent's and the user's permissions), agent writes wait for human approval by default, per-agent budgets are enforced, and every action goes to a hash-chained audit log exported as Ed25519-signed evidence bundles; commercial, with an Apache-2.0 CLI and offline audit verifier ([source](https://github.com/Liyagent/liyagent)).
- [MARGINAL](https://github.com/SignalLayerLabs/Marginal) - Local-first runtime governor for AI coding agents that starts in Shadow Mode, records evidence for proven no-progress repetition, and enables narrow Codex tool enforcement only after repository-local evidence; Claude Code and OpenCode integrations are observe-only.
- [Meilynx](https://www.meilynx.com/platform) - Inline proxy for LLM and agent traffic that applies governance rules to each request, permits or blocks specific tools and MCP calls per policy at the boundary, and records each decision in a tamper-evident, hash-chained audit trail. The verifier that checks a Meilynx audit chain is open source ([meilynx-verify](https://github.com/Meilynx/meilynx-verify), Apache-2.0) and runs offline, with no Meilynx system in the loop.
- [MREA](https://github.com/JairValle/mrea-framework) - Multi-role enterprise agent governance framework with separate Architect, Auditor, and Implementer roles, enforcing human approval gates and independent audits to prevent self-validation bias in AI-assisted development.
- [Okto Nexus](https://github.com/OktoLabsAI/okto-nexus) - Local-first MCP coordination hub for teams of AI coding agents, with single-winner task claims, human-in-the-loop approval on risky actions, and durable handoff history for crash recovery.
- [Okto Pulse](https://github.com/OktoLabsAI/okto-pulse) - Local-first, spec-driven SDLC workbench enforcing independent validation and blocking evidence gates at the permission level, with a knowledge graph that catches drift from recorded decisions.
- [OpenProxyAI](https://github.com/Rayyan-Oumlil/OpenProxyAI) - Open-source LLM gateway that limits every request, fallbacks included, to models cleared for its data class, with policy checks and an audit trail.
- [Operational Memory Gates](https://github.com/NiraNexus-Ltd/operational-memory-gates) - MIT specification and reference implementation of 21 mechanical pre-code gates for AI-assisted development, each documented as either a production incident made mechanical or a discipline made mechanical. Twenty refuse with a non-zero exit; one advises. The reference script is deliberately hardcoded to the author's stack, so the artifact is a checkable specification rather than a turnkey tool.
- [Praesidia](https://praesidia.ai/) - Governance control plane for supported agent and MCP actions routed through Praesidia, with tool permissions, human approvals and signed decision records; proprietary platform with a free Developer plan and open-source SDKs and audit verifier.
- [Proofpane](https://proofpane.com) - Runtime governance gateway for AI coding agents and MCP clients, enforcing policy gates and DLP redaction in the execution path with a hash-chained, offline-verifiable audit. Closed-source (proprietary daemon); [public reference architecture](https://github.com/Proofpane/architecture) under CC BY 4.0.
- [Provenza](https://github.com/kironovlaziz-del/provenza#readme) - Self-hosted AI and agent governance control plane: discovers AI use and AI agents (endpoint agent for Linux, Windows and macOS, browser extension, DNS and proxy logs), enforces team- and agent-level policies with human approvals and a kill switch, and keeps a hash-chained audit log with signed Merkle checkpoints. Apache-2.0.
- [Recued](https://github.com/recued/recued) - Self-hosted server between AI agents and the owner's mail, calendar, files and CRM: each agent connects over MCP through a contract listing the tools it may use, every call passes one gate and is logged before it runs, and writes and deletes wait for the owner's approval (per call, batch or session) by default. AGPL-3.0.
- [Regulus](https://github.com/neul-labs/regulus) - EU & UK compliance plane for Google ADK encoding 10 regulations (EU AI Act, GDPR, DORA, NIS2, EHDS, UK GDPR, FCA SYSC, PRA SS1/23, PRA SS2/21, NHS DSPT) and 6 governance frameworks as runtime ADK `BasePlugin` profiles; emits hash-chained audit envelopes with GRC adapters (ServiceNow IRM, OneTrust, MetricStream).
- [SayFirst](https://github.com/fredaime/sayfirst-control-plane) - Local control plane an agent asks before each governed action: allow, deny or suspend from a human-readable policy, one-person approval of what waits, and a hash-chained decision record checked offline. Graded observability: the governed program can rewrite that record, so no tamper evidence is claimed.
- [SealRun](https://github.com/RobGanon/bsv-ai-security) - Verifies an AI run's exact bytes against a signed manifest before launch and refuses to start if tampered; records a hash-chained audit journal with optional BSV anchoring. Stdlib-only Python, zero dependencies; research preview.
- [SEMAPRAX](https://wavect.io/semaprax/) - Apache-2.0 experimental systems programming language ([source](https://github.com/wavect/semaprax)) whose compiler gives declarations stable semantic identities, independently replays patch evidence before supported mutations, and models explicit capability and authority boundaries for agent-driven code changes. v0.2 pre-alpha; no built-in model, autonomous agent, transport, keys, or production authority.
- [ScopeBlind protect-mcp](https://github.com/ScopeBlind/scopeblind-gateway) - Security gateway for MCP servers with Cedar policy enforcement (AWS Cedar via WASM), Ed25519-signed decision receipts, issuer-blind spending authority (VOPRF), and multi-agent swarm tracking. [Merged into AGT](https://github.com/microsoft/agent-governance-toolkit/pull/667).
- [Sentience Governor](https://github.com/crescerelabs/sentience-governor) - Open-source, local-first runtime governance for AI agents: evaluates observed agent actions against declared scope and policy, with the declared objective as context, flags deviations, and records local evidence. Blocking and course correction are available separately as Sentience Runtime Enforcement, a commercial offering.
- [Squelette](https://github.com/JyMinet/squelette) - Repository-level governance for AI coding agents: work items declare the file paths they may touch and a pre-commit gate refuses anything outside them, human decisions are recorded in the repo, and a task cannot close without evidence verified against its artifacts.
- [sofagent](https://github.com/KongFangXun/sofagent) - Open-source harness for governing AI coding agents: ontology-driven workflows plus 28 commit-time audit rules over git diffs (secrets, out-of-scope edits, blind modifications, prompt injection), HMAC-signed tamper-evident audit history, and MCP tools for governance aggregation. MIT.
- [Speakeasy](https://www.speakeasy.com/product/ai-control-plane) - Enterprise AI control plane for governing access, policy, and auditability across agents, MCP servers, and Skills.
- [TrinityGuard](https://github.com/AI45Lab/TrinityGuard) - Multi-agent safety framework with three-layer defense for detecting and preventing unsafe agent behaviors.
- [Verax](https://github.com/verax-ai/verax) - MCP server that sits between an agent and its tools: a policy gate decides tool calls and writes signed decision records to a local ledger before execution; calls the policy will not decide alone are held for an operator on the same machine. `verax verify` reads the ledger back with nothing on the network. Apache-2.0.
- [Veyra](https://veyra.money) - Hosted spending limits for AI agents that pay: per-payment and daily caps, a recipient allowlist and human-approval bands are checked server-side before a non-custodial USDC payment on Base is sent, and every decision is logged. Free tier; MIT MCP client ([source](https://github.com/zapxlabs/veyra-mcp)).
- [WitnessOS](https://github.com/narko4u/witnessos) - Runtime governance layer producing evidence-grade receipts for every agent action, with policy evaluation before execution and a tamper-evident audit chain.
- [YBK (元冰可)](https://github.com/01men/ybkkasi) - MIT-licensed self-hosted control plane for MCP servers, skills, agents and AI apps: per-tool permission points rather than token-wide scope, a lifecycle state machine with gray deploys and dependency-aware impact preview, usage attributed per department × agent × skill, and an append-only audit log. Single process by default; multi-node HA is designed but not shipped.
- [YYLO](https://github.com/yylo-dev/yylo) - Command-line orchestrator that governs coding-agent repository changes: each task freezes the protected target SHA and runs in a dedicated branch/worktree behind typed task, validation, merge, and release-readiness boundaries; the merge queue owns risk-based review (low risk has no semantic reviewer, high risk two sequential reviewers on one frozen candidate) and stops as REVIEW_FINDINGS_EXHAUSTED instead of starting an unbounded review loop; runs retain declared receipt hashes and terminal manifests as receipt-backed repository changes. MIT, on npm as @yylo/cli; orchestrates Pi and Codex subagents.

## End-to-End Governance: Software and Hardware

*Tools that pair software rules with evidence from the hardware. The rules, the logs and the agent's identity run inside a trusted execution environment (TEE), a protected area of the chip whose memory stays encrypted while it runs, and the chip signs a report of exactly what was loaded (an attestation). A privileged operator, a tampered runtime or a supply chain attack cannot forge that report. The result is a compliance record that anyone can check offline, without having to trust the company running the agent.*

*The stack, in the order of the AgenTrust chain from model weights to evidence: Weight Custody Manifest hands out the key that decrypts a model's weights only to a machine whose attestation checks out. Agent Manifest signs all ten parts of an agent deployment into one identity document. AGT checks actions against Cedar policies in software, cMCP runs those checks inside a TEE for MCP tool calls (MCP is a common way agents connect to tools), and cA2A is a profile for checkable handoffs of work between agents over A2A. TRACE records the result as a signed receipt.*

- [Agent Manifest](https://github.com/agentrust-io/agent-manifest) - Signs all 10 parts of an agent deployment (system prompt, policy bundle, model identity, tool schemas, RAG corpus, memory baseline, decision trace, A2A delegation chain, build provenance, HITL approvals) into one record, so any later change to any part shows up. Can include a signed hardware report (attestation) from a TPM, AMD SEV-SNP or Intel TDX chip. Four conformance levels, with compliance mappings for the EU AI Act, DORA, GDPR, and HIPAA. 197 conformance tests. Python. Developer preview.
- [cMCP (Confidential MCP Gateway)](https://github.com/agentrust-io/cmcp) - A gateway that sits between an agent and its MCP tools and checks each tool call against Cedar policy inside a TEE. On real hardware, the policy bundle is recorded in the chip's signed report before any code runs, and the signing key never leaves the protected area; software mode gives no hardware protection. Every tool call produces a signed receipt (a GatewayClaim) tied to that hardware record. Supports TPM, AMD SEV-SNP, and Intel TDX attestation. Developer preview.
- [cA2A (Confidential A2A)](https://github.com/agentrust-io/ca2a) - A profile for the Agent2Agent (A2A) protocol, which agents use to hand work to each other. A2A's Signed Agent Card proves only who owns a domain. cA2A adds delegation where each agent can pass on the same or less authority than it received, provably; a hardware check of the other agent's runtime; a sealed channel between the two (tying the seal to a verified hardware measurement on a live call is on the roadmap); and a record of each handoff that can be checked offline. Reuses the delegation rules from Agent Manifest and the TEE and policy building blocks from cMCP. Python, developer preview; installable with `pip install ca2a-runtime`.
- [TRACE (Trust Runtime Attestation and Compliance Evidence)](https://github.com/agentrust-io/trace-spec) - Open specification (a Series of LF Projects, with an AAIF Sandbox proposal open) and Python SDK for signed receipts of what an agent run did. Each run produces a signed record of the model, the runtime, the policy version and the tool calls, which anyone can check offline without contacting the operator; proving which hardware it ran on needs a separately verified attestation. Built on IETF RATS (RFC 9334), EAT (RFC 9711), SCITT, SLSA, and SPIFFE. Spec v0.2.
- [Weight Custody Manifest (WCM)](https://github.com/agentrust-io/weight-custody-manifest) - Open, pre-1.0 specification and Python SDK that hands out the key to decrypt a model's weights only to a workload whose CPU (and, when required, GPU) attestation matches a signed manifest, with short-lived approval and a record of each release. The reference SDK verifies AMD SEV-SNP, Intel TDX, and NVIDIA H100 CC evidence captured on real hardware. Against an operator who physically owns the machine it offers accountability rather than cryptographic custody. Apache-2.0; `pip install weight-custody-manifest`; docs at [wcm.agentrust-io.com](https://wcm.agentrust-io.com).
- [SourceryKit](https://github.com/ProvablyAI/sourcerykit) - Verifies an agent's outbound requests and MCP handoffs against a source of truth using zero-knowledge proofs, so a call only goes out if the agent's claims check out. Hooks into the HTTP libraries, logs every outbound call, and blocks endpoints not on the trusted allow-list. Python, BSL 1.1 (source-available), with a hosted backend that runs the proof and source-of-truth check.

## Policy as Code

*Languages and engines for writing access rules as code and checking them. Useful for limiting what an agent may do, which tools it may call and which data it may touch.*

- [agent-evidence-admission](https://github.com/probityai/agent-evidence-admission) - Apache-2.0 Kubernetes admission policies for OPA, Kyverno, and Sigstore policy-controller that evaluate agent-execution evidence, with documented enforcement limits and conformance checks.
- [Casbin](https://github.com/casbin/casbin) - Cross-language authorization library supporting ACL, RBAC, and ABAC models. Available in Go, Python, Java, and more.
- [Cedar](https://github.com/cedar-policy/cedar) - Amazon's policy language for fine-grained, type-safe access control. Used as the policy engine in the Agent Governance Toolkit. Fast, formally verified, and human-readable.
- [Cedarling](https://docs.jans.io/stable/cedarling/) - Linux Foundation Janssen Project-governed embeddable PDP powered by the Cedar Rust engine. Offers 8 language bindings and 2 platform bindings, JWT token validation, and enterprise management features. Enable logging and telemetry to make policy decisions observable and support governance.
- [Cedarling-sidecar](https://docs.jans.io/stable/cedarling/sidecar/cedarling-sidecar-overview/) - OpenID [AuthZEN-compatible REST](https://openid.github.io/authzen/) server for Cedar Policy authorization using Cedarling. The sidecar runs the authorization service in a separate container, making it suitable for cloud-native microservice environments.
- [Chock](https://github.com/open-coder-ai/chock) - Apache-2.0 policy-as-code for AI coding agents: policies in the repository compile to agent hooks, git hooks and a CI check, with a per-agent label saying whether each policy blocks, asks or is advisory.
- [GOPAL](https://github.com/Principled-Evolution/gopal) - Apache-2.0 library of 85 Rego policies encoding AI-governance regulations (EU AI Act, NIST AI RMF, ICAO/FAA/EASA aviation, FERPA/COPPA, fair lending) as executable allow/deny checks for the OPA engine, versioned per framework with allow/deny tests in CI.
- [Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa) - CNCF general-purpose policy engine. Decouples policy decisions from application logic using the Rego language. Widely deployed for Kubernetes and API authorization.
- [Prismor](https://github.com/PrismorSec/prismor) - Apache-2.0 runtime that checks an AI coding agent's tool calls against a policy file before they run, with an MCP gateway and a local audit trail.
- [SpiceDB](https://github.com/authzed/spicedb) - Google Zanzibar-inspired database for fine-grained, relationship-based authorization. Useful for cross-agent and multi-tenant permission modeling.

## LLM Safety & Guardrails

*Filters that check what goes into and comes out of a language model (LLM): unsafe content, leaked personal data, and prompt injection, which is text written to hijack the model's instructions.*

- [ai-evaluation](https://github.com/future-agi/ai-evaluation) - Open-source LLM evaluation framework with 50+ metrics, LLM-as-Judge, and guardrail scanners (jailbreak, PII, injection).
- [Arthur Shield](https://www.arthur.ai/product/shield) - Firewall for LLMs that detects hallucinations, toxicity, PII leakage, and prompt injection in real time.
- [claude-bulkhead](https://github.com/dooly6276/claude-bulkhead) - Pre-tool hooks for Claude Code, Codex, Gemini CLI, Copilot CLI, Cursor and other coding agents that match the shell command text against a fixed set of known destructive patterns (recursive deletes through an empty variable or into a drive root, link-following deletes, `rm -rf .git`, broad `pkill`) and deny them with a safer form. Not a sandbox: it does not see deletes inside scripts the agent runs.
- [Excellent](https://www.excellent.so/) - macOS app for reviewing local coding-agent activity, with free manual scans and optional Pro checks for selected actions in supported agents.
- [Guardrails AI](https://github.com/guardrails-ai/guardrails) - Framework for structural, type, and quality guarantees on LLM outputs. Guardrails Hub provides community validators.
- [Hyperion](https://github.com/Salesforce/hyperion) - Framework for evaluating and improving robustness of LLM-based agents against adversarial attacks.
- [Lakera Guard](https://www.lakera.ai/) - Real-time API for detecting prompt injections, data leakage, toxic content, and other LLM security threats.
- [LLM Guard](https://github.com/protectai/llm-guard) - Input and output scanners covering toxicity, PII, prompt injection, invisible text, and code detection.
- [Meta Llama Guard](https://github.com/meta-llama/PurpleLlama) - Safety classifier models for filtering unsafe LLM inputs and outputs. Part of Meta's Purple Llama safety suite.
- [NVIDIA NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) - Open-source toolkit for adding programmable guardrails to LLM-based conversational systems using Colang.
- [Rebuff](https://github.com/protectai/rebuff) - Prompt injection detection using multi-layer defense: heuristics, LLM analysis, and canary tokens.
- [shim-cli](https://github.com/GetSHIM/shim-cli) - Local hooks for Claude Code, Codex, Copilot CLI and VS Code that detect secrets and personal data in agent traffic, mask them in Claude Code tool results before the model reads them, and keep a count-only session record.
- [Sunglasses](https://github.com/sunglasses-dev/sunglasses) - Open-source local scanner that checks text and files for prompt injection, credential leaks and data exfiltration. Runs as a CLI, a Python API or an MCP server.
- [ValGuard](https://valguard.ai) - Hosted runtime validation and policy enforcement for LLM calls and agent steps, with deterministic rules and shadow mode; free tier available. Growth+ plans provide downloadable HMAC-signed evidence for individual requests.
- [Vigil](https://github.com/deadbits/vigil-llm) - LLM security scanner for detecting prompt injections using embedding similarity, heuristics, and canary tokens.

## Agent Frameworks with Governance Features

*Toolkits for building agents that include places to plug in safety checks, human approval or policy rules.*

- [AEGIS by 100monkeys.ai](https://github.com/100monkeys-ai/aegis-orchestrator) - Self-hosted, AGPL-3.0 agent orchestrator, in beta, that enforces manifest-declared network and filesystem policy in the orchestrator, runs agents in isolated runtimes, and verifies tool calls end to end with the SEAL protocol.
- [AgentScope](https://github.com/modelscope/agentscope) - Multi-agent platform with fault tolerance, agent-level monitoring, and configurable message validation.
- [Ailoy](https://github.com/brekkylab/ailoy) - Apache-2.0 agent SDK that can run an agent inside a virtx microVM sandbox: when a sandbox is supplied through `.sandbox(sandbox)`, the agent's shell and file tools run in their own Linux microVM, isolated from the host by a hypervisor, and the sandbox's outbound networking can be disabled.
- [AutoGen](https://github.com/microsoft/autogen) - Multi-agent conversation framework with human oversight, code execution sandboxing, and conversation policies.
- [CorvinOS](https://github.com/CorvinLabs/CorvinOS) - Self-hosted agentic OS connecting local and cloud models to Discord, Telegram, WhatsApp, Slack, and Email, with a fail-closed GDPR consent gate, hash-chained audit log, and bot-disclosure controls. Python, Apache-2.0.
- [CrewAI](https://github.com/crewAIInc/crewAI) - Multi-agent orchestration with role-based agents, task delegation, and configurable guardrails.
- [CUGA](https://github.com/cuga-project/cuga-agent) - IBM Research generalist agent harness with five configurable policy types (Intent Guard, Playbook, Tool Approval, Tool Guide, Output Formatter), including human-in-the-loop approval of tool calls.
- [Dify](https://github.com/langgenius/dify) - LLM app development platform with content moderation, rate limiting, and annotation logging.
- [Google Agent Development Kit (ADK)](https://github.com/google/adk-python) - Google's agent framework with safety callbacks, evaluation tools, and multi-agent session management.
- [Google Sovereign Agent Mesh (SAM)](https://github.com/google/sam) - Apache-2.0 agent-mesh project with cryptographic node identities, authenticated peer connections and packets, discovery, authorization policies, and MCP sidecar routing. The repository states that it is not an officially supported Google product.
- [Haystack](https://github.com/deepset-ai/haystack) - End-to-end NLP framework with pipeline-based architecture supporting content filtering and validation.
- [LangChain](https://github.com/langchain-ai/langchain) - Composable framework with callbacks, tracing, and moderation chains for LLM applications.
- [LangGraph](https://github.com/langchain-ai/langgraph) - Stateful, multi-actor agent framework with human-in-the-loop and persistence built in.
- [LightAgent](https://github.com/wanxingai/LightAgent) - Python agent framework with narrowing-only security contexts, scoped capability gates, durable human approvals, and application-owned verification before publishing immutable DAG artifacts.
- [LlamaIndex](https://github.com/run-llama/llama_index) - Data framework with observability callbacks, evaluation modules, and structured output guarantees.
- [Microsoft Agent Framework (MAF)](https://github.com/microsoft/agent-framework) - Microsoft's multi-agent orchestration framework for Python and .NET, with migration paths from Semantic Kernel and AutoGen. Governance-relevant pieces are human-in-the-loop workflow steps, checkpointing, and built-in OpenTelemetry tracing.
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) - Official OpenAI SDK with built-in guardrails, input/output validation, and handoff controls.
- [PydanticAI](https://github.com/pydantic/pydantic-ai) - Agent framework with type-safe tool definitions, structured outputs, and dependency injection.
- [Semantic Kernel](https://github.com/microsoft/semantic-kernel) - Microsoft's AI orchestration SDK with plugin permission models, function filtering, and responsible AI hooks.
- [smolagents](https://github.com/huggingface/smolagents) - Hugging Face's lightweight agent library with sandboxed code execution and security controls.
- [Trina AX](https://github.com/trina-app/trina-ax) - Self-hosted, AGPL-3.0 team AI server that runs Claude Code and Codex as its engine, checks every file request against the asking person's folder permissions, sets token limits per person, group or team, and runs the engine in a bubblewrap, Landlock and seccomp sandbox on Linux.
- [YPipe](https://ypipe.com) - Local-first neuro-symbolic AI workspace (macOS, Windows, Linux) that keeps raw documents on-premise, extracts grounded W3C Schema.org JSON-LD graphs via an open-weights ([Apache-2.0](https://huggingface.co/ypipe/gliner-neuro-symbolic-extractor)) INT8 ONNX model, and exposes scoped context to external agents over Model Context Protocol (MCP) for GDPR and EU AI Act data-minimization workflows. Free community tier available.

## Agent Identity & Attestation

*Ways to give an AI agent an identity that others can check with cryptography, and to trace where it came from. For agent identity backed by a signed hardware report, see [End-to-End Governance: Software and Hardware](#end-to-end-governance-software-and-hardware).*

- [Agent Card / AI Card](https://a2a-protocol.org/latest/specification/#8-agent-discovery-the-agent-card) - Specification for machine-readable agent capability and policy metadata, enabling discovery and trust decisions.
- [Agent Passport System](https://github.com/aeoess/agent-passport-system) - Apache-2.0 protocol for agent identity, scoped delegation with monotonic narrowing, runtime enforcement, and signed action receipts. TypeScript and Python SDKs; active IETF Internet-Draft (draft-pidlisnyi-aps).
- [Etch](https://etch.systems) - Signed, offline-verifiable audit chain for AI agent decisions with portable per-agent identity across MCP client tools. Open-source reference verifier (`world-model-mcp` on PyPI, MIT): hybrid Ed25519 + FIPS 205 SLH-DSA-SHA2-128f signing over Merkle-chained epochs, chain-integrity + signature verification offline. Hosted service (etch.systems, BSL 1.1) extends with Sigstore Rekor + Bitcoin OpenTimestamps anchoring, key rotation, delegation grants and revocations, and memory-per-identity across MCP client tools. Portable identity envelope + JSON Schema + conformance vectors on Zenodo ([DOI 10.5281/zenodo.22154537](https://doi.org/10.5281/zenodo.22154537)).
- [Kepil](https://github.com/oleg-vdv/kepil) - AGPL-3.0 Python toolkit for agent-version passports, per-job mandates, and a gateway that checks submitted actions against permissions, spending limits, and expiry. Passport construction rejects the highest autonomy class. Uses the Python standard library.
- [scitt-cose](https://github.com/action-state-group/scitt-cose) - Payload-agnostic IETF SCITT + COSE verification substrate (Python): verifies Signed Statements and RFC 9162 SHA-256 Receipts with inclusion/consistency proofs, offline. Open source to run yourself, or hit the free community verify service at verify.agentactioncapsule.org to check a receipt without trusting the issuer. Apache-2.0.
- [SPIFFE/SVID](https://spiffe.io/) - Secure Production Identity Framework for Everyone. Cryptographic workload identity applicable to agent-to-agent authentication.
- [W3C Decentralized Identifiers (DIDs)](https://www.w3.org/TR/did-core/) - W3C standard for decentralized, self-sovereign identifiers applicable to durable agent identity without centralized registries.

## Agent Action Records

*Formats and services that record what an agent actually did as signed receipts and public logs, which anyone can check later, offline if needed. The Agent Identity & Attestation section covers who the agent is; this one covers what it did.*

- [Agent Action Capsule (AAC)](https://github.com/action-state-group/agent-action-capsule) - Open SCITT statement profile (IETF draft-mih-scitt-agent-action-capsule) for recording and verifying what an AI agent did: each action is sealed into a content-addressed, offline-verifiable capsule (JCS/RFC 8785) a third party can check without calling the operator. Apache-2.0; reference library, test vectors, and standard site at agentactioncapsule.org.
- [AER-1 (AI Agent Execution Receipt)](https://datatracker.ietf.org/doc/draft-zambo-aer1/) - IETF Internet-Draft by Brennan Zambo (Zambo) defining a verifiable receipt for each AI agent tool call: SHA-256 over the exact saved output bytes in canonical_bytes, chained per job, so anyone can check the saved result was not changed. Open-source kit and conformance corpus (143 vectors, 146 checks); verifier at zambo.dev/verify.
- [agent-evidence-vectors](https://github.com/probityai/agent-evidence-vectors) - Apache-2.0 conformance corpora and reference verifiers for proposed agent-execution evidence predicates, SCITT/COSE carriage, and related evidence-binding profiles.
- [agent-trace](https://github.com/oleg-vdv/agent-trace) - MIT TypeScript verifier for Python-generated, hash-chained agent journals. Checks sequence, chain linkage, and record hashes, reporting the first failing record's sequence number. Developed in the ProofByte monorepo.
- [Asqav](https://github.com/jagmarques/asqav-sdk) - Python and TypeScript SDK that writes hash-chained receipts for agent decisions. A receipt records a decision and the bytes that passed through; it does not prove the action ran, or ran once. Cloud-issued receipts are signed server-side with ML-DSA-65, so the agent never holds that key; locally signed receipts use Ed25519 or ES256. Receipts verify offline, and cloud receipts also through a public endpoint without an account. Adapters for LangChain, CrewAI, LlamaIndex, Haystack, Strands, smolagents and the OpenAI Agents SDK. Elastic License 2.0.
- [Auditant](https://auditant.co) - Hosted audit trail for AI agents. The Python and TypeScript SDKs (Apache-2.0, [source on GitHub](https://github.com/4ugusta/auditant-sdk)) emit the hash, rather than the payload, of each model and tool call, linked, so that an edit or deletion can be discovered. Synchronous policy check and offline verifier (does not need to touch Auditant). It's commercial, free for 1 agent.
- [capsule-anchor](https://github.com/action-state-group/capsule-anchor) - Software for anyone to run their own vendor-neutral SCITT Transparency Service (RFC 9162): submit a digest, get a COSE receipt anchoring it into an append-only, independently auditable log that anyone can verify offline. Run your own, or use the free community instance at witness.agentactioncapsule.org. Apache-2.0.
- [capsule-emit](https://github.com/action-state-group/capsule-emit) - The reference implementation of Agent Action Capsule: a one-call `emit()` producer that seals an action into a capsule, anchors it by default, and ships a ledger-view CLI with thin framework adapters. Apache-2.0.
- [Cedulon](https://github.com/dogrucanemek-alt/cedulon) - Audit layer for agent-to-agent commerce: signed trade manifests, default-deny spend policy, COSE_Sign1 receipts, epoch checkpoints, and a completeness check of receipts against a rail extract. The published MCP server settles on a mock rail and holds no wallet; Cedulon is not a payment rail. Specified in IETF Internet-Drafts (draft-dogru-cedulon). Apache-2.0.
- [keel-verifier](https://github.com/keelapi/keel-verifier) - Open-source (MIT) CLI that checks signed AI Permit records (decisions, reviews and closures) offline against Keel's published keys, without contacting Keel. Does not detect manipulation by a privileged operator at signing time.
- [Mandare](https://github.com/mandarelabs/mandare) - Self-hosted LLM gateway that enforces human-signed per-agent spend mandates and writes every allow and refusal to a hash-chained, witnessable ledger. Apache-2.0 libraries, AGPL-3.0 servers.
- [Oathline](https://github.com/oathline/oathline) - Binds a human's yes to exactly what they were shown or heard, executes the approved agent action once, and records it in a hash chain that detects edits; catching a privileged rewrite needs `audit.head()` anchored outside the log. Python, no dependencies.
- [PIC Standard (Provenance & Intent Contracts)](https://github.com/madeinplutofabio/pic-standard) - Open, local-first protocol for pre-execution action gating in AI agents: the agent declares intent, provenance, and evidence before a high-impact tool call; the verifier returns allow or block, failing closed on missing or invalid evidence, under a Trust Axiom that trust is verifier-derived, not producer-asserted. Apache-2.0. Pre-v1.0 draft.
- [proofbundle](https://github.com/b7n0de/proofbundle) - Signed, portable receipts for AI evaluation and review results, verifiable offline with the public key alone: Ed25519 over canonical JSON (RFC 8785), RFC 6962 Merkle inclusion for samples, optional SD-JWT selective disclosure and in-toto statement export, a verifier with a fixed exit-code contract and a 130-case conformance corpus. Establishes evidence integrity, not whether the result is correct. MIT.
- [Quilzo](https://github.com/quilzo/quilzo) - Self-hosted control plane for AI agents whose agent runs, app calls and erasures come as receipts: each record with an inclusion proof against a log head signed with Ed25519 and ML-DSA, checkable offline against published keys.
- [SealedRun](https://github.com/sealedrun/sealedrun) - Recorder that writes each agent step (LLM, MCP and A2A calls through its proxy, plus SDK self-reports) as a hybrid Ed25519 + ML-DSA-65 signed record in a hash chain, with the signing key held by the recorder rather than the agent; run heads are anchored in an RFC 3161 time-stamp authority and evidence bundles verify offline in Python or TypeScript. Apache-2.0.
- [Signed Decision Receipts (IETF)](https://datatracker.ietf.org/doc/draft-farley-acta-signed-receipts/) - Internet-Draft defining a portable, cryptographically signed receipt format for machine-to-machine access control decisions. Ed25519 + JCS canonicalization. Independently verifiable offline.
- [solvi](https://github.com/solvi-ai/solvi) - Apache-2.0 Python runtime whose Guard checks each agent tool call against a catalog, argument types and policy rules, then allows it, denies it or escalates it to a person, storing every decision as a hash-chained trace that can be replayed offline.
- [Tracekit](https://github.com/Cygnux-Labs/Tracekit) - MIT signer that decides each agent tool call before it runs (allow, deny, or wait for a person) and records the call, the decision and the result as Ed25519 signatures over RFC 8785 canonical JSON in an RFC 6962 Merkle log, with C2SP checkpoints for witnesses to cosign. Each run exports as a `.tkb` bundle that independent Python and TypeScript verifiers check offline against pinned keys. A verified run proves the record is intact, not that every action was captured, and the log resists tampering only when the signer runs where the agent cannot reach it.
- [YYLO Benchmark](https://github.com/yylo-dev/yylo-benchmark) - Evaluation layer for task prompts that records each attempt for verification: every candidate runs in a private fresh-repository workspace behind an initial workspace receipt plus a deterministic post-execution manifest covering Git HEAD/tree/refs/index/status and every worktree file; recovery reuses hash-verified terminals, and retained state is rejected unless the complete chain from state, plan, and attempt through receipt, manifest, terminal, and evidence forms one exact linkage. Deterministic and LLM-judge evaluations append immutable records with evidence and evaluator provenance hashes; running a plan grants no production or external authority. MIT; CLI `yylo-benchmark` (also delegated unchanged by `yy benchmark`) and library on npm as @yylo/benchmark; part of the YYLO suite alongside the YYLO CLI orchestrator.

## Observability & Monitoring

*Tools for tracing, monitoring, testing and debugging what AI agents do.*

- [AgentOps](https://github.com/AgentOps-AI/agentops) - Agent observability SDK with session replay, LLM cost tracking, compliance monitoring, and failure detection.
- [Aident Loadout](https://aident.ai) - Hosted MCP server and CLI that runs agent tool calls through a credential vault (agents get results, not raw API keys), shows the cost of each action before it runs, and keeps an audit log of what ran, where it came from, whether it succeeded and what it cost. Commercial with a free pay-as-you-go tier; MIT-licensed client skill.
- [Arize / Phoenix](https://github.com/Arize-ai/phoenix) - Open-source AI observability with LLM tracing, evaluation, retrieval analysis, and experiment tracking.
- [Braintrust](https://www.braintrust.dev/) - Evaluation and monitoring platform with logging, scoring, and experiment comparison.
- [Datadog LLM Observability](https://www.datadoghq.com/product/llm-observability/) - Enterprise monitoring with trace clustering, cost attribution, and quality scoring.
- [Future AGI](https://github.com/future-agi/future-agi) - Open-source self-hostable end-to-end agent engineering platform with tracing, evals, guardrails, and gateway.
- [Helicone](https://github.com/Helicone/helicone) - Open-source LLM observability with request logging, cost tracking, caching, and rate limiting.
- [Jaeger](https://www.jaegertracing.io/) - Open-source distributed tracing for monitoring agent workflows and debugging latency across services.
- [Langfuse](https://github.com/langfuse/langfuse) - Open-source LLM engineering platform with tracing, prompt management, evaluations, and cost tracking.
- [LangSmith](https://smith.langchain.com/) - LangChain's platform for debugging, testing, evaluating, and monitoring LLM applications.
- [MLflow](https://github.com/mlflow/mlflow) - Open-source ML lifecycle platform with experiment tracking, model registry, and LLM evaluation tools.
- [OrcaPromptVault](https://github.com/Continuum-AI-Corp/OrcaPromptVault) - Versioned archive of agent prompts, developer instructions, and tool schemas. Distinguishes locally captured material with reproduction commands from model-reported material whose accuracy is unverified. AGPL-3.0.
- [Prometheus](https://prometheus.io/) + [Grafana](https://grafana.com/) - Industry-standard metrics and visualization. Foundation for custom agent SLO dashboards.
- [Provena](https://github.com/rajfirke/provena) - Open-source Python library for tamper-evident audit trails of AI agent context inputs: hash-chained logging, provenance validation, and freshness checking, with EU AI Act and OWASP ASI06 compliance reporting.
- [punchtape](https://github.com/neurophant/punchtape) - External state machine for AI coding agents that runs the declared checks against the agent's work itself and records a checksummed finish in a local task journal only when all of them pass. The journal is within the agent's write reach, so a verdict nobody watched being earned is re-checked with `punchtape --verify`.
- [Scalekit](https://www.scalekit.com/) - Agent integration platform that brokers per-user OAuth access to 600+ apps with scoped permissions, serves selected tools to each agent through virtual MCP servers, and records every agent tool call in an audit log (SIEM streaming on Enterprise). Commercial with a free tier.
- [traceAI](https://github.com/future-agi/traceAI) - Open-source OpenTelemetry-native tracing for LLM and agent apps with 50+ framework integrations.
- [Weights & Biases](https://wandb.ai/) - ML experiment tracking with LLM tracing, evaluation pipelines, and model monitoring.

## Security Testing

*Scanners, red-teaming tools (which run simulated attacks) and frameworks for testing how AI agents and LLMs hold up against attackers.*

- [agentest](https://github.com/srpadmanabhuni/agentest) - Offline, deterministic tests of what an AI agent actually did, reading OpenTelemetry GenAI traces, A2A AgentCards and MCP tool lists.
- [Commit](https://getcommit.dev) - Supply chain trust scoring for npm, PyPI, Cargo, and Go packages. Scores maintainer concentration, OIDC publisher gaps, and release consistency to surface high-risk dependency patterns that vulnerability databases miss. CLI, GitHub Action, IDE hooks, REST API, and MCP server.
- [Counterfit](https://github.com/Azure/counterfit) - Azure's tool for assessing ML model security through adversarial attacks.
- [CyberSecEval](https://github.com/meta-llama/PurpleLlama/tree/main/CybersecurityBenchmarks) - Meta's benchmark suite for LLM cybersecurity risks including insecure code generation and prompt extraction.
- [Garak](https://github.com/NVIDIA/garak) - LLM vulnerability scanner from NVIDIA. Probes for hallucination, data leakage, prompt injection, toxicity, and more.
- [Hermes Jailbench](https://github.com/hermes-labs-ai/hermes-jailbench) - Deterministic jailbreak regression battery that runs repeatable attacks against an LLM endpoint and scores refusal, partial, and compliance outcomes across runs.
- [HouYi](https://github.com/LLMSecurity/HouYi) - Prompt injection attack framework for testing LLM-integrated application security boundaries.
- [Ironheights](https://github.com/Frank-Masciopinto/ironheights) - Apache-2.0 local scanner for OpenClaw/ClawHub agent skills that flags prompt injection, credential reads, remote-exec installs and persistence before install, and records an integrity baseline to flag later changes.
- [llm-redteam-banking-checklist](https://github.com/ErcinDedeoglu/llm-redteam-banking-checklist) - Apache-2.0 release gate for LLM red-team findings in banking: scores findings across nine harm categories (seven mapped to the OWASP LLM Top 10 2025), checks five go/no-go gates, and fails pytest or a GitHub Actions job when a gate is red. Sends no prompts and calls no model.
- [mcp-evidence-validator](https://github.com/narko4u/mcp-evidence-validator) - Reference implementation of SHA-256 evidence chains for MCP agents: verifies declared tool contracts against observed runtime behavior (declared vs observed). Apache-2.0, OpenSSF Best Practices badge.
- [npmscan](https://github.com/salemalem/npmscan-mcp-plugin) - Read-only MCP server and agent skills that report confirmed malware, known vulnerabilities, maintainer takeovers and install scripts for npm packages an AI agent is about to install, plus a PASS/WARN/FAIL verdict on dependency changes. It doesn't block installs itself; enforcement is up to the agent or CI workflow that consumes the verdict.
- [PyRIT](https://github.com/Azure/PyRIT) - Microsoft's Python Risk Identification Toolkit for red-teaming generative AI systems with automated attack strategies.
- [sentinel-scan-cli](https://github.com/Ventrova/sentinel-scan-cli) - Free, open-source CLI (and MCP server) that scans MCP manifests and LLM apps for tool poisoning, prompt injection, and rug-pulls, with OWASP LLM Top 10-mapped findings.
- [Snyk Agent Scan](https://github.com/snyk/agent-scan) - Security scanner for AI agents and MCP servers. Detects vulnerabilities in tool configurations, permissions, and data flows.

## Fairness & Bias Auditing

*Toolkits for checking AI decision systems for unfair bias and measuring whether a fix worked.*

- [Fair Code](https://github.com/yakew7/Fair-Code) - Audits real-world-style AI decision systems (criminal justice, hiring, lending, insurance, welfare, hospital readmission, tenant screening) for algorithmic bias, pairing a biased baseline with a mitigated version and measured before/after fairness metrics.

## Standards & Specifications

*Protocols, specifications and regulations that matter for governing agents and for making agents from different vendors work together.*

- [AIREP (AI Runtime Evidence Protocol)](https://github.com/halvrenofviryel/ai-runtime-evidence-protocol) - Experimental, vendor-neutral runtime-evidence format for AI decisions, control delivery, execution, and observed effects, with signed/hash-linked artifacts and explicit missing or unevaluated states. Open specification; not a ratified standard.

- [AI Agent Trace Schema](https://github.com/Isaacruwa/ai-agent-trace-schema) - Open JSON Schema normalizing AI-agent runtime events (tool calls, human interventions, errors, deployment changes) into a common format for compliance evidence, with converters for OpenTelemetry and LangSmith exports.

- [agent-evidence-vocabulary](https://github.com/probityai/agent-evidence-vocabulary) - Versioned CC0 vocabulary for adversarial-execution evidence claims, with crosswalk templates, governance rules, and validation tooling. Repository code and documentation are Apache-2.0.

- [Agent Governance Vocabulary](https://github.com/NOSAI-Federation/agent-governance-vocabulary) - Vendor-neutral vocabulary of agent governance signal types with crosswalks that record how each mapped system's records correspond, including partial matches, false analogs and gaps. Apache-2.0.

- [Agent-to-Agent Protocol (A2A)](https://github.com/google/A2A) - Google-led open protocol for inter-agent communication, task delegation, and capability discovery.

- [Universal Commerce Protocol (UCP)](https://github.com/Universal-Commerce-Protocol/ucp) - Open protocol for interoperable agentic commerce, including checkout operations and response-carried request constraints that can narrow what a client is permitted to submit.

- [ACI/AIP/AJSON](https://github.com/narko4u/aci-spec) - Open standards for agent interoperability and governance: Agent Communication Interface (ACI), Agent Interaction Protocol (AIP), and Agent JSON (AJSON) machine-readable agent manifests for discovery, delegation, and governance.

- [CoSAI Risk Map v1](https://github.com/cosai-oasis/secure-ai-tooling) - Coalition for Secure AI's component-level risk taxonomy for agentic AI systems: 23 components, 35 controls, 36 risks (including 6 agentic-specific), 10 personas, 8 lifecycle stages. Cross-walks to MITRE ATLAS, NIST AI RMF, STRIDE, OWASP LLM Top 10, ISO 22989, and EU AI Act. Launched June 2026.

- [CSA Agentic Trust Framework](https://github.com/massivescale-ai/agentic-trust-framework) - Cloud Security Alliance / MassiveScale framework defining 5 Core Elements (Identity, Behavior, Data Governance, Segmentation, Incident Response) with 25 requirements across a 4-tier maturity model (Intern, Junior, Senior, Principal). Public Review Draft v0.9.1 (April 2026). Two conformance tiers: ATF Compatible / ATF Certified.

- [CSA MCP Security Resource Center](https://modelcontextprotocol-security.io/) - Cloud Security Alliance community project for securing MCP servers and AI agents: hardening guides, audit database, and vulnerability database.

- [CSA Non-Human Identity & Agentic AI Governance v1](https://labs.cloudsecurityalliance.org/research/csa-whitepaper-nonhuman-identity-agentic-ai-governance-v1-cs/) - Cloud Security Alliance whitepaper recommending a 6-field NHI registry (Identity, Owning Team, Business Purpose, Systems Accessed, Privilege Scope, Expiration/Review Date) for managing non-human and agentic identities. Published May 2026.

- [EU AI Act](https://artificialintelligenceact.eu/) - EU regulation classifying AI systems by risk with requirements for transparency, human oversight, and governance.

- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) - Open protocol connecting LLMs to tools and data sources with standardized server/client architecture.

- [NIST AI 600-1 (GenAI Profile)](https://www.nist.gov/itl/ai-risk-management-framework) - NIST profile of the AI Risk Management Framework focused on generative AI, enumerating 12 risk categories (CBRN, Confabulation, Dangerous Content, Data Privacy, Environmental Impacts, Harmful Bias, Human-AI Configuration, Information Integrity, Information Security, Intellectual Property, Obscene Content, Value Chain). 200+ suggested actions across Govern/Map/Measure/Manage functions. Published July 2024.

- [NIST AI Risk Management Framework](https://www.nist.gov/artificial-intelligence/executive-order-safe-secure-and-trustworthy-artificial-intelligence) - NIST framework for managing AI risk including governance and accountability.

- [NIST IR 8596 (Cyber AI Profile)](https://csrc.nist.gov/pubs/ir/8596/iprd) - NIST profile crossing the Cybersecurity Framework 2.0 against AI in three focus areas (Secure AI System Components, Defend with AI, Thwart AI-Enabled Threats) across six CSF functions (Govern, Identify, Protect, Detect, Respond, Recover). Preliminary Draft (December 2025).

- [OpenTelemetry](https://opentelemetry.io/) - Vendor-neutral observability standard for traces, metrics, and logs. Foundation for agent observability pipelines.

- [Oracle Agent Spec](https://github.com/oracle/agent-spec) - Enterprise agent interoperability specification with governance and management capabilities.

- [OWASP Agentic Applications Top 10 (2026)](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/) - OWASP classification of the top 10 security risks in agentic AI: excessive agency, trust boundary failures, identity spoofing, and more.

- [OWASP AI Security Verification Standard (AISVS)](https://github.com/OWASP/AISVS) - OWASP verification-controls standard with 14 chapters covering training data, input validation, model lifecycle, infrastructure, access control, supply chain, model behavior, memory/embeddings, autonomous orchestration (C9), MCP security (C10), adversarial robustness, privacy, monitoring, and human oversight. Releases v1.0 at OWASP Global AppSec EU Vienna on 24 June 2026.

- [OWASP Non-Human Identities (NHI) Top 10 (2025)](https://github.com/OWASP/www-project-non-human-identities-top-10) - OWASP awareness list of the top 10 risks for non-human identities (Improper Offboarding, Secret Leakage, Vulnerable Third-Party NHI, Insecure Authentication, Overprivileged NHI, Insecure Cloud Deployment Configurations, Long-Lived Secrets, Environment Isolation, NHI Reuse, Human Use of NHI). Risk-ranked using OWASP Risk Rating Methodology. Published December 2024.

- [Singapore IMDA Model AI Governance Framework for Agentic AI](https://www.imda.gov.sg/-/media/imda/files/about/emerging-tech-and-research/artificial-intelligence/mgf-for-agentic-ai.pdf) - Singapore IMDA framework defining eight components of an agentic system (Model, Instructions, Memory, Planning & Reasoning, Tools, Protocols, Controls, Logging/Monitoring) and four governance dimensions (bounding risks, human accountability, technical controls, end-user responsibility). v1.5 published 20 May 2026

- [SPDX 3.0.1 AI Profile](https://github.com/spdx/spdx-3-model) - SPDX specification for AI Bill of Materials (AIBOM) with AIPackage and DatasetPackage classes covering automation level, autonomy type, hyperparameters, model explainability, safety risk assessment, anonymization method, dataset size, and sensitive personal information flags. Stable since December 2024 (3.0.1); 3.1-RC1 pre-release adds EU AI Act-aligned dataset size properties (token count, item count, content duration).

## Research Papers

*Key academic papers on agent safety, governing groups of agents that work together, and trust in AI systems.*

- [A Survey on Large Language Model based Autonomous Agents](https://arxiv.org/abs/2308.11432) - Comprehensive survey of LLM-based agents covering architecture, capabilities, and safety.
- [Agent Safety: An Emerging Research Direction](https://arxiv.org/abs/2502.09689) - Analysis of safety challenges unique to autonomous AI agents beyond traditional LLM safety.
- [Constitutional AI: Harmlessness from AI Feedback](https://arxiv.org/abs/2212.08073) - Anthropic's methodology for training AI systems to be helpful, harmless, and honest using AI feedback.
- [Multi-Agent Safety: A Systematic Survey](https://arxiv.org/abs/2502.09859) - Survey of safety challenges in multi-agent systems including coordination failures and emergent behaviors.
- [Practices for Governing Agentic AI Systems](https://openai.com/index/practices-for-governing-agentic-ai-systems/) - OpenAI's whitepaper on governance practices: oversight, monitoring, and containment.
- [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) - Self-reflective agent architecture with implications for building self-correcting, safer agents.
- [The Landscape of Emerging AI Agent Architectures](https://arxiv.org/abs/2404.11584) - Survey of agentic architectures with analysis of governance-relevant design patterns.
- [The Rise and Potential of Large Language Model Based Agents: A Survey](https://arxiv.org/abs/2309.07864) - Survey covering agent construction, applications, and societal implications including safety.
- [Toolformer: Language Models Can Teach Themselves to Use Tools](https://arxiv.org/abs/2302.04761) - Foundational work on tool-using LLMs, relevant to understanding tool governance requirements.
- [Towards Autonomous AI Agents: A Safety-First Approach](https://arxiv.org/abs/2501.13649) - Framework for integrating safety constraints into autonomous agent design from the ground up.

## Industry Reports & Guidance

*Practical guides, threat models (lists of how a system can be attacked) and industry analysis on governing agents.*

- [AI Agent Incident Register](https://companyscope.io/register) - A numbered public corpus of AI agent incidents, each analysed for the legal duty engaged, who bears liability across the chain (deployer / shared / vendor), and the governance that would have prevented it. Includes a Liability Crosswalk mapping OWASP's agentic Top 10, the NIST AI RMF, Singapore's IMDA framework, and the EU AI Act to each other and to who carries liability. Free to read and cite; CC BY 4.0 machine-readable feed.
- [AI Agent Incident Tracker](https://permissionprotocol.com/agent-incident-tracker/methodology) - Public, source-linked collection of AI-agent incidents and controlled demonstrations, with evidence-quality labels, overlap notes, JSON/CSV exports, and dated snapshots for reproducible citation. Published by Permission Protocol; counts describe collected records, not population failure rates.
- [Singapore AI Governance Readiness Checklist](https://vyrwork.com/tools/singapore-ai-governance-readiness-checklist) - Free evidence-oriented planning checklist translating IMDA's 2026 agentic AI governance dimensions into 24 prompts for risk bounds, accountable ownership, lifecycle technical controls, and end-user responsibility. It is a planning aid, not a certification or compliance score.
- [Preventive vs. Reactive AI Agent Governance](https://penholder.ai/preventive-vs-reactive-ai-agent-governance.html) - Comparison of preventive control (gating an agent's write to a system of record behind human approval before it commits) versus reactive governance (detecting and remediating harmful actions after they have executed), and the trade-offs of each model.
- [Agent Index](https://theagentindex.io) - Free, sourced directory and CC BY 4.0 open dataset (`agents.json` & `auditors.json`, DOI: `10.5281/zenodo.23604511`) of AI agents for compliance, security, and risk, plus audit firms (ISO 42001, SOC 2, ISO 27001, FedRAMP, CMMC, CERT-In), each labelled as independently checked by Agent Index or registry-listed.
- [DPDP Act & CERT-In AI Agent Security Checklist](https://theagentindex.io/guides/dpdp-checklist/) - Free checklist mapping India's DPDP Rules 2025 and CERT-In Advisory CIAD-2026-0049 (scoped agent identities, audit logs, and breach reporting clocks) for teams running AI agents.
- [Anthropic's Responsible Scaling Policy](https://www.anthropic.com/responsible-scaling-policy) - Framework for responsible AI deployment with AI Safety Levels (ASL) and safety evaluation commitments.
- [Anthropic: Trustworthy Agents in Practice](https://www.anthropic.com/research/trustworthy-agents) - Anthropic's practical guidance on deploying trustworthy agents: balancing autonomy with human oversight, prompt-injection resistance, and operational safeguards.
- [CSA AI Safety Initiative](https://cloudsecurityalliance.org/research/working-groups/artificial-intelligence) - Cloud Security Alliance publications on AI safety and security best practices.
- [Google Secure AI Framework (SAIF)](https://safety.google/cybersecurity-advancements/saif/) - Conceptual framework for securing AI systems across the development and deployment lifecycle.
- [Microsoft Responsible AI](https://www.microsoft.com/en-us/ai/responsible-ai) - Hub for Microsoft's responsible AI practice: the six principles, the governance structure behind them, and transparency notes for shipped systems. Links out to the Responsible AI Standard itself, which is a separate document.
- [MITRE ATLAS](https://atlas.mitre.org/) - Adversarial Threat Landscape for AI Systems. Adversary tactics and techniques against AI/ML systems, structured like ATT&CK.
- [OWASP Agentic AI Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/) - OWASP's threat catalog and mitigation strategies for agentic applications.
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) - Top 10 security risks for LLM applications including prompt injection, insecure output handling, and supply chain vulnerabilities.
- [Model Trust Gate](https://github.com/josephManzambi/model-trust-gate) - Adopter-side method for deciding whether to trust one AI model for one use, ending in a signed, expiring record with a JSON schema a policy engine can check.
- [Agent Attribution Practice (AAP)](https://github.com/shimo4228/agent-attribution-practice) - MIT-licensed set of ten architecture decision records on how authorship, consequences and causal reconstruction of an autonomous agent's behavior are distributed (for example, capability absence, a named human approval gate for behavior-modifying writes, causal traceability), with four Business AI Quadrants for deciding whether a use case needs an autonomous agent at all.
- [Agentic AI Test Checklist 110](https://huggingface.co/datasets/srinivaspadmanabhuni/agentic-ai-test-checklist-110) - CC BY 4.0 checklist of 110 test cases for AI agents with manual procedures, evidence to capture, and crosswalks to OWASP Agentic 2026, NIST AI RMF, EU AI Act and ISO/IEC 42001 themes.
- [AI System & Agent Inventory Register](https://github.com/digitalfortressaudit/ai-system-agent-inventory-register) - Free CC BY 4.0 CSV and Excel register for AI systems and agents, with NIST AI RMF, ISO/IEC 42001 and EU AI Act screening fields, including the MCP tools and delegated permissions each agent holds.
- [AI Governance Templates](https://github.com/nosistech/governance-templates) - Four templates for small and mid-size companies: an AI acceptable-use policy in Word and Markdown, an AI tool register in Excel with a Word guide, an AI vendor questionnaire in Word and Excel, and an AI incident response playbook in Word with an Excel incident log. Four versions of each template.
- [AI Agent Security Disclosure Index](https://aiagentsearch.ai/ai-agent-security-disclosure-index.html) - Monthly index, updated each month, of what AI agent startups currently state publicly about security and control: SOC 2 reports, a documented human approval step before the agent acts, audit logs, training and retention statements. It tracks public disclosures only and does not independently verify compliance. Method, codebook and totals-only CSV under CC BY 4.0. Published by Agentic Solutions LLC.
- [Can AI fill out forms for you? How computer use agents work](https://opitor.com/guides/can-ai-fill-out-forms-for-you) - Practical guide to keeping a computer-use agent in check on web forms: isolated sessions, passwords kept out of chat, approval of the exact submit or payment step, no automatic retry of an unclear payment, and stopping at bot checks.
- [Unofficial OWASP Agentic Top 10 Checklist](https://decisionterrain.com/tools/owasp-agentic-top-10-checklist) - Free browser self-assessment for one agentic application against the OWASP Top 10 for Agentic Applications 2026: 30 checks, three per risk, each linked to its OWASP risk ID. Drafts stay in local storage with JSON export and import; CC BY-SA 4.0, not created or endorsed by OWASP. Published by Decision Terrain.

## Talks & Videos

*Recorded talks and sessions on governing agents, enforcing rules while agents run, and running agents on hardware that can prove what it ran. Speaker and venue are listed so you can see who said what.*

- [Agentic AI Is Running Your Infrastructure](https://www.youtube.com/watch?v=1Z_7hvy_-YE) - Mike Bursell, Confidential Computing Consortium. Keynote on what changes when agents operate infrastructure rather than assist people, and where confidential computing sits in that trust model. Confidential Computing Summit 2026.
- [Building Governed AI Agents with the Agent Governance Toolkit](https://www.youtube.com/watch?v=uDQBqp9Om5s) - Imran Siddique (Project Lead) walking through AGT's policy enforcement and audit model for enterprise deployments. GenAI Gurus, May 2026.
- [Governing AI Agents at Runtime: Open Source Zero-Trust with AGT](https://www.youtube.com/watch?v=YtjjoPTN0U8) - Imran Siddique on runtime governance for agents moving from demo to production. Ubuntu Summit 26.04, Canonical.
- [Open Source Friday: Governance for AI Agents](https://www.youtube.com/watch?v=bIioEmT2KEM) - Imran Siddique with GitHub on why prompts are not a control surface, plus the practical side of running a fast-growing governance project in the open. June 2026.

## Conferences & Communities

*Where research, practice and discussion on agent governance happen.*

- [AAMAS](https://www.aamas-conference.org/) - International Conference on Autonomous Agents and Multi-Agent Systems.
- [ACM FAccT](https://facctconference.org/) - ACM Conference on Fairness, Accountability, and Transparency in sociotechnical systems.
- [AI Safety Camp](https://aisafety.camp/) - Research program for AI safety and alignment.
- [Alignment Forum](https://www.alignmentforum.org/) - Community forum for AI alignment and safety research.
- [Confidential Computing Summit](https://confidentialcomputingsummit.com/) - Annual conference on confidential computing, TEE hardware, and hardware-attested workloads. Primary venue for TRACE, cMCP, and Agent Manifest launch (June 2026, San Francisco).
- [ICML](https://icml.cc/) - International Conference on Machine Learning, with safe and reliable ML tracks.
- [NeurIPS](https://neurips.cc/) - Leading ML conference with AI safety, alignment, and trustworthy ML workshops.
- [OWASP GenAI](https://genai.owasp.org/) - OWASP community for security guidance on generative AI and agentic applications.
- [r/agentic](https://www.reddit.com/r/agentic/) - Reddit community for autonomous AI agents, tools, and governance.

## Contributing

Contributions are welcome. Read the [contribution guidelines](https://governance.agentrust-io.com/CONTRIBUTING/index.md) and open a pull request. Open-source governance tools, research papers and community resources are especially welcome.

Join the community on [Discord](https://discord.gg/grgzFEHgkj).

______________________________________________________________________

*Maintained by [Imran Siddique](https://github.com/imran-siddique), Project Lead, creator of the [Agent Governance Toolkit](https://github.com/microsoft/agent-governance-toolkit), and contributor to OWASP ASI, CoSAI WS4, and the Agentic AI Foundation. The curator also maintains the [agentrust-io](https://github.com/agentrust-io) repositories: Weight Custody Manifest, Agent Manifest, cMCP, cA2A, TRACE and its conformance suite and registry, and AgenTrust Telemetry.*
