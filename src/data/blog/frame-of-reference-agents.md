---
author: Diego Alducin, Ph.D.
pubDatetime: 2026-12-06T04:01:05Z
title: "Frame of Reference"
slug: frame-of-reference-agents
featured: false
draft: true
tags:
  - agents
  - llms
  - context
  - always-on-agents
description: "Always-on, persistent agents need a frame of reference, up-to-date information that lets them decide on the action to take."
---

In physics, frame of reference usually refers to a single point in time and space. A point across the number of dimensions you want to make a calculation on.

In LLMs, or agents, we have several ways in which the model takes context. System instructions make sure the agent behaves as it should, like internal guidance or consciousness (not really, it's just an analogy, so don't crucify me for it). The context window gives the model more information about the current task at hand, and it usually spans a project with several threads or chats. And the prompt, which is the final instruction the model has to act on.

A missing piece here is the frame of reference. The model usually infers or draws on this by doing a web search or taking information from the context window or prompt.

If we want always-on, persistent agents, I believe this frame of reference should be essential. It allows the model to make decisions based on the most up-to-date information about the action it needs to take.
