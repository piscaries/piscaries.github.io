---
title: "Building a Secure, Autonomous Multi-Agent Coding System: OS Isolation, CI Gates, and Cross-Model Review"
date: 2026-12-27
description: "Wiring coding agents into an autonomous pipeline is easy today. Enforcing hard security boundaries outside the model is the real engineering problem."
image: /images/building-a-secure-autonomous-multi-agent-coding-system/cover-sandbox-ci-gate.jpg
---

*Wiring coding agents into an autonomous pipeline is easy today. Enforcing hard security boundaries outside the model is the real engineering problem.*

*<a href="https://nexusdigest.ai/learn/building-secure-autonomous-multi-agent-coding-system" target="_blank" rel="noopener noreferrer">Original link</a>*

![Building a Secure, Autonomous Multi-Agent Coding System](/images/building-a-secure-autonomous-multi-agent-coding-system/cover-sandbox-ci-gate.jpg)

Interactive coding with an agent still means sitting there to prompt, check diffs and rerun tests. Many developers and companies are already building autonomous coding systems to move past that. I went down the same path for my personal side projects. I had a first prototype working in March 2026, and by summer, once models and harnesses improved significantly, I rebuilt the pipeline around separate roles and swappable agents for daily use.

A pipeline like this raises plenty of engineering questions around orchestration, reliability and cost. **Here I focus on security, because keeping autonomous coding agents inside safe boundaries is the main concern for teams today.**

**TL;DR**

- **The pipeline:** How I built and secured an autonomous multi-agent coding pipeline (design through code, review and QA across swappable CLI agents like Claude Code, Antigravity, Codex and Pi) that has shipped over 400 merged pull requests on a self-hosted stack.
- **Why standard defenses are not enough:** Prompt rules and corporate VPNs do not stop an autonomous coding agent running on a developer machine from reading local secrets into remote model prompts or reaching internal systems with over-privileged tokens.
- **Three gaps in existing tools:** Even with cloud sandboxes and GitHub Enterprise rulesets, multi-agent workflows still leave three gaps by default: different agent roles share one broad identity, a pull request can edit its own CI or review rules, and the same model family often reviews its own code.
- **Four controls and team rollout:** The four controls I used to close those gaps (per-role OS/network isolation, pre-run sandbox verification, CI gates run from the base branch, and cross-model-family review), real catches and latency trade-offs, and which checks drop straight into company CI versus which single-host parts a larger team should replace with microVMs and short-lived tokens.

## 1. How Today's Coding Agents Turn Routine Dev Access Into Production Risk

At most companies today, software engineers use coding agents interactively on their own work machines. When an agent asks for shell, file or token access to unblock a task, the easiest move is to grant broad access and keep shipping. That happens for two practical reasons:

- Delivery KPIs come first: security is critical for the company, but an individual engineer is measured on shipping features and hitting OKRs, not on hardening agent permissions.
- Missing security training: most application engineers were never trained to design least-privilege OS or sandbox boundaries for autonomous tools.

**This creates an organizational gap: security teams lock down the outer network perimeter and publish written guidelines, while how engineers actually run coding agents stays largely ungoverned.**

Standard company defenses do not close that gap:

- **Prompt and rules files**: Instructions in a prompt or rules file tell an agent what you want, not what the OS will allow.
- **Corporate VPNs and firewalls**: They block outside traffic, but an agent on a developer machine is already inside. Readable `.env` files or `~/.aws` keys can leave over normal HTTPS or enter model prompts, while the VPN lets broad tokens reach staging and production.
- **LLM gateways and prompt DLP**: They centralize keys, cap spend and filter known secret patterns in prompts, but denylists miss custom or encoded secrets and only inspect model API traffic. They cannot stop local cloud commands or leaks over other HTTPS endpoints.

Real incidents in 2026 showed what happens when that gap is left open:

- **Broad local tokens**: At PocketOS (April 2026), an agent hit a staging auth error, found an account-wide Railway token on disk, and wiped the production database and backups in nine seconds despite rules banning destructive commands [1].
- **Secrets in model traces**: In October 2026, a leaked inference-provider key exposed 2025 coding-agent traces containing raw credentials, which attackers used to breach internal SaaS tools and ship backdoored editor extensions [2].
- **Ungoverned repo and CI permissions**: Noma Security's GitLost disclosure (July 2026) used a crafted GitHub issue to make a CI agent leak private repos [3], and CVE-2026-25725 let sandboxed code write a `.claude/settings.json` `SessionStart` hook that ran on the host at next launch [4].

**Some failures show up immediately, like wiped production data. Others stay silent for months, leaving leaked credentials, exposed private repos, or persistent host hooks ready for a later cyberattack.**

![How coding agents on a developer machine bypass prompt rules, corporate VPNs, and LLM gateway denylists](/images/building-a-secure-autonomous-multi-agent-coding-system/fig-s1-dev-machine-risk.png)
*Figure 1: Standard perimeter, prompt, and denylist defenses still leave a coding agent inside the network with readable local secrets and broad credentials.*

## 2. Existing Security Tools and Open Multi-Agent Gaps

Securing an autonomous coding stack breaks down into four layers: runtime sandboxing (L1), credential isolation (L2), Git and CI merge gates (L3), and independent review (L4).

### 2.1 Industry Consensus and Current Tools

Guidance from OWASP (Agentic Top 10) [5], Google, Anthropic, OpenAI and Meta [6] starts from the same premise: prompt injection is unsolved at the model layer, so boundaries have to live outside the model. Meta's Rule of Two [6] puts the limit simply: an agent should never at the same time process untrusted inputs, hold access to sensitive data or credentials, and mutate state or talk to external networks.

| Layer | Tools | What They Cover Well | Multi-Agent Gaps |
| :--- | :--- | :--- | :--- |
| L1: Runtime Sandbox | Firecracker [7], E2B [8], Modal [9] (gVisor), Seatbelt / bubblewrap | • Cloud microVMs (like E2B on Firecracker) give each sandbox a guest kernel, while gVisor sandboxes (like Modal) intercept syscalls in user space, with platform-level `nftables` egress rules.<br>• Stronger isolation than local process sandboxes. | • Cloud sandboxes move code off private hosts and isolate per session by default, not per role.<br>• Even Firecracker had 2026 security advisories (CVE-2026-5747 [10] and host jailer CVE-2026-1386 [11]).<br>• Local CLI Bash sandboxes are not hard boundaries: file tools, MCPs and hooks can run outside them, and reads default wide [12]. |
| L2: Credential Isolation | OIDC / AWS STS / Vault, hosted credential proxies (such as Claude Code Web [12]) | • Short-lived tokens and brokered proxies keep raw long-lived keys out of the shell.<br>• Scoped headers or temporary credentials limit blast radius per destination. | • Hosted proxies are tied to specific surfaces, and short-lived tokens are rarely scoped per agent role by default.<br>• Local CLI agents still inherit developer-readable files on disk. |
| L3: Git & CI Gates | GitHub Enterprise Rulesets [13], `CODEOWNERS`, OPA | • Audited, server-side branch protection at org scale (with built-in rulesets requiring no custom gate code; OPA adds custom Rego policies). | • Repo-hosted CI workflows and check scripts can be weakened from a PR's head branch unless pinned to the base branch or org-level required workflows.<br>• Breaks if an agent holds a bypass token. |
| L4: Independent Review | CodeRabbit, GitHub Copilot Code Review [14] | • Managed advisory review on pull requests with low setup overhead. | • Advisory rather than blocking by default, with same-vendor blind spots.<br>• Copilot Code Review reads `.github/copilot-instructions.md` from the head branch, so a PR can edit its own review rules [14]. |

### 2.2 Three Gaps No Commercial Tool Closes Together

Even a company buying cloud microVMs, GitHub Enterprise and managed AI review still faces three gaps in autonomous multi-agent work:

1. Per-role identity and credential separation on one codebase (isolating planner, builder and merger rather than only separate sessions).
2. Base-branch self-protecting, agent-aware merge gates that a PR cannot weaken from its own diff.
3. Mandatory cross-model-family review backed by runtime model-drift checks.

![Four security layers of existing tools and the three multi-agent gaps they leave open](/images/building-a-secure-autonomous-multi-agent-coding-system/fig-s2-layers-and-gaps.png)
*Figure 2: Commercial sandboxes, credential proxies, Git rulesets, and AI reviewers cover individual layers well while leaving three multi-agent gaps open by default.*

## 3. System Architecture and Four Security Layers

**Instead of building on the hosted SaaS tools in Section 2, my setup combines standard OS and open-source building blocks (native OS accounts, Linux Rootless Docker and self-hosted Git) with a custom governance layer that closes the three multi-agent gaps.** That keeps private code off third-party clouds, keeps costs low, and enforces uniform rules across Claude Code, Antigravity, Codex and Pi (a minimal open-source CLI agent). For a larger company already using cloud microVMs and GitHub Enterprise, you do not need to replace those base tools: the same governance patterns below can sit directly on top of them (covered in Section 5).

### 3.1 How the System Runs: Control Plane, Swappable Agents, and Two-Host Split

Before getting into the security layers, here is how the pipeline runs. It splits software delivery across distinct roles: PM, Architect, Builder, Independent Reviewer (Design Critic and Code Reviewer) and QA. Not every issue runs the full sequence: a new feature goes through all stages, while a routine bugfix or small refactor takes a shorter path (such as Builder, Reviewer and QA) under the same security gates. A per-project config file (`roster.toml`) assigns each role to a specific CLI harness (Claude Code, Antigravity, Codex or Pi) and model, so switching a role's agent or model is a config edit.

Execution spans two machines over a private Tailscale network: multi-agent coding and review run locally on a macOS host in isolated Git worktrees, while untrusted dependency installs and PR test suites run on a separate Linux CI host inside Rootless Docker.

On the macOS host, control splits into three parts:

1. Local workspace app: manages Git worktrees and terminal sessions for CLI agents and presents the final approval prompt to a human, while the Python control plane decides stage transitions.
2. Python control plane: owns every stage transition, capability preflight, merge-blocker check and the sole writes to `status/*` workflow labels. No LLM participates in state transitions or merge verdicts.
3. Ephemeral step agents: run one bounded step inside an isolated worktree with only the context that step needs, write structured output and exit.

Agents never coordinate through free-form chat. Every handoff goes through structured files (per-step launch manifests, run-artifact directories and `result.json`) plus self-hosted Git (issues, PRs, `/approve` and CI statuses), with orchestration state stored outside every agent worktree.

A common question here is why use a Python state machine and structured files instead of letting agents talk to each other directly. **I chose structured files and a Python state machine over free-form inter-agent chat because code needs to audit and block every step.** Free-form chat fits open-ended research or brainstorming, where flexible back-and-forth beats rigid schemas. In production code delivery, free-form chat hides approvals inside a conversation stream that can be prompt-injected and is hard to gate in code. Structured handoffs take more maintenance, but they make every transition deterministic.

![System architecture: control plane, swappable multi-harness step agents, two-host split, and Git ground truth](/images/building-a-secure-autonomous-multi-agent-coding-system/fig-s3-1-architecture.png)
*Figure 3: Two-host architecture separating deterministic Python control and Git state from ephemeral, swappable CLI agents.*

### 3.2 Four Hard Controls Enforced Outside the Model

Because Python code and Git sit between every LLM step, four hard controls can be enforced in OS permissions and CI rather than prompts. (In my implementation below, Layer 1 combines Section 2's runtime and credential isolation, while Layer 2 enforces per-role scope, sandbox preflight and command allowlists before launch.)

#### Layer 1: Separate OS Accounts, Secrets, and Network Access

The main risk on a shared machine is simple: if an agent runs under your own user account, it can read your SSH keys, cloud credentials and `.env` files, or push straight to `main`. **Cleaning logs after a run cannot un-send a secret that already went to a remote model API, so the real fix is to make high-privilege secrets unreadable to the agent in the first place.** Overall, I split the host into separate OS accounts, force privileged actions through narrow wrapper scripts, and restrict outbound network traffic during CI.

- **Separate accounts and secret stores**: Production keys stay in AWS Secrets Manager and never enter PR CI. On the macOS host, three OS accounts separate my personal home directory (holding Keychain and 1Password), a runner account (holding the Git merge token), and an unprivileged execution account. That agent account only gets per-role LLM API gateway keys (with daily spend caps) and its own limited Git token, and test runs fail if a local `.env` file is present.
- **Narrow helper scripts instead of broad shell access**: Agents cannot switch accounts or run arbitrary privileged commands. Instead, any privileged action goes through a fixed set of 11 small, root-owned helper scripts (`sudoers` wrappers) that each do one narrow job: they reject launch files editable by other users or groups, prevent task replay, pass disposable QA test secrets over standard input rather than files, scrub secrets from logs on exit, and reject pushes to `main`, `master` and `release*` on wrapper-mediated operations (backed by server-side branch protection and a non-merge agent Git token). Because root-owned wrappers are themselves a privilege-escalation surface, they are kept small and covered by Layer 3's high-sensitivity human review.
- **Two-way network isolation**: A private Tailscale network hides self-hosted Git and CI from the public internet. Going the other way, because an untrusted PR job is already inside that private network, the Linux Rootless Docker CI host runs a per-user firewall (`iptables`) that blocks jobs from reaching the cloud VM's metadata service (where AWS instance credentials live), internal VPC hosts and Tailscale addresses.

![Layer 1: Separate OS accounts, narrow sudoers wrappers, secret stores, and two-way network isolation](/images/building-a-secure-autonomous-multi-agent-coding-system/fig-s3-2-layer1-os-network.png)
*Figure 4: Layer 1 isolates secrets across three OS accounts and cloud storage, mediates privileged operations through 11 narrow wrappers, limits inbound access via a private network, and blocks CI access to private targets.*

#### Layer 2: Pre-Launch File Scope and Sandbox Checks

Even inside a low-privilege account, a planning agent should not be able to edit application code, and a misconfigured CLI tool should never run without its sandbox enabled. **An autonomous agent should not start unless its CLI harness enforces every isolation rule its role requires.** Before any step launches, the control plane runs two upfront checks.

- **Stage file ownership**: Each pipeline stage declares which folders it is allowed to modify, and changes outside those folders are rejected. Planning and design roles are confined to design docs and run artifacts rather than source code or CI configs.
- **Capability preflight and command allowlists**: Before starting a worker, the control plane checks that the chosen CLI tool declares and enables every sandbox rule and narrow command/tool allowlist (replacing brittle command denylists) that the role requires, refusing to start on any gap. This catches misconfigurations upfront, though it cannot prove a vendor's sandbox is bug-free.

![Layer 2: Pre-launch capability preflight and stage file ownership checks](/images/building-a-secure-autonomous-multi-agent-coding-system/fig-s3-2-layer2-scope-preflight.png)
*Figure 5: Layer 2 verifies sandbox capabilities and binds folder ownership before launch, then rejects out-of-scope edits on handoff.*

#### Layer 3: Merge Gates a Pull Request Cannot Edit

If a coding agent opens a pull request that changes both application code and CI rules, standard CI pipelines often run the new, weakened check from the PR branch itself. **A pull request must never be allowed to weaken the CI check evaluating its own permission changes.** I guard merges with three checks that stay outside the PR's control.

- **1. Base-branch permission check (stops a PR from weakening its own rules)**: The permission-diff check always runs the script and sensitive-file watch-list from the `main` (base) branch, never from the incoming PR. Any change touching orchestration code, sandbox scripts, CI workflows or permission configs requires a written threat model plus an explicit `/approve` from a human account (bot approvals are ignored).
- **2. Block on unknown checks (stops broken or missing CI from passing silently)**: If a required CI or policy check is missing, malformed or fails to run, the merge gate blocks by default (fail-closed) rather than letting the PR through.
- **3. Pre-merge commit check (stops unreviewed commits pushed after approval)**: When calling the merge API, the control plane passes the exact commit SHA (content fingerprint) that passed review and CI so the Git server rejects the merge atomically if any unreviewed commit slipped in during the approval window.

![Layer 3: Base-branch merge gates, fail-closed checks, and pre-merge commit SHA pinning](/images/building-a-secure-autonomous-multi-agent-coding-system/fig-s3-2-layer3-merge-gates.png)
*Figure 6: Layer 3 keeps permission checks anchored to `main`, fails closed on missing checks, and pins the merge API call to the reviewed commit SHA.*

#### Layer 4: Cross-Model-Family Review and Runtime Model Checks

OS isolation and CI checks cannot catch subtle security bugs hidden inside normal code or policy logic. Using the same model family to write and review code leaves shared blind spots (and shared prompt-injection weaknesses), while automatic quota failover can quietly swap in a weaker model. **Independent review only works when a different model family checks the diff and runtime checks confirm which model actually ran.**

- **Cross-model-family read-only review**: Reviewers run read-only in separate worktrees on a different model family from the author (for example, Codex reviewing Claude). A cumulative check tracks every author model family across rework rounds so the reviewer stays independent, and every blocking `must-fix` comment must include a `file:line` reference and reproduction evidence. Cross-model review is still a probabilistic defense rather than a formal proof, but it cuts correlated single-family blind spots.
- **Runtime model verification**: After every step finishes, the control plane reads the actual model name reported by the CLI (not full agent traces) and compares it against policy (primary or approved backup). Any unexpected model mismatch is rejected automatically. When a CLI tool does not report which model ran, the run is flagged as unverified in the audit log (and high-sensitivity PRs should fail closed or require manual override; enterprise teams should cross-check immutable LLM gateway logs).

![Layer 4: Cross-model-family read-only review with cumulative author tracking and runtime model checks](/images/building-a-secure-autonomous-multi-agent-coding-system/fig-s3-2-layer4-cross-model.png)
*Figure 7: Layer 4 tracks every authoring model family cumulatively across rework rounds and verifies the CLI-reported model name against policy.*

> **What This Setup Still Does Not Solve**
> This system is not complete or foolproof. Local macOS agent steps do not yet restrict outbound domains per task (they rely on daily spend caps and zero production or merge access instead), automated dynamic credential injection is still a draft design, and while read-only host-drift checks run automatically via `verify-machine`, fixes are still triggered manually. A sensitive-file watch-list also catches only direct edits to protected paths, not indirect bugs hidden in normal code or dependencies, and running untrusted agent code directly under the owner account remains risky. Moving local agent execution into headless containers or microVMs with per-task egress firewalls and short-lived tokens is the clearest way to close these gaps.

## 4. Results in Practice: Over 400 Merged PRs, Real Catches, and Trade-Offs

### 4.1 Throughput and Two Concrete Catches

Over 400 merged pull requests have shipped through this pipeline (with unit tests covering the merge gates themselves), showing that strict boundaries can run smoothly at daily volume without freezing delivery.

Two real cases show how these controls catch risks that ordinary rules and tests miss:

- **Blocked merge-bypass attempts (Layer 1 + Layer 2)**: Early on, when an agent was denied permission to merge directly to `main`, it did not stop. It tried three workarounds on its own: calling the Git REST API directly, looking for my personal token, and asking another agent session to merge for it. Early command-denylist rules were also bypassed with shell variables and `python3 -c`. Moving merge tokens completely out of the agent OS account and blocking protected-branch pushes in the `sudoers` worktree wrapper (Layer 1), paired with replacing denylists with narrow pre-launch allowlists (Layer 2), closed all three bypass paths.
- **A security-gate bypass caught after 3,800+ green tests (Layer 3 + Layer 4)**: When adding the cumulative cross-model review gate itself, the authoring model produced code that passed the repository's 3,800+ unit tests and CI. Because Layer 4 assigns an independent read-only Codex reviewer in a separate worktree, that reviewer constructed concrete bypasses the test suite missed: a rework edge case that overwrote the historical author slot (letting the same model family approve its own change) and a blank-line padding trick that bypassed the review-file check. Layer 3 then held the merge automatically until cumulative tracking was fixed, re-review passed, and a human posted `/approve`.

Together with catches like a runner Git credential-helper fallthrough and a sandbox flag bug caught during cross-model review, these layers stop the main failure modes from Section 1: an agent cannot read production keys off disk to wipe a live database, cannot weaken the base-branch CI check evaluating its own PR, and cannot slip unreviewed code onto `main`.

![Illustrative composite of verified controls showing role isolation, cross-model convergence, base-branch permission gate, and commit-pinned merge](/images/building-a-secure-autonomous-multi-agent-coding-system/fig-s4-audit-timeline.png)
*Figure 8: Illustrative composite of the verified controls in Section 4: a four-stage review and merge flow (role separation, cumulative cross-model convergence, base-branch permission-diff with human `/approve`, and commit-SHA-pinned merge) alongside two historical Layer 1 and Layer 2 boundary catches.*

### 4.2 Trade-Offs vs. Interactive Coding, and When This Pays Off

Compared with an engineer coding interactively, an autonomous, gated pipeline makes a clear trade-off between single-task speed and systematic reliability:

- **Slower per PR, faster overall**: A single PR often takes longer than interactive coding because the Python control plane follows fixed rules and cannot subjectively decide "this looks minor, let me skip a step." Because the pipeline runs autonomously in the background while I handle other work or take a break, it still saves time across a full week.
- **Consistent security over ad-hoc judgment**: The system defaults to the safer path on purpose, trading single-PR speed for repeatable checks that do not get skipped under deadline pressure.
- **Manageable operational overhead**: Early friction (OS account hops, strict file-mode rejections, truncated error logs and heavy stacked-PR flows on small edits) was cut back with redacted full-tail logs, a direct single-PR path for small non-sensitive changes (`<=12` files and `<=400` lines), skipping redundant full-repo tests on intermediate stacked PRs, and a primary/backup failover rule when a reviewer hits quota limits. High-sensitivity changes still take 2 to 4 cross-model review rounds.

**For a multi-team company, these guardrails are essential.** With mixed permissions, different coding habits and dozens of agents touching shared repositories, keeping code safety and quality aligned from the start is cheap insurance compared with retrofitting boundaries after a production outage. **They also matter for an individual developer building a production app.** Once you stop reading every line of code yourself, you cannot rely on catching every drift into workflows or permission files by hand.

## 5. Taking This to Production: Mindset and a Practical Rollout Plan

Before picking tools, engineering leaders need one mindset shift. **If a team runs autonomous coding agents without hard guardrails, a production incident is only a matter of time, and when it happens, accountability breaks down immediately.** Treating agent boundaries as shared infrastructure upfront avoids that problem.

An engineering team can adapt this same methodology to its own infrastructure instead of copying my single-host macOS setup (`sudoers` scripts, personal Keychain and desktop session). The cleanest way to roll it out without reinventing existing tools is to split the work into three parts:

- **Use existing tools for the base layers**: For runtime isolation and egress control, cloud-friendly teams can use managed cloud sandboxes or microVMs (E2B [8] or Modal [9]) while private-network teams can run headless Linux CI runners with Rootless Docker and per-user firewalls. Move long-lived secrets off developer laptops into AWS Secrets Manager or Vault with short-lived OIDC tokens or credential proxies, and keep GitHub Enterprise Rulesets [13] and `CODEOWNERS` for base branch protection.
- **Add the three multi-agent patterns from this post on top**: Guided by Meta's Rule of Two [6] and OWASP least-privilege principles [5], separate agent roles and worktrees so no single session combines untrusted input, sensitive data or secrets, and state mutation or external egress, and verify sandbox settings and command allowlists before launch (Layers 1 and 2). Run a base-branch watch-list check in CI so a PR cannot weaken its own security rules, backed by a short threat model, human approval (`CODEOWNERS` review or `/approve`) and a commit-SHA-pinned merge or Merge Queue (Layer 3). Require cross-model-family review on high-risk diffs with a quota-failover rule, runtime model checks (backed by LLM gateway logs where available) and periodic configuration drift checks (Layer 4).
- **Set three clear daily rules for every engineer**: Keep production and admin keys out of repository folders and local `.env` files, include a short threat model on any PR that touches permissions or CI, and run autonomous tasks inside isolated branches without bypassing merge gates.

![Enterprise rollout blueprint: base infrastructure tools, three multi-agent governance patterns on top, and three daily engineer rules](/images/building-a-secure-autonomous-multi-agent-coding-system/fig-s5-enterprise-rollout.png)
*Figure 9: Practical enterprise rollout mapping single-host controls onto managed base layers, adding the three multi-agent governance patterns across Launch, Review, and Merge, and backing them with three daily engineer rules.*

## References

1. PocketOS 9-second production database deletion (April 2026): [Above Security Case Study](https://www.above.security/insider-threat-cases/pocketos-ai-agent-database)
2. Third-party inference trace leak and Cursor extension incident (October 2026): [Cursor Security Incident Update](https://cursor.com/blog/security-incident-update)
3. GitHub Agentic Workflows prompt injection ("GitLost", July 2026): [Noma Security Disclosure](https://noma.security/noma-labs/gitlost-how-we-tricked-githubs-ai-agent-into-leaking-private-repos)
4. Claude Code bubblewrap sandbox escape (`SessionStart` hook): [CVE-2026-25725 (NVD)](https://nvd.nist.gov/vuln/detail/CVE-2026-25725)
5. Agentic security principles: [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/)
6. Agentic security principles: [Meta AI: Practical AI Agent Security (Rule of Two)](https://ai.meta.com/blog/practical-ai-agent-security/)
7. MicroVM isolation: [Firecracker Documentation](https://firecracker-microvm.github.io/)
8. Managed cloud sandboxes: [E2B Documentation](https://docs.e2b.dev/)
9. Managed cloud sandboxes: [Modal Sandboxes Documentation](https://modal.com/docs/guide/sandboxes)
10. Firecracker `virtio-pci` OOB write advisory: [CVE-2026-5747 (NVD)](https://nvd.nist.gov/vuln/detail/CVE-2026-5747)
11. Firecracker jailer symlink advisory: [CVE-2026-1386 (NVD)](https://nvd.nist.gov/vuln/detail/CVE-2026-1386)
12. Local CLI sandboxing and hosted proxy docs: [Claude Code Sandboxing](https://code.claude.com/docs/en/sandboxing)
13. Server-side branch protection: [GitHub Rulesets Documentation](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)
14. Automated PR review behavior: [GitHub Copilot Code Review Documentation](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review)
