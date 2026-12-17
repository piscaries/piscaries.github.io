---
title: "What Matters More Than the Model: The Hidden Blind Spots That Hold Back Machine Learning Optimization, and How Coding Agents Help Get the System Right Faster"
date: 2026-11-20
description: "What really slows down production machine learning (ML), the blind spots teams usually miss, and which parts agents can speed up. Lessons from Klaviyo."
original: "https://klaviyo.tech/what-matters-more-than-the-model-the-hidden-blind-spots-that-hold-back-machine-learning-86b47381299b"
---

*What really slows down production machine learning (ML), the blind spots teams usually miss, and which parts agents can speed up. Lessons from Klaviyo.*

[Haifeng Zhao](https://www.linkedin.com/in/haifengzhao/), [Jason Ma](https://www.linkedin.com/in/jason-ma-5a4b2090/), [Richard Zhu](https://www.linkedin.com/in/huanbiao-richard-zhu/)

![Illustration of a production ML pipeline: data sources flow into storage, feature processing, model training at an engineer’s workstation, a model, and serving to devices, then an A/B test and a metrics dashboard, with a feedback loop back to the start. Amber warning icons mark hidden problems along the way, and people work with robot agents to inspect them.](/images/what-matters-more-than-the-model/7490b2c486.png)

## The bottleneck isn’t the model

Many people, ML engineers included, spend most of their ML time on feature engineering and modeling. But if a team works mainly on those two, its gains usually stop growing after a while. The first one or two improvements after launch usually land. After that, the business metric gets harder and harder to move.

What blocks long-term improvement is partly technical and partly organizational.

**On the technical side, Machine Learning systems fail differently from ordinary software.** In ordinary software, most bugs are loud: a test fails, a request errors out. In ML, many bugs are silent, and some of them push the offline metric *up*. The problem is the data, or the measurement, or a wrong assumption, or sometimes how the business problem was understood in the first place. These mistakes show up at four levels, and none of them gets fixed by a better model architecture or by adding features. If any one level is wrong, the gain never reaches the business, no matter how good the model is.

- **Metric definition: the metric doesn’t measure what it claims to.** The optimized number drifts away from what it is meant to capture and from what customers care about, and the harder the model pushes on it, the wider the gap gets.
- **Offline evaluation: offline results don’t predict online ones.** The offline data only shows what happened at the hours the old model picked, so it carries that model’s bias. Features can leak the outcome. The code can have bugs. The online and offline implementations drift apart over time. Any one of these pulls offline evaluation away from what happens online, and gains that look real offline often vanish after launch.
- **Online analysis: the statistics run, but the conclusion is wrong.** A wrong grouping, exclusion or significance rule still produces a clean-looking number. It’s just the answer to a different question.
- **Operation: failures go unnoticed.** The service stays up and the usual monitors stay green. Meanwhile the system is running on missing data, stale scores or whatever a skipped job left behind, and its output still looks normal.

**On the organizational side, two problems compound these technical issues.**

- **The work crosses teams, and nobody owns the gaps.** Data, metrics, modeling and online evaluation usually sit with different teams. People join and leave, and each team’s understanding of the definitions slowly drifts. A problem that spans teams rarely has a clear owner.
- **Engineering discipline is missing.** Software design principles and ML practices aren’t standardized. Metric logic gets copied into several scripts, and a job with no input still reports success. Training data includes information the model won’t have at prediction time, and A/B results get counted before outcomes are complete. The system gets harder to clean up each year, and coding agents without shared rules copy these patterns faster than anyone can review them.

Many ML system problems can be identified and fixed by coding agents, but there are still areas where people have to lead. Agents do well when the work has a known recipe and a metric to check against, as feature engineering and model architecture do, once that metric can be trusted. The blind spots above have neither: they depend on the specific optimization problem and the specific system, and no ready-made test flags them. Spotting them still takes people who know where to look. Once people turn that search into narrow, stage-by-stage checklists, agents can run the checks across the whole system.

We would like to share our work on PESTO (Personalized Send Time Optimization), Klaviyo’s model for choosing the best hour to send each recipient an email. (In this post, customers are the brands that use Klaviyo, and recipients are the people who get their emails.) We start with a few blind spots we found in PESTO, then show how agents make a full review of an ML system practical, and end with the ground rules we use when agents fix and improve ML systems.

## A few blind spots we found in PESTO

Here is one concrete example from PESTO for each of the four levels.

## Metric definition: the facts a metric assumes may not match reality

Our model assumes an open means a person looked at the email, so it relies on the upstream machine-open flag to remove the opens that don’t. That flag is hard to get right. Apple’s Mail Privacy Protection downloads emails in the background, tracking pixel included, without the person opening them. Gmail’s image proxy caches images, which hides the device and repeat opens. A machine open and a human open can look almost the same in the data, so no flag catches all of them.

So we moved the model’s focus to clicks, both as a training label and as the main metric for offline model selection, and kept opens and conversions as guardrails, since a sharp drop in either still signals harm.

## Offline evaluation: the model saw the answer early

Everyone in ML knows to keep training and evaluation data apart so information doesn’t leak. Feature engineering can leak too, though, and email is an easy place for it to happen. Because of time zones and delivery gaps, the same email can reach different people hours apart. Handle the details carelessly and the leak is very hard to see.

In our dataset, all recipients of a campaign shared one feature cutoff: the campaign’s last delivery time. So for early recipients, their own reaction to the email leaked into their features, which serving never has when it scores. Replay, our offline estimate of a new model’s lift, showed a 10%–20% click lift. Online, the lift was under 5%.

After we moved each recipient’s feature cutoff to their own scoring time, with a regression test to guard it, replay lift became much more consistent with online results. The shared cutoff was a sensible habit from the early days, and a detail this small was easy to keep through later cleanups.

## Online analysis: one test, two numbers

The internal product analysis reported that a test lifted clicks by +1%. The ML team’s A/B readout reported +3.5%. Two numbers for one test undermine trust in both, and nobody can tell from them whether the new model works. Both were computed as designed, but only one kept the randomization.

The root cause was grouping. The A/B readout compared people by the group they were assigned to. The product analysis grouped them by the model that actually served them, so whenever the new model had no prediction and the send fell back to a predefined hour, that person was counted in the default-hour group instead of the new model’s. Those recipients had no history, and many were new subscribers, who can be more active, so moving them pulled the measured lift down. Which recipients fall back isn’t random, so this grouping no longer compares like with like.

The fix: use intention-to-treat analysis based on assigned groups as the primary experiment readout, computed from a shared outcomes table, so teams make decisions using the same metric and definition.

## Operation: the system ran fine, but the scores were stale

When a scoring job got no input, it still reported success and the old scores stayed live. Sends went out as usual, so some recipients kept getting sends based on scores that were months old, with no error anywhere. Ingestion, scoring, storage and serving each had an owner, but nobody owned investigating the chain as a whole. We only found it by tracing each send back to the scoring run behind its score.

The fix: scores now carry their age and stop being used once they expire, and a job with missing input fails outright and notifies its owner. We also listed every way the pipeline can fail, with its alert and owner, and filled the gaps.

## What they have in common

None of these four problems was one person’s mistake, and most sat at handoffs between teams or stages. They led us to two lessons:

- Troubleshoot end to end. Look past the model at how the data is produced, how labels are defined and how reports are computed, and knock out assumptions one at a time.
- Keep one source of truth across teams, and give every problem a clear owner.

## Agents make a full review of an ML system practical

The four issues above are only examples. A production ML system likely has many more like them. In the past, it was hard for ML teams to review a whole system end to end to find them: most ML issues don’t crash anything, so only experienced people can spot them, and those people rarely have time to dig through code, data, docs and tickets across several repositories.

Coding agents helped us make this review more practical. With experienced engineers defining the scope and review criteria, agents could examine code, documentation, and pipeline behavior across the system, while people validated the findings and made the final decisions. With agents, we split PESTO into 12 stages, reviewed each one, and found more than 130 issues. These ranged from correctness risks to smaller maintainability and engineering quality improvements.

**Here’s how we ran it:**

1.  **Set the bar first:** check each stage for correct logic, proven on a small example, and for how easy it will be to change later.
2.  **Break each stage into narrow tasks:** hand each task to a subagent, a separate agent that does one job, and give each stage a checklist the review must pass.
3.  **Give every task the same rules:** cite a file and line for every claim, flag anything uncertain, change no code, and ask before querying data.
4.  **Sweep first, then go deep:** run a quick read-only pass over all 12 stages, then review each stage in depth, mostly in parallel.
5.  **Leave decisions to people:** have agents write up the options and evidence, and let people make the calls and review every issue.

The figure below shows the 12 stages and the key checks for each.

![Cards showing the 12 stages of an end-to-end ML review and key checks for each: goal and metrics, tracking data and labels, features, training, offline evaluation, replay, scoring and decision policy, deployment, A/B readout, retraining and refresh, monitoring and alerts, and impact reporting, plus checks across all stages: a named owner per stage and no unchecked manual steps. The full list of checks follows in the text.](/images/what-matters-more-than-the-model/92173cfa57.png)

Terms used in the figure: *replay* uses logged sends and the probability of each chosen send time to estimate the lift a model would have produced. We are adding randomized sends to make these estimates more reliable. A *gate* is a check a model or change must pass before it moves on. A label or outcome is *mature* once its measurement window has closed. A *fallback* is a decision made by a default rule because the model had no answer. *Shadow* means running a new model on live traffic without acting on its output, before ramping up its share. *Power* is the chance a test detects a real effect of the expected size.

## Ground rules for using agents to fix and improve ML systems

Many of the 130+ issues would be nice to fix, but they aren’t urgent. We narrowed them down to a dozen or so that had to be fixed: issues that made data wrong, made reported numbers disagree, or were high-risk manual steps. Most of the rest were craftsmanship issues, worth cleaning up but not urgent.

With that list in hand, the next step was having agents fix them. If every engineer runs their own agent setup, the same thing gets done several ways and becomes new tech debt, so the team first agrees on how people use agents and how far agents can go on their own.

**Principles**

1.  **One shared agent setup for the whole team:** agent instructions, automated hooks and permissions live in the repository and get reviewed like code.
2.  **Guidelines where exceptions are fine, enforced checks where they aren’t:** anything that must happen every time is enforced by hooks and CI.
3.  **Hand agents the bulk work a machine can verify:** agents do the work, CI judges it, and people handle only the exceptions.
4.  **For exploratory work, people set the direction and the budget:** agents run the experiment loop within those bounds.
5.  **Keep evaluation out of the agent’s reach:** gates and held-out test sets live in infrastructure the agent can’t change, and the final held-out set is used once, after the candidate is frozen. Every “win” it reports stays a candidate until a gate confirms it.
6.  **Every change gets an independent check:** a reviewer that had no part in the work goes over it before it merges.
7.  **People make the calls that have no right answer, change a definition, or can’t be undone:** agents prepare the options and the evidence.

**Engineering discipline for ML systems.** The principles above are about how to work with agents. Separately, ML systems need engineering discipline of their own, and people and agents both have to follow it. In our review, roughly 80% of the issues were related to gaps in the seven engineering practices below. Strengthening these practices could help prevent similar issues in the future. The rest came down to ML, statistics or product judgment.

1.  **One definition, in one place (single source of truth):** metrics, labels and exclusion lists each live in exactly one place.
2.  **Fail explicitly (fail fast):** missing pipeline input fails the job instead of quietly falling back to a default. At serving time, a missing prediction gets an explicit, logged fallback.
3.  **Record what actually happened (observability):** log the actual decision, the probability, the scoring version and the fallback reason.
4.  **Checks have to be able to block a release (enforceable gates):** gates are written as code, so a failed check stops the release.
5.  **Process as code:** config, launch, rollback and alerts don’t depend on manual steps.
6.  **Extend by config, not by copying (open-closed principle):** adding a new channel or model type takes a config change or a new module, not a copied pipeline.
7.  **Data has a contract (design by contract):** schema, version and point in time all have to be right; a feature that isn’t available at scoring time can’t be used in training either.

![Diagram: ground rules for fixing ML systems with agents. Who does what: agents do verifiable bulk work, people steer exploratory work, people decide hard calls. Four safeguards: shared agent setup, enforced checks, evaluation out of the agent’s reach, independent review. Seven practices for people and agents: single source of truth, fail fast, observability, enforceable gates, process as code, extend by config, data contracts. About 80% of the 130+ issues were avoidable with them.](/images/what-matters-more-than-the-model/e552a8d848.png)

## Summary

Models and features still matter. But how far an ML system can go is often decided by the blind spots outside them. Look for issues end to end, across metric definition, offline evaluation, online analysis and operation. Then fix the ones that matter, with people and agents working together under shared principles and engineering discipline. What you get is a more reliable, more stable system: offline and online results agree more closely, and we expect each model iteration to take less time.
