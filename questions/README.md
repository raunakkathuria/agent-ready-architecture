# Questions this book answers

Short answers on agentic engineering, vibe coding, spec-driven development, software factories, and how to check code that AI agents write. Each answer is a passage from the book, with a link to the chapter that explains it. The one exception is the answer about agentic engineering, because the book does not use that name.

## What is agent-ready architecture?

A system that AI agents can change safely. A person decides what to build, each change stays small, and a check that the agent did not write decides whether the work is done.

Whether you can trust what an agent builds depends more on the architecture than on the agent.

Read more: [What this book is](../preface/) and [Chapter 1](../chapter-1/).

## Why does architecture matter more when AI agents write the code?

AI agents make code fast and cheap to write. Three jobs are still hard: deciding what to build, splitting the system into parts that can change one at a time, and checking the result. Skip these jobs, and an agent builds the wrong thing fast.

Agents are non-deterministic, and a stronger model does not change that. So build your system to check their work.

Read more: [Chapter 1](../chapter-1/).

## What is vibe coding, and why does it not scale?

You ask an agent for code, it writes the code in seconds, and you keep what seems to work. This way of working is often called *vibe coding*: building with AI, with no spec, no plan, and no checks.

Without architecture, fast agents break things faster. Do not build a production system that way.

Read more: [Chapter 1](../chapter-1/) and [Chapter 20](../chapter-20/).

## What is agentic engineering?

Many people call the way of working in this book agentic engineering: AI agents build the software, with a spec, a plan, and checks for every change. The book's own name for it is the agentic development life cycle (ADLC), which the next answer explains.

## What is the agentic development life cycle (ADLC)?

Every change to a product should go through the same steps, from the first request to production. Those steps are the ADLC (the agentic development life cycle that Chapter 8 compared to an assembly line). Agents do the work along the line. A person approves what to build at Gate 1, and approves the release at Gate 2.

Read more: [Chapter 8](../chapter-8/) and [Chapter 9](../chapter-9/).

## What is a software factory?

A name that some teams use for a line of agents that builds software. On this book's line, agents design and build, and people decide what to build and whether to release it.

Every change goes through the same steps, in the same order. AI agents do the work at most steps, and after each step a check tests the result. A change that fails the check goes back, and a change that passes moves on.

Read more: [Chapter 8](../chapter-8/).

## What is spec-driven development?

Writing the spec before the code, and letting agents build from it, is called *spec-driven development*.

The ADLC starts and ends with the spec. Each product has one *living spec*. A living spec is a description of what the product must do, kept in Git next to the code.

Read more: [Chapter 9](../chapter-9/) and [This book builds on others' work](../related-work/).

## How do you check code that an AI agent wrote?

A developer trusts their own code, and that is why teams have testers. AI agents need the same kind of outside check.

All the tests can pass, and every requirement can have a test, while the product still does the wrong thing. For this reason, a separate agent, the **Verifier**, checks each feature against the spec. It reads the spec first, before the code. Then it uses the running product the way a customer does.

Read more: [Chapter 14](../chapter-14/).

## Do people stay in the loop when AI agents build the code?

A person approves what to build at Gate 1, and approves the release at Gate 2. Between the gates, agents build and check, and no person approves anything.

Some kinds of change can later go live without a person at Gate 2. They need evidence first.

Read more: [Chapter 17](../chapter-17/).

## What is API-first, and why does it matter for AI agents?

API-first means that the API contract is approved before anyone builds. The API contract is the written description of the calls that an API offers: what each call takes, what it returns, and which errors it can give.

The contract matters more when agents build. The agents that build the API, the web app, and the mobile app often work in separate repos. They share no session, so the contract is the one thing that they all read.

Read more: [Chapter 4](../chapter-4/).

## What is a self-healing loop?

A problem that is only fixed where it shows up can come back. The cause is often somewhere else, such as in the spec, or in the instructions that an agent follows.

So the line sends each finding back to the place that can fix its cause.

Read more: [Chapter 16](../chapter-16/).

## Can AI agents build a whole product in one shot?

A *one-shot build* makes the whole first version of a product from one *problem statement*. The statement says what the product must do, what a good result looks like, and what the agents may read. A *council* (a group of agents with separate jobs) writes and checks the design. Then agents build the product in steps. "One-shot" does not mean one try, because the council works in rounds.

A person writes none of the design or the code, but approves the plan and each build step.

Read more: [Chapter 19](../chapter-19/).

## How ready is my codebase for AI agents?

These ten questions show how ready one product is for AI agents to change it. Answer them for one product and one team. Say yes only when you can show the proof, such as the check, the file, or the name.

Read more: [Ten questions show where you stand](../ten-questions/) and [Start small in the first 30 days](../first-30-days/).

---

[Contents](../README.md)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**. The [paperback](https://www.amazon.com/dp/B0HXFSWSWS) and the [Kindle edition](https://www.amazon.com/dp/B0HXFZ4DN3) are on Amazon.
