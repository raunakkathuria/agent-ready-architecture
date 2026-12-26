# 13. Three agents: one plans, one builds, one verifies

**Who does which job on the line, and what each one may not do**

*Why the line splits its agents by job, not by layer of the system. How the Planner, the Builder, and the Verifier divide the work. What each of them may not do. Why the Planner and the Builder share context but never a session, and why the Verifier shares no session and no notes with them. Where people stand, and which model each persona needs.*

<p align="center">* * *</p>

> "The greatest improvements in the productive powers of labour, and the greater part of the skill, dexterity, and judgment, with which it is anywhere directed, or applied, seem to have been the effects of the division of labour."[^1]
>
> Adam Smith

Chapter 12 showed how every agent gets the same standards. The next question is which agents work on the line, and what each one does. A single agent could plan a change, build it, and check it. But then the same agent would judge its own work.

So the line has three *personas*. A persona is a role with one job, its own rules, and a clear limit on what it may do. The *Planner* turns a request into a change to the spec, and it may not write code. The *Builder* writes the code and its tests, and it may not change the spec. The *Verifier* checks the finished feature against the spec, and it may not write code.

The Planner and the Builder share the same business context: they read the same spec, business facts, and standards. But they never share a session (one conversation with a model and its memory). The Verifier reads the spec too, but it shares no session with them, and it has not seen the Planner's or the Builder's notes.

The line also runs a few helper agents. Triage sorts each new issue, the spec reviewer reads each change to the spec, and the code reviewer reads each code change. The book does not call them personas, because none of them carries the change forward. People make the decisions at the two gates: at Gate 1, a person approves what to build, and at Gate 2, a person approves the release to production.

Figure 13.1 shows the three personas from the top down. The Planner works before Gate 1, and the Builder and the Verifier work between Gate 1 and Gate 2. If the Verifier's check fails, the change goes back to the Planner, and then to Gate 1. If it passes, the change goes to Gate 2.

![Figure 13.1. The three personas, and what each one may not do.](figure-13-1.svg)

Figure 13.1. The three personas, and what each one may not do.

## Split agents by job, not by layer

You can split work between agents in two ways. One way is by layer of the system: one agent for the front end, one for the back end, and one for the database. The other way is by job: one agent plans, one builds, and one checks.

The line splits its agents by job. A layer tells you where the code lives, but it does not tell you who is allowed to judge the code. With a split by job, the agent that checks the code never wrote it.

My own build tool once had both kinds of split. It had an agent for each layer, and two reviewer agents: one reviewed the code, and one reviewed security. A later pull request removed the layer agents. A change that touches several layers can follow one normal plan, and the steering documents from Chapter 12 carry the rules for each layer. The two reviewers stayed, because their value came from their job: they did not build the work that they checked.

## The Planner may not write code

The Planner starts after triage has sorted a new issue. It turns the issue into a spec delta (the proposed change to the spec from Chapter 3). It also splits the delta into tasks, one for each repo that the change touches. The Planner works before Gate 1, so that the person at Gate 1 approves the spec delta together with the business document and the preview from Chapter 8. The Builder starts only after that approval.

The Planner may not write code. If it could, it would start to decide how to build while it decides what to build, and its guesses would go into the code with nobody checking them. The plan must be finished, and visible, before the Builder starts to build the change.

The Planner can follow all its rules and still write a wrong spec delta. The Verifier does not look for that mistake, because it compares the code with the spec, not the spec with the request. In the demo shop from Chapter 8, a spec delta once covered less than the request asked for. The code matched that smaller spec, so the Verifier passed it, and the gap reached Gate 2 unseen.

Catching that gap is the job of the spec reviewer, one of the helper agents. It reads each spec delta against the request. In the book's design, it reports what is missing to the Planner before Gate 1. It gives advice, and it does not block the change. In the demo shop, a person still passes these reports on by hand.

The Builder can make mistakes too. So another agent or a test must check each spec delta and each code change, never the persona that wrote it.

## The Builder may not change the spec

The second persona, the Builder, writes the code and its tests for the approved spec delta. For a bug, the Builder has one job even before Gate 1: it reproduces the bug with a failing test, so that the person at Gate 1 sees proof. The Builder may not change the spec. If a requirement turns out to be unclear or wrong, the Builder stops work on that part and reports it. The report goes back to the Planner. The demo shop has a rule for this: a gap found while building "is a finding routed to the Planner, not a licence to improvise".[^2]

The Planner and the Builder read the same spec, but they never share a session. The demo shop's design notes give the reason: "a plan cannot leak its assumptions into the build". Every assumption that the Builder needs must be written in the spec delta, where a person can read it.[^3]

## The Verifier starts in a new session

The third persona, the Verifier, checks the finished feature. It starts in a new session. It has not seen the sessions or the notes of the Planner and the Builder. It reads the spec and the spec delta first, and works out from them what the feature must do. Only then does it open the code and use the running product.

The demo shop explains the reason with a factory comparison:

> This is not ceremony. It is the same reason a factory's quality inspector does not report to the line supervisor. An agent that just spent twenty minutes convincing itself a change was right is the worst possible reviewer of that change.

Tell the Verifier that its job is to find problems, not to defend the work. The instructions for one checking agent tell it to act as an investigator, not as an advocate. They also tell it that each problem it finds is a good result.

When the Verifier finds a gap, the work goes back to the Planner, not to the Builder. A gap between the product and the spec often means that the spec was silent or wrong, and more code cannot fix that. So the Planner writes a new spec delta, and the change goes back to Gate 1, where a person approves it again.

## People make the two key decisions

The three personas are AI agents. People make the two decisions that carry the accountability.

At Gate 1, a *product owner* approves what to build. A product owner is the person who owns what a product does and decides on its spec. At Gate 2, the owner of each repo approves the release to production. Between the gates, the personas do the work, and a person steps in only when the line stops and asks.

Working at the gates changes what people spend their time on. They no longer write most of the code or review every change. They decide what the product should do, set the standards that the personas follow, and judge the result.

## Pick each agent's model for its job

The three personas do different jobs, so they do not need the same model. A model is the AI that does the thinking, such as one of Anthropic's Claude models or one of OpenAI's GPT models. Stronger models cost more.

A strong model matters most where a mistake is hardest to catch. A mistake by the Builder is caught by the tests and the Verifier. A mistake by the Planner is harder to catch, because the spec delta is the thing that the checks compare against. So the Planner is the persona that most needs a strong model.

In one team, the strongest models run the search for problems in the live product, where an agent must judge with little to check it against. Cheaper models do the functional work, where tests check every result.

The model for each check also matters. Chapter 14 shows that the code reviewer should use a model from another provider, because a model from the same provider can share the Builder's blind spots.

## For leaders

When a team shows you its agents, ask who checks the work, not how many agents there are. Then ask what each persona may not do, and ask to see those limits in writing. Nobody can check a limit that is not written down.

Using one model for every persona means either paying for a strong model where tests catch the mistakes, or using a weak model at the Planner. Set the budget for models one persona at a time.

Chapter 14 asks who checks that the code does what the spec delta says, and why that check must come from an agent that did not write the code.

---

[← Previous](../chapter-12/) · [Contents](../README.md) · [Next →](../chapter-14/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**. The [paperback](https://www.amazon.com/dp/B0HXFSWSWS) and the [Kindle edition](https://www.amazon.com/dp/B0HXFZ4DN3) are on Amazon.

[^1]: Adam Smith, [*An Inquiry into the Nature and Causes of the Wealth of Nations*](https://archive.org/details/aninquiryintothe03300gut), 1776, book 1, chapter 1.

[^2]: [Line 57 of the demo shop's `AGENTS.md`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/AGENTS.md#L57).

[^3]: The demo shop's [table of roles](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/CONCEPT.md#L81-L86), [the rule on sessions at line 88](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/CONCEPT.md#L88), and [the factory reason at line 94](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/CONCEPT.md#L94), all in `CONCEPT.md`. The repo still uses the old name "Executor" for the Builder.
