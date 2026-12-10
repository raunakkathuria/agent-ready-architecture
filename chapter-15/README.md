# 15. Finding bugs that nobody thought of

**Why you need an agent that tests the live product with fresh eyes**

*Why the tests that a team writes miss the problems that the team never thought of. How a discovery agent uses the live product like a new customer. Why a bug counts only with proof. How a finding goes back into the line. Why discovery gives advice and never blocks a change.*

<p align="center">* * *</p>

> "Program testing can be a very effective way to show the presence of bugs, but is hopelessly inadequate for showing their absence."[^1]
>
> Edsger W. Dijkstra

Chapter 14 showed the checks that run before a release. The Verifier checks one change against its spec. But customers use the whole product, not one change at a time. Some problems appear only when a real customer uses it, in a place and in a way that nobody planned for.

So a separate agent, the *discovery agent*, uses the live product like a new customer. It knows nothing about the code, and it remembers nothing from its last run. It runs on a schedule, nightly or daily, and reports bugs and screens that confuse customers.

A bug counts only with proof. Usually, the proof is a test that the line writes for the finding. The test must fail on the live product. Each finding becomes a new issue, and it goes through the line like any other change. Discovery gives advice, but it never blocks a change. It has no spec of its own to block against, so its findings must first become issues and tests.

Figure 15.1 shows this flow from the top down. A cheap model sorts the agent's findings, and a test for each likely bug runs against the live product. If the test fails, the bug becomes a new issue for the line. If the test passes, the finding is closed with its report. If the test cannot run, the result is inconclusive, never a pass. At the bottom, discovery only advises, and tests with no AI model in them block a change.

![Figure 15.1. A bug counts only when a test proves it.](figure-15-1.svg)

Figure 15.1. A bug counts only when a test proves it.

## Tests miss what nobody thought of

A team's tests check the cases that the team thought of, and only those.

Tests usually call the product in the ways that its builders already use. A new customer may use the product in ways that nobody planned, and find defects that no test looked for.

So an agent or a person who did not build the product must also use it, as a stranger would. That job is discovery. The Verifier cannot do it, because the Verifier starts from the spec of one change. A discovery agent starts from the whole product.

## The agent explores like a new customer

A discovery agent does not follow a test script that lists each click, because a stranger would not. The agent gets a *customer journey*, written as a skill: a goal and its main steps, such as signing up and placing a first order. The journey sets where the agent goes, and the agent chooses what to try on the way. It tries odd inputs, presses a button twice, and uses a name with an emoji. On a live product, the agent uses only accounts that are marked as test accounts, so no real money moves.

The agent also stays random on purpose. Each run behaves like a new customer who has never seen the journey. So two runs can find different things: one run recorded two usability problems, and the next recorded none. Chapter 14 showed that a model's judgment changes from run to run. That is a weakness in a check that blocks a change, but it helps discovery, because real new customers differ too.

Where the customer is also matters. Some problems appear only in one country, such as a wrong currency, or an outside service that times out from one place. So a discovery agent can run the critical journeys from the countries where most customers are. When it hits the same service error from one country again and again, it files an issue with screenshots, and the finding becomes a test. No engineer on call has to be paged.

A discovery agent needs a strong model, because it must judge what a customer would find wrong, with no spec to compare against. Chapter 13 explained why the strongest models go where mistakes are hardest to catch.

## Report a bug only with proof

A discovery agent that reports everything it suspects soon loses its readers. In one team, the first version of the discovery agent filed each finding as an issue at once. Most of the "bugs" came from the test tools themselves, such as a button that the tool could not find, or from steps that no real customer takes. Soon the team stopped reading the issues.

The team fixed this with one rule, that a bug is real only when a test reproduces it. Each finding now goes through two steps before a person sees it. First, a cheap model sorts the findings and drops those that are clearly not problems in the product. Then a stronger model writes a test for each likely bug and runs it against the live product. If the test fails, the bug is confirmed. If the test cannot run at all, the result is "inconclusive", never a pass.

A finding that does not reproduce is not thrown away. The demo shop from Chapter 8 closes it with the full report attached. If someone reports the same problem again, triage reopens it with both reports, and the line tries again to reproduce it. In the words of the demo shop's design notes, "two independent sightings become the evidence the first run lacked."[^2]

A team stops reading a report that is often wrong, and then it also misses the findings that are right. The proof rule keeps the reports worth reading.

## Each finding becomes a new issue

No agent fixes a finding on the spot. The finding becomes a new issue and enters the line like any request. Triage decides what kind of work it is, as Chapter 8 showed. A confirmed bug gets a failing test. Every finding goes through Gate 1 and gets a spec delta, like any other change.

The demo shop shows a finding that was not a bug yet. At the time, its line explored the main branch on a schedule. One run found that the names and codes of items were written into the page without escaping. Escaping turns the special characters of a text into plain text, so that a browser shows the text and never runs it as code. Without escaping, the page was open to the stored cross-site scripting from Chapter 14. But no attacker could reach the problem yet, because customers cannot edit items. So triage did not treat the finding as a bug to reproduce; it sorted it as a change to make the product safer.

The issue still went through the whole line. Seven minutes after the run filed it, the Planner's spec delta was waiting at Gate 1. The first delta covered four places on the page. The spec reviewers found two more, and the person at Gate 1 passed them to the Planner. So the final delta covered all six. Chapter 14 described what the reviewer then found in the code.[^3]

Not every finding has one right answer. A crash has a right answer, so a test can prove it and the line can fix it. A page that works but confuses customers has no right answer that a test can check. If an agent fixed that page on its own, it would be making a product decision with no spec behind it. So a confusing page also gets a spec delta, and a person decides at Gate 1. Every kind of finding follows the same path.

A line that files its own issues could also keep itself busy forever. The demo shop later switched its exploration to start by hand, because each scheduled run started new work every morning. Chapter 9 described the stop rule that limits this loop: an issue that the line filed may start work, but an issue filed by that work waits for a person.

## Discovery advises, and never blocks a change

Because every finding goes through the line, a discovery agent only gives advice. A daily hunt for bugs can end with "can release" or "hold". The person who decides on the next release can use that advice. The findings become issues. The hunt never blocks a change by itself.

Chapter 14 explained that some findings from an AI model block a change, such as a broken requirement that the Verifier finds. Those findings are checked against the spec of the change. A discovery agent has no change to block and no spec to check against. Its finding is a judgment until a test proves it.

So two kinds of check split the work. The discovery agent finds problems. Each confirmed problem becomes a *fixed test*. A fixed test is a test with no AI model in it that gives the same result every time. The fixed tests run in CI on every change, and they block a change when a known bug comes back. A bug that discovery finds once should never need to be found again.

## For leaders

Run a discovery agent against production, on a schedule, on the journeys that matter most to your customers. It finds problems that your customers would otherwise report. Budget for a strong model, because the agent judges what a customer would find wrong with no spec to compare against.

Do not accept a bug report without proof: a test that fails on the live product. A team that gets many false reports stops reading all of them.

Keep discovery as advice, and let only the fixed tests block a change.

A confusing page is a product decision, not a bug to fix. Send it through a spec delta to the person at Gate 1, so that no agent decides alone what your product should do.

Chapter 16 asks how the system can also fix the cause of each fault, and get better on its own.

---

[← Previous](../chapter-14/) · [Contents](../README.md) · [Next →](../chapter-16/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**

[^1]: Edsger W. Dijkstra, ["The Humble Programmer"](https://www.cs.utexas.edu/~EWD/transcriptions/EWD03xx/EWD340.html), his Turing Award lecture, 1972.

[^2]: [Line 60 of the demo shop's `CONCEPT.md`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/CONCEPT.md#L60).

[^3]: The scheduled run filed [issue #76](https://github.com/raunakkathuria/adlc/issues/76). An earlier finding on the same pattern was [issue #57](https://github.com/raunakkathuria/adlc/issues/57). The spec delta is [pull request #77](https://github.com/raunakkathuria/adlc/commit/8a6fff065bf80df5ba81e00918559cb5be960b1d), and the code is [pull request #79](https://github.com/raunakkathuria/adlc/commit/352809e5ad580e712a17ed78fdaa704273ad2b66). The change to a manual start is explained at [lines 10 to 12 of `quality.yml`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/.github/workflows/quality.yml#L10-L12).
