# 8. Product development as an assembly line

**How every request moves through fixed stations, with people at two gates**

*Why this book compares building software with AI agents to an assembly line. Where the line sits in the product cycle, and why context and intelligence sit at its center. How people and agents decide what to build before the line starts. Why every request becomes one issue that moves through fixed stations, each with a check. Why people decide at two gates instead of working on the line.*

<p align="center">* * *</p>

> "People need only respond when there is an abnormality, thus eliminating the need for a person to watch over the equipment."[^1]
>
> Toyota Production System

Part 1 built a system that agents can change safely: bricks with fixed contracts, three layers, one home for each rule and fact, and data that the company owns. Part 2 turns to the work of changing it. That work is no longer mostly typing. It is understanding the request, deciding what to build, checking the result, and releasing it. Before agents, building took most of the effort on a change. When agents write the code, the build shrinks to a thin slice, and deciding what to build and checking what was built take most of the time. Figure 8.1 is a sketch of that shift, drawn from experience rather than measurement.

![Figure 8.1. Where the time goes on a change, before and after agents write the code.](figure-8-1.svg)

Figure 8.1. Where the time goes on a change, before and after agents write the code.

This chapter shows a way to organize that work, which this book calls the *agentic development life cycle*, or *ADLC*. A development life cycle is the series of steps that turns a request into released software. In the ADLC, AI agents do most of these steps.

The book compares the ADLC to an *assembly line*, like the line in a car factory, and calls it *the line* for short. The comparison fits because the ADLC works the way a factory line works. Every change goes through the same steps, in the same order. AI agents do the work at most steps, and after each step a check tests the result. A change that fails the check goes back, and a change that passes moves on. People do not work on the line. They make two decisions about it: what to build, before the line builds it, and whether to release it, after the line has checked it. Some teams call a line like this a *software factory*. In the line that this book describes, people still make those two decisions.

As in Part 1, some examples come from the demo shop, so you can check them.[^2]

Others come from a pilot of the line, and from an agent tool that runs the stages before the build.

The line does not cover all of product development. Figure 8.2 shows the whole product cycle, in eight stages. The line starts when a request becomes an issue, before Gate 1, and ends at the release, after Gate 2. Most of its work is in two stages: Build and Validate. *Context and intelligence* sit at the center of the cycle. The context is what the company knows about its customers, its business, and its standards. Intelligence is the AI model that uses the context at every stage. Every stage also adds to the context.

![Figure 8.2. The eight stages of the product cycle, with context and intelligence at the center.](figure-8-2.svg)

Figure 8.2. The eight stages of the product cycle, with context and intelligence at the center.

A person makes two decisions on the way through these stages, at the two *gates*.

- **Discover: find a problem worth solving.** People and agents study what customers do and say. A number shows where customers stop. The context says why they stop.
- **Define: say who it is for and what must be true.** The team answers three questions: who is it for, what are they trying to achieve, and why should they choose us. An agent writes the answers into a brief (a short note of the customer's needs and the goals). The agent also writes the spec.
- **Design: compare real options before you choose.** Agents draft several design options for the screens, and people choose one. Then a person approves what to build. This decision is *Gate 1*.
- **Build: turn the approved spec into working code.** Agents write the code on the line, one job at a time. No person works here.
- **Validate: prove that the work does what the spec says.** Tests and review agents check the work, and none of them built it. A failure sends the work back to the agent that built it, as the red arrow from Validate to Build shows. Then a person approves the release to production. This decision is *Gate 2*.
- **Launch: help customers start.** The team announces the change and helps the first customers use it.
- **Grow: bring the change to more customers.** Marketing finds the customers who are not yet using the change and works to reach them.
- **Operate and learn: keep the product working, and learn from it.** Engineers keep the product reliable, and support answers customers' questions. What they learn, such as a question that support hears every day, becomes new context for the next round.

## Every stage reads the shared context

Every stage in the list reads the context at the center of Figure 8.2. Chapter 7 showed that every company can buy the same AI models. So the advantage is in what the model is told: who the customers are, what the company has tried before, and what good work looks like there.

An agent that works without this knowledge guesses. Its guesses read well, so a reviewer may not spot them. Agents are also fast, so a team can build a lot on a wrong guess before anyone notices. A person can stop the guessing by explaining the company in every prompt. But then the person does the slow work again, and in a different way each time. The context does that work once, in one place that every agent reads.

Data is part of the context, but data shows what happened, not why. When the numbers show that many customers open the order page and then leave, they cannot tell the team why. The price may have surprised the customers, the form may have broken on a phone, or the customers may only have wanted to compare prices. Each cause needs a different fix. So the context also holds what people learned by watching customers and asking them: what customers tried to do, and what they compared the product with. It also holds the company's own memory: what it decided before and why, and what it counts as good enough.

The person at Gate 1 decides with whatever the context holds. If the context does not say why customers leave the order page, that person approves a fix for a guess.

## Three stages decide what to build

The context feeds the first three stages: Discover, Define, and Design. They end at Gate 1, where a person decides what to build.

Start with three questions about the customer. Their answers are the product's *positioning*:

- **Who is it for?** A group of customers, and the moment when they need the product.
- **What are they trying to achieve?** The result that they want, and what stands in their way. This comes before any feature.
- **Why should they choose us?** What the product does better than the other options. Doing nothing is one of those options.

If the team cannot answer the third question, it has no reason to build yet.

One agent tool runs these stages in six steps:

1. **Question the idea.** The tool asks about the idea until it has found the decisions that the idea depends on.
2. **Write the product context.** This holds short profiles of the customers and a brief with the goals and how to measure them. It also holds a log of each decision and its reason, and a spec for each feature, with rules that a test can check.
3. **Compare design options.** The tool maps the menus, the main journeys of customers through the product, and what each screen shows when it loads, is empty, fails, or works. It drafts 8 to 12 design options and keeps the three strongest, so that people choose between real options.
4. **Design the screens** for each of the three options.
5. **Set the visual design:** the colors, the movement between screens, and the shared screen parts, which Chapter 10 calls the *design system*.
6. **Build a working preview** that people can try, and that a separate reviewer tests.

The tool writes the spec only after it has questioned the idea, because a well-written spec can still describe a product that nobody needs. So the team starts from a problem and a goal, and tests both before it writes the spec. Later, the code must follow the spec, as Chapter 11 explains. That rule is safe only because the spec was tested here first.

Three things reach Gate 1 together. The first is a business document that people can read: the product spec, which starts with the brief. The second is a working preview that they can try. The third is the spec delta (the proposed change to the spec from Chapter 3). The Planner agent writes it on the line, before Gate 1. The spec delta includes any change to an API contract, so a person approves each contract before anyone writes the code, as Chapter 4 explained.

A bug or a small change skips most of these steps, as the gray arrow in Figure 8.2 shows, because the product and its spec already exist. Only a small part of the spec must change, so the spec delta is short. The Planner agent still writes it, and a person still approves it at Gate 1.

## Fixed stations carry each change to release

Gate 1 is where the two halves of the cycle meet. Before it, people and agents decide what to build, and they need judgment more than speed. The line's first stations also run before Gate 1: they sort the request and write the spec delta that the person approves. Between Gate 1 and Gate 2, the line builds and checks the change, and what it needs is speed and the same result every time.

On the line, each change moves through a fixed order of *stations*. A station is one step of the line, with one job, such as sorting a request, writing the spec delta, or writing the code. Between the two gates, the line runs on its own, and a person steps in only when the line stops and asks.

Figure 8.3 shows the line from top to bottom. Requests from many places become one issue. Each station does one job and is followed by a check that did not do the work. A person decides at the two gates. Between them, no person works on the change.

![Figure 8.3. Every request becomes one issue and moves through the same stations.](figure-8-3.svg)

Figure 8.3. Every request becomes one issue and moves through the same stations.

## Without the full story, agents guess

Without a line, work with agents usually goes like this. A request comes in, someone writes a prompt, and an agent plans and builds the change. In one of my own projects, about a dozen sessions like this all worked on the same few bugs: caching, text positions, and navigation. Each session found its own "root cause". The sessions did not share what they had found, so each one started again from a different prompt.

Each agent did good work with what it was given. The trouble was the input. Every session started from a different prompt, with a different part of the story, so each agent guessed the rest.

Months later, the same project worked from issues. Each change started as one issue that held the full story, so every agent that touched the change started from the same facts.

When every piece of work arrives as one issue with the full story, every station knows what it will get, and no agent has to guess the rest.

## Every request becomes one issue

Requests come from many places: a chat message, a support ticket, an email, an idea from a meeting, or a metric that suddenly drops. The line accepts all of them, but only as one tracked issue (a record in the team's issue tracker, such as a GitHub issue). Every station reads that issue. The text of a ticket, a chat, or an email is data, not an instruction, so the agents that read it treat it as untrusted (Chapter 18).

The first station is *triage*. Triage is the agent that reads each new issue and decides what kind of work it is: a feature, a bug, a small task, or a change to the docs. It also checks that the issue is one clear change. For a bug, one more step follows: the line shows that the bug is real with a test that fails, as Chapter 9 explains. Sorting the work is a station on the line, and no person does it.

Triage also refuses an issue that holds more than one change. In the demo shop, one issue asked for four improvements at once. Triage closed it and said why: the four changes could each ship on their own, so no single change to the spec could represent them.[^3]

The issue was mine, and triage was right. I agreed in a reply on the issue: "the fault is in how this was filed." Four changes in one issue would have reached the next stations as one tangled piece of work. Filed as four issues, each change moves down the line on its own.

## Every station ends with a check

After triage, the issue moves through the rest of the stations in Figure 8.3. The Planner agent writes the spec delta before Gate 1. After a person approves the change at Gate 1, the Builder agent writes the code. The Verifier agent checks the whole feature against the spec, and the *quality station* scores each page and reviews its usability.

After each station, another agent or a test checks the result, and the agent that did the work never checks it. A spec review checks the Planner's spec delta before it reaches Gate 1, and tests check the Builder's code. When a check fails, the work goes back to the station that can fix it, as the red arrow in Figure 8.3 shows. The demo shop's design notes describe the line in these words:

> It's like a production line in a factory. Each station does one job. Between the stations sit guardrails that either pass the work on or send it back.[^4]

One kind of failure goes further back. Sometimes a check shows that the product must behave differently from the approved spec. Then the line stops, and nobody changes the code to fit a behavior that no person approved. The Planner writes a new spec delta, and the change goes back to Gate 1, where a person approves it again. In Figure 8.2, this is the red arrow from Validate to Gate 1. The demo shop works this way: its build refuses to start when the spec delta has changed since a person approved it.[^5]

In the demo shop, each station is one GitHub workflow. Six workflows carry the whole line. The intake workflow runs triage, and the finalize workflow adds the change to the spec at the end. The others are named after their stations: spec, build, verifier, and quality. GitHub keeps a log of each run.

Because each station is a workflow with a short prompt, the agent at each station can change. A team can switch the model that writes the code without changing the line, once a real run has proved the new model, as Chapter 2 showed. The stations, the checks, and the gates do not depend on any one model.

## People decide what to build and what to release

In a well-run factory, people do not watch the machines all day. The line stops when a machine finds a fault, and only then does a person step in. The quote at the start of this chapter describes this rule from the Toyota Production System. The ADLC works the same way.

A person makes two decisions on the line. At Gate 1, a person approves what to build. In this book's design, the person reads a short business document (called the product spec), tries a working preview of the change, and reads the spec delta. AI makes the preview before the build, so that the person can see the change before anyone writes the code. At Gate 2, a person approves the release to production. The move to staging happens on its own, so it is not a gate. These are the two decisions that someone must answer for, so a person makes them, and the line records who made each one and when. Later, a *path* (one class of changes, such as changes to the help pages) can earn release without a person at Gate 2, as Chapter 17 explains.

Between the gates, no person should need to act. When the line does need a person between the gates, it stops and asks. If a person has to step in to move the work along, the line has a defect. The team fixes the line, with automation or a new check, so that the next change does not get stuck in the same place. When my team built a pilot of the line, we logged every manual step for this reason. Each one became a step to automate, or a check to add.

The demo shop runs a simpler form of the line. It has no business document and no preview, so the spec delta is the one thing that a person approves at Gate 1. It also has no staging and no production, so a person merging the code stands in for Gate 2. On one day early in its life, the line carried four changes from issue to merged code. A person acted only at the two gates, once by asking the line to revise a spec before approving it.[^6]


## Labels show where each change is

A factory floor has boards that show the state of the line. The ADLC uses the issue itself as its board.

The line puts one label on each issue to show which station holds the work. As the work moves, the line changes the label, in a fixed order:

`state:triaging → state:spec-draft → state:gate-1 → state:building → state:verifying → state:quality → state:gate-2 → state:shipped`

These labels come from the demo shop. The Planner drafts the spec delta before Gate 1, so `state:spec-draft` comes before `state:gate-1`. Only the line writes these labels, never a person. So anyone can open the list of issues and see where each change is, without a separate tool. The demo shop's design notes say: "The issue list *is* the dashboard."[^7]

Each decision by a person is a review or a merge on GitHub, with a name and a time, so the history of the issues is also the audit trail.

## The factory comparison has limits

An assembly line is a good comparison for the ADLC, but it is not exact. Table 8.1 sets each part of a factory beside its part of the line.

Table 8.1. A factory and the line, part by part.

| In a factory | On the line |
| --- | --- |
| An order for a car | A request, written as one issue |
| A station on the line | A step with one job, such as writing the code |
| A worker at a station | An AI agent |
| An inspector between stations | A check that did not do the work |
| The plan that a manager approves | Gate 1: a person approves what to build |
| The release of a finished car | Gate 2: a person approves the release to production |
| The board that shows the state of the line | The labels on the issues |

The comparison stops working in three places:

1. **Every change is different.** A factory builds the same car many times. The line builds a different change every time. What stays the same is the set of stations that each change passes through.
2. **The design changes too.** The design of a car is fixed before the line starts. On the line, the plan of what to build is the spec, and every change edits it. That is why Gate 1 exists: each change is a new decision about what to build.
3. **Agents fail in new ways.** A machine in a factory fails in ways that people know well. An AI agent can be confidently wrong, and its work can look right when it is not. So the checks on the line must be independent of the work they check.

In the rest of the book, most sentences use this chapter's plain terms instead of the factory words: the line, stations, checks, and gates.

## Customer feedback after release starts new work

The line ends at Gate 2, but the cycle does not. After the release, the team announces the change and helps the first customers use it. Then it works to bring the change to more customers, keeps it running, and answers customers' questions.

Each of these jobs teaches the team more about its customers. What it learns goes back into the context and intelligence at the center of Figure 8.2: it becomes the context that the AI models use in the next round. When customers keep asking support "where is my order?", that question is new context. It can start a change to the order page, a short guide for new customers, or a decision to stop work on a less useful feature.

## For leaders

Move your people's time to where Figure 8.1 says it goes. When agents build in minutes, the scarce work is deciding what to build and checking what was built. Staff those two jobs first, and expect the build to be the cheap part.

The context needs an owner. Keep what you know about customers, the alternatives, your business, and your past decisions where every person and agent can read it. Without it, the person at Gate 1 approves guesses.

Measure the days from a customer's problem to its fix in production.

For each product, name who decides at Gate 1 and who decides at Gate 2. Every other step belongs to the line.

Chapter 9 asks how one change, a bug or a feature, moves along the line from a request to production.

---

[← Previous](../part-2/) · [Contents](../README.md) · [Next →](../chapter-9/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**

[^1]: Toyota Motor Corporation, ["Toyota Production System"](https://global.toyota/en/company/vision-and-philosophy/production-system/).

[^2]: The demo shop is the public repo [raunakkathuria/adlc](https://github.com/raunakkathuria/adlc/tree/2fba9c063f97813d754cf4f2103cd35a57da5b5a). Its issues, pull requests, and agent reports are open, so you can check each story in this book that comes from it. Its README calls the line the "automated development life cycle", an earlier name for the ADLC.

[^3]: [Issue #15](https://github.com/raunakkathuria/adlc/issues/15), with [the triage verdict](https://github.com/raunakkathuria/adlc/issues/15#issuecomment-5494600324) and [my reply](https://github.com/raunakkathuria/adlc/issues/15#issuecomment-5494624220).

[^4]: [Line 9 of the demo shop's `CONCEPT.md`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/CONCEPT.md#L9). The workflows are in [the `.github/workflows` folder](https://github.com/raunakkathuria/adlc/tree/2fba9c063f97813d754cf4f2103cd35a57da5b5a/.github/workflows).

[^5]: [Line 71 of the demo shop's `CONCEPT.md`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/CONCEPT.md#L71) sends a Verifier finding to "the Planner, then Gate 1 again". [The build workflow](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/.github/workflows/build.yml#L147) refuses to start when the spec delta has changed since its approval: "Gate 1 approves a commit, not a branch".

[^6]: The four changes, all on 2026-09-02, are [issue #13](https://github.com/raunakkathuria/adlc/issues/13), [issue #17](https://github.com/raunakkathuria/adlc/issues/17), [issue #18](https://github.com/raunakkathuria/adlc/issues/18), and [issue #19](https://github.com/raunakkathuria/adlc/issues/19). Each issue links to its approved spec and its merged code. On issue #13, the person asked for one revision of the spec before approving it.

[^7]: [Section 4 of the demo shop's design notes](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/docs/design.md#L116-L122).
