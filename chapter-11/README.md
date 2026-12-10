# 11. The non-negotiables of product development

**Which rules no team may change, and why they deserve the most time**

*Why a rule counts only when a check blocks the changes that break it. Which two parts no team may change, and which rules they hold. Why every check must be able to fail. Which rules are hard limits that no gain can buy. Why the list stays short, and why its checks go in before the line grows.*

<p align="center">* * *</p>

> "Continuous attention to technical excellence and good design enhances agility."[^1]
>
> Principles behind the Agile Manifesto

Chapter 10 gave a test: swap any build system, keep the standards, and expect a working result. It also said that every team shares two of the four parts, the Business Layer and the Verification Layer. The standards that those two parts hold are the *non-negotiables* of product development: the rules that no team may change on its own.

A rule is non-negotiable only when a check blocks every change that breaks it. A rule that lives only in a document does not hold, because nothing stops a person or an agent from breaking it. Some rules are also *hard limits*: legal, regulatory, and ethical duties. A change that breaks a hard limit is rejected, whatever it gains.

These rules deserve the most time, for two reasons. First, every build system reads the same Business Layer and passes the same checks, so one flaw in a rule or a check reaches every team. Second, agents make changes faster than people can read them, so the checks must be in place before the line grows.

Figure 11.1 shows the four parts from Chapter 10 again, from the top down, with the two non-negotiable parts marked. Each marked part lists the rules that it holds. The Business Layer is a white box because it holds documents and data, and the Verification Layer is blue because agents run its checks. The build systems and the line in the middle are each team's choice. The hard limits sit under all four parts, and they reject any change that breaks a legal, regulatory, or ethical duty.

![Figure 11.1. The two parts that no team may change.](figure-11-1.svg)

Figure 11.1. The two parts that no team may change.

Table 11.1 adds the check behind each rule. Each row names a rule and the check that blocks a change that breaks it. The first six rows are the rules in Figure 11.1, in the same order, with the hard limits last. The last two rows add money code and security, which the figure leaves out because every part must follow them.

Table 11.1. The non-negotiables, and what blocks a change that breaks each one.

| Kept by | Rule | What blocks a change that breaks it |
|-------|----------|----------|
| Business Layer | The code follows the spec. | The build check fails when a requirement has no test. |
| Business Layer | People can read and act on every document. | A readability check fails a document that is too hard to read. |
| Business Layer | Each business rule and each business fact lives in one place, outside the front end. | Code review blocks a change that writes a business fact into the front end. |
| Verification Layer | Every test fails before the code makes it pass, and a test that fails at random is a bug. | The Builder lists each test that it saw fail, and the person at Gate 2 reads the list. |
| Verification Layer | Code review, security review, the Verifier, and the quality station run on every change. | A security finding, a broken requirement, or a broken customer journey. A fixed score that is too low. |
| All parts, as hard limits | Legal, regulatory, and ethical duties. | The change is rejected before anything else is scored. |
| All parts | Money code follows strict rules. | Review and tests against the rules for money code. |
| All parts | Security. | A security review runs on every change, and a security finding blocks the merge. Chapter 18. |

## The code follows the spec

The first row of Table 11.1 is the rule that the others depend on. The demo shop from Chapter 8 writes it in one line of its `AGENTS.md` (the instruction file that every agent reads before it works):

> If the code and the spec disagree, the code is wrong. Fix the code, not the spec.[^2]

This rule is about the build. While an agent builds, it must not change the spec to fit its code, and it must not fill a gap in the spec with its own guess. The same file says that such a gap "is a finding routed to the Planner, not a licence to improvise". The Planner is the agent that writes the spec delta (the proposed change to the spec). Chapter 10 described a different case, where the inputs themselves gave a bad result. There, the fix went into the inputs, not into the code. Both cases follow one rule: the agent that writes the code never changes the inputs to fit its code.

A rule like this needs a check, or an agent in a hurry will break it. So in the demo shop, each requirement in the spec has an ID, and each test names the requirement that it checks. This link is called *requirement coverage*. The *build check* reads both lists. It is the one command with no AI model in it that decides whether the work is done. If a requirement has no test, the build check fails.

To test the build check itself, a test file was deleted on purpose. The build check failed at once, with the message "specified but never tested". It named the requirement that had lost its only test. So an agent that deletes a failing test to make the build green cannot hide what it did.

Requirement coverage proves that each requirement has a test. It cannot prove that the test checks the right thing. A test can name its requirement and still never fail, and the Verifier can catch such a test, as Chapter 14 shows. So the line needs both: the build check for a missing test, and the Verifier for a gap that a test cannot see.

## Write documents that people can read

The code follows the spec, so the spec must be clear. If a person cannot read a document in the Business Layer, that person also cannot see when the document is wrong. And every build that reads a wrong document makes the same mistake.

In one team, the documents in the Business Layer had grown long and hard to read. So the team wrote a standard for its documents. Each document is written for its reader. A feature spec, for example, is written for an engineer from outside the team, who has no context. Every claim in a document is a named decision, a named piece of evidence, or an open question that is marked as open.

Then a check enforced the standard. Its fixed rules fail a sentence of more than 30 words, and a text that needs more than nine years of school to read. A second check uses an AI model as a reader, to find what the fixed rules miss, such as a term that is never explained. The score says how many documents pass, such as "2 of 38". It never says how much of a document AI wrote, because the score measures whether a person can act on the document, not who wrote it.

The first run of the fixed rules passed only 2 of the 38 documents. In a sample of five documents, fixes then cut the problems that had to be fixed from 99 to 3.

The low first score shows what happens when a standard has no check. The documents grew for months with nothing to stop a bad one, so most of them failed on the first day of the check.

## Keep each business rule and fact in one place

Clear documents state the business rules and facts. Each one must then live in one place, so that every part of the product gives the same answer. Chapter 6 explains why business rules belong outside the code.

In one product, a hunt for bugs looked through the front-end code (the part of the product that runs in the customer's browser or app). It found business rules and facts written by hand, some of them copied into several files.

Each copy was written where the code needed the value. But every copy can drift from the real value.

After the hunt, the team made a rule: the front end shows the value that the API declares, and writes no business rule or fact of its own. The rule is one that code review must catch, because lint (a tool that checks code against fixed rules) cannot catch it. A finding of this kind blocks the change.

A rule that only people enforce depends on every person and every agent remembering it. So the rule sits in code review, which runs on every change, even the changes that agents make at night.

## Every check must be able to fail

The first three rows of Table 11.1 keep the inputs true. The next two rows are about the checks. A check has value only when it can fail, and when it fails for a real reason.

The first part of this rule is *red before green*. A test must fail (red) before the code is written, and pass (green) after it, because a test that passes at once may check nothing. The demo shop's instructions for the Builder agent say: "A test that passes the moment you write it is testing nothing."[^3] So the Builder lists each test that it saw fail before the fix. This list is the *proof of red*. The build check cannot see whether a test was red first, so the person at Gate 2, who approves the release, reads the list. This is the one row of Table 11.1 that a person enforces, not a check. On a path that later releases without a person at Gate 2, as Chapter 17 describes, a check must read the list instead.

The second part is that a test that fails at random is a bug. It is easy to call such a test "flaky", run it again, and move on. But a check that sometimes fails for no reason teaches people to ignore it, even when it fails for a real reason. The cause may also be in the product code, not in the test. So file each random failure as a bug, and fix it like any other bug.

A target for code coverage (the share of the code that the tests run) is not a non-negotiable. A test can run a line of code without checking what it does. So the rule is a test for every requirement, seen failing first. A team may keep a minimum coverage number to find code with no tests at all, but the number is never the target.

## Four checks run on every change

Once the tests can be trusted, the change goes to the checks that did not build it: code review, security review, the Verifier, and the quality station. The quality station is the last check before Gate 2, and it scores each page for performance (speed) and for accessibility. The rule is that every team runs these checks on every change. A team may choose how it runs them, but it may not skip them.

Not every finding can block a change. A check with no AI model in it, such as a test or a score with a fixed minimum, blocks a change when it fails. For example, a page whose score for performance or accessibility falls below its minimum is blocked. Most findings from an AI model only add a comment, because a model's judgment can change from run to run. Table 11.1 lists the model findings that still block a change. They are a security finding, a broken requirement, a broken customer journey, and a business fact in the front end.

## Legal, regulatory, and ethical limits always win

Most checks send work back to be improved. A hard limit is stricter. A change that breaks a hard limit is rejected, and no gain elsewhere can make up for it.

Chapter 10 explained that the Business Layer holds the goals, such as how many visitors sign up. A build system may make several versions of a page and give each one a score against that goal. The score can combine several measures, such as sign-ups, speed, and tone. Legal, regulatory, and ethical duties are not part of that score. A version that breaks one is removed before any score counts. If a duty were only one part of the score, a large gain in sign-ups could make up for a small breach of the law. A hard limit removes that trade. "No version is good enough" is then a valid result, and the work goes back to a person.

Legal text needs a rule of this kind. The terms that customers agree to must be copied word for word from their source, and never written by an agent. A check enforces the rule by comparing each character of the page with the source.

Money code is not traded against a goal either. It follows strict rules. The demo shop stores every price as a whole number of cents. Another common choice is exact decimal numbers. Neither uses a floating-point number. A floating-point number rounds in small ways: 0.1 plus 0.2 does not come out as exactly 0.3. A good design for money code goes further. Every change to a balance is recorded, and each input is checked before anything is written. A write that runs twice has the same result as a write that runs once. So a retry can never pay a customer twice. Payments are also a protected path (a risky part of the product that needs more checks, not fewer).

Security gets the same strict treatment, and it needs a chapter of its own, Chapter 18.

## Keep the list short, add checks early

A list of non-negotiables helps only while it stays short. Each new rule makes every build harder to pass. And agents follow written rules closely, so a rule written for one case is also applied in cases where it does not fit.

Agents built the website from Chapter 10 three times. After each build, a person added a new rule to the agents' instruction file, to stop the last mistake from happening again. After three builds, the rules told the agents how to build, not only what to build. Chapter 10 explained that a spec says what and why, never how. The rules had crossed that boundary, and the team asked for guidance that was less strict. A rule written from one mistake catches only that mistake, so write rules that say what good looks like, which catch the whole class.

Keep a short *floor* of checks (the minimum that every repo must pass). A good floor is tests, lint, a type check or a build, no secrets in the code, and review before merge. As one team's notes point out, a floor helps only if every repo can meet it. Every stack can already meet these checks, so no team can say that the floor does not fit.

Bring in each new check in the three steps of Chapter 5. It blocks changes in one pilot repo, it only reports in the other repos, and then it blocks changes in every repo.

A check that keeps the spec and the code together starts to block only after a person has reviewed the spec. If the spec is still wrong, a check against it would only enforce the mistakes in it.

The steps decide when a check starts to block. They do not mean that the check comes late. The check should exist from the first day, so that it reports the problems while they are few. The readability check came after the 38 documents, and only 2 of them passed. A line that makes many changes each day, with nothing to report the bad ones, fills up with problems faster than people can fix them.

## For leaders

Ask which check blocks each rule today, and start with security: which check blocks a security finding? Expect a new check to fail most of the work on its first run. The readability check passed only 2 of 38 documents. Plan the time to fix what it reports.

The person at Gate 2 enforces one rule by hand: the proof of red. Give that person the time to open it for every change, because a quick click does not open the proof.

Name your protected paths, such as payments, login, balances, and data migrations, and give them more checks than other parts. They may run without a person only after a higher bar of evidence, which a person approves.

No goal, such as more sign-ups, outweighs a legal, regulatory, or ethical duty, so accept "no version is good enough" as an answer.

Chapter 12 asks how these standards, and the team's judgment, reach every agent and every team.

---

[← Previous](../chapter-10/) · [Contents](../README.md) · [Next →](../chapter-12/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**

[^1]: [Principles behind the Agile Manifesto](https://agilemanifesto.org/principles.html), 2001.

[^2]: The demo shop's [`AGENTS.md`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/AGENTS.md). [Line 17](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/AGENTS.md#L17) says that the code is wrong when it disagrees with the spec. [Line 57](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/AGENTS.md#L57) sends a gap found while building to the Planner, and [line 49](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/AGENTS.md#L49) stores money as whole cents. The build check prints "specified but never tested" at [line 146 of the requirement coverage script](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/scripts/req-coverage.mjs#L146).

[^3]: [Line 16 of the Builder's instructions](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/prompts/build.md#L16). The repo still uses the old name "Executor" for the Builder.
