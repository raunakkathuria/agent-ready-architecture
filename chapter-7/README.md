# 7. Data sovereignty

**Why your data and your customers' trust are your moat**

*Why models and tools cannot be your moat. How to own your data while you rent the tools. Why every business fact needs one home, and why an agent must answer "unknown" instead of guessing. How customers' trust comes from evidence, not from claims. Why agents should work with test data, not with one customer's data.*

<p align="center">* * *</p>

> "…in the cloud, … we became borrowers of our own data."[^1]
>
> Martin Kleppmann, Adam Wiggins, Peter van Hardenberg, and Mark McGranaghan

Chapter 6 gave each business rule one home. The next question is who owns the data under those rules and facts, and why that ownership is your *moat*: a lasting advantage that competitors cannot easily copy. Every company can buy the same AI models, coding tools, and database services, so none of them can be a moat. In the AI world, two things are hard to copy: your own data, and your customers' trust.

This book calls the data half of the moat *"data sovereignty*": you own your data, even when you rent every tool around it. In the LEGO® terms of Chapter 2, the tools are bricks that you can swap, and your data is the baseplate under them. The trust half comes from showing customers only what that data can prove.

Here is the whole idea in five steps:

- **Rent the tools, and expect to replace them.** A team rents its AI models, coding tools, database services, and rules engine. When a better tool appears, the team swaps it, and the data stays.
- **Own your data, whatever tools you use.** The company keeps the *schema* (the structure of its database) as code in its own repo. It keeps a full copy of all its data from the start, and a restore that it has tested without the tool.
- **Keep each business fact in one place.** Each business fact, such as a fee or a limit, has one home: the system that owns it. A *facts register* is an index that points to each home. It keeps a checked copy of each value, which a daily sync refreshes.
- **Answer "unknown" instead of guessing.** When an agent cannot check a value against its home, the agent says so and gives the reason. When two systems disagree, the fact waits until a named person settles it.
- **Earn trust: show only what you can prove.** The product shows customers only what a fact supports. The company keeps its agents on test data and totals, away from the data of any one customer.

Figure 7.1 groups the five steps into three bands: what you rent, what you own, and how you earn trust. You can replace a tool because the data stays, and a fact reaches a customer only after it is checked against that data. The rules engine sits with the rented tools, and its rule files and facts sit with your data, as Chapter 6 advised.

![Figure 7.1. Tools that you can replace, the data that you own, and the trust that you earn.](figure-7-1.svg)

Figure 7.1. Tools that you can replace, the data that you own, and the trust that you earn.

## Every company can buy the same model

The tools at the top of Figure 7.1 are the easiest part to copy. One model can be much better than another for a given job, but every company can buy the same models from the same providers. As I wrote in a post, "The model is no longer what separates you."[^2]

The other tools are on sale to everyone too: coding tools, database services, and rules engines. Even the line of Part 2 can be copied, because the demo shop runs it in public.[^3]

So no tool can be a moat, because a competitor can buy the same tool. What a competitor cannot buy is what your company has built up on its own: its data and its customers' trust.

## Prove you can restore your data yourself

When a service is rebuilt with new tools, as in the Introduction, its data stays where it is. Owning the data also means that you can restore it without the service that hosts it.

On one new platform, the main database ran on a hosted database service. At first, the structure of the database existed only inside that service, so both the structure and the data lived with another company. Early on, someone asked what would happen if the service raised its prices sharply.

That question changed the plan. While the database was still small, the team built three things:

- **The schema as code.** Files in the team's own repo describe the structure of the database. A tool creates the database from them, on this service or any other.
- **A full copy.** The data was copied continuously to a data warehouse (a database for analysis that the team controls).
- **A restore.** The team set up a way to rebuild the database from the schema files and the full copy, without the hosted service.

Later, the team tested the restore. It rebuilt the database in staging on another cloud's database service, and put it under load there. The restore worked, and the team stayed with the service. I learned then that a real choice has value even when you never use it.

A legal right to your data is not data sovereignty. You have data sovereignty only when you can restore the data without the service, and you know that only after you have done it once.

## Data you never saved is gone

A full copy protects only the data that you saved. A rented tool often keeps only the latest value, or only a short history. For example, a hosted analytics tool may keep its events for only a few months. If a later study needs the older values, and nobody saved them, that history is gone. Such data exists only from the day you start to save it.

So do not count on a rented tool to keep your history. Copy every table from the start, even one that looks unimportant today.

## Your data makes your agents useful

In the AI world, your data does one more job: it makes your agents better than a competitor's.

An operations agent was asked about the common causes of failure in one of a team's tools. It answered from general knowledge, the same answer that any company would get. It said nothing about the team's own recent incidents. I asked why the agent had missed them, since they were in the team's incident channels. The question had been too general, and the agent had never been given the incident data.

Two companies can buy the same model, and the one that gives the model its own history gets the better answer. That history includes the specs, the business facts, what agents learn while they work, and the record of what the company decided and why.

## Keep each business fact in one place

Part of that history is the business facts. A *business fact* is a value that the company shows customers or runs on, such as a fee amount or a limit. A business rule, from Chapter 6, is a decision that uses facts, such as who pays which fee. Like a rule, a fact needs one home: the system that owns it.

The home depends on who decides the value. For a value that the company decides, such as a fee or a limit, the home is the rules engine. For a value that another system owns, such as which payment methods the payments system offers, the home is that system.

The facts register keeps track of these homes. It is an index: for each fact, it holds an ID that never changes, and it points that ID to the fact's home. It also keeps a checked copy of each value, with the date of the check, and a daily sync refreshes that copy from the home. If the sync has not refreshed a value in time, the register refuses to give it out. Three rules keep the register honest:

- **Only production counts.** A fact's home is a live system, never a document, a spreadsheet, or the website.
- **Apps cite facts and never supply them.** In the design, apps, specs, and agents cite a fact by its ID and resolve it through the register. For a decision, such as who pays a fee, they ask the rules engine's API. A number written into an app's code is only a copy.
- **A wrong fact is fixed in its home.** If the rules engine holds a wrong value, the team fixes the rules engine, not the register.

With these rules, every page, app, and agent that reads a fact gets the same value.

## Mark unknown facts as unknown, never guess

An index that points to each fact's home also needs a way to say what it does not know. Each fact in the register has one of three states:

- *Resolved*: the fact has a value, and the home that the value came from.
- *Unknown*: nobody could check the value. The fact has a reason, and a named person who is responsible for it.
- *Contested*: two systems disagree. The fact waits until a named person settles it.

There is no fourth state for a good guess. A guess that an agent made while it built the register shows why.

The payments system added a marker to the name of one payment option, and the other systems did not know what the marker meant. The agent saw the marker and guessed that it meant "retired". On that guess, it built a guard in the code, stopped two facts from being updated, and wrote three paragraphs of notes. Nothing in that work said that it rested on a guess. The register's rules say that anything built on a guess looks as trustworthy as the checked facts around it.

The guess was taken out, and a rule took its place. When the daily sync finds two systems that disagree about a fact, the register does not pick one. It marks the fact contested, and the fact waits for a person. Here, a person on the payments team confirmed what the marker means.

The guess had been close, but until a person confirmed it, nobody could tell it from a checked fact. A refusal costs one more run after a person answers, but this guess had spread into code and notes before anyone checked it.

## Say only what you can prove

Data is one half of the moat. The other half is your customers' trust, and it rests on the same rule as the register: say only what you can prove. Customers trust a product when what it says and does turns out to be true, every time. That record builds up one true claim at a time.

Agents put that record at risk, because they write claims faster than anyone can check them. A rule that lives only in a document may not stop them. So put each rule about what the product may claim into the spec, and add a test that fails the build when a page breaks it.

As Chapter 1 explains, agents are non-deterministic, so the system must check their work. But a check is only as good as what it checks against: your specs and your facts.

A stricter rule goes further than a test for each rule. Every claim on a page must point to a fact in the register, and a claim with no fact stays off the page, whatever the spec allows.

## Keep each customer's data away from agents

Customers also trust you with their own data: their names, their documents, and their money. So make it a rule that agents work with test data or totals, never with any one customer's data.

The rule changes how agents are built. An agent that tests the live product the way a new customer would uses only test accounts. It does not accept a customer's account ID, and it hides codes and passwords. Another agent built a guide from a data API using only totals and reference data (the shared lists that describe no single customer).

The same idea keeps personal data out of rented tools: as Chapter 3 showed, the identity provider holds as little personal data as it can.

Here the two halves of the moat meet: a company that loses its customers' data also loses much of the trust that brought those customers.

## For leaders

Data sovereignty has a cost every month: a full copy, its storage, and the time to test a restore. Its value shows only on a bad day, such as a sudden price change or a service that closes. Decide to pay that cost while the data is small, when a full copy is easiest to start.

Ask when your team last restored the data without the service, and what broke. Put a restore drill on a schedule, such as once a quarter.

When a team says that a number "lives in a spreadsheet", do not accept the sheet as the number's home. The team has found a fact with no system behind it. Decide which system will be its home.

Chapter 8 asks how to turn product development into an assembly line.

---

[← Previous](../chapter-6/) · [Contents](../README.md) · [Next →](../part-2/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**

[^1]: Martin Kleppmann, Adam Wiggins, Peter van Hardenberg, and Mark McGranaghan, ["Local-first software: You own your data, in spite of the cloud"](https://www.inkandswitch.com/essay/local-first/#conclusions), Ink & Switch, 2019. The quote is from the section "Conclusions".

[^2]: ["The AI model is a commodity. Taste isn't."](https://raunakkathuria.substack.com/p/ai-model-is-commodity-taste-isnt), my post on Substack.

[^3]: The demo shop is the public repo [raunakkathuria/adlc](https://github.com/raunakkathuria/adlc/tree/2fba9c063f97813d754cf4f2103cd35a57da5b5a).
