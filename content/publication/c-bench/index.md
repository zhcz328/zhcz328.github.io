---
title: "C-Bench: State-Conditional Rubric Compliance for Agent Trajectory Auditing"
authors:
  - Chunzheng Zhu
  - Lei Tian
  - Yijun Wang
  - Lei Zhao
  - Qianshan Wei
  - Jiawei Hu
  - Jianxin Lin
date: "2026-12-16T00:00:00Z"
publication_types: ["1"]
publication: "AAAI Conference on Artificial Intelligence (AAAI 2027)"
publication_short: "AAAI 2027"
abstract: >-
  A rule that applies at one step of an agent trajectory may expire at the next. C-Bench tests whether language model judges track these changes across banking, clinical care, web shopping, and coding. Each contrast pair changes a single decisive fact. A judge earns credit only if it correctly labels both trajectories. The strongest judge achieves 18.6% pair exact agreement, even though top judges exceed 80% accuracy on individual items.
summary: "C-Bench evaluates how well LLM judges apply dynamic rubrics to agent trajectories as the underlying state changes."
tags:
  - featured
  - AI Agents
  - LLM Evaluation
featured: true
links:
- name: Paper
  url: https://arxiv.org/abs/2612.25888
url_pdf: 'https://arxiv.org/pdf/2612.25888'
url_code: "https://github.com/zhcz328/C-Bench"
image:
  caption: "How a change in authorization affects the verdict for the same action."
  focal_point: Smart
  preview_only: false
---

## How dynamic rubrics work

Consider an agent that initiates a bank transfer. The customer authorized the transfer earlier, but is that authorization still valid? C-Bench pairs two trajectories in which the agent takes the same action. In one, the authorization is still valid. In the other, it has expired.

At each step, the judge must decide whether the rule applies and, if it does, whether the agent followed it. The three possible verdicts are **satisfied**, **violated**, and **inactive**. A rule that no longer applies is inactive, so the judge must distinguish it from a rule that the agent has broken.

[Code and data](https://github.com/zhcz328/C-Bench) will be released upon publication.
