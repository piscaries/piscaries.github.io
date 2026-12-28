---
title: "Building NexusDigest as a One-Person Team: AI Made the Prototype Easy. Production Was the Real Engineering Challenge."
date: 2026-12-20
description: "Vibe coding gets an AI prototype working in days. Turning it into a product people can depend on still demands real, heavy software engineering."
---

*Vibe coding gets an AI prototype working in days. Turning it into a product people can depend on still demands real, heavy software engineering.*

*<a href="https://nexusdigest.ai/learn/building-nexusdigest-one-person-team-production-architecture" target="_blank" rel="noopener noreferrer">Original link</a>*

![Building NexusDigest as a One-Person Team](/images/building-nexusdigest-one-person-team/cover-island-a.png)

## 1. Background: Why I Built This App

Early this year, a colleague asked me: *"Where do you actually go to stay up to date on AI?"* At the time, I relied on two resources, and neither solved the problem:

- **General chatbots (ChatGPT, Claude)** only answer what you already know to ask. Their **coverage** is too narrow to keep you ahead of the field.
- **AI newsletters** have three gaps: they are not **personalized** to your specific interests, they rarely give you the **full storyline**, and they focus on **news** rather than helping you **systematically learn a technology**.

To close that gap, I built NexusDigest with two goals:

- **Build a specialized AI learning tool for myself**: tailored coverage, the full storyline behind key developments, and structured technical guides instead of raw news.
- **Extend myself from a machine learning expert into an end-to-end multi-agent software engineering architect**: I already had deep expertise in machine learning and multi-agent systems. Running an internet-facing product pushed me to step into full software engineering ownership, architecting the entire production stack across operations, reliability, security, scalability, cross-platform delivery, and cost governance.

In March, I shipped a digest-only prototype on a single EC2 instance. By May, I had added multi-agent pipelines for Learn guides and new surfaces. From May onward, the focus shifted to production hardening and the automation needed for multiple coding agents to ship safely without breaking live releases. Today, it delivers on both goals: an AI learning product I rely on daily, and a production-grade multi-agent system owned end to end.

Below, I start with a quick look at what users see on the surface, then walk through the four-layer architecture and engineering challenges beneath it.

## 2. Product: What Users See

Before going beneath the waterline, here is the user-facing product across web, mobile, and external AI clients:

| Surface | What It Does |
| :--- | :--- |
| **Digest** | Daily personalized feed of AI news, tech blogs, papers, and repos based on reader interests and history. Supports summaries, bookmarks, and sharing, while linking back to original sources out of respect for copyright. |
| **Learn** | Structured technical guides produced by a multi-agent pipeline: separate agents discover trending topics, research and draft the guide, and evaluate quality before publication. |
| **Events** | Curated calendar of AI meetups, conferences, and technical sessions in one place. |
| **Watchlist** | *(Actively being refined)* Custom tracker for following specific companies, products, or technical themes with targeted daily updates. |
| **Model Context Protocol (MCP)** | Standard interface letting external AI assistants read user-authorized content. Connects a user's own assistants or bots in one to three steps, turning their feed and curated knowledge into live context. |

![From left to right: Digest, Learn, and Events on mobile.](/images/building-nexusdigest-one-person-team/surfaces-row1.png)
*From left to right: Digest, Learn, and Events on mobile.*

![From left to right: Watchlist and MCP quick-connect setup.](/images/building-nexusdigest-one-person-team/surfaces-row2.png)
*From left to right: Watchlist and MCP quick-connect setup.*

## 3. Beneath the Waterline: The Four-Layer Architecture

Keeping an internet-facing multi-agent product fast, secure, cost-controlled, and maintainable by a one-person team means solving four connected challenges: serving live users reliably, running heavy background pipelines, securing and shipping cloud infrastructure, and keeping high-speed AI-assisted development safe. Below is the four-layer architecture that addresses those challenges together.

The overview diagram below maps how all four layers connect end to end, from live serving and offline pipelines inside the private VPC to AWS release operations and multi-coding-agent controls.

![NexusDigest Four-Layer Production Architecture Overview](/images/building-nexusdigest-one-person-team/section3-overview.png)

### Layer 1: Online Serving and AI Cost Control

Live requests arrive from web browsers, mobile apps, and external MCP clients. **Keeping this layer responsive under traffic spikes while blocking untrusted inputs and runaway LLM bills starts with one rule: keep heavy AI reasoning off the interactive request path.** Daily feed ranking uses traditional ML for predictable latency and bounded cost, while multi-agent Learn generation runs asynchronously offline.

Five components separate edge protection, interactive serving, and model access:

- **Public Edge & Load Balancer (Cloudflare + AWS ALB)**: Handles CDN caching, DDoS protection, and edge HTTPS termination at Cloudflare, then routes traffic through an AWS Application Load Balancer (ALB) into a private network (VPC).
- **Web & Core API (ECS on EC2)**: Serve the frontend and REST/MCP endpoints while enforcing payload limits, per-user JWT rate limits, `<untrusted>` tags (marking external text as data rather than instructions), and a public-only MCP access policy (restricting external MCP reads to published public content and user-authorized feed views, never exposing private internal data).
- **ML Ranking (ECS on EC2)**: Scores and personalizes daily feeds on the request path (awaited over async HTTP by the API) with bounded latency, while heavy multi-agent Learn writing stays off the request path.
- **Async Worker & Read-Optimized Feed Projection (ECS on EC2)**: Handle lightweight background tasks and maintain precomputed feed views so pages load quickly under load.
- **Centralized LLM Gateway (LiteLLM Proxy)**: Replaces scattered vendor SDK calls across ~50 files with one gateway that routes closed and open model tiers, keeps vendor keys out of app containers, and enforces daily spending caps.

![Layer 1: Online Serving and AI Cost Control](/images/building-nexusdigest-one-person-team/layer1-online-serving.png)

Centralizing all LLM calls behind one gateway did more than enforce daily spending caps. The unified visibility also caught real cost leaks that are easy to miss when SDK calls are scattered, such as unbounded hidden reasoning tokens and automatic image-generation retries multiplying spend.

### Layer 2: Offline Jobs, Data, and Shared Foundations

Heavy background work cannot block live traffic, and scheduled jobs need failure guards and cost checks to avoid silent drift. At the same time, shared data and tooling must stay modular so future products do not rebuild the same plumbing from scratch.

Five components separate background execution, durable storage, and shared foundations:

- **Background Workers (28 Scheduled AWS Fargate Jobs)**: Run daily news ingestion, catalog sync, ML feature prep, and deterministic health and billing audits (daily vendor key and budget checks plus Tuesday reconciliation against official vendor billing APIs) in on-demand containers.
- **Offline Multi-Agent Learn Pipeline (EFS Checkpoints & S3 Evidence Store)**: Persists per-run state (`state.json`) and trace logs (`trace.jsonl`) on EFS for clean resume and manual quality sampling, stores evidence materials and images in S3, and requires quality checks before publication. Because generation is currently low-frequency and admin-triggered, it runs as an async background task backed by EFS checkpoints rather than a scheduled Fargate cron, a pragmatic trade-off that can move to dedicated worker compute as volume grows.
- **Delivery, Concurrency & Staging Guards (EventBridge, 14-Day SQS DLQ & PostgreSQL Advisory Locks)**: EventBridge retries failed job triggers and retains undelivered events in a 14-day dead-letter queue (SQS DLQ). Inside containers, PostgreSQL advisory locks block overlapping runs and staging checks verify generated content before publishing it live.
- **Primary Database (Encrypted RDS PostgreSQL 16)**: Stores user accounts, digests, and guides with 7-day backups, deletion protection, and table-level Row-Level Security to isolate per-user data.
- **Shared Foundations (5-Min Catalog Replica & Private PyPI SDKs)**: Separates runtime data sharing from build-time code reuse by pulling an upstream public content catalog (stripped of private user preferences) into a local replica every 5 minutes, while packaging reusable research and agent utilities in a private PyPI registry for future apps.

![Layer 2: Offline Jobs, Data, and Shared Foundations](/images/building-nexusdigest-one-person-team/layer2-offline-data.png)

Keeping batch compute off the live path protects response times, while staging checks and weekly billing reconciliation catch quality or spend drift early. Together, the shared data layer and private SDKs form a modular foundation for future products instead of ad hoc scripts.

### Layer 3: Deployment, Security, and AWS Operations

Shipping weekly across web, mobile, and backend as one person risks downtime, environment drift, mobile apps crashing against an older backend, and noisy alerts. Moving off the March prototype (one server with 5 open ports) meant locking down access and automating safe releases.

Five practical controls keep deployments predictable and secure:

- **Private Network & Split Compute (AWS VPC, ECS on EC2 & Fargate)**: Replaces the single public server with a private network behind the edge load balancer, keeping application and database servers off the public internet. Always-on servers handle live traffic, while on-demand serverless containers run scheduled jobs.
- **Locked-Down Admin Access & Isolated App Keys (Tailscale, AWS Session Access & Private Release Repo)**: Removes public SSH completely so admin access requires a private mesh or AWS session login. After a security incident hit a legacy self-hosted Git server in September, I rebuilt the host cleanly and moved all iOS and Android store release credentials into a separate, owner-only repository so everyday builds never touch release secrets.
- **Predictable, Zero-Downtime Backend Deploys (Pinned Commit SHAs & Selective Releases)**: Locks each deploy to pinned commit SHAs and image versions, updates only the services that changed, and rolls out web and API updates with zero downtime (starting new containers before draining old ones).
- **Keeping Mobile Apps Synced with the Backend (Capacitor & Fastlane Store Gate)**: Builds web and mobile from the exact same code commit; whenever a release touches backend, infrastructure, migration, or scheduled lanes, a fail-fast gate verifies that the live backend revision is already deployed (an ancestor of the mobile commit) before native build, signing, and upload to TestFlight or Google Play.
- **Lightweight User-Flow Monitoring (6 CloudWatch Alarms & 15-Min Live Browser Check)**: Skips expensive enterprise monitoring suites in favor of 6 focused alarms and an automated browser check that logs in, reads, and writes on the live site every 15 minutes.

![Layer 3: Deployment, Security, and AWS Operations](/images/building-nexusdigest-one-person-team/layer3-deploy-security.png)

Together, these controls turn weekly releases into a repeatable pipeline while keeping store credentials isolated and live user flows continuously verified.

### Layer 4: Development and Multi-Coding-Agent Control

Turning to the development side, I run multiple coding agents (Claude Code, Codex, and Antigravity) together to cross-validate each other's work and switch to whichever model performs best. Without strict guardrails, that speed creates unreviewable diffs, lost context, regressions, and security risks. Four controls keep that velocity safe before code ever reaches production:

- **Plan-to-PR Traceability (Repo Docs + Self-Hosted Git)**: Links repository design plans, review reports, pull request diffs, and CI results in one permanent history.
- **Parallel Isolation & Playbooks (Isolated Git Worktrees + 50 Repo Skills)**: Keeps parallel agents in separate working directories so edits never collide, while 50 versioned repo skills (reusable markdown playbooks) encode shared rules and safety checks.
- **Sandboxed Automated Tests (Rootless Docker CI & Impact-Based Selection)**: Runs pull request checks inside network-isolated containers (`iptables` blocking cloud metadata and internal networks). Targeted backend unit tests and end-to-end browser specs run per change, widening to broader fallback suites when impact is uncertain and running a full audit when warranted.
- **Independent Cross-Agent Review (Separate Review Critics)**: Routes pull requests to separate review agents with fresh context to audit architecture, security, and edge cases before merge.

![Layer 4: Development and Multi-Coding-Agent Control](/images/building-nexusdigest-one-person-team/layer4-dev-control.png)

This loop delivers high-throughput multi-agent collaboration with full auditability and fail-closed checks, anchored by one firm rule. **No single agent grades its own homework.**

> **The Last Mile AI Still Can't Automate Away**
>
> Even with multi-agent automation, parts of production still require manual ownership. Setting up third-party authentication (Supabase), rotating vendor tokens, configuring Google Workspace mail, managing domains, and filing trademark paperwork cannot be handed off to a coding agent. Emerging voice-controlled desktop agents like OpenAI Skydive may soon help handle parts of this UI-driven operational work on a laptop, though human ownership and sign-off remain essential. Shipping a real product means owning both the automated stack and the operational last mile.

## 4. Reflections and What Comes Next

Building a working prototype or an isolated feature with vibe coding and coding agents is no longer the hard part. **Today's real software R&D challenge is sustaining reliability, security, cost control, and architectural clarity day by day as AI-driven changes compound over months.**

There is a clear reason for this gap. Today's AI models excel at building individual features because open-source repositories give them abundant examples of feature code. What public codebases rarely capture, however, is how a live production system evolves over months: private infrastructure, security boundaries, cost caps, cross-platform releases, and the day-to-day operational trade-offs that hold everything together.

Without strong training signal on that live operational reality, models cannot reliably manage a production system on their own. **That is why the human architect remains essential, bringing end-to-end engineering judgment and serving as the software engineering harness that keeps AI-built systems safe, reliable, and sustainable over time.**

This post is only an overview of what sits beneath the surface. I have plenty more lessons from building and operating this system, from AI-amplified failure modes to how engineering teams can adapt, that I look forward to sharing and discussing in future posts.

In the meantime, if you want a calmer, more structured way to stay current on AI, give **NexusDigest** a try on [Web](https://nexusdigest.ai), [iOS (App Store)](https://apps.apple.com/app/nexusdigest/id6760097991), or [Android (Google Play)](https://play.google.com/store/apps/details?id=com.aidigesthub.app). Share feedback directly in-app, connect on LinkedIn, or reach out on X (`@kevin_hf_zhao`).
