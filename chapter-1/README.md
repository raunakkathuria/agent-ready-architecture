# 1. Why architecture matters more than ever

**Fast agents need an architecture that says what to build, keeps changes small, and checks the work**

*Why cheap code makes the architecture around it matter more. What a fast agent builds with no architecture. Why a stronger model still needs written rules. How layers keep each change small enough for an agent. Why the checks must come before the agents.*

<p align="center">* * *</p>

> "The value of 90% of my skills just dropped to $0. The leverage for the remaining 10% went up 1000x."[^1]
>
> Kent Beck

AI agents make code fast and cheap to write. Three jobs are still hard: deciding what to build, splitting the system into parts that can change one at a time, and checking the result. Skip these jobs, and an agent builds the wrong thing fast.

Agents are non-deterministic, and a stronger model does not change that. So build your system to check their work. A person decides what to build. The system is split into parts, so that each change stays small. A check that the agent did not write decides whether the work is done. This book calls these choices the *architecture*: how a system is split into parts, how the parts connect, and how each change is described, built, and checked. Whether you can trust what an agent builds depends more on the architecture than on the agent.

## Architecture decides how fast you can change

Architecture mattered long before agents wrote code. The Introduction described how Deriv replaced its old system with a new one.

Like any system that grows for years, the old system had become slow to change. The new system was built in *layers* (levels stacked from the data at the bottom to the user applications on top). The layers talk to each other only through APIs, as Chapter 3 explains. It shipped in sixteen months.

Both systems ran the same business at Deriv. What changed between them was the architecture. So the way a system is split into parts can decide how fast a company can change it. A tangled system stays hard to change, even when agents write the code. Each change that an agent writes still lands in a system, and the architecture of that system decides how hard the change is.

## Architecture does four jobs around the agent

When an agent writes the code, the architecture around it does four jobs. Three of them are the hard jobs from the start of this chapter. The fourth job lets the agent do what it does fast, which is to build from the spec:

- **Say what to build.** A person decides what to build and approves the *spec* (the written description of what the product must do). Written rules sit next to the spec. They say how every change must be built, for example how to test it.
- **Let the agent build from the spec.** The agent writes the code from the spec and the rules. Where the spec and the rules are clear, the agent does not have to guess.
- **Keep each change in one layer.** Each layer offers an API to the layer above it, and the layers meet only through those APIs. So the agent changes one layer, and it reads only that layer and the APIs at its edges.
- **Check the result.** A *check* is an automatic test or review of the work. The check that matters here is one that the agent did not write, so it does not share the agent's mistakes. The check passes the work, or it sends the work back to the agent with the reason.

Figure 1.1 puts the same agent in two places, to show what the four jobs change. On the left, nothing surrounds the agent, so its wrong code reaches customers. On the right, the four jobs surround it, and a check stops the wrong code before customers see it.

![Figure 1.1. Same agent, with and without a well-defined architecture.](figure-1-1.svg)

Figure 1.1. Same agent, with and without a well-defined architecture.

## This book helps you build that architecture

The right side of Figure 1.1 is what this book helps you build. The book is for engineers and tech leads who build software with AI agents every day. It is also for the leaders who decide how those teams work. A leader can read just the opening paragraphs of each chapter and the "For leaders" section at its end.

The Introduction lists the three parts of the book and where its stories come from. Chapter 8 compares product development to an assembly line in a factory, where agents build each change and checks test it. This book calls that assembly line *the line*.

## Without architecture, fast agents break things faster

The left side of Figure 1.1 is the easy way to start. You ask an agent for code, it writes the code in seconds, and you keep what seems to work. This way of working is often called *vibe coding*: building with AI, with no spec, no plan, and no checks.

I built a side project this way, and at first it was exciting. Within a week, the project had 137 commits, "each one a desperate attempt to fix what the previous commit had broken".[^2] With each commit, the project became harder to change, to debug, and to trace.

The next projects still had an agent write the code, but inside a fixed way of working:

- Each feature started as documents: the requirements, the plan for the code, and what "done" means.
- The work went in phases, and each phase had clear criteria to start and to finish.
- Tests checked the code that the agent wrote.

The post that tells this story says that this way of working "has worked well for three projects".

An agent writes faster than any person, so with no architecture around it, it also breaks things faster. In the side project, that speed went into fixes of fixes, 137 of them in one week.

## Better models still need your written rules

The projects that worked began with documents that said what to build and how. Every agent runs on an AI *model* (the part that a provider trains), and providers release stronger models often. Some engineers expect a strong model to know the "how" by itself.

When one team discussed written rules for how its agents should lay out code, one engineer asked whether such rules were still needed. In the engineer's view, modern models already knew how to structure files, so more rules might make the results worse.

The next day, an engineer reported what one of the newest and strongest models did when no written rule said otherwise. It pasted the same code into several files. It also wrote weak tests, which checked only that an endpoint returned the status code 200. Such a test shows that the API answered with a success code, not that the answer was right.

A strong model knows a lot about good code in general. But it does not know the choices your team has made, such as one copy of each piece of logic, or tests that check the answer. The model in that report copied code and wrote weak tests where no written rule asked for anything else. So write the rules down next to the spec, where every agent reads them, and keep them when you move to a newer model.

## Agents miss things in a tangled system

Written rules tell the agent how to build. The architecture decides how much the agent must read before it can build anything.

Deriv's old system shows the problem. One customer's details were stored in several tables, as the Introduction describes, so one change had to update each copy. An engineer who has worked on a system like this for years can cross its boundaries from memory. An agent knows only what it is given. So for one change in such a system, an agent either misses one of the copies or must first read most of the system.

The layers of the new system were designed for people and low-code tools. In my view, they suit agents even better, because each change needs only one layer and the APIs at its edges. Nobody has measured how much reading that saves.

An agent needs the layers more than a person does, because it has no memory of the system to fall back on.

## Set up the checks before agents write code

Rules and layers make the agent's work better, but they do not make it right. An agent can still skip a rule or misread a spec, and its work can still look right. The weak tests in the story above show the risk. When the agent writes the only tests, those tests check the agent's own reading of the spec.

Once, a colleague proposed moving one more service to code that agents write. The answer was: not yet, because the checks had to be in place first. Agents change code faster than people can read the changes. So a person who reads each change cannot be the check, and the automatic checks must be in place before agents start to change a service.

The demo shop states the same limit in its design notes: "none of this makes an agent reliable. It makes an unreliable agent's output checkable".[^3] A check lets you trust work that no person has read line by line. For that, the agent must not have written the check, and the check must run on every change.

A check that sends work back also starts a loop. The agent gets the failure and the reason, and it tries again. In this book's design, when the same failure keeps coming back, the team fixes the rule that let it through, or adds a check. Then the next change does not fail in the same way. Loops like this one let a system find its own faults and fix them. Part 2 builds these loops in Chapter 16. First, Part 1 covers the system they fix.

## For leaders

Before you ask whether to use AI agents, ask what architecture they will work in.[^4]

Treat the specs, the APIs, and the checks as the assets that your company keeps. Agents can write the code again. If no spec describes a piece of code, that code should not run in production, because nobody can check it against what the business wants.

Budget for adding checks to each old system. Count on speed from agents there only after those checks run.

Chapter 2 asks why a system built from standard parts, like LEGO® bricks, can change one part at a time.

---

[← Previous](../part-1/) · [Contents](../README.md) · [Next →](../chapter-2/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**

[^1]: Kent Beck, ["90% of My Skills Are Now Worth $0"](https://newsletter.kentbeck.com/p/90-of-my-skills-are-now-worth-0), April 19, 2023. Beck first wrote these words in a tweet, on the day that he got over his reluctance to try ChatGPT. The post repeats them in its last section. In the post he writes that he does not have the answer for which skills are in the 90% and which are in the 10%.

[^2]: ["From Vibe to Craft Coding: Mastering AI Development"](https://raunakkathuria.substack.com/p/vibe-to-craft-coding-mastering-ai), my post about this project and the way of working that replaced vibe coding.

[^3]: [Line 126 of the demo shop's `CONCEPT.md`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/CONCEPT.md#L126). The line goes on: the two decisions that matter "land on a person who can be held to them".

[^4]: ["The Agentic Stack"](https://raunakkathuria.substack.com/p/the-agentic-stack), my post on what AI agents change in a system. It says: "Most leaders ask: “Should we use AI?” That’s the wrong level." Then: "Ask instead: What’s the architecture?"
