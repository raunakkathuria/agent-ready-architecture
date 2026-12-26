# 9. The agentic development life cycle

**How one change moves from a request to production**

*Why every change, bugs included, starts as a change to one living spec. How agents carry a change from a request to production, while a person decides at two gates. How one feature splits into one pull request for each repo. Why the spec joins the main branch last. Which stop rules let the line run without a person watching.*

<p align="center">* * *</p>

> "The hardest single part of building a software system is deciding precisely what to build."[^1]
>
> Fred Brooks

Every change to a product should go through the same steps, from the first request to production. Those steps are the ADLC (the agentic development life cycle that Chapter 8 compared to an assembly line). Agents do the work along the line. A person approves what to build at Gate 1, and approves the release at Gate 2.

The ADLC starts and ends with the spec. Each product has one *living spec*. A living spec is a description of what the product must do, kept in Git next to the code. Every change, bugs included, starts as a spec delta (the proposed change to the spec from Chapter 3). The delta joins the living spec only after the change is released, so the spec on the main branch always describes what the product does.

Figure 9.1 shows the ADLC from the top down. A change enters as a bug or as a request for a feature. Both pass *triage* (the agent that sorts each new issue), and the Builder also reproduces a bug with a failing test. Then the Planner writes the spec delta. At Gate 1, a person approves three things together: the business document (what the product must do and why), a working preview of the change, and the spec delta. The Planner, the Builder, and the Verifier are the three agents from Chapter 8.

![Figure 9.1. From request to production, with the spec updated last.](figure-9-1.svg)

Figure 9.1. From request to production, with the spec updated last.

## A bug goes through the spec too

This bug comes from the demo shop of Chapter 8 (the small online shop that runs the line in public). The endnote links to each step.[^2]

The shop has a rule: one order can have at most 20 units of an item. If a customer orders more, the shop must say that the order is over the limit. Another rule says that the shop must refuse an order when it has too few items in stock. When a customer ordered 21 pens and the shop had only 8, both rules applied. The shop said "not enough stock".

This looks like a small bug, but it is a question about the product: when both rules apply, which reason should the customer see? The spec did not say clearly, and each answer needs different code. So a quick fix by an agent would have been the wrong approach. When the spec is unclear or silent, a person decides what the product should do. The job of the line is to bring that question to the person quickly, with the evidence ready.

When I first built the line, bugs skipped the spec. The line reproduced the bug, fixed the code, and opened a pull request. The pens bug shows why that was wrong: a fix in the code alone would have chosen an answer that nobody approved. Now every bug gets a spec delta too. For a bug, the delta is short: the correct behavior as one example, with the failing test as the evidence.

The demo shop runs a simpler form of the line. It has no business document and no preview, so a person approves only the spec delta at Gate 1. It also has no production, so a person merging the code takes the place of Gate 2. Here is the bug's path through the demo shop, in order:

**Triage and reproduce**

1. Triage accepted it as a bug. Then the Builder reproduced the bug with a failing test.

**Gate 1**

2. The Planner wrote a spec delta that chose one answer: an order over 20 always gets "over the limit", whatever the stock.
3. A spec reviewer (an agent that checks each spec delta) pointed out a harder case. For an item with no stock at all, the customer would now be told that the order is too big.
4. A person approved the delta, with that case in view.

**Between the gates**

5. The Builder changed the code, so that the limit is checked first.
6. The Verifier checked the change against the running shop.

**Gate 2**

7. A person merged the code.

It took 21 minutes from the issue to the merged code. A person made the two gate decisions, and agents did all the other work.

## Each repo gets its own pull request

A bug usually touches one repo. A feature often touches several. The example here is a feature that ran on a real product. It added one new setting to a payments product, with a screen for it in the web app and in the mobile app.

One step came in a different order from Figure 9.1. At Gate 1, a person approved the business document for the feature and a working preview of the new screens. The Planner wrote the spec delta after that. The book's design moves the spec delta before Gate 1, so that the person approves it too.

The feature touched three repos, so the line worked in two steps. In *decomposition*, the Planner split the spec delta into tasks, one for each repo. In *fan-out*, each task went to its repo as its own pull request:

- The web app: a new screen and a confirm dialog;
- The mobile app: a native screen;
- The API: the contract for the setting and its validation.

The split follows the repos, not the layers of the system, because each repo has its own owner and its own checks. One parent issue holds the whole feature, with one child issue for each repo. The parent issue closes only when every pull request has merged.

Then the Verifier checked the whole feature against the spec delta and the team's standards. A failure would have gone back to the Planner for a new spec delta, and then to Gate 1. At Gate 2, the code owner of each repo approved the release to production.

This is the one feature that has gone through the whole fan-out, and it was released. That run and a few early runs before it taught three lessons:

- Put everything that an agent needs into its child issue. An agent cannot use a link to a document that it cannot open.
- Give the agent all the repos that the change needs, the whole issue, and a model that is strong enough. In one early run, the agent could open only some of the repos. It saw only the first part of a long issue, and it used a smaller model. The web part worked, and the mobile part failed. Any of these three limits could explain the failure.
- Plan the order of the tasks, because some tasks must wait for others. In a trial run, two tasks could start at once, and the rest waited until those were done.

## Update the spec last, after the code

Whether a change is a bug or a feature, its spec delta joins the main branch only at the end. In the demo shop, the spec delta and the code each have their own pull request, and issue #93 shows the order. A person approved the spec delta at Gate 1, but its pull request stayed open. The Builder then opened the pull request for the code, and a person merged it. Twenty seconds later, the line added the delta to the living spec, with the message "the living spec now describes what shipped".[^3]

I first did this the other way round. A person merged the spec at Gate 1, and that merge started the build. But then the main branch described a feature that did not exist yet, and the spec was wrong whenever the build failed. When the spec merges last, it describes only what has been built.

The step that adds the delta to the living spec can fail too, so test it as carefully as the steps that build the code. It failed on one change in the demo shop. The step looked for each requirement by its exact heading, and the Planner had renamed a heading. For a while, the main branch had the new code but the old spec. The step failed with an error, so a person saw it and finished the step by hand. The Planner's instructions now say to keep the exact heading, but a model can still get that wrong.

## Three rules tell the line when to stop

Except at the two gates, the line runs without a person watching. So the line must know when to stop and ask a person. The demo shop's line has three stop rules.[^4]

**It stops instead of guessing.** If a step cannot read a result, the line stops and asks a person. In one run, the code reviewer (the agent that reads each code change) approved a change but wrote its verdict in bold. The line's parser could not read it, so the line opened no pull request and asked a person. The stop cost a person a few minutes, and it kept the line from acting on a verdict that it could not read.

**It retries failed work at most twice.** If the work still fails, the line stops and asks a person to read the attempts.

**It limits how far issues can spread.** Agents find problems while they work, and the line files them as new issues. The line may work on an issue that it filed itself. But if that work files yet another issue, the new one waits for a person. In the demo shop, a person asked for a price filter. While working on that, the line found that the search box had no label, and filed an issue. While working on that issue, the line found that every Order button sounded the same to a screen reader, and filed a second issue. The line stopped at the second issue and asked a person to confirm it before more work was spent.

## For leaders

Make one rule: **every change goes through the spec, bugs included**. Going through the spec adds little time: the pens bug took 21 minutes from the issue to the merged code. That time includes the spec delta and the person's approval.

Beyond the names that Chapter 8 asks for at each gate, fan-out needs one more: an owner for each repo. If the owner of a repo is unclear, the split of each feature is unclear too. At first, the owner merges the repo's pull requests and approves its release at Gate 2. Later, once the automated checks have proven that they work, pull requests can merge on their own, and the owner keeps only the release decision.

Do not let the line run alone until it has its three stop rules.

Chapter 10 asks what goes into the line, and which parts of product development are your moat (the things that competitors cannot copy).

---

[← Previous](../chapter-8/) · [Contents](../README.md) · [Next →](../chapter-10/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**. The [paperback](https://www.amazon.com/dp/B0HXFSWSWS) and the [Kindle edition](https://www.amazon.com/dp/B0HXFZ4DN3) are on Amazon.

[^1]: Frederick P. Brooks, Jr., ["No Silver Bullet: Essence and Accidents of Software Engineering"](https://www.cs.unc.edu/techreports/86-020.pdf), University of North Carolina, 1986.

[^2]: The pens bug is [issue #85](https://github.com/raunakkathuria/adlc/issues/85) in the public demo shop. See [the rule in the spec](https://github.com/raunakkathuria/adlc/blob/c256268a57c2773e5d71524c1ccb646b9f0347d8/openspec/specs/orders/spec.md#L35-L48) and [the code before the fix](https://github.com/raunakkathuria/adlc/blob/c256268a57c2773e5d71524c1ccb646b9f0347d8/app/server.mjs#L64-L66). The spec delta is in [pull request #86](https://github.com/raunakkathuria/adlc/commit/c256268a57c2773e5d71524c1ccb646b9f0347d8), with [the review that named the harder case](https://github.com/raunakkathuria/adlc/pull/86#issuecomment-5550465226). The code is in [pull request #87](https://github.com/raunakkathuria/adlc/commit/77f285b3f1ab380bcb60062a768f9caf56508374), with [the Verifier's report](https://github.com/raunakkathuria/adlc/pull/87#issuecomment-5550493293). The rule that bugs go through the spec is [line 62 of `CONCEPT.md`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/CONCEPT.md#L62). Each step of the line runs from one short prompt, such as triage, spec, build, and verify. All of them are in [the demo shop's prompts folder](https://github.com/raunakkathuria/adlc/tree/2fba9c063f97813d754cf4f2103cd35a57da5b5a/prompts). The repo calls the ADLC the "automated development life cycle". This book says "agentic".

[^3]: [Issue #93](https://github.com/raunakkathuria/adlc/issues/93), [the spec pull request #94](https://github.com/raunakkathuria/adlc/commit/9ccc33d202a14257bd1d392bd387316f7d4dfc32), [the code pull request #97](https://github.com/raunakkathuria/adlc/commit/7b6a362e3d6647b7981de7c85d8c8689407f1247), and [the commit that added the delta to the spec](https://github.com/raunakkathuria/adlc/commit/91a9530b77d0e347671befee6d1c5347d8c40f50). The demo shop states this order in [line 52 of `CONCEPT.md`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/CONCEPT.md#L52). The step that failed is described in [the commit that finished it by hand](https://github.com/raunakkathuria/adlc/commit/99608a71794075ba5e72bd4f199fdaf82e10dfde), and the new instruction is in [this commit](https://github.com/raunakkathuria/adlc/commit/7eb157b64b958dbffe6d3ba60bdd4904fbdb4b1b).

[^4]: [The verdict in bold on issue #108](https://github.com/raunakkathuria/adlc/issues/108#issuecomment-5862264922) and [the count of build attempts on issue #85](https://github.com/raunakkathuria/adlc/issues/85#issuecomment-5550472645). The chain of issues is [issue #4](https://github.com/raunakkathuria/adlc/issues/4), [issue #19](https://github.com/raunakkathuria/adlc/issues/19), and [issue #29](https://github.com/raunakkathuria/adlc/issues/29), where [the line stopped](https://github.com/raunakkathuria/adlc/issues/29#issuecomment-5503774016).
