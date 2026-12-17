---
type: Guide
title: Reading the axes
description: How the axes are grouped, how to read one and what to do when a problem sits at the hard end.
---

See [index](index.md) for full list.

## The five groups

There is no single "correct" way to collate or break the space of all problems into. Therefore we've chosen to use Stuart Russell and Peter Norvig method as a practical start. They sum up any task an agent faces as PEAS: its performance measure, environment, actuators and sensors ([Task environment properties](../frameworks/1995-task-environment-properties.md)). An agent here is anything that senses and acts, whether a person, a firm or a program. The groups follow them, with actions and information in place of actuators and sensors for everyday readability. The sub-groups are our own.

- [Environment](index.md#environment). How does the system behave, whoever is looking at it?
  - [Randomness](index.md#randomness): what the spread of outcomes looks like.
  - [Change](index.md#change): how the system moves over time.
  - [Stimulus](index.md#stimulus): what a push does to the system, whether it comes from you or from outside.
  - [Reactivity](index.md#reactivity): whether the world notices your answer and reacts to it.
  - [Structure](index.md#structure): how the parts fit together, and so how hard a good answer is to find.
- [Information](index.md#information). What can you find out, and how fast?
  - [Uncertainty](index.md#uncertainty): what kind of doubt you face.
  - [Evidence](index.md#evidence): how you can learn what is going on, and whether you can tell you were right.
- [Actions](index.md#actions). What moves do you have?
  - [Options](index.md#options): what choices are on the table and how they link.
  - [Control](index.md#control): whether you hold the levers, whether you can undo a move and how long you have.
- [Performance](index.md#performance). What counts as good, and what do you stand to win or lose?
  - [Goal](index.md#goal): what a good answer looks like and who decides.
  - [Stakes](index.md#stakes): what you stand to win or lose, and how the gains and losses add up.
- [Agent](index.md#agent). What does the task ask of whoever solves it? The same problem sits at different points for different solvers, so this is where you check a solver fits the task.
  - [Know-how](index.md#know-how): where the skill and the facts live.
  - [Incentives](index.md#incentives): who has to answer for the call and who pays for a mistake.

## What's on an axis page

Every axis page has the same four parts.

- **The two ends.** We have tried to order these axes so that the "easy end" comes first (as it can be argued that a deterministic system is easier to deal with than a stochastic one), however these are obviously subjective. A few axes also name a middle when it is a case of its own e.g. [Self-righting vs tipping](self-righting-vs-tipping.md).
- **Actions.** What to do differently at each end. Each opens with a plain rule that holds for anyone, then a list of what that rule means in practice, whoever is solving the problem. Each item ends with a number, like [2], that points at its source under Citations.
- **Correlated with.** The other axes this one tends to move with, each with a tag in brackets.
- **Citations.** The frameworks the axis came from, then any outside papers or reports the actions cite.

Correlated means a problem near the hard end of one axis tends to sit near the hard end of the other. Most entries are correlated, and their tag says how we know. The rest are tagged with how they break that pattern.

| Tag | Meaning |
|---|---|
| **logic** | Correlated, because it follows from what the two axes mean |
| **study** | Correlated, and there is evidence or a worked case showing them together |
| **bundled** | Correlated, because a framework puts both under one label |
| **by definition** | Correlated, because one axis is partly built into the other. Tagging both may count the same thing twice |
| **opposite** | The hard end of one goes with the easy end of the other |
| **tension** | The two hard ends clash when they meet |
| **independent** | They look linked but aren't |

## Before you tag a problem

Three checks stop the same problem getting tagged two different ways.

1. **Say the scale and timescale.** Where a problem sits on most axes depends on how closely you look and over what time. One boiler breaking down is random, but a fleet of ten thousand breaks down at a steady rate.
2. **Split the task into its decisions.** The cardiology story in the [motivation](../BACKGROUND.md) is two problems in one task. Putting in a stent is a practised skill with fast, clear feedback. Deciding whether to is a slow, statistical call where your gut misleads you. Tag the whole task and you average them into a problem that doesn't exist.
3. **Ask whether it's one case or a policy.** In 1990 Donald Redelmeier and Amos Tversky gave doctors the same case in two forms ([Individual vs group decisions](../frameworks/1990-individual-vs-group-decisions.md)). Seen as one patient, a student with fatigue got an extra $20 blood test 30% of the time. Seen as one of a group just like them, the figure was 17%. A doctor who sees that kind of patient every week is setting a policy whether they mean to or not, and should judge the choice that way.

## What changes at the hard end

Near the easy ends a rehearsal tells you how you'll do for real. Robin Hogarth and his co-authors call a setting kind when the place you practise matches the place you play, and wicked when it doesn't ([Kind vs wicked learning environments](../frameworks/2001-kind-vs-wicked-learning-environments.md)). Towards the hard ends the two drift apart, so each step below trusts the rehearsal less. Whether a faithful rehearsal can be built at all is an axis of its own, [Rehearsable vs live only](rehearsable-vs-live-only.md). Step 1 is its easy end and step 3 its hard end.

The steps don't cover every axis. Some ask other things, like whose goal counts, which options exist or who pays for a miss. Their pages carry their own moves.

1. **Trust the rehearsal.** Practice, past cases or a trial run predict how you'll do for real. Let the solver act alone, check in lightly and plan the work like any routine job. This only holds where the task is regular and practice gave quick, clear feedback ([Conditions for intuitive expertise](../frameworks/2009-conditions-for-intuitive-expertise.md)).
2. **Add a checker.** Pair the solver with tests, rules or a second opinion. Let it act alone only where the check can confirm the result. Many answers that are hard to find are cheap to check ([NP problems](../frameworks/1971-np-problems.md)).
3. **Try it small and for real.** Stop treating the rehearsal as the gate. Run small live trials side by side and judge them by what happens downstream, not by how well they did in rehearsal. Shift towards what works while you keep testing ([Multi-armed bandit](../frameworks/1933-multi-armed-bandit.md)).
4. **Keep a way out.** Have someone who can take over, a stop button or a rule to freeze when cases stop looking like the ones you learnt on. Where a rare loss could wipe you out, cut your exposure rather than trust a better forecast ([Fourth quadrant](../frameworks/2008-fourth-quadrant.md)).

A real problem sits near the hard end of several axes at once, and their actions can pull against each other. A drifting world says relearn often and move fast, while a ruinous one says set hard limits and keep a fallback ready. **When actions clash, the step furthest down the list wins.**

Both stories in the [motivation](../BACKGROUND.md) show someone running the easy end playbook on a hard end problem. The reverse is a mistake too, just a cheaper one. Building live trials and stop buttons for a stable task you can check in seconds wastes months you could have spent getting it done.

## Telling look-alike axes apart

Three axes describe problems with no one right answer, and they used to blur together. They split on why there are many good answers, and each reason calls for a different move.

| Why there are many good answers | Axis | Can you blend two good answers? | What to do | Example |
|---|---|---|---|---|
| The goal has several parts that pull against each other | [Single objective vs trade-offs](single-objective-vs-trade-offs.md) | Yes, a blend sits on or near the trade-off | Lay out the trade-offs and let the owner set the weights | A car buyer weighing price against comfort |
| The good answers differ in kind | [Convergent vs divergent](convergent-vs-divergent.md) | No, halfway is worse than either | Commit to one, and sample rather than average | A best man writing his speech |
| The goal has several owners who rank the results differently | [Shared vs contested values](shared-vs-contested-values.md) | Only as a deal between them | Settle whose weights count, in the open | Two towns that each want the bridge |

The moves clash, so tagging the wrong one does harm. Blending is right for the car buyer and wrong for the best man. Letting the buyer pick works, but nobody has the standing to pick between the two towns. Each example sits at the hard end of its own axis and the easy end of the other two.

## Adding or renaming an axis

A new axis has to pass three tests, and a rename has to update every link to the page. [CONTRIBUTING.md](../CONTRIBUTING.md) sets out both, along with the naming rules.
