---
layout: single
title: "Giving an AI Agent Tools Is Not Enough"
date: 2026-11-28
permalink: /blog/thinkcompute/
excerpt: >-
  The same tool-allocation policy can help one foundation-model agent and hurt another. A look at what runtime traces reveal about the gap between tool access, execution, and verified reasoning.
author_profile: false
comments: false
subtitle: "What ThinkCompute reveals about tool allocation and verified reasoning"
---

<p class="hero-subtitle">What ThinkCompute reveals about tool allocation and verified reasoning</p>
<p class="page__meta"><a href="{{ '/' | relative_url }}">Aleksandar Slavov</a> · Baba Tonka High School of Mathematics and Informatics</p>
<p class="page__date"><strong>Published:</strong> November 28, 2026</p>

## TL;DR

Giving a language model access to a calculator, a Python interpreter, or a symbolic solver seems like a straightforward way to improve its reasoning. In practice, the outcome depends on what the model does with those resources.

In [ThinkCompute](https://openreview.net/pdf?id=t3T62ahnSr), my work accepted to the Interpreting Agent Behavior workshop at NeurIPS 2026, I study this problem using formal mathematics. Three foundation-model configurations are evaluated under different tool-allocation policies, with every submitted proof independently checked by Lean.

The main result is that integrating deterministic computation into the reasoning trajectory reduces verified solving by 25 percentage points for Spark, changes it by only 3.1 points for Luna, and increases it by 25 points for Sol. All three execute the tools successfully in nearly every run under the integrated policy. Their subsequent behavior, however, is quite different.

**Spark:** 43.8% → 18.8% verified solving (−25 pp)

**Luna:** 34.4% → 37.5% verified solving (+3.1 pp)

**Sol:** 37.5% → 62.5% verified solving (+25 pp)

![Verified solve counts for three model configurations under the optional and integrated allocation policies.](/images/blog/thinkcompute/policy-effects.svg)

*Figure 1. Verified outcomes under the primary paired comparison. Each configuration is evaluated on 32 matched theorems under both policies. The contrast changes the complete allocation policy, not only the information returned by a tool.*

## What happens between a question and an answer?

Imagine asking two agents to prove the same theorem. Both have access to Python, an SMT solver, and Lean. Both eventually return a correct proof.

The first agent might reason about the theorem, write a candidate proof, receive an error from Lean, and fix it without ever executing Python. The second might compute several examples, identify a useful invariant, and use that invariant to construct a proof. A third agent could run exactly the same computation but ignore the result and continue with its original approach.

A benchmark that records only whether the final proof succeeds cannot distinguish the first two trajectories. A tool-use benchmark that records only successful execution cannot distinguish the second from the third.

These are hypothetical examples, but they illustrate the measurement problem that motivated ThinkCompute. I wanted to study tool allocation as an observable behavior rather than infer it from the resources an agent is given or from the quality of its final answer.

## ThinkCompute: instrumenting the reasoning process

Formal mathematics is a useful environment for this question. The goal can be specified precisely, and the final outcome can be checked without asking another language model whether the reasoning looks convincing.

ThinkCompute mediates the agent's interaction with its environment through a broker. At each round, the agent can produce one of four types of action:

| Action | Role |
|---|---|
| `THINK` | Neural deliberation and updates to the reasoning state |
| `PYTHON` | Numerical or symbolic computation using Python/SymPy |
| `SMT` | Constraint solving using Z3 |
| `LEAN` | Submission of a candidate formal proof |

The broker validates requests, applies the allocation policy, executes permitted computations in a restricted environment, and records the result. Lean diagnostics are returned during proof repair. Terminal verification checks the original theorem against a pinned Mathlib environment, rejecting altered statements, placeholders, and disallowed shortcuts.

For each problem, I can therefore study the sequence of externally observable actions alongside the verified result. I distinguish four nested events: tool availability, a request to use a tool, successful execution, and observable incorporation of its output into a later action.

Terminal correctness is measured separately. A theorem can be proved without using any deterministic tool at all, so verification is not simply the final stage of a tool-use funnel.

There is also an important distinction between incorporation and internal reasoning. A trace can provide evidence that an earlier result appears in a later state update or proof action. It cannot directly establish what the model represented internally or whether that information caused the proof to succeed.

## Experiment 1: Do agents use the tools they are given?

The first question is whether different model configurations behave similarly when the tools are available but optional.

**Setup.** Spark, Luna, and Sol are evaluated on 32 matched theorem identities. The primary resource setting allows eight neural invocations, an assigned deterministic-compute budget of ten seconds, and six intermediate Lean attempts. The optional policies differ in their action and repair constraints.

| Configuration | Free allocation (A1) | Structured optional allocation (A2) |
|---|---:|---:|
| Spark | 1/32 | 1/32 |
| Luna | 5/32 | 4/32 |
| Sol | 15/32 | 15/32 |

*Table 1. Number of runs containing at least one successful deterministic tool execution. Lean is not counted as a deterministic computation in this statistic.*

Under free allocation, Sol executes Python/SymPy or Z3 in nearly half the runs. Spark does so in only one. Requiring an initial deliberation step and introducing a structured repair rule does not remove this ordering.

One possible interpretation is that the configurations differ in how they recognize opportunities for useful external computation. That is a hypothesis, not a conclusion established by these counts. What the experiment does establish is that exposing the same resources does not produce the same realized allocation behavior.

## Experiment 2: What if computation is integrated into the policy?

Next, I compare structured optional allocation (A2) with an integrated allocation policy (A4). Under A2, a model begins with a `THINK` action and may choose whether to use deterministic computation. Under A4, the initial neural invocation includes mathematical analysis and a deterministic experiment. Subsequent repair follows the A2 structure.

The intervention makes successful execution almost universal: 30/32 runs for Spark, 32/32 for Luna, and 31/32 for Sol. If tool execution alone were a useful proxy for improved reasoning, one might expect their verified outcomes to move in the same direction.

They do not.

| Configuration | A2 verified | A4 verified | Change | Paired McNemar p |
|---|---:|---:|---:|---:|
| Spark | 14/32 | 6/32 | −25.0 pp | 0.0386 |
| Luna | 11/32 | 12/32 | +3.1 pp | 1.0000 |
| Sol | 12/32 | 20/32 | +25.0 pp | 0.0386 |

*Table 2. Primary matched comparison; p-values are two-sided exact McNemar tests as reported in the paper.*

For a model configuration m, define the policy effect as Δ(m) = R(m, A4) − R(m, A2), where R is the proportion of independently verified solutions. The difference between the Sol and Spark policy effects is **50 percentage points**. The reported problem-level paired-bootstrap 95% confidence interval for this interaction is [28.1, 71.9] percentage points, with a sign-flip permutation p-value below 0.0001.

The distinction matters for evaluation. An average across the three configurations would suggest only a small overall effect, while concealing opposite responses of substantial magnitude. The interaction is more informative than that average.

There is a caveat: A4 changes several aspects of the trajectory simultaneously, including the initial action, information timing, and opportunity costs. These results identify a policy effect. They do not establish that deterministic information itself makes Spark worse or Sol better.

The size of the interaction also depends on the reference. Comparing A4 with free allocation (A1) gives a Sol-versus-Spark interaction of 9/32, or 28.1 percentage points. Comparing with the no-deterministic-computation policy (A0) gives 11/32, or 34.4 points. The direction is preserved, but 50 points is specifically the A4-versus-A2 result.

## Experiment 3: What do agents do after a successful tool call?

The most interesting part of the trace begins after the tool has returned its result.

Under A4, Spark goes back to `THINK` in 22 of its 30 executing runs, whereas Sol immediately attempts a Lean proof in 26 of its 31 executing runs. Luna falls between these two configurations.

| Configuration | Successful execution | Next action: LEAN | Next action: THINK | Observable uptake |
|---|---:|---:|---:|---:|
| Spark | 30/32 | 8/30 | 22/30 | 18/30 |
| Luna | 32/32 | 19/32 | 13/32 | 24/32 |
| Sol | 31/32 | 26/31 | 5/31 | 29/31 |

*Table 3. First post-tool action and reported operational uptake under A4. The last three columns use tool-executing runs as their denominators.*

These transition patterns are not themselves a measure of reasoning quality. Deliberating again might be the correct response to an unexpected tool result. Similarly, immediately submitting a proof does not demonstrate that the returned information contributed to the proof.

To separate these cases more carefully, ThinkCompute records operational uptake: evidence that content from an earlier tool result propagates into a later observable state or action. Even here, the annotation should be interpreted as a description of the trace, not a causal explanation of the model's internal computation.

The key observation is that near-universal successful execution leaves substantial behavioral differences intact. An evaluation that ends at the successful tool call loses precisely the part of the trajectory where those differences become visible.

## Where I think this becomes useful

The immediate engineering question is how to allocate external computation at inference time. Many agent systems expose a collection of tools and leave the allocation decision to the language model. Others enforce a predefined workflow.

Neither strategy is guaranteed to work equally well across configurations. A promising direction is to learn a policy that chooses when to deliberate, when to compute, and when to attempt verification, conditioned on the current state and the remaining resources. That policy should be evaluated on independently verified outcomes, rather than optimized to maximize tool-call frequency.

There is a more fundamental research question here, too. How much of the observed benefit comes from the information a tool returns, and how much comes from restructuring the reasoning trajectory? A useful next experiment would hold the action schedule fixed while varying whether the returned information is correct, withheld, or replaced by an appropriately controlled alternative. This would help separate informational effects from changes in the workflow.

ThinkCompute does not yet answer these questions. The experiments involve a modest set of formal mathematics problems and three configurations from one model ecosystem. The trace annotations do not establish internal causation, and the resource accounting does not measure hardware utilization, energy, or serving costs. I see the framework as a way to make these questions experimentally tractable, rather than as evidence for a universally optimal tool policy.

## Conclusion

The ability to execute a tool and the ability to reason effectively with its output are different properties of an agent. The latter is harder to measure, but it is also closer to what we care about when designing systems that solve difficult problems reliably.

I think the most useful agent benchmarks will increasingly need to evaluate both the answer and the trajectory that produced it. Formal verification gives us a clean terminal signal; the runtime trace gives us an opportunity to study what happened along the way.

## Paper

Aleksandar Lyubomirov Slavov. *Availability Is Not Utilization: Trace-Based Evaluation of Tool Allocation in Foundation-Model Agents.* NeurIPS 2026 Workshop on Interpreting Agent Behavior (IAB).

[Paper](https://openreview.net/pdf?id=t3T62ahnSr) | [Workshop](https://iab-agents.github.io/accepted-papers/)
