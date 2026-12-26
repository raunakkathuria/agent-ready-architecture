# 16. Self-healing loops

**How the system finds its own faults and fixes their causes**

*Why each finding must go back to the place that can fix its cause. How the four routes heal the change, the spec, the product, and the line. Why a defect in production also needs a fix to the check that missed it. Why the stop rules need tests of their own. Why people must decide what a better product means.*

<p align="center">* * *</p>

> "Every system is perfectly designed to get the results it gets."[^1]
>
> Paul Batalden

Chapters 14 and 15 showed where the line finds problems: the reviewer and the Verifier check each change, and the discovery agent checks the live product. A problem that is only fixed where it shows up can come back. The cause is often somewhere else, such as in the spec, or in the instructions that an agent follows.

So the line sends each finding back to the place that can fix its cause. There are four routes:

- A problem in the code goes back to the Builder, and heals the change.
- A gap in the spec goes back to the Planner, and heals the spec. Then the change goes back to Gate 1.
- A defect outside the change becomes a new issue, and heals the product.
- A finding that keeps coming back changes the prompts and the checks, and heals the line.

On top of the four routes, a defect that reaches production also starts a second job, which fixes the check that let it through.

The stop rules from Chapter 9 keep this loop from running forever, and they need tests of their own. Getting better on its own, beyond fixing faults, is a design in which the product improves toward a written goal, inside hard limits that it can never break.

Figure 16.1 shows the four routes, from the smallest loop at the top to the widest at the bottom, with the second job and the stop rules under them.

![Figure 16.1. Each finding goes back to its cause.](figure-16-1.svg)

Figure 16.1. Each finding goes back to its cause.

## Builder fixes code, Planner fixes spec gaps

The first two routes are short, and Chapter 14 describes them. In the book's design, a problem that the code reviewer finds in the code goes back to the Builder, because the code is the cause. A gap that the Verifier finds between the product and the spec goes back to the Planner, because the spec is often the cause. In the demo shop from Chapter 8, only the Verifier's verdict sends work back by itself. The code reviewer's findings do not.

The route to the spec does not end with the Planner. The Planner writes a new spec delta, and the change goes back to Gate 1, where a person approves it again, as Chapter 8 explains. No agent changes the code to fit a behavior that no person approved.

The demo shop's design notes list all four routes in one table. They say that the second route is the one that teams skip:

> When a reviewer says "the spec doesn't say which of these two rules wins," that is not a nuisance. It is the most valuable thing the run produced, and it belongs in the spec before the next person guesses.[^2]

Any check can find a gap in the spec, even a code reviewer. The pens question in Chapter 14 was one: it sat in a saved review with no route to the spec, and it came back weeks later as a bug. A finding that goes to the right place only needs fixing once.

## Defects outside the change become new issues

The third route is for problems that a check finds outside the change that it checks. The quality station checks the whole running product, not only the change. So it often finds defects that the change did not cause.

Such a defect does not belong in the current change, which has its own approved spec. So the line files it as a new issue, and the new issue enters through triage, like a request from a person. Chapter 9 showed one: while the line worked on a price filter, it found that the search box had no label, and filed an issue. In the demo shop, this route is busy. When I counted, the line itself had filed 42 of the 51 issues in the repo. It found 32 of them while working on another issue, and 10 on scheduled runs of discovery.[^3]

The product heals itself one issue at a time, and every fix still passes Gate 1 and Gate 2.

## Repeated findings mean the line must change

The fourth route is the widest. When the same kind of finding comes back again and again, the cause is not in one change. The cause is in the line: in an agent's instructions, or in a check that is missing.

In the demo shop, the Planner missed places on the page in two spec deltas in a row. The second was the cross-site scripting fix from Chapter 15. Each time, the spec reviewers found the places, and a person had to pass the finding on to the Planner. At first, the agent that helped me saw only a Planner that kept missing places. A closer look found two gaps in the Planner's instructions:[^4]

- **A safety requirement did not move with the text.** An earlier requirement said that the search text must never run as code. Then one change put the search text in a new place on the page. No rule told the Planner to apply the requirement there too.
- **An old reason was no longer true.** An earlier fix had left out some places on the page, for a reason that a person accepted at Gate 1. Later, another change sent the item's label code through one of those places, so the reason no longer held. No rule told the Planner to check an old reason again.

So the fix went into the Planner's instructions. A person chose the fix, and the agent wrote it. Two of the Planner's rules got a new sentence each. One says that when you put existing data in a new place, every requirement on that data goes with it. The other says that before you leave a place out because an earlier change left it out, read why.[^5]

These two rules do not catch everything. The Planner can still miss a place that nobody has mentioned. So when a finding repeats, look for its cause in the line, and let a person decide the fix.

## Each defect in production needs two fixes

A defect that reaches production got past every check on the line. So it needs two fixes: one for the bug, and one for the check that should have caught it. One escape to production is enough to start the second job.

The same question helps with any defect, not only one that reached production. In one team, after a defect in a repo of business facts was fixed, I asked whether it could come back. The answer was a new check that blocks that kind of defect.

Sometimes the check already exists, but it is broken. The cleaner skill from Chapter 12 found such a check in the repo of my build tool. The check passed when it should have failed, and it looked fine, because it was green. So when a defect gets through, ask first whether a check should have caught it. Then ask whether that check works.

## The stop rules need tests too

A line that sends work back to itself could also run forever. Chapter 9 described the three stop rules that prevent this loop:

- Work is retried at most twice.
- An issue filed by the line's own work waits for a person.
- When a step gives a result that the line cannot read, the issue waits for a person, so that no agent has to guess.

A stop rule that has never been tested may not work. In one team, a guard was meant to stop a job that kept failing. The guard counted one kind of failure, but the job reported a different one. One job failed six times, and the guard never stopped it.

The demo shop learned the same lesson later. The script that decides whether to retry or to stop was the only script in its folder with no tests. So eleven tests were added, because the stop rules are what make it safe to leave the line alone.[^6]

## People decide what better means

The four routes fix what is broken. The same loop could also make a working product better. This part is a design, and it has not been run yet.

In this design, the build system makes several versions of a page and scores them against a goal from the Business Layer (the shared truth from Chapter 10). Two measures matter most. *Discoverability* is how many people find the product. *Conversion* is the share of those visitors who sign up and become customers. Live data from the product, such as where visitors stop, comes back as evidence for the next round. Chapter 11 described the hard limits: a version that breaks a legal, regulatory, or ethical duty is removed before any score counts.

Two rules keep this loop safe. First, the goal cannot approve itself. Only the people who decide at Gate 1 may change the goal or its limits. Second, live results cannot change the goal silently. They are evidence for a person's next decision, not a new rule.

The goal also depends on the kind of product. Some products already earn money. For these products, the loop works to make them better, and each change must protect the customers who rely on them. Other products are bets that have not yet shown their value. For a bet, the loop's job is to learn. After each round on a bet, a person makes one of three decisions: invest more, change direction, or stop.

The book gives no formula that combines the measures. A team could multiply them, add them, or rank them, and each choice leads to a different product. That choice is a product decision, so a person makes it.

## For leaders

Every kind of finding needs a place to go. Ask your teams where each one goes, and who fixes its cause.

When the same finding keeps coming back, fix the line, not only the change: the agent's instructions, or the check that is missing. A person decides each fix to the line. After each defect in production, ask which check should have caught it, and fix that check too.

Test the stop rules on purpose. A stop rule that has never fired may not work when you need it.

Before any agent tries to improve a product, write down what "better" means for that product, and keep the goal with the people at Gate 1. Then say whether the product already earns money or is still a bet. For each bet, decide in advance what evidence would make you invest more, change direction, or stop.

Chapter 17 asks why no person needs to approve the work between the two gates.

---

[← Previous](../chapter-15/) · [Contents](../README.md) · [Next →](../chapter-17/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**. The [paperback](https://www.amazon.com/dp/B0HXFSWSWS) and the [Kindle edition](https://www.amazon.com/dp/B0HXFZ4DN3) are on Amazon.

[^1]: Paul Batalden, as told in ["Like Magic? ('Every system is perfectly designed…')"](https://www.ihi.org/insights/magic-every-system-perfectly-designed), Institute for Healthcare Improvement, 2015.

[^2]: The table "What each finding heals" is at [lines 64 to 76 of the demo shop's `CONCEPT.md`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/CONCEPT.md#L64-L76).

[^3]: [The demo shop's issues](https://github.com/raunakkathuria/adlc/issues?q=is%3Aissue). Each issue that the line filed says "Found by the line" in its text.

[^4]: [Line 149 of the demo shop's `docs/design.md`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/docs/design.md#L149).

[^5]: The two rules are [rules 5 and 6 in the Planner's instructions](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/prompts/spec.md#L56-L57).

[^6]: [Line 159 of the demo shop's `docs/design.md`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/docs/design.md#L159).
