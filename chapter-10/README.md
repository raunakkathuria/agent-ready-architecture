# 10. The four parts of product development

**Share the business knowledge and the checks, and let each team choose how it builds**

*Why the code is no longer the thing you keep. How the Business Layer holds the truth that every build system reads, and how an old product gets into it. Why a team can swap its build system and still meet the same standards. Which parts every team must share. Why your moat is your data and your customers' trust.*

<p align="center">* * *</p>

> "A truly great business must have an enduring 'moat' that protects excellent returns on invested capital."[^1]
>
> Warren Buffett

Agents write code quickly and cheaply. So the code is no longer the most valuable thing a product team has. Code can be rewritten. What is hard to replace is a clear description of what the product must do, and checks that prove the product does it. Code written without such a description is guesswork, and production systems should not be built that way.

Chapter 8 showed the product cycle, and the line that carries each change through its build. Chapter 9 followed one change along that line. The cycle and the line depend on four parts of product development. The context at the center of Figure 8.2 lives in the first of them, the Business Layer. Each part has one job:

- The *Business Layer* holds the truth: the specs, the business facts, the customer data, the design, and the goals.
- A *build system* turns an approved change into code. It is made up of a team's own agents and tools, so two teams can follow the same steps with different agents.
- The *line* is the order of steps that every change goes through, from a request to production, as Chapter 8 showed.
- The *Verification Layer* is the set of checks that did not build the work, such as code review, security review, the Verifier, and the quality station.

Do not confuse two of these names with the three layers of the system from Chapter 3. The Business Layer and the Verification Layer are parts of product development.

Each team may keep its own build system. But every team shares the Business Layer and the Verification Layer. These two parts also hold your moat (the thing that competitors cannot easily copy). The Business Layer holds your data, and the Verification Layer earns your customers' trust.

Figure 10.1 shows the four parts, from the top down. Two build systems from two teams read the same Business Layer, and either one can be swapped. Both run on the line, and the Verification Layer checks every result.

![Figure 10.1. The four parts of product development. Two of them hold your data and your customers' trust.](figure-10-1.svg)

Figure 10.1. The four parts of product development. Two of them hold your data and your customers' trust.

## Every build system reads the same inputs

An agent builds what its inputs tell it to build. If the inputs are vague, the agent fills the gaps with guesses. The Business Layer is the set of inputs that every build system reads, so that every team starts from the same truth.

The Business Layer holds a few kinds of documents, and each answers one question:

- The specs say what the product must do. The product spec says what and why, for leaders. It is the business document that a person approves at Gate 1. A feature spec says what one feature must do, for engineers.
- The business facts give exact values, such as fees, limits, and addresses. Each fact points to the system that owns it.
- The design system gives the shared screen parts and rules.
- The positioning says how the product is described against its competitors.
- The goals say what the product should improve, such as how many visitors sign up.
- The customer data shows what customers do: how they use the product, where they stop before they sign up or buy, and which problems they report.

The specs, the facts, the positioning, and the goals each live in their own repo, with an owner. A small map lists where each one lives, so that an agent can find what it needs without loading everything at once.

Each document must also say whether it holds a measured fact or a guess, so that an agent knows how far to trust it.

Old decisions must be marked as replaced. To an agent, an old page and a current page look the same, so it will follow an old decision that it finds. The Business Layer keeps a *decision log*: each decision, the person who made it, and the reason. When the team changes a decision, the log marks the old one as replaced and points to the new one.

A spec says what and why, never how. A person who orders a new house tells the architect that they want a bright house, not which cement to use. In the same way, a spec says what the product must do and why, and the build system decides how. If a spec allows only one way to build a feature, it is a design document, not a spec.

A spec must still be complete. In one team, an early spec for withdrawals held three rules about numbers. It said nothing about the customers, or about errors. A reviewer's note said plainly that it was not a product spec. After that, the team added a check that refuses a spec with missing parts.

The goals need one more rule. A build system may use the goals to choose between two designs, but it can never change them. Only the people who decide at Gate 1 may approve a change to the goals, even when results from the live product suggest one.

## Give each role the data it needs

The Business Layer helps only if the people and agents who make decisions can use it. So every person on the team should be able to reach the business knowledge and the customer data that their work needs. The same goes for the tools that build the product.

A product manager who can see where customers stop before they buy can decide with the customer in mind, instead of guessing. So can a developer who can read the problems that customers report.

Open access still has rules. Each person and each agent gets the access that their role needs, and personal data about customers stays protected. Chapter 7 covers who owns the data.

## For old products, agents write the spec first

Most companies already have products with no specs. Those products cannot enter the line until the Business Layer describes them. So the first step for an old product is to write its spec from its code. This book calls this step *code-to-spec*.

An agent can read the code and draft a spec. But a spec drawn from code may copy the code's bugs, and it may describe behavior that nobody ever chose. So a spec drawn from code carries a label that says how far it can be trusted:

- *Generated*: an agent wrote it, and no person has checked it.
- *Reviewed*: the owner of the product has read it and agreed with it.
- *Verified*: its examples have been run against the real product, and they hold.

A spec moves up one step at a time. A person decides each step, because an agent cannot decide that its own draft is right. An agent skill can draft these specs at the first step.

Code-to-spec is only for products that have no spec yet. It is a way into the line, not a way of working. Once a product has a spec, all new work goes from the spec to the code.

## Fix the documents, not only the code

The Business Layer is also where you fix a bad result. Agents once rebuilt a public website from its product documents. The live website served only as a reference for design and quality. A person merged each result.

One preview of the homepage came out wrong. Its pages were short, and they led with the products instead of with what visitors want. The agents had done what the inputs told them to do. The positioning set the order of the messages, so the products came first. The prompt told the agents to stop after the opening part of the page, so the pages were short.

So the fix went into the inputs, such as the positioning and the prompt. If you fix only the code, the next build from the same inputs makes the same mistake.

## Teams may change build systems, not standards

Every build system reads the same Business Layer, so a fix to the inputs reaches all of them. For the same reason, a team can change its whole build system, as long as the standards stay the same. Chapter 8 showed a smaller form of this idea: the model at a station can change while the line stays the same.

One team may build with one coding tool, and another team with a different one. A team that already has a way of building that works may keep it. The rule that makes this safe is a test: swap any build system, keep the standards, and expect a working result. A new build system, given the same inputs, must pass the same checks. It does not need to write the same code or draw the same screens.

This test has worked on a real product. A team changed its build system and kept the standards, and the result still passed the same checks.

The same idea works for one model at one station. In a run by hand in the demo shop, the triage station ran on two different models: Gemini 2.5 Flash from Google, and `gpt-5` from OpenAI. Both sorted the same bug report the same way. Both named the same broken requirement, using only the spec.[^2]

A new model or a new build system can make mistakes too. The checks make the result safe, because they stay the same when the model changes. So when you change a build system, run the same shared checks on the new one before you rely on it.

## Every team shares the checks

If each team chose its own checks, the swap test would mean nothing, because a team could pass it by checking less. So every team shares the checks: code review, security review, and quality automation, such as the quality station from Chapter 8. Together with the Verifier, these checks form the Verification Layer.

The line itself is more flexible. A team does not have to run the same workflows as every other team. But there is one default setup of the line for teams that have none. Whatever line a team runs, every change still passes the shared checks and the two gates.

## Data and trust are your moat

Chapter 7 showed why data and trust are the moat when every company can buy the same models and tools. In product development, the two shared parts hold both of them. A line is no moat on its own: the design of a reference line is public in the demo shop's repo, and anyone can copy it.

The Business Layer holds your data: the specs, the business facts, what you know about your customers, and the record of what was decided and why. A competitor can copy your screens, but not the knowledge behind them.

The Verification Layer earns your customers' trust, because it proves each change against the spec before the change reaches them. A competitor can copy the checking tools too. But the tools help only when they have good specs and standards to check against, and those are yours. So the trust that the checks earn over time belongs to you.

## For leaders

Put your best people on the checks and the data. Your competitors can buy the same coding tools, but they cannot buy your data or the trust that your checks earn.

When a result is wrong, ask what the inputs said before you ask who wrote the code.

Plan a person's time for each old product, because only the product's owner can move a generated spec to reviewed. Until then, the spec may copy the code's bugs.

Chapter 11 asks which rules in the two shared parts are non-negotiable, and why they deserve the most time.

---

[← Previous](../chapter-9/) · [Contents](../README.md) · [Next →](../chapter-11/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**. The [paperback](https://www.amazon.com/dp/B0HXFSWSWS) and the [Kindle edition](https://www.amazon.com/dp/B0HXFZ4DN3) are on Amazon.

[^1]: Warren Buffett, [letter to the shareholders of Berkshire Hathaway, 2007](https://www.berkshirehathaway.com/letters/2007ltr.pdf).

[^2]: The model swap is in [the demo shop's notes on using any model](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/docs/any-model.md#L130-L138).
