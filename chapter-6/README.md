# 6. Business rules outside the code

**Keep each business rule in one place, so that every system gives the same answer**

*Why a copy of a business rule drifts away from the rule. Why a rule split across systems has no owner. How every system, AI agents included, asks one rules engine for the answer. Which values belong in the rules engine, and which do not. Why every change to a rule must go through the same steps.*

<p align="center">* * *</p>

> "There should be one cohesive body of rules, enforced consistently across all relevant areas of business activity."[^1]
>
> The Business Rules Manifesto

A *business rule* is a decision that a company wants to make the same way everywhere, such as who pays which fee, or who may open an account. A rule uses business facts (Chapter 3). Business facts are the values that the company decides, such as a fee or a limit. When each system keeps its own copy of a rule, the copies drift apart. Then a customer, a partner, or an AI agent gets two answers to one question, and nobody can say which one is right.

So give each rule one home outside the code: a *rules engine*. A rules engine is a service that holds the rules as data and answers questions about them through an API. So the business rules are exposed as an API, like any other component. The API mandate of Chapter 5 applies to them too: every system, AI agents included, reaches the rules only through that API. Every system sends the inputs of a case and acts on the answer. Whoever changes a rule, the change must go through the same steps, with tests and review, before it reaches production.

Here is the model in four steps:

- **Keep each rule in one place.** The team that owns a rule writes it once, in the rules engine. No other system keeps a copy, in its code or anywhere else.
- **Every system asks the rules engine.** The app on a customer's phone, the payment service, and an AI agent all ask the rules engine through its API. Each one sends the inputs, such as the amount and the currency, and acts on the answer.
- **Stop two rules from giving different answers.** Inside the rules engine, two rules must never answer the same question. A check runs on every change to the rules, and it stops a change that adds a second answer. The check has no AI model in it, so it gives the same result every time.
- **Send every rule change through a pull request.** A compliance person starts a change in the rules engine's editor. A developer starts one in the rule files, which are kept in Git. Either way, the change must go through a pull request, tests, review, and staging before it reaches production.

Figure 6.1 compares the two ways to hold a rule. When each system keeps a copy, one copy can drift, and the answers differ. When every system asks one rules engine, all of them get one answer, and a change to the rule happens in one place.

![Figure 6.1. A rule copied into every system, or kept in one place.](figure-6-1.svg)

Figure 6.1. A rule copied into every system, or kept in one place.

## Copies of a rule drift apart

Think of a shop that charges a delivery fee. The rules that decide the fee live in the database. The shop's app also shows the fee to customers before they order. If no API serves the fee to the app, the app keeps its own copy of it, typed in from the design files.

Nothing checks the copy in the app against the rules in the database. So when someone changes the fee in the database, the app goes on showing the old fee. The app then shows one fee, and the shop charges another.

The app has a real need: it has to show the fee. But no test fails when the copy and the database drift apart.

A copy of a rule, or of the facts that it uses, is a second answer that nobody keeps up to date. To stop the drift, remove the copy. Keep the rule in one home, and let every other system ask that home through an API.

## A rule split across systems breaks too

A rule can also break with no copy at all, when its parts sit in different systems.

Picture the same delivery fee, this time with no copy. An order can pass through three systems, and each one can hold a part of the fee:

- The API logic adds the fee.
- The rules engine holds a *decision table* for the fee. In a decision table, each row is one case, with its conditions and its result.
- The payment service charges the fee.

Then no one system holds the whole decision of when to charge the fee. Each system does its own part, and the fee can still come out wrong, because no system owns the decision.

The API contract can hide the problem too. When an endpoint takes a decision, such as a fee, as an input, a developer who reads the contract cannot see where that decision is made.

So one home must hold the whole decision, not a part of it. The caller sends the inputs, such as the items and the delivery address. The rules engine returns the decision, such as the fee. The caller acts on that answer and does not decide the same question again before or after the call. When a service takes a decision as an input, ask which system made that decision.

## Every system asks the same rules engine

The rules engine is that one home. In the LEGO® terms of Chapter 2, it is one brick, and its API is the studs that every other brick connects to. A system that needs a rule does not read the rules engine's files or keep a copy. It calls the API, as it calls any other service, because the API mandate of Chapter 5 allows no other way in.

Payment checks show how a service asks. A payment service asks the rules engine before any money moves. When a customer asks to deposit money, the payment service sends the inputs to the rules engine: the customer's status, the currency, and the amount. The rules engine answers with a pass, or with an error that holds a code and a description. The payment service acts on the answer.

The web app and the mobile app (the user application layer of Chapter 3) must not hold a rule either. A rule in an app's code can change only when a new version of the app ships, so the test in Chapter 3 finds it in the wrong layer.

For an AI agent, the risk is a number from memory. An agent that writes a page must not write a fee or a limit from memory, because that number is one more copy, and nothing keeps it up to date. In the design, the agent asks the rules engine's API, as any service does, and uses the answer.

## Not every value belongs in the engine

When every system can ask the rules engine, a team may want to put every value in it. A rules engine is the right home only for the rules and facts that change when a person decides to change them. A useful split puts rules, facts, settings, and checks into three homes:

- **Business rules and business facts go to the rules engine.** These are the rules and the values that a regulator or a product owner can change, such as a fee, a minimum, or which customers may use a product. The facts register of Chapter 7 points each of these facts to its home in the rules engine, and agents ask the rules engine's API for decisions.
- **Settings that change while the system runs go to the database.** The system reads them there, and they can change without new code.
- **Checks that need live data stay in the service (the code that handles the request).** These checks hold locks, make a repeated request safe, and check that a price quote has not expired. They need the current state of an account, which the rules engine does not keep.

The payment checks are split the same way. The rules engine checks only the data in the request: the amounts, the currencies, and the rates. It needs no memory of earlier requests. The payment service should do the rest. It takes a lock, so that two requests cannot spend the same money. It makes a repeated request safe, so that a request sent twice has no extra effect. And it checks the time limit on a price quote.

There is one exception to the one-home rule: a *sanity check*, which refuses a value that cannot be right, such as a negative balance. A sanity check may repeat a rule at each layer, to stop *exploits* (attempts to profit from a gap in the checks). It does not count as a second copy of the rule. It only refuses an impossible value, and the rules engine still makes the decision.

## Two rules in one engine can conflict

Even with every rule in one rules engine, two rules inside it can give different answers to one question.

A *decision graph* joins several decision tables into one decision. Two decision graphs can answer the same question, such as where a product is offered. Then one graph is, in effect, a copy of the other inside the rules engine. When one graph changes and the other does not, the answer that a system gets depends on which graph it asks.

A check in CI (the checks that run on every pull request) can guard against such copies. The check finds any two decision tables or graphs that answer the same question, and it fails the build.

The check has no AI model in it, so it gives the same result on every run, whoever made the change. AI agents edit these rules too. They follow written guidelines, but an agent can miss an instruction, and the check in CI does not depend on the agent.

## Every rule change needs a pull request

The check in CI runs on a pull request, so it protects the rules only if every change arrives as a pull request.

Two kinds of people change rules. A compliance person, who knows what the law and the company require, edits a rule in the rules engine's editor. A developer edits the rule files in Git directly, by hand or with an AI agent. The design gives both of them the same steps:

1. **A pull request holds the change.** A change made in the editor must be copied into Git first, so that it arrives as files too.
2. **The existing tests run.** A rule that breaks a known case fails here.
3. **A developer reviews the change.**
4. **The change goes to staging.**
5. **The change goes to production** as a numbered release (a snapshot of the rules that does not change). Customers get the answers of the release in production, not of a Git branch.

The editor must not release a rule to production. Every production release must go through Git and its checks.

A change to a rule can break a customer's journey, as a change to code can. If a rule could be published from the editor, a change could reach customers with no test and no review.

## For leaders

Buy the rules engine, as Chapter 2 advises, but keep every rule as a file in your own Git, so that each change can be reviewed and recorded.

Decide who may change each kind of rule: a compliance person, a developer, or both.

Give each domain, such as payments, its own Git repository for its rule files, so that each team can change and release its rules on its own.

Pick one rule change from the last month. Ask to see its pull request, its test run, and the name of the person who approved it. If nobody can show you all three, the change skipped those steps, and the next one can too.

Chapter 7 asks why data and trust form the most important moat in the AI world.

---

[← Previous](../chapter-5/) · [Contents](../README.md) · [Next →](../chapter-7/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**

[^1]: Business Rules Group, ["The Business Rules Manifesto"](https://www.businessrulesgroup.org/brmanifesto.htm), version 2.0, edited by Ronald G. Ross, 2003, article 2.3.
