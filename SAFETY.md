---
type: Overview
title: Safety
description: Why we can't see the whole of what an AI model can do, why testing every skill in every industry won't fix it, and how mapping benchmarks onto the shape of a problem could show where we aren't testing.
---
# Safety

## AI safety

One of the biggest issues with AI is that we don't know its capability space. We can sample what it can do, but seeing the whole space of what it could do is extremely hard. That's bad for opportunity cost, but devastating for safety.

In November 2022 Jack Clark, a co-founder of Anthropic, [pointed out](https://jack-clark.net/2022/11/28/import-ai-310-alphazero-learned-chess-like-humans-learn-chess-capability-emergence-in-language-models-demoscene-ai/) that we only know a model has picked up a new skill because someone built a test for it. "What about all the capabilities we don't know about because we haven't thought to test for them?" In January 2025 he [wrote up](https://importai.substack.com/p/import-ai-397-deepseek-means-ai-proliferation) one of them. A general language model, with no biology training, could improve protein sequences. Peter Barnett and Lisa Thiergart at MIRI [put it more sharply](https://arxiv.org/abs/2412.08653): "Evaluations cannot establish upper bounds on AI system capabilities, because they do not provide strong evidence about the lack of capabilities." A failed test only tells you the model didn't do it this time.

Think of AI and biology. To know how someone could use AI to cause harm, you'd need to cover a huge range of skills. Some are narrow, like designing a protein. Others are open ended, like an AI that speeds up its own research, which is called recursive self-improvement (RSI). The 2025 [risk index](https://www.rand.org/pubs/external_publications/EP71093.html) of AI biological tools from RAND Europe and the Centre for Long-Term Resilience says these tools "may enable beneficial applications or misuse which are difficult to anticipate". The 2025 [International AI Safety Report](https://internationalaisafetyreport.org/publication/international-ai-safety-report-2025) says protein design is "particularly difficult" to assess, because each design has to be built and tested. In December 2025 Jassi Pannu [told a House committee](https://www.congress.gov/119/meeting/house/118773/witnesses/HHRG-119-IF02-Wstate-PannuJ-20251217.pdf) that language models get tested for bioweapon uplift, but "autonomous science systems and biological AI models have not received the same treatment."

The obvious fix is to test every capability in every industry. That's insane. Each industry has thousands of tasks, and the grid of industry by skill grows far faster than anyone can sample it. Worse, most of that grid is context. Capability tends to leap at a skill, not at an industry. The protein result is a good example. The model was never taught biology. It already knew how to search for a better answer when each guess gets a score straight back, and that skill carried over. A skill, in our terms, is a shape of problem: here a [verifiable](axes/verifiable-vs-unverifiable.md) one with [immediate feedback](axes/immediate-vs-delayed-feedback.md).

So we think the work comes in three steps.

1. **Map the landscape.** The [axes](axes/index.md) are a first go at coordinates for the shape of a problem, whatever industry it comes from.
2. **Map the data we have onto it.** Tag existing benchmarks and evals on the same axes, so each one lands as a point on the map. Dense regions are well tested. Empty ones are where we are blind. The [METR proof of concept](experiments/metr/README.md) is a scratch first try at this.
3. **Build proxies of unsafe behaviour.** When a dangerous task sits in an empty region, or can't be tested safely, find a harmless task from another industry with the same shape and test that. How a model does on it is a proxy for the dangerous one, and the same proxy covers every industry that shares the shape.

Concretely mapping capabilities across domains will help create density, and show clearly where we're missing coverage.
