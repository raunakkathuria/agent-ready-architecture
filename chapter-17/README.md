# 17. No human in the loop for building

**How to automate everything between two decisions by a person**

*Why people stand at two points only. What a person decides at Gate 1, and why that decision cannot be handed to an agent. Why a manual step between the gates is a defect in the line. How a path can earn release without a person at Gate 2, after evidence. How to switch the line off.*

<p align="center">* * *</p>

> "One great advantage which we may derive from machinery is from the check which it affords against the inattention, the idleness, or the dishonesty of human agents."[^1]
>
> Charles Babbage

Chapter 9 and Chapters 14 to 16 followed a change through the line. Agents wrote the spec delta, built the code, checked it, and sent problems back to their causes. People stand at two points only: Gate 1 and Gate 2, where Chapter 8 placed them.

Babbage saw that a machine can check what tired people miss. The line uses its machines for the checks that repeat, and keeps people for the decisions.

To keep people at the gates, and only there, everything between the gates runs with no person. A manual step there counts as a defect in the line. Once the checks have proven that they work, code that passes every check may merge on its own before Gate 2.

A product can also release without a person at Gate 2, but only one path at a time, and only after evidence. A *path* is one class of changes, such as changes to the help pages. Each path must first run through an audit period with no compliance problems that got past the checks. Changes to a protected path (Chapter 11), such as payments and login, need a higher bar. The whole line also has one switch that turns it off.

At Deriv, two rules stay in place: code owners and service owners approve what goes to production, and payments, login, balances, and data migrations carry a higher bar.

Figure 17.1 shows the line again, with the band between the gates marked. A request and a bug both pass triage, and the line also reproduces a bug with a failing test. The Planner writes the spec delta before Gate 1. Between the gates, agents build and check, and no person approves anything.

![Figure 17.1. People decide at the two gates, and no person decides in between.](figure-17-1.svg)

Figure 17.1. People decide at the two gates, and no person decides in between.

## People approve the spec, and checks test the code

The first version of my build tool asked a person for one decision: to read a short spec and say yes. After that, CI merged the code by itself. The tool promised that nobody needed to read the code. That first version ran only on internal repos that carried no risk, never on production code. Six weeks later, I removed the automatic merge, because how code merges is each team's own decision. A person merged every change again, and I later dropped that promise.

Months later, I wrote about that promise: "Half of that was right and half was wrong." The right half was to decide the intent before any code exists, because a diff cannot show why a change should exist. The wrong half was to think that the automated checks of that time made a later review by a person unnecessary. An approved purpose cannot show that the code is safe.

The line in this book keeps the right half: a person approves the intent at Gate 1. For the wrong half, the line adds checks that the early tool did not have. The code reviewer from Chapter 14 should use a model from a different provider from the Builder's. The Verifier checks the whole feature against the spec. Once these checks have proven that they work, code may merge on its own, as Chapter 9 explains. The person's review then moves to the release, at Gate 2.

## Only a person approves what to build

The first decision is what the product should do. At Gate 1, a person approves three things together:

- **The product spec:** the business document that says what the product must do and why, for leaders. Stakeholders review it before Gate 1.
- **A working preview of the change:** an agent makes it before any code is built. So the person sees the change before its code exists.
- **The spec delta:** the Planner writes it before Gate 1. It changes the feature spec, which says what one feature must do, for engineers. It also holds any change to an API contract.

After that approval, the build and the checks start on their own. An agent can help a person prepare the documents, but only a person approves. An agent never approves its own intent.

The line also checks who approved. In the demo shop from Chapter 8, the build starts only after an approval from someone with write access to the repo. An approval from anyone else, including the bot account that runs the line, does not start it.[^2]

Gate 1 is the one decision that the line can never make for itself. The line can check that the code matches the spec. It cannot check that the spec describes what the company wants.

## Automate every manual step between the gates

After Gate 1, agents build and check, and no person approves the work. If a person has to step in, the line has a defect, and the fix is to automate that step. This rule is about building. An agent that runs in production is a different case. A person approves each of its risky actions, such as a payment or a change of access, as Chapter 18 explains.

Chapter 8 described how my team logged every manual step in a pilot of the line. The rule of the pilot was that each such step is a bug in the line. The pilot logged twelve of them. The count turns a vague feeling (that people still step in) into a list of defects that the team can work through. One more step stayed manual on purpose: the platform team reviews each piece of new infrastructure. Whether that review should count as a third gate is still an open question.

The demo shop had one of these defects too. Gate 1 should be one decision. But when the line opened a spec pull request, GitHub asked for two approvals. One approval let the workflow run, and the other approved the spec. I clicked both. The first click was not a decision about the product at all. It came from how the line was set up: a pull request opened by the line's own token starts no workflows until a person allows them. The line needs a separate identity, such as a GitHub App (a bot account with its own permissions).[^3]

In the book's design for a product with production, code that passes every check may merge on its own, once the checks have proven themselves. The demo shop has no production, so there a person's merge of each pull request stands in for Gate 2.

## Some changes can earn release without Gate 2

The second decision is what goes live. At Gate 2, a person approves the release to production. This decision carries the accountability for what customers see.

A path can also earn the right to release without a person at Gate 2, but not all at once. A path earns an automatic release only after an audit period with no *compliance escapes*. A compliance escape is a compliance problem that got past every check and reached production. The risk and compliance owners decide, for each path, what counts as an escape, how long the audit period lasts, and who counts the escapes. This book gives no numbers for them, because each company and each path differs.

Three rules keep this promotion safe:

- **The automation never approves its own promotion.** The owner of the product and the owner of the risk approve it, for one path only.
- **Changes to protected paths need more evidence, not less.** Changes to payments, login, balances, and data migrations need more automated tests and checks, and a higher bar that someone approves separately.
- **The promotion is not permanent.** A problem that gets through again returns the path to a person's approval.

In my own work, no path has yet earned an automatic release. One line has released a feature to production, as Chapter 9 described. But the code owner of each repo approved that release at Gate 2. The demo shop has no production at all.

## One switch must stop the whole line

A line that runs with no person must also be easy to stop. The demo shop's switch is a credential (a secret key that lets its agents call a model). With the credential, the line runs on its own, end to end. Without it, each step that calls a model explains itself and stops. The checks with no AI model in them still run.[^4]

So a person has to turn the line on, on purpose. A repo that can open pull requests on its own should not start doing so by accident.

A larger line needs a *kill switch* as well. It blocks every new automatic run and pauses each running one before its next step. It keeps the evidence and the work that has already finished, so that people can see what happened. Once each agent has its own identity (Chapter 18), the switch should also be able to revoke that identity, so that a stopped agent cannot act again.

## For leaders

A manual step between the gates is a defect in the line, so ask each team to log every one. Some reviews stay manual on purpose, such as a platform team's review of new infrastructure. Decide for each such review whether it is a third gate, with a named person, or a step to automate.

Release without a person at Gate 2 is earned one path at a time. Before a team asks for it on any path, name the risk and compliance owners for that path, and let them set the bar. Never let the line decide by itself that a path may release without a person.

Make sure that you can switch the line off, and that someone knows how. On a larger line, that means a kill switch that is built and tested.

Chapter 18 asks why security and compliance are non-negotiable when agents build, and how to enforce them.

---

[← Previous](../chapter-16/) · [Contents](../README.md) · [Next →](../chapter-18/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**

[^1]: Charles Babbage, [*On the Economy of Machinery and Manufactures*](https://archive.org/details/oneconomyofmac00babb), 1832, chapter 8, "Registering Operations".

[^2]: The demo shop's two gates are described at [lines 80 to 85 of its `AGENTS.md`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/AGENTS.md#L80-L85). The check of who approved is at [lines 135 to 150 of `build.yml`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/.github/workflows/build.yml#L135-L150).

[^3]: The design notes explain why a pull request opened by the line starts no workflows, at [line 142 of `docs/design.md`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/docs/design.md#L142).

[^4]: [Line 31 of the demo shop's `docs/design.md`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/docs/design.md#L31).
