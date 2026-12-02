---
author: Diego Alducin, Ph.D.
pubDatetime: 2026-12-02T16:08:06Z
title: "Agentic AI Visualizer"
slug: agentic-ai-visualizer
featured: false
draft: false
tags:
  - ai
  - agents
  - visualization
  - video
description: "Agent videos mostly show a CLI, so I want a friendly, non-technical way to see and record what an AI agent is doing."
---

The recent videos I've seen of agents acting or working on stream are subpar. Most of them are just showing whichever CLI they are working from, Codex or Claude Code.

Most people (not tech-savvy enough to use these tools) I believe are somewhat intimidated by this.

A video of an agent being shown as a friendly entity that is using some tools, showing its train of thought in a non-technical, immersive way, should be an option.

How to do this? Let's do some research.

## Claude's Research

Right now, the top visualizers as of 2026-12-02, by GitHub stars, are:

[Pixel Agents](https://github.com/pixel-agents-hq/pixel-agents) (10.5k ⭐),

[Claw 3D](https://github.com/iamlukethedev/Claw3D) (2.2k ⭐),

[AgentFlow](https://github.com/patoles/agent-flow) (1.7k ⭐) and

[zoetrope](https://github.com/furkankly/zoetrope) (1.2k ⭐).

AgentFlow and zoetrope look great but are very tech heavy, with a CLI interface, and are not easy to follow in a video. And honestly, my wife would not like looking at that in an Instagram or TikTok video.

So that is the goal: make it very visually appealing so that whenever we know an AI agent is in the mix, it is easy to see and easy to follow what it is doing. Not really explaining too much of the tech stuff (unless you want it to).

Pixel Agents and Claw3D are a nerd's visualization of what an orchestration looks like, in a cartoonish kind of way. Don't get me wrong, I am also a big nerd of pixelated art and 3D representations, but I only see The Office when I see this. It's also not easy to see what every individual agent is doing. So that is not what I want to show.

## The idea

So the main requirements are:

- Easy to see and easy to record
- Can be used with any major LLM provider (including local LLMs)
- The agent's train of thought can be easily represented and followed.
- The agent's tools and the things that it's doing are not tech heavy.
- Easily connect and record, probably mainly through your phone.
- Can be customized?

So the big questions are:

- How do we build this? Through hooks? MCP connections? Skills?
- Should it be a humanoid representation, a type of toy (like Muse), or abstract (like a nucleus)? Should we give the option?
- Should it work only on the phone? Or only on the PC? Or both?

I will continue exploring and building this to expand.
