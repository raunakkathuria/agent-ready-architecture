# 17. No human in the loop for building

**How to automate everything between two decisions by a person**

*Why people stand at two points only. What a person decides at Gate 1, and why that decision cannot be handed to an agent. Why a manual step between the gates is a defect in the line. How a kind of change can earn release without a person at Gate 2. How to switch the line off.*

<p align="center">* * *</p>

> "One great advantage which we may derive from machinery is from the check which it affords against the inattention, the idleness, or the dishonesty of human agents."[^1]
>
> Charles Babbage

In 1832, Charles Babbage wrote about machines in factories. By "human agents" he meant people, not AI agents. His point was that a machine can guard against careless or dishonest work. The line uses machines in the same way, for the checks that repeat, and keeps people for the decisions.

Chapter 9 and Chapters 14 to 16 followed a change through the line. Agents wrote the spec delta, built the code, checked it, and sent problems back to their causes. People decide at two points only: Gate 1 and Gate 2, where Chapter 8 placed them. The line divides the work like this:

- **A person always approves what to build.** This decision is Gate 1.
- **Agents do everything between the gates.** If a person has to step in there, the line has a defect, and the team automates that step.
- **Some kinds of change can later go live without a person at Gate 2.** They need evidence first. Changes to a protected path (Chapter 11), such as payments and login, need a higher bar.
- **One switch turns the whole line off.**

At Deriv, two rules stay in place: code owners and service owners approve what goes to production, and payments, login, balances, and data migrations carry a higher bar.

Figure 17.1 shows the line again, with the band between the gates marked. A request and a bug both pass triage, and the line also reproduces a bug with a failing test. The Planner writes the spec delta before Gate 1. Between the gates, agents build and check, and no person approves anything.

![Figure 17.1. People decide at the two gates, and no person decides in between.](figure-17-1.svg)

Figure 17.1. People decide at the two gates, and no person decides in between.

## People approve the spec, and checks test the code

A person must approve the spec, but that approval does not show that the code is safe. I learned this from one of my own projects, a build tool for AI agents. In its first version, in a staging environment, a person approved a short spec, and then the tool merged the code with no review by a person. I later removed the automatic merge.

Approving the spec first was right, because code cannot show why a change should exist. Skipping the review was wrong, because the automated checks of that time were not enough to show that the code was safe.

In this book's line, a person still approves the spec first, at Gate 1. The line then adds checks that the early tool did not have. The code reviewer from Chapter 14 should use a model from a different provider from the Builder's. The Verifier checks the whole feature against the spec. Once these checks have proven that they work, code may merge on its own, as Chapter 9 explains. A person then approves the release, at Gate 2.

## Only a person approves what to build

A check can tell you that the code does what the spec says. It cannot tell you that the spec asks for the right thing. Only a person can decide that, so a person always decides at Gate 1, even when other steps are automated.

At Gate 1, a person approves three things together:

- **The product spec:** the business document that says what the product must do and why, for leaders. Stakeholders review it before Gate 1.
- **A working preview of the change:** an agent makes it before any code is built. So the person sees the change before its code exists.
- **The spec delta:** the exact change to the feature spec, which tells engineers what one feature must do. The Planner writes it before Gate 1, and includes any change to an API contract.

After that approval, the build and the checks start on their own. An agent can help a person prepare the documents, but only a person approves them.

The line also checks who approved. In the demo shop from Chapter 8, the build starts only after an approval from someone with write access to the repo. An approval from anyone else, including the bot account that runs the line, does not start it.[^2]

## Automate every manual step between the gates

After Gate 1, agents build and check, and no person approves the work. If a person has to step in, the line has a defect, and the fix is to automate that step. This rule is about building. An agent that runs in production is a different case. A person approves each of its risky actions, such as a payment or a change of access, as Chapter 18 explains.

Log every manual step between the gates, and treat each one as a bug in the line. My team did this in the pilot from Chapter 8, and logged twelve. The log gave the team a list of defects to fix, instead of a vague feeling that people still step in.

One more step stayed manual on purpose: the platform team reviews each piece of new infrastructure. If your team keeps a review like this, decide what it is. Make it a third gate with a named person, or treat it as a step to automate.

A manual step can also come from the setup, not from a real decision. In the demo shop, GitHub asked me for two approvals on a spec pull request that the line opened. One approved the spec, which is the Gate 1 decision. The other only let the workflow run. That second click decided nothing about the product, so it is a defect. GitHub asks for it because the line opens the pull request with its own token. To remove the click, the line needs a separate identity, such as a GitHub App (a bot account with its own permissions).[^3]

The demo shop has no production. So a person merges each pull request there, and that merge takes the place of Gate 2.

## Some changes can earn release without Gate 2

The second decision is what goes live. At Gate 2, a person approves the release to production, and is accountable for what customers see. Start this way for every kind of change. My own work is still at this stage: no path has yet earned an automatic release.

A *path* is one class of changes, such as changes to the help pages. A path can earn release without a person at Gate 2, but each path must earn it separately. It first goes through an audit period with no *compliance escapes*. A compliance escape is a compliance problem that got past every check and reached production.

The risk and compliance owners set the rules for each path. They decide what counts as an escape, how long the audit period lasts, and who counts the escapes. This book gives no numbers, because each company and each path differs.

Three rules keep this promotion safe:

- **The automation never approves its own promotion.** The owner of the product and the owner of the risk approve it, for one path only.
- **Changes to protected paths need more evidence, not less.** Changes to payments, login, balances, and data migrations need more automated tests and checks, and a higher bar. That bar needs its own separate approval.
- **The promotion is not permanent.** If a problem later gets past the checks, a person must approve releases on that path again.

## One switch must stop the whole line

A line that runs with no person must also be easy to stop. In a small line, the switch can be a secret key. The demo shop's agents need this key to call a model. With the key, the line runs on its own, end to end. To stop the line, remove the key: each step that calls a model then stops and says why. The checks with no AI model in them still run.[^4]

So a person has to turn the line on, on purpose. A repo that can open pull requests on its own should not start doing so by accident.

A larger line also needs a *kill switch*, which stops work that has already started. It blocks every new automatic run and pauses each running one before its next step. It keeps the evidence and the work that has already finished, so that people can see what happened. Once each agent has its own identity (Chapter 18), the switch should also be able to revoke that identity, so that a stopped agent cannot act again.

## For leaders

A manual step between the gates is a defect in the line, so ask each team to log every one. Some reviews stay manual on purpose, such as a platform team's review of new infrastructure. Decide for each such review whether it is a third gate, with a named person, or a step to automate.

Release without a person at Gate 2 is earned one path at a time. Before a team asks for it on any path, name the risk and compliance owners for that path, and let them set the bar. Never let the line decide by itself that a path may release without a person.

Make sure that you can switch the line off, and that someone knows how. On a larger line, that means a kill switch that is built and tested.

Chapter 18 asks why security and compliance are non-negotiable when agents build, and how to enforce them.

---

[← Previous](../chapter-16/) · [Contents](../README.md) · [Next →](../chapter-18/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**. The [paperback](https://www.amazon.com/dp/B0HXFSWSWS) and the [Kindle edition](https://www.amazon.com/dp/B0HXFZ4DN3) are on Amazon.

[^1]: Charles Babbage, [*On the Economy of Machinery and Manufactures*](https://archive.org/details/oneconomyofmac00babb), 1832, chapter 8, "Registering Operations".

[^2]: The demo shop's two gates are described at [lines 80 to 85 of its `AGENTS.md`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/AGENTS.md#L80-L85). The check of who approved is at [lines 135 to 150 of `build.yml`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/.github/workflows/build.yml#L135-L150).

[^3]: The design notes explain why a pull request opened by the line starts no workflows, at [line 142 of `docs/design.md`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/docs/design.md#L142).

[^4]: [Line 31 of the demo shop's `docs/design.md`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/docs/design.md#L31).
