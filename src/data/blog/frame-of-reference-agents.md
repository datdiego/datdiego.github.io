---
author: Diego Alducin, Ph.D.
pubDatetime: 2026-12-06T04:01:05Z
title: "Frame of Reference"
slug: frame-of-reference-agents
featured: false
draft: true
tags:
  - ai-agents
  - llm
  - context
  - persistent-agents
description: "Always-on agents need a frame of reference, updated every loop, to make decisions from the most current information."
---

In physics, frame of reference usually refers to a single point in time and space. It is a point across the number of dimensions you want to make a calculation on.

In LLMs, or agents, there are several ways in which the model takes context. System instructions make sure the agent behaves as it should, like internal guidance or consciousness (not really, but it's just an analogy, so don't crucify me for it). The context window gives the model more information about the current task at hand, and it usually spans a project with several threads or chats. And the prompt is the final instruction the model has to act on.

A missing piece here is the frame of reference. The model usually infers or draws on this by doing a web search or taking information from the context window or prompt.

If we want always-on, persistent agents, I believe this frame of reference should be essential. It allows the model to make decisions based on the most up-to-date information about the action it needs to take.

Information can be set up depending on the actions the agent needs to take, and it can be updated per loop of the persistency. There are variables that should always be present, such as system time, but also variables that are set by the user. For example, the persistency may be based on an event that happens frequently and needs updated context, such as a meeting for a project. Action items are set for a meeting, and the agent acts on them daily, asking the assignee for updates, so that the agent updates the info and it can be tracked by the PM. That way the interaction becomes minimal and the tracking more optimal.

That way the micromanaging becomes automated. I'm not sure that we want that specifically.
