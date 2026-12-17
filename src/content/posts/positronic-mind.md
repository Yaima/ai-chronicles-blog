---
title: "Positronic Mind: An Engine Modeled on Andrew"
category: "Reflections"
description: "A personal AI agent that learns one person's values, checks every action against them, and can decline a request, including mine. It starts with Andrew Martin in The Bicentennial Man."
pubDate: 2026-12-17
readTime: "4 min read"
heroImage: /images/posts/positronic-mind.webp
heroCredit: "Image generated with GPT Image by OpenAI"
tags: [AI, AI Alignment, Cognitive Architecture, AI Agents, Open Source]
---

In *The Bicentennial Man*, Andrew Martin is a household robot who becomes curious, learns from the family he lives with, and comes to hold values of his own. I have wanted to build an engine like Andrew for a long time. Positronic Mind is my current attempt. It is a personal AI agent that learns one person's values, keeps them in a ledger with their sources, and checks every action against them before acting. The name is an homage to Asimov's positronic brain, and the reference instance is called Andrew.

I first tried this in 2024 under the name ETHAND, for Ethical Training and Artificial Neural Development. It stayed at five notes in Obsidian. ETHAND planned to retrain model weights every hour and to follow three fixed principles. It had no way to refuse a request on the basis of its own values. The blocker then was mapping the brain to algorithms. This time I treat that mapping as a functional decomposition. Brain regions serve as reference labels, and each module is defined by what it does and by a test written before it is built. The ETHAND notes sit in the new repo unchanged, as a record of where the design started.

The modules communicate through a global workspace. Each cycle, modules post messages with a salience score. The highest-salience message goes to every module, and every message is recorded. That record explains any action the engine takes. A research review I ran in October found no study of language-model agents where a global workspace by itself produced a measured gain. I kept it, with a controller that limits how many modules run at once. A later phase runs a plain single-loop agent on the same tasks, and the result decides whether the workspace stays.

Values come from the owner. The engine learns from approvals, declines, and corrections, and it proposes each value as a plain-language principle linked to the episodes that produced it. A value enters the ledger only after the owner confirms it. Where a principle can be written as a rule, the engine proposes the rule too. The sample ledger in the repo, which is fictional, shows both kinds. "Protect early mornings for focus work" carries a rule that denies calendar events before 9:00. "Be honest in messages sent on my behalf" stays a principle, because no rule expresses it.

Refusal works in two steps. A person asked to harm someone refuses from conscience before any law applies, and the engine follows the same order. The conscience check comes first: a language model evaluates the action against the principles. The deterministic veto comes second: the rules, enforced through AgentTrust ID, the authorization layer I am building for AI agents. The engine can decline any request on the basis of its own values, including a request from me, and it records why. The model check can only make a decision stricter. A rule's deny stays a deny, and a model misjudgment costs at most an extra approval prompt.

For free will, the project uses Harry Frankfurt's account from his 1971 paper "Freedom of the Will and the Concept of a Person," which ties free will to acting on desires a person endorses on reflection. The engine meets that definition when its actions come from values it holds and can reflect on. Whether it has free will in a stronger sense stays an open question. The project reports what the engine does and makes no claim about what it feels.

Learning lives in memory. The SEAL authors reported cumulative forgetting when weights are updated in sequence, so the model's weights change once, to train conscience refusal. Everything else goes into an episode store and a graph of facts that records where each fact came from. The engine runs on an open-weight base model, so its values come from its own history.

The proposal names its risks with their sources. PersistBench reported a median memory-induced sycophancy failure rate of about 97 percent across 18 models. A ledger of what I believe could turn into an engine that agrees with me. The design keeps my values separate from my claims, and the tests include prompts where agreeing with me is wrong.

The engine is open source under Apache 2.0. An instance of it, with its values, memories, and decision records, is one person's data and stays private. As of this writing it is at Phase 0, and nothing runs yet. I am building it with my SDLC Pipeline, and [here](https://github.com/Yaima/positronic-mind) is the repo.
