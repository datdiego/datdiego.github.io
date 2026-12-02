---
author: Diego Alducin, Ph.D.
pubDatetime: 2026-12-02T16:08:09Z
title: "On Tokens"
slug: on-tokens
featured: false
draft: false
tags:
  - ai
  - llm
  - tokens
  - transformers
description: "Are all LLM tokens equal? I asked Claude and walked through what I learned about transformers, wrong tokens, and reasoning."
---

I was thinking about tokens this morning. LLM providers mostly measure input/output through the number of tokens inferred, but my question is: are all tokens valued the same?

Does a different token weigh or cost more based on context?

For example, in a very simple generated question for an inference:

Input:

> Hi how are you?

Output:

> Good thank you! How can I help you with?

Are all of the tokens in the output sentence required the same amount of energy/calculation per inference and generation?

How about the wrong tokens?

#### Claude's answer

> **Short answer:** No. The price for each token is almost flat, but the calculation for each token is not exactly equal, and the value of each token is very different.

Yes, I understand that the difference between each token at the very big picture is almost negligible, but there must be some tokens that, even in the most extreme scenarios, are the most expensive.

So where I am going with this is: if there are reasoning steps in complex calculations, our inferences are different and more complex. Logic is not easy, yet some mathematical proofs that are recently being brought forth by LLMs are probably making predictions on tokens based on both a probability and a bit of luck. Or are they being so recursive in their reasoning that it's brute-forcing through all the probabilities (which is something we did not have the luxury or time for before) until it finds the correct answer?

Short answer by Claude, which fixed some of my understanding of transformers, and I'm paraphrasing it (oh, the irony):

> In a standard transformer, no token gets more calculation than the other; the depth is fixed. The most expensive token is the last one.

> A wrong token is expensive as it becomes the decision point in the rest of the generation that could make the rest of it have no value.

> It's not fully brute force or luck, it's the continuous verification of proof. A sufficiently good intuition can make the search for proof practical, and together with sufficient compute it can lead to many paths, including the right one.

So there it is. Try not to take its answers as the final say in everything. LLMs can and have been wrong before, but they are becoming increasingly essential to answering fundamental questions.
