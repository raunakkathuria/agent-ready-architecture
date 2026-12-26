# 4. API-first architecture

**What API-first means, and why agents need it**

*What an API contract is, and why it comes before the code. How agents build both sides of a feature at the same time. Why every consumer, from a web app to an AI agent, calls the same API. Why errors belong in the contract. How a stable contract lets you rebuild what sits behind it.*

<p align="center">* * *</p>

> "We knew that designing APIs was a very important task as we'd only have one chance to get it right."[^1]
>
> Werner Vogels

API-first means that the API contract is approved before anyone builds. The API contract is the written description of the calls that an API offers: what each call takes, what it returns, and which errors it can give. In the LEGO® comparison of Chapter 2, the contract is the studs on a brick (the part that other bricks connect to). The order matters too. When the code comes first and the contract is written afterwards, the contract only describes what the code happens to do. This book calls that *API-last*.

The contract matters more when agents build. The agents that build the API, the web app, and the mobile app often work in separate repos. They share no session, so the contract is the one thing that they all read. AI agents also call APIs themselves, and they usually follow the contract as it is written. For both reasons, the contract must be one shared description that changes only when a person approves the change. Every *consumer* (any program that calls the API) then uses the same API.

Here is the whole process in five steps:

- **Write the contract.** Before anyone writes code, an agent or an engineer writes the API contract. It names each call, its inputs, its answers, and its errors. For an HTTP API, the standard format is *OpenAPI* (a file format that both people and programs can read).
- **A person approves the contract.** A person reads the contract and answers every open question in it, before any code exists. The contract is part of the spec delta (the proposed change to the spec from Chapter 3). The person approves both together at *Gate 1* (Chapter 8), the point where a person approves what to build. The book's design and the demo shop both work this way.
- **Build the API and the apps from the contract.** The agents that build the API and the apps that call it all start from the same contract, at the same time. No agent waits for another agent's code.
- **Test each part against the contract.** Tests call the API over HTTP, the way every consumer calls it. If the API does not do what the contract says, the build fails.
- **Change the contract only through the spec.** If a build shows that the contract must change, no agent changes it on its own in the code. The change goes back to the spec as a new spec delta, and a person approves it again at Gate 1.

Figure 4.1 puts the five steps into two halves: approve the contract while no code exists, then build against it. Every consumer calls the same API, and no consumer reaches what sits behind it in any other way. Behind the API sit the services and the business rules (Chapter 6). Business rules are the company's decisions, such as who pays which fee.

![Figure 4.1. Approve the API contract first, then build.](figure-4-1.svg)

Figure 4.1. Approve the API contract first, then build.

## Agree on the API before writing code

The first two steps happen before any code exists, and the demo shop shows both.[^2] It keeps its API contract inside the spec, as numbered requirements with examples.

A request asked for a price filter, so that customers could see everything up to a chosen price, alongside the search that the shop already had. An agent wrote a spec delta with a new call: `GET /api/items?max_price={cents}`. Two review agents read the draft and listed the questions it left open. What should the API do with an empty value? With `'+10'`, `'1e3'`, or `' 10'`? With the same value given twice?

A person answered each question before any code was written:

- The value is a whole number of cents, so it must match `^\d+$`;
- An empty value is refused, like any other value that does not match;
- An item priced exactly at the limit is included;
- A value given twice is refused, because the API must not guess which one the customer meant.

Every refusal gets the same answer: the status `400` with `{"reason":"invalid_max_price"}`. The person also asked for an example of a borderline value, "so two people implementing this independently cannot disagree".[^3] Then the person approved the contract at Gate 1.

Only then did the build start. Another agent wrote the code and one test for each example in the contract. Each test calls the API over HTTP, as the page or any other consumer would. The test for an empty value asks for `/api/items?max_price=` and expects the `400`:

```js
const { status, body } = await get('/api/items?max_price=');
```

All the tests passed, and a person merged the code.

Each of those questions needed an answer from someone. If the contract had left them open, the agent that wrote the code would have answered them inside the code, where nobody reviews the choice. If two agents had built two sides of the feature, each could have chosen a different answer. API-first moves these choices to the one place where a person sees them. The tests then hold the code to the approved answers, from the outside. The demo shop's rules give the reason for testing through HTTP: "A test that reaches past the interface can pass while the product is broken."[^4]

## Agents build both sides from one contract

The demo shop keeps the API and its page in one repo. A larger system often splits them: the API in one repo, the web app in a second, and the mobile app in a third. When the contract is approved first, the agents in all three repos can start at the same time.

The line of Part 2 is designed to work this way. When a feature needs an API change, the contract is approved as part of the feature's design. The web and mobile tasks then start from the contract. They do not wait for the API's code.

Three rules make this work:

1. **Every link between two repos is a named contract.** The contract must exist before the work that depends on it starts. If planning cannot name the contract, the tasks cannot run at the same time.
2. **The contract lives in one place.** Each repo links to it and never keeps its own copy, because copies of one contract drift apart.
3. **Each app gets code generated from the contract.** This code calls the API for the app, and it is generated before work on any screen starts. If an app then calls the API in a way that the contract does not allow, the app does not build.

The reason for the rules is the way agents work. An agent in the mobile repo shares no session with the agent in the API repo. It cannot ask the other agent what a field means, or whether a value can be empty. The contract must answer those questions, or each agent guesses.

## Fix a wrong contract in the spec

A contract that is approved before the build can still turn out to be wrong. You can change it during the build, but you change it in the spec first, not in the code. The change goes back to the spec as a new spec delta, and a person approves it at Gate 1 before anyone builds it.

In one build, the team found a security need that the approved contract had missed. The team did not change the API's code on its own. It wrote the change into the spec first. From there, the change became new tasks for the web app and the mobile app, so every side changed together.

Never change only one side, such as the API alone. A change like that would break every consumer that was built for the old contract.

So API-first is not a *waterfall* process, where every decision is made up front and nobody can learn during the build.

## Apps, partners, and agents call one API

The contract binds more consumers than the web app and the mobile app. A partner's app, an internal tool, and an AI agent all make the same calls, through the same contract. No consumer gets a *back door*: a path to the data or the logic that goes around the API (Chapter 5 shows how to close back doors).

AI agents are a newer kind of consumer, and they get no back door either. One team keeps a facts register (Chapter 7). It lists business facts, such as which payment methods each country allows, and each fact stays in the system that owns it. People ask the register questions in a chat. AI agents needed the same facts. So the register also serves them over an HTTP API and over *MCP* (the Model Context Protocol). MCP is a standard way for AI tools to call a service.

The register's MCP server is not a back door, because it does not go around the register's logic. It uses the same logic for facts that the register already has, and it keeps no copy of that logic. If each kind of consumer had its own copy, the copies would drift apart. Then two consumers could get two answers to one question.

## Agents need clear contracts more than people do

The facts register also shows why AI agents depend on the contract more than people do. A person who meets a confusing API can try a few calls, read the errors, and ask a colleague. An AI agent usually reads the contract and does what it says. When the contract is wrong, the agent's calls are wrong too.

The register's MCP server offered a call that takes a list of fact IDs. But the contract that the MCP server published said that `ids` was a single string. A test call that followed the contract sent one ID as a string. The MCP server read that string as a list of one-letter IDs and looked up each letter. Every letter came back as "no such fact".

Nobody had written that contract by hand. A library wrote it from the code, and the code gave the library no types, so the library guessed "string". That bug was API-last on a small scale: the code came first, and the contract described what the code happened to say. An AI agent that followed the contract would have got nothing back.

The fix had two parts. The code now declares that `ids` is a list of strings, so the published contract says the same thing. New tests check that the published contract says "a list", and that a plain string gets a clear error. The first of those tests checks the contract itself (the part that an agent reads) and not only the code behind it.

## Errors are part of the contract

A consumer also acts on the errors that the contract declares. An HTTP *status code* (the number that comes with every answer) tells the consumer what to do next. A `400` means that the request itself is wrong, so sending it again gives the same answer. A `429` or a `503` means that the consumer should wait and try again.

So the status code must be right. Sometimes an API returns a `400` for a failure that is only temporary, such as a fault inside the service itself. The consumer then believes that the request is wrong, so it gives up and does not try again. A batch job that handles many customers then marks each such customer as failed. Those customers should be set aside for a retry, because the same request will work later. The wrong status code turns a temporary failure into a final one.

Besides the status code, an error carries an *error code*: a fixed name for the error, such as `invalid_max_price` in the demo shop. Both codes are part of the contract, because consumers decide what to do from them. Consumers act on the codes, never on the message, because a message can change.

Use one error format for every API, so that consumers can handle errors in the same way everywhere. In production, never show internal details in an error, such as file paths or stack traces.

## A stable API lets you rebuild behind it

Every consumer sees only the contract, and never the code behind it. So the code behind the contract can be replaced. In the LEGO terms of Chapter 2, the studs stay the same while the brick behind them is replaced.

When a service first built with low-code tools is rebuilt as code that AI agents write, it keeps its contract, so existing consumers need no changes.

A stable contract matters even more when the inside changes often. A sign-up flow, for example, may change often. If partners call such a flow directly, a change to it can break their integrations. So do not let them call it directly. Give them one stable *endpoint* (a single call that stays the same), and let that endpoint run the flow behind it. Then the flow can change, and the partners' integrations keep working.

## For leaders

Approving a contract first takes time at the start of every feature that crosses a team or a repo. Plan for that time. Do not let teams skip it to start coding sooner, because agents in separate repos then guess at each other's work.

Set one error standard for every API, including the APIs that serve business rules.

Count AI agents as consumers of your APIs. When a team asks for a back door for an AI tool, ask why the API that every other consumer uses is not enough.

Before you open an API to partners, ask how often its inside changes. If it changes often, put one stable endpoint in front of it first.

Chapter 5 asks how to enforce the API mandate: the rule that the parts of a system talk to each other only through their APIs.

---

[← Previous](../chapter-3/) · [Contents](../README.md) · [Next →](../chapter-5/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**. The [paperback](https://www.amazon.com/dp/B0HXFSWSWS) and the [Kindle edition](https://www.amazon.com/dp/B0HXFZ4DN3) are on Amazon.

[^1]: Werner Vogels, ["10 Lessons from 10 Years of Amazon Web Services"](https://www.allthingsdistributed.com/2016/03/10-lessons-from-10-years-of-aws.html), All Things Distributed, 2016. The quote is from lesson 5, "APIs are forever".

[^2]: The demo shop is the public repo [raunakkathuria/adlc](https://github.com/raunakkathuria/adlc/tree/2fba9c063f97813d754cf4f2103cd35a57da5b5a). Its issues, pull requests, and agent reports are open.

[^3]: [Issue #4](https://github.com/raunakkathuria/adlc/issues/4) holds the request and the person's three answers: [the first](https://github.com/raunakkathuria/adlc/issues/4#issuecomment-5492061043), [the second](https://github.com/raunakkathuria/adlc/issues/4#issuecomment-5492130306), and [the third](https://github.com/raunakkathuria/adlc/issues/4#issuecomment-5492666809). The approved contract is [the price-filter requirement in the approved spec delta](https://github.com/raunakkathuria/adlc/blob/14b3618e20153f8a47e3a190e7b0f1ea8f59d418/openspec/changes/catalog-price-filter/specs/catalog/spec.md#L3-L7). The code and its tests are in [pull request #16](https://github.com/raunakkathuria/adlc/commit/14b3618e20153f8a47e3a190e7b0f1ea8f59d418), and the test for an empty value is [in the test file](https://github.com/raunakkathuria/adlc/blob/14b3618e20153f8a47e3a190e7b0f1ea8f59d418/test/catalog.test.js#L99-L104).

[^4]: [Line 51 of the demo shop's `AGENTS.md`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/AGENTS.md#L51).
