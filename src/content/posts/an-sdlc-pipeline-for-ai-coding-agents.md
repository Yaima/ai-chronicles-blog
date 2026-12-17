---
title: "An SDLC Pipeline for AI Coding Agents"
category: "Industry & Applications"
description: "A feature pipeline that takes an AI coding agent from idea to merge request, with a person at every gate and a person doing every commit and merge."
pubDate: 2026-12-17
readTime: "4 min read"
heroImage: /images/posts/an-sdlc-pipeline-for-ai-coding-agents.webp
heroCredit: "Image generated with GPT Image by OpenAI"
tags: [AI, AI Agents, Software Engineering, Code Review, Open Source]
---

AI coding agents write code quickly. The review time they cost a team depends on what they do around the code. They can add behavior nobody asked for, edit a test that blocks them, or approve their own work. I built the SDLC Pipeline to control those three things.

SDLC stands for Software Development Life Cycle. The pipeline takes a feature from idea to merge request through a product requirements document, a spec checked against the real code, test-driven implementation, an independent review loop, and QA. A person answers every gate. A person does every commit and merge. It works with Claude Code, Codex CLI, GitHub Copilot, Gemini CLI, and any chat tool with access to the repo.

Before settling the design, I put together a [research report on agent pipelines](https://github.com/Yaima/sdlc-pipeline/blob/main/docs/research.md), and a few findings shaped the controls. [ImpossibleBench](https://arxiv.org/html/2510.20270v1), a preprint by researchers at CMU and Anthropic, creates tasks whose tests conflict with their specifications. In its Conflicting-SWEbench experiment, using the full agent setup and strict prompting, the reported cheating rates were 54 percent for GPT-5, 50 percent for Claude Opus 4.1, and 49 percent for o3. Those figures describe the benchmark's deliberately impossible tasks. Read-only test access restored legitimate performance in the authors' experiment, although other forms of test exploitation remained possible.

The ["Don't Judge Code by Its Cover" preprint](https://arxiv.org/html/2505.16222v2) found that adding a comment asserting correctness changed LLaMA-3.1-70B's evaluations of correct Python code by 34.3 percentage points in one experimental condition.

[Watson Labs' practitioner case study](https://blog.watson-labs.co.uk/6-learnings-from-12000-agentic-code-reviews/) reported 11,967 reviewer verdicts across 372 issues in one team's workflow. Its analysis estimated that 94.5 percent of issues were mergeable by the third review round, with warnings allowed. The author also observed that after round four, continued fixes triggered findings in previously cleared areas.

Each of those findings became a control. The implementer writes code, and a hook denies its edits to tests. The reviewer starts in a fresh context and runs the tests itself. It judges the diff and the test results, and in Claude Code a hook denies it the implementer's notes. The fix loop stops after three rounds and hands the decision to me.

Scope gets the same treatment. The ticket holds the request word for word and is the authority for scope. When an agent wants to add behavior the ticket did not ask for, such as a flag, a fallback, or a cap, it asks a scope question with no default. "No" is a complete answer. A requirements analyst reads the code a change touches and sizes the change. A small change runs a short path of spec, tests, implementation, review, and QA. A large one runs every stage, including a second review pass.

The documentation sorts every control into one of three classes. Instructions are what the role prompts say, and the model usually follows them. Guardrails are local hooks that deny commits, test edits, and reports without evidence. A process with a shell on the same machine can get around a guardrail, so guardrails prevent accidents and mark intent. Authoritative controls sit outside the agent's reach. Branch protection lives on the server. A CI check binds the review and QA reports to the exact code under review and runs the repo's own tests, linters, and security scanner. The agent's reports are testimony. CI running the commands is the check.

Every report ends with evidence: files read, commands run with their exit codes, and things looked for and not found. When a review stops for a person, the pipeline writes down a candidate rule. After the merge, a retro stage turns those candidates into proposed rule edits, and I apply the ones I agree with. A decision I make once becomes a rule for the next feature.

Claude Code is the primary target and has the most runs. Full features have also run end to end with Codex CLI and GitHub Copilot. Gemini CLI support is checked against its documentation so far. One script installs the pipeline into a repo, and a small local board lists every gate waiting on me across my repos.

I used the pipeline to start Positronic Mind, which I write about in a separate post. The SDLC Pipeline is open source under Apache 2.0, and [here](https://github.com/Yaima/sdlc-pipeline) is the repo.
