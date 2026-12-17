---
type: Overview
title: The Shape of a Problem
description: A shared vocabulary for the shape of a problem, built from a century of frameworks, so people and AI models can tell what kind of expert a task needs.
---
<div align="center">

# The Shape of a Problem

**A shared vocabulary for the shape of problems, so people and AI models
can tell what kind of expert a task needs.**

[![Open Knowledge Format](https://img.shields.io/badge/format-OKF-lightgrey?style=flat-square)](https://okf.md) [![Axes](https://img.shields.io/badge/axes-50-blue?style=flat-square)](axes/index.md) [![Frameworks](https://img.shields.io/badge/frameworks-104-blue?style=flat-square)](frameworks/index.md) [![Licence](https://img.shields.io/badge/licence-CC%20BY%204.0-lightgrey?style=flat-square)](LICENCE)

</div>

<br>

## The goal of this repo

The space of AI capability is enormous and fast moving. We try to map that capability by sampling it with benchmarks, but it's well known that benchmarks are a biased sample. There are a few efforts, like [CRUX](https://cruxevals.com), that test long, real-world tasks that benchmarks can't grade. However we don't yet have a good map of the space of possible samples, let alone how clustered our current samples are.

This is an extremely real [safety issue](SAFETY.md). Take AI and biology. There are narrow capabilities like protein design, tacit ones like knowing how to run a wet lab, and broader skills like experimental taste and analysis. To guard against misuse we need to target our resources, so knowing what AI can do in terms of specific skills, and forecasting it, is vital.

We need to do a form of principal component analysis on all capabilities. This gives us a coordinate system to plot all benchmark data against. Then we can map capability trends by axis across industries more objectively, giving safety teams in, say, biology more data to work with.

The same gap, with no shared map of problem types, has been known in [human expertise](BACKGROUND.md) for decades. But previous attempts to fill it have been [piecemeal](BACKGROUND.md#attempts-to-make-sense-of-this), with frameworks such as Cynefin. Each [framework](frameworks/index.md) tends to bundle several distinct axes together, and covers only a small fraction of all the axes.

This repo is an attempt to create a unified coordinate system from those axes, so that we can start benchmarking appropriately.

## An example

In 2026 Anthropic's [automated safety researchers](https://arxiv.org/abs/2608.28945) beat human researchers at training out failures like deception and sycophancy, because each failure had a benchmark to score against. The UK AI Security Institute had [already warned](https://arxiv.org/abs/2605.06390) that this only works on "crisp" tasks, where success is [verifiable](axes/verifiable-vs-unverifiable.md), and that most safety work isn't like that. Anthropic's paper agrees, "Without benchmarks, AARs have nothing to hill-climb against", and its title went from "reliably mitigate alignment failures" to "mitigate well-characterized alignment failures". This is likely true for more axes than just verifiability.

## Rollout and oversight

A [2015 study](BACKGROUND.md#problem-blindness) found that cardiologists fall into the same trap. There are several problem types within a single task, yet they tackle them all with the same techniques. This is a system design failure. As we roll out AI, we need to break tasks down properly, to set AI up for success and avoid potentially life-altering downsides.

Treating a heart attack is two problems in one task.

| Axis | Putting in the stent | Deciding whether to |
|---|---|---|
| [Immediate vs delayed feedback](axes/immediate-vs-delayed-feedback.md) | **Immediate.** You see the artery open on the screen | **Delayed.** Whether it helped shows up only in death rates across many patients |
| [Verifiable vs unverifiable](axes/verifiable-vs-unverifiable.md) | **Verifiable.** The scan shows whether blood flows | **Unverifiable.** You can't check whether this patient would have lived without it |
| [Explicit vs tacit know-how](axes/explicit-vs-tacit-know-how.md) | **Tacit.** The skill lives in trained hands | **Explicit.** Trial data and risk scores can be written down |

Splitting tasks this way also gives us a concrete way to see where we need stronger oversight.

## Why the vocabulary needs pinning down

Frameworks are slippy it's easy for their meaning to drift. This is particularly true when theres many axes bundled into a single concept. When a problem is defined by a bunch of "OR" things it _could_ be invites people to add to that definition over time. Because those observations and axis need a home, so it's natural people add them to concepts which _feel_ the same.

| Term | First meant | Later stretched to | Axes it feeds |
|---|---|---|---|
| Wicked | Rittel and Webber, 1973: a [planning problem](frameworks/1973-tame-vs-wicked-problems.md) where people can't agree what the problem is | Hogarth, 2001: a [learning environment](frameworks/2001-kind-vs-wicked-learning-environments.md) where feedback is missing or misleading | [Shared vs contested values](axes/shared-vs-contested-values.md) for the first, [Immediate vs delayed feedback](axes/immediate-vs-delayed-feedback.md) for the second |
| Black swan | Taleb, 2007: an [event](frameworks/2007-mediocristan-vs-extremistan.md) from a fat-tailed world that past data gives no hint of | Popular writing: any nasty surprise, even a widely predicted one. Taleb called Covid a white swan | [Thin vs fat tails](axes/thin-vs-fat-tails.md) and [Risk vs Knightian uncertainty](axes/risk-vs-knightian-uncertainty.md) |
| Goodhart's law | Goodhart, 1975: a [pattern in the data](frameworks/1975-goodharts-law.md) that collapses once policy leans on it | Strathern, 1997: people game any target you set them | [Inert vs reflexive](axes/inert-vs-reflexive.md) for the first, [Direct vs proxy measure](axes/direct-vs-proxy-measure.md) for the second |
| Infinite game | Carse, 1986: a [game](frameworks/1986-finite-and-infinite-games.md) played to keep play going, not to win | Sinek, 2019: thinking long term in business | [Curable vs chronic](axes/curable-vs-chronic.md) |

## The five groups

We've grouped the axis for sanity using Russell and Norvig's [task environment properties](frameworks/1995-task-environment-properties.md). These aren't strict boundaries but their categories is a really great start.

| Group | The question it asks | Sets |
|---|---|---|
| Environment | How does the system behave, whoever is looking at it? | [Randomness](axes/index.md#randomness), [Change](axes/index.md#change), [Stimulus](axes/index.md#stimulus), [Reactivity](axes/index.md#reactivity), [Structure](axes/index.md#structure) |
| Information | What can you find out, and how fast? | [Uncertainty](axes/index.md#uncertainty), [Evidence](axes/index.md#evidence) |
| Actions | What moves do you have? | [Options](axes/index.md#options), [Control](axes/index.md#control) |
| Performance | What counts as good, and what do you stand to win or lose? | [Goal](axes/index.md#goal), [Stakes](axes/index.md#stakes) |
| Agent | What does the task ask of whoever solves it? | [Know-how](axes/index.md#know-how), [Incentives](axes/index.md#incentives) |

## How to reference axes

Link to the axis page, like [`axes/thin-vs-fat-tails.md`](axes/thin-vs-fat-tails.md). Names still change as we find better words, and a renamed page moves to its new path.

To tag a task, write the end labels in lower case with hyphens. No two ends share a label, so `fat-tails` can only mean one end of one axis. Here is the heart attack from [above](#rollout-and-oversight).

```text
Putting in the stent    immediate-feedback, verifiable, tacit-know-how
Deciding whether to     delayed-feedback, unverifiable, explicit-know-how
```

## What's in the repo

```text
README.md                    this page
SAFETY.md                    why the project exists: we can't see all an AI model can do, and how the axes could help
BACKGROUND.md                where the project came from, and what we mean by "problem blindness"
CONTRIBUTING.md              how to add, name and rename pages
index.md                     the Open Knowledge Format index of the whole project
log.md                       big changes, newest first
LICENCE                      CC BY 4.0, the terms for reusing these pages
axes/
├── README.md                how to read an axis page, what the tags mean and how to tag a task
├── index.md                 every axis by group, with both ends in one line
└── thin-vs-fat-tails.md     one file per axis, 50 in all
frameworks/
├── README.md                what the frameworks share and what's on a framework page
├── index.md                 every framework by date, oldest first
└── 1921-risk-vs-uncertainty.md   one file per framework, 104 in all
grid/
├── README.md                three grids that test the axis groups, and why three more were ditched
├── index.md                 the three kept grids
├── placements.csv           the cell each grid gave each axis
└── second-party.md          one file per grid, 3 in all
experiments/
└── metr/                    a scratch proof of concept on METR's public tasks, not yet reviewed
```

## Contributing

This will never be finished. If you spot a missing framework, a wrong link or a better example, please open a pull request. [CONTRIBUTING.md](CONTRIBUTING.md) covers adding an axis or framework, the tests a new axis must pass, naming, how to write and cite actions, which pages to update together and how to rename a page without breaking links.

## Future projects

In 2025 [METR](https://arxiv.org/abs/2503.14499) scored its tasks on 16 "messiness" factors, like whether the agent could check its own answer. In their words, "an increase in task messiness by 1 point reduces mean success rates by roughly 8.1%". That is a fantastic start at using traits like these axes to quantify performance.

We'd like to run the same kind of test with these axes. So far we pulled together a [scratch proof of concept](experiments/metr/README.md). However, note this was built by Claude and it has not been reviewed by a human in depth yet. So please don't put much trust in its results or its design. This is still at the idea stage, and a fuller, properly reviewed study is planned very soon.

By pinning these axes down, we can also create a structured catalog for automated pre-mortems. Right now building a good checks or processes comes from learning or tacit knowledge. More structure helps AI and humans predict unintended consequences, which improves the safety of deploys and our checks. [Targeted oversight](SAFETY.md#targeted-oversight) says more.

## Licence

The writing in this repo is under [CC BY 4.0](LICENCE). You can copy, adapt and build on it for any purpose, including commercial work and training models, as long as you credit [The Shape of a Problem by Tim Davey](https://github.com/timjdavey/problem-shape). You don't need to credit anyone just to tag a task with the end labels. Quotes and the works we link to keep their owners' terms.
