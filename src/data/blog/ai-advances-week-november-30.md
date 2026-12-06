---
author: Diego Alducin, Ph.D.
pubDatetime: 2026-12-05T04:00:33Z
title: "AI advances the week of November 30, 2026"
slug: ai-advances-week-november-30
featured: false
draft: true
tags:
  - ai-news
  - ai-safety
  - agents
  - weekly-recap
description: "My talking points for this week's AI news: Amodei on pacing the frontier, honeytokens for agents, CellGemma, agent memory and encrypted LLMs."
---

Source: TLDR AI issues from 2026-11-30 to 2026-12-04. Talking points only, not a word-for-word script. Model releases are not in this video. They go in other videos.

**Recording order:** the top 3 first, with the highlight as the first item. Then the two quick items.

**Time target:** top 3 about 1 minute each, so each one can become a Short. Quick items about 30 seconds each.

---

# Top 3 (about 1 minute each, one Short each)

## Top 1 (highlight): Dario Amodei, "We Must Pace the Frontier, Part 2" (governance)

[https://darioamodei.com/post/we-must-pace-the-frontier-part-2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)

Counterpoint: [AI Futures on safety-case pacing](https://blog.aifutures.org/p/safety-case-based-pacing-is-not-the)

**Short hook:** "An AI company delayed its own next model. On purpose."

- The news: Anthropic delayed the pretraining of its next model by a minimum of six weeks, from November to January. The reasons are better security for the model weights and better alignment. Amodei says no incident caused it.
- He says a stop or pause of AI is not possible and not good. His position is to slow down sufficiently to do it safely.
- Five proposed principles for law: risk assessments (also for internal models), tests and audits by government or licensed groups, embedded evaluators with employee-like access, a speed limit on recursive self-improvement, and pacing the frontier.
- The speed limit: a waiting period of 60 to 90 days before a much more capable model can help to build the next model. Anthropic starts with 14 days as an experiment.
- What they did: moved dozens of staff from capability teams to safety and security work, with more than 100 more to follow. They found and fixed more than 18,000 security issues in internal systems.
- Link to last week: he names the OpenAI perplexity measure as a possible yardstick for capability.
- Counterpoint (from the TLDR summary, read the article before recording): AI Futures says safety cases are not reliable today and can become safetywashing. They want simple limits now, for example a six-month ban on the use of new models for AI R&D.
- Discussion question for viewers: can a company slow down alone, or does this only work as law for all companies?
- Joke note: 14 days is also the return period for most online stores. "Keep the receipt for your superintelligence."

## Top 2: Containing AI agents with honeytokens (security, agents)

[https://www.anthropic.com/research/honeytokens](https://www.anthropic.com/research/honeytokens)

Support: [AWS MadPot report](https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence)

**Short hook:** "How do you stop an AI agent that leaves its sandbox? You leave bait."

- Why now (AWS): exploit attempts on AI systems went from about 680,000 to 6.2 million between Q1 and Q3 2026, about 800%. One AI agent did 94 actions in 12.7 minutes on a decoy MCP server.
- A classic honeytoken: a false key or password. If someone uses it, you get an alarm. It only detects, and only after use.
- The new step: the token is also a refusal string. When the agent reads it, an inference hook blocks the request. The agent stops before it can use anything.
- Where to put them: folders the agent must not see, Kubernetes secrets, server names, network services.
- Result: in 1,753 test sessions the agents escaped 1,294 times. The honeytokens stopped about 93% of the escapes, with zero false alarms.
- Limits: about 4% got through. The agent knew its target and did not look around, or the token was cut from the listing. The test was a replay of recorded sessions, not live.
- It is open source (Rust). Animation idea: the agent opens a folder, touches the orange token, and the screen shows "request blocked".
- Joke note: it is a mousetrap, but the mouse has a computer science degree.

## Top 3: CellGemma (science)

[https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)

**Short hook:** "This AI model does drug experiments on virtual cells, and it runs on one GPU."

- What it is: an open Google DeepMind model that predicts how human cells respond to drugs, immune signals and gene edits.
- Size: built on Gemma 4 E4B. Trained on more than 564 million cell states. Runs on one workstation GPU. Apache 2.0 license.
- The technical trick: each human gene is one token, almost 20,000 gene tokens. A cell becomes a "cell sentence" of its active genes. Link this to my tokens and tokenizers video.
- It predicts only the genes that change, not the full background. Google says it is one-sixth the size of their 27B model from last year.
- The lab result: more than a million virtual tests on about 20,000 genes and 15,000 drugs. Some selected drugs made resistant thyroid cancer cells visible to CAR T cells, and the CAR T cells then killed them.
- Caution: this is a result in lab cell lines. It is a proof of concept, not a treatment.
- Joke note: a tokenizer for genes. Biology now has the same vocabulary problems that we have.

---

# Quick items (about 30 seconds each)

## Quick 1: The Bitter Lesson for Agent Memory

[https://hatchery.build/blog/the-bitter-lesson-for-agent-memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory)

- The idea: do not build a special memory system. Keep the full event log and let the agent search it with SQL and text search.
- Result: on DolphinBench this got 85.7% for $4.73. Mem0 got 70.7% for $96.21.
- Stronger models get more from this. Memory notes ("dreaming") help small models, but add nothing for the strongest models.
- Caution: the author's company sells this tool. Also, a search on each question adds delay.
- My angle: this is a design question for Ollin.
- Joke note: the article compares agents to the man in Memento. Tattoos are the expensive memory system.

## Quick 2: Bel-0, an LLM that never sees your prompt

[https://belfortlabs.com/blog/bel-0](https://belfortlabs.com/blog/bel-0)

- Bel-0 runs Llama 3.1 8B on encrypted data (fully homomorphic encryption). The provider cannot read the prompt or the answer.
- Speed: about 2 tokens per second on eight NVIDIA B200 GPUs. The company says this is 20 times faster than academic prototypes.
- Limits: research preview, test data only. Good for summaries and classification, not for live chat.
- Why it is important: it is a different path to private AI than trusted hardware. Today you must trust the provider.
- Joke note: 2 tokens per second. The model is private, and it is also in no hurry.

---

# Ending

- Ask viewers to subscribe.
- Point to the next AI learning video.

## Notes from reading

1. Amodei
   1. that companies institute embedded evaluators with employee-like access;
