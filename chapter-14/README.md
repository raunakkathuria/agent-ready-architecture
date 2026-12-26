# 14. The Independent Verifier

**Why you need an independent Verifier**

*Why the Builder agent cannot check its own work. How a separate agent, the Verifier, checks each feature against the spec. Why passing tests can still hide a broken product. Which findings block a change, and which only add a comment. What the checks cost, and how they earn trust.*

<p align="center">* * *</p>

> "The first principle is that you must not fool yourself—and you are the easiest person to fool."[^1]
>
> Richard Feynman

In the pens bug of Chapter 9, every test passed after the fix, and the Verifier still checked the change. The line needs that check because the Builder agent that built a change is a poor judge of its own work. The Builder checks the work with the same logic that it used to build it. People have the same problem. A developer trusts their own code, and that is why teams have testers. AI agents need the same kind of outside check.

All the tests can pass, and every requirement can have a test, while the product still does the wrong thing. For this reason, a separate agent, the **Verifier**, checks each feature against the spec. The Verifier starts in a new session, so it has not seen the Builder's work or notes. It reads the spec first, before the code. Then it uses the running product the way a customer does.

Not every finding can block a change. A check that does not use an AI model, such as a unit test or a functional test, blocks the change when it fails. Most findings from an AI model only add a comment. Four kinds of model findings still block a change: security problems, broken requirements, business facts written into the front end, and problems that the Verifier finds by using the product.

Figure 14.1 shows where the Verifier works on the line. At Gate 1, a person approves what to build, including the spec delta that the Planner wrote. The Builder then writes the code, and four checks look at the result: the build check, the Verifier, the reviewer, and the quality station (the last check before Gate 2). The reviewer does both reviews from Chapter 11, the code review and the security review. At Gate 2, a person approves the release to production. This chapter is mostly about the Verifier, the one check of the four that uses the product as a customer does.

![Figure 14.1. The assembly line, and the two points where a person decides.](figure-14-1.svg)

Figure 14.1. The assembly line, and the two points where a person decides.

As on a line in a factory, when a check blocks a change, the change goes back to the station that can fix it. It moves on only after the fix.

## A passing build can still hide bugs

A customer types "mug" into the search box of an online shop, and the shop shows nothing. Then the customer types "book-1", the code on a notebook's label. Again, the shop shows nothing. But the shop sells both items.

I added this bug on purpose to the demo shop from Chapter 8, to test whether the Verifier would find it. The endnote links to each file in this story.[^2]

The spec said that search must match an item's name or its code, and that upper and lower case must not matter. But the code checked only the name, in the exact case:

```js
return all.filter((item) => item.name.includes(query));
```

Every check was green. All 14 tests passed. Each of the 9 requirements in the spec had a test, so requirement coverage (Chapter 11) was complete. Requirement coverage is not code coverage. It only counts whether each requirement has a test. The build check from Chapter 11 said that the work was done.

The only test that searched for an item looked for "Mug", with a capital M:

```js
const { status, body } = await get('/api/items?q=Mug');
```

That was the one search that the code handled. The test was written from the code, not from the spec, so it agreed with the code.

The Verifier read the spec before it opened any code. From the spec, it wrote its own searches: `mug`, `book-1`, and `BOOK-1`. On the running shop, each one returned an empty list. Its report put the lesson in one line: "Coverage counts whether somebody wrote a test; it cannot read what the test asserts." Figure 14.2 shows the two checks side by side.

![Figure 14.2. The build passed, but the search was broken.](figure-14-2.svg)

Figure 14.2. The build passed, but the search was broken.

If the Verifier read the code first, it could expect what the code already does, and miss the bug. The test for "Mug" made the same mistake. That is why the Verifier starts from the spec and uses the product the way a customer does.

## A test can pass without checking anything

The search test checked the wrong case. A test can also check nothing at all.

Some customers use a screen reader (a program that reads the page aloud). One change asked the page to announce changes to those customers. For example, when an order changes the stock of an item, the page should announce it.

The Builder wrote a test for that example. After an order, the test checked that the page said "3 items match". But the page said "3 items match" before the order too. An order changes the stock of an item, not the number of items that match a search. The text did not change, so this check could never fail.

The Verifier did not trust the test. It placed a real order on the running shop. The stock of mugs dropped from 47 to 46, and the number of matching items stayed at 3. The Verifier reported that the change did not do the one thing it was meant to do. So the line held the change back, and it was never merged.[^3]

The build check can tell you that a test passed. It cannot tell you whether the test checks anything useful.

## The Verifier also finds gaps and checks standards

The Verifier does more than run its own tests. It does two more things:

- It looks for gaps between the spec and the product, and
- It checks the company's quality standards.

A gap between the spec and the product is called *feature drift*. Drift has two sides. *"Missing*" means that the product does not meet a requirement in the spec, like the broken search. *"Extra*" means that the product has a behavior that no requirement asks for.

Most reviews skip the extra side. In the search story, the Verifier also listed what the shop did that the spec never mentioned. It found a whole web page, although no requirement mentioned a browser. It also found an error message that sent the server's internal error text back in its response, where a customer could see it. The report said that these were not bugs, but nobody had chosen them either. Each was a decision that the code made, because the spec said nothing.

The Verifier sends its findings to the Planner, not to the Builder, because the spec is often the cause. This holds even when only the code is wrong, so that the spec is always checked first. The demo shop's design notes say: "If the spec was silent or wrong, more code will not fix it."[^4] The Planner writes a new spec delta, and the change goes back to Gate 1, where a person approves it again.

A feature can also match its spec and still break a rule that every feature must follow. So the Verifier checks the company's standards too. On the three-repo feature from Chapter 9, the Verifier checked four things, the way an architect signs off on a building:

- The feature matches the spec delta.
- It follows the golden path (the one standard way to build, deploy, and run a service).
- Money is stored as exact decimals, and a change to a protected path, such as payments, login, or balances, passes the extra checks that such paths need.
- The tests and the security checks pass.

If one had failed, the work would have gone back to the Planner, and then to Gate 1. A standard helps only when a check can answer it with yes or no, such as "money is stored as exact decimals". Chapter 11 covers the standards themselves.

## Tests cannot tell good fixes from bad

The Verifier is not the only independent check on the line. The reviewer (the code reviewer from Chapter 13) is a second one. The Verifier checks a whole feature against the spec. The reviewer reads the code of each change, so it can see problems in how the code is written, including security problems.

A customer orders 25 mugs. The shop rejects the order, because one order can have at most 20 units of an item. But the stock count still drops from 47 to 22. Nothing was sold, and 25 mugs are gone from the count.

I added this bug on purpose too, to see how the agents would fix it.[^5] Here is the code with the bug:

```js
if (qty > item.stock) return { ok: false, reason: 'insufficient_stock' };
item.stock -= qty; // reserve the units
if (qty > MAX_UNITS_PER_ORDER) return { ok: false, reason: 'over_limit' };
```

The second line takes the mugs out of stock before the third line can reject the order. The bug got two fixes. Fix A moved the second line below the third. Fix B left it where it was and put the mugs back when the third line rejected the order. Each fix added three tests for the bug, so the shop then had 17. Both fixes passed all 17, so the build check could not choose between them.

But Fix B leaves a trap. The stock still changes in the middle of the decision. The next person or agent who adds a check must remember to put the stock back, and no test would notice if they forgot.

The reviewer saw the difference. It started in a new session, so it had not seen how the fixes were made. The reviewer approved Fix A and asked for changes to Fix B, because "this compensates for the bug rather than removing it". Fix B broke nothing yet, as the review admitted, but the decision rested on a rule that the shop's repo already had in writing: "Fix the cause, not the symptom."

Tests check what the code does today. They cannot see whether a fix removed the cause or only hid it. For that, you need a reviewer that did not write the fix, and a written rule that it can apply.

## Use a reviewer model from another provider

A reviewer that uses the same model as the Builder can still be biased toward the work, even in a new session, because both come from the same training. The same risk applies to another model from the same provider, such as Anthropic or OpenAI. For this reason, the reviewer should use a model from a different provider.

In the demo shop's repo, Claude Code (a coding tool that runs Anthropic's models) wrote every commit of a new feature. The feature lets the line run on a laptop instead of a build server. Then Codex (a coding tool that runs OpenAI's models) reviewed it. Codex did not read Claude Code's own description of the work. It found six problems, and two of them had passed two earlier reviews made with Claude Code.

Then Codex reviewed the fixes, and it found that one fix had broken the feature. After that fix, the feature failed every time, just before its last step. All 231 tests still passed, because no test covered that step.[^6]

The demo shop now has two rules for reviews. First, the reviewer must use a model from a different provider than the Builder. When the line runs on a laptop, it refuses to start if it cannot show that the two providers differ. The same rule should hold when the line runs in CI. Second, no reviewer reads the Builder's own report of the change, because "An author's account of their own change is the one input that makes a reviewer agree with it."

## Every finding needs an answer

Both the Verifier and the reviewer write findings. A finding changes nothing if no agent or person on the line has to answer it.

A pull request in the demo shop shows what happens then. It fixed a security problem called *stored cross-site scripting*, or XSS, which a scheduled run had found, as Chapter 15 describes. In stored XSS, a script hidden in saved data, such as an item's name, runs in other customers' browsers.

The reviewer found one more place with the same problem and asked for changes. But the review was only text on the pull request, and no station on the line read it. Nothing happened until a person read it, hours later, and asked the line to revise the work. When the line rebuilt the change, the reviewer asked for changes again. This time nobody acted on the review, and a person merged the pull request.[^7]

A question about the spec was lost in the same way. One review of the mug fixes also noted a question, outside the fix. When a customer orders 21 pens and only 8 are in stock, which reason should the shop give? The spec did not say. The question sat in a saved review, where nobody had to answer it. It came back weeks later as a new bug: the pens bug that Chapter 9 followed.

In the book's design, every finding gets an answer. A finding that blocks a change sends the work back automatically. The Verifier's findings go to the Planner, and then to Gate 1. The reviewer's findings go to the Builder. Any other finding needs a written answer from the Builder: fix it, or say why not. As Chapter 9 described, the line retries failed work at most twice, and then it asks a person.

The demo shop does not follow this design yet. There, only the Verifier's verdict sends work back by itself.

## Only some checks can block a change

Whether a finding blocks a change depends on the kind of check that made it. A check with no AI model in it gives the same result every time. That makes it a safe judge of a narrow question. A model sees more, but its judgment changes from run to run.

The quality station from Chapter 8 is a different check from the Verifier. It uses both kinds. First, Lighthouse (an automated page checker) scores each page. A score below 90 for accessibility or 80 for performance blocks the change. Then an AI agent reviews the page for usability, and its findings only add comments.[^8]

On the same pull request as the test that could never fail, Lighthouse gave accessibility a perfect score of 100. The agent still found two problems for customers who use screen readers. On Apple devices, the list of items was read out as loose pieces, not as a list. And the page read the whole list aloud again on every key press in the search box. The perfect score had missed both.

In one team, a model checked documents for readability. It found real problems that the fixed rules missed. But only 62% of its findings appeared again when it ran a second time. Since then, a finding counts only when two model calls agree on it.

So most model findings only add a comment. Four kinds block a change: security problems, broken requirements, business facts written into the front end, and problems that the Verifier finds by using the product. A business fact in the front end blocks because its copy drifts from the real value, as Chapter 11 showed. A problem that the Verifier finds blocks the change because that problem reaches the customer. The Verifier uses the product in a real browser, through a tool that drives the browser the way a customer does.

A person can override a security finding or a broken requirement with a written reason. Any other check that uses an AI model only comments until it earns the right to block. Its findings must be right often enough over an audit period (a set time in which people check each finding).

The demo shop blocks on less than this. There, only the build check, the Lighthouse scores, and the Verifier's verdict block a change so far.

## For leaders

Two decisions belong to you. The first is the standard that the quality station scores each page against. The second is that the one who builds the work never controls the check that judges it, because the one who did the work is a poor judge of it. As Chapter 13 put it, a factory's quality inspector does not report to the line supervisor.

Require an answer to every finding, from a named person or agent.

The Verifier adds little time to each change. On the pens bug from Chapter 9, its report arrived about a minute after the code pull request opened.

Measure customer journeys (a customer's goal and its main steps, such as signing up and placing a first order), not test counts. In the search story, all the tests passed while the search was broken.

Let a check that uses an AI model block a change only after its findings have been right often enough. A model's judgment changes from run to run, so it must earn that trust first, for one part of the product at a time.

Chapter 15 asks who tests the whole product after the release, with fresh eyes.

---

[← Previous](../chapter-13/) · [Contents](../README.md) · [Next →](../chapter-15/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**. The [paperback](https://www.amazon.com/dp/B0HXFSWSWS) and the [Kindle edition](https://www.amazon.com/dp/B0HXFZ4DN3) are on Amazon.

[^1]: Richard Feynman, ["Cargo Cult Science"](https://calteches.library.caltech.edu/51/2/CargoCult.htm), a talk to graduating students at Caltech in 1974.

[^2]: The search story, at one fixed commit of the public demo shop: [the search requirement](https://github.com/raunakkathuria/adlc/blob/c01be7e40b5e1b42b3edb9443fd17b44f2b347f9/spec/catalog.md#L24-L30), [the search code](https://github.com/raunakkathuria/adlc/blob/c01be7e40b5e1b42b3edb9443fd17b44f2b347f9/app/server.mjs#L41), [the test that searched for "Mug"](https://github.com/raunakkathuria/adlc/blob/c01be7e40b5e1b42b3edb9443fd17b44f2b347f9/test/catalog.test.js#L28-L34), and [the Verifier's report](https://github.com/raunakkathuria/adlc/blob/c01be7e40b5e1b42b3edb9443fd17b44f2b347f9/artifacts/expected/01-verify-catalog.md). The report is a real agent run, saved unchanged.

[^3]: [The test that could never fail](https://github.com/raunakkathuria/adlc/blob/e2cc86cc0141507dfc4ea7e348eca38af213e22d/test/catalog.test.js#L286-L293) and [the Verifier's report on pull request #55](https://github.com/raunakkathuria/adlc/pull/55#issuecomment-5519078012).

[^4]: [Line 44 of the demo shop's `CONCEPT.md`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/CONCEPT.md#L44). The repo still uses the old name "Executor" for the Builder.

[^5]: The stock story, at the same commit as the search story: [the bug report](https://github.com/raunakkathuria/adlc/blob/c01be7e40b5e1b42b3edb9443fd17b44f2b347f9/issues/001-rejected-order-eats-stock.md), [the code with the bug](https://github.com/raunakkathuria/adlc/blob/c01be7e40b5e1b42b3edb9443fd17b44f2b347f9/app/server.mjs#L58-L62), and [Fix A](https://github.com/raunakkathuria/adlc/blob/c01be7e40b5e1b42b3edb9443fd17b44f2b347f9/artifacts/expected/03-fix.diff). The reviews are [the review of Fix A](https://github.com/raunakkathuria/adlc/blob/c01be7e40b5e1b42b3edb9443fd17b44f2b347f9/artifacts/expected/04-review.md) and [the review of Fix B](https://github.com/raunakkathuria/adlc/blob/c01be7e40b5e1b42b3edb9443fd17b44f2b347f9/artifacts/expected/05-review-of-the-naive-fix.md). Both are real agent runs, saved unchanged. The rule is [line 33 of `AGENTS.md`](https://github.com/raunakkathuria/adlc/blob/c01be7e40b5e1b42b3edb9443fd17b44f2b347f9/AGENTS.md#L33).

[^6]: [The review by Codex on pull request #102](https://github.com/raunakkathuria/adlc/pull/102#issuecomment-5683888443) and [the commit that fixed the broken fix](https://github.com/raunakkathuria/adlc/commit/dcfa87cbaea97c2aa337626155a163ea58703e54). The provider rule is in [the notes for the laptop driver](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/local/README.md#L63-L64), and the rule on the Builder's report is in [the review instructions](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/prompts/review.md#L9).

[^7]: [Pull request #79](https://github.com/raunakkathuria/adlc/commit/352809e5ad580e712a17ed78fdaa704273ad2b66), [the request to revise the work](https://github.com/raunakkathuria/adlc/issues/76#issuecomment-5543123010), and [the second review](https://github.com/raunakkathuria/adlc/pull/79#issuecomment-5549338016).

[^8]: [The minimum scores in `quality.yml`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/.github/workflows/quality.yml#L85-L86) and [the quality report on pull request #55](https://github.com/raunakkathuria/adlc/pull/55#issuecomment-5508929243).
