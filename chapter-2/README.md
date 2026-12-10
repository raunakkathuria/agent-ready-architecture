# 2. Parts that fit together, like LEGO bricks

**Why a small shared standard lets every other part change**

*Why a system built as one piece cannot change one part at a time. How LEGO® bricks map to the parts of a system. Which few parts every team must share. When a brick, even an AI model, can really be swapped. Which bricks to buy, and which to build.*

<p align="center">* * *</p>

> "…two LEGO bricks produced 60 years apart can still fit together."[^1]
>
> The LEGO Group

AI agents write code fast, and the AI models and tools behind them change often. When every part of a system depends on the others, no part can change alone, so the system cannot keep up. The *LEGO mindset* builds a system from bricks instead. Each brick does one job, and it joins the other bricks only through its studs (a contract that stays the same). Everything inside a brick can change.

Every team shares a small standard: the studs, the company's data, the specs and business knowledge, and the checks that every change must pass. Each team is free to choose the rest, such as its languages, its tools, and its AI models. This is *standardized flexibility*. With it, a team can buy the common bricks and build the ones that make its product different. It can even swap an AI model, once a real run shows that the new one does the job.

In this book, each part of a LEGO set stands for one part of a system, as Table 2.1 shows.

Table 2.1. A LEGO set and a system, part by part.

| In a LEGO set | In a system |
| --- | --- |
| A brick | A *component*: a part of the system that does one job, such as login |
| The studs (the small bumps on top of a brick, where other bricks join) | The brick's *API contract*: the written description of how other parts may call it |
| The baseplate that the bricks stand on | The data that you own |
| The finished LEGO model | The product |

Other bricks see only the studs. They never reach inside a brick, so the inside can change without the other bricks noticing.

Here is the LEGO mindset in four steps:

- **Split the system into parts.** The team splits the system into components, and each one does one job. One brick calls another only through its studs, and never reads the code or the data inside it. So the team that owns a brick can change its inside without opening any other brick.
- **Share a few standards across teams.** Every team keeps to the same few shared parts. Inside its own bricks, each team works in its own way, with its own tools.
- **Replace a part only after a real test.** A new brick must fit the same studs. Then it runs on a real case, and a check reads the result. Only a pass shows that the new brick does the job.
- **Buy common parts, and own your data.** The team buys the bricks that every company needs, and builds the bricks that make its product different. The data stays in a place that the team controls, whatever bricks stand on it.

Figure 2.1 shows what stays the same and what can change. Bought bricks, a built brick, and an AI model stand on one baseplate, and together they make the product (the finished LEGO model that customers use). The lower part shows a swap, in which a second AI model with the same studs takes the first one's place and passes the same check.

![Figure 2.1. Standard parts on data that you own.](figure-2-1.svg)

Figure 2.1. Standard parts on data that you own.

## Without clear parts, every change touches everything

A system that is not split into bricks can work well for years. The trouble starts when one part of it must change.

Four experienced engineers once set out to rewrite the main services of an old platform in a modern language. They worked on nothing else. It took them six weeks to learn what the old code did, because the people who wrote it had left years before. Then they found 47 dependencies between parts of the code that no document mentioned. They found each one only when it broke staging (a test copy of production). The old code also handled edge cases that nobody had written down, and the new code missed them. Meanwhile, 15 requests for new features came in, and nobody was free to work on them. After eight months, only 20% of the code had been moved to the new language, and the rewrite stopped.

The old code had no borders inside it. Any part could depend on any other part, so the engineers could not move one part and leave the rest running. To move anything, they first had to understand everything, and that took longer than the business could wait.

Bricks put those borders into a system. When other parts reach a brick only through its studs, a team can move that one brick to a new language and leave the rest running. The other bricks do not notice the move, as long as the studs stay the same.

## Teams share one small standard, not their tools

Borders between bricks solve the first problem. The same platform also had a second problem, and it began after the rewrite stopped.

The services that had moved now ran in the new language. Another team preferred a third language, and it built its newer services in that one. The main services still ran in the old language. The platform had several frameworks and four ways to test. A new developer had to learn all three languages and needed about eight weeks to find their way around the code.

Each team had made a reasonable choice, but nothing made the choices fit together. Teams can keep the choice. A brick can be built in any language, because other bricks never see its inside. What must be the same for every team is the small set of parts that every brick depends on. This is the small standard from the start of the chapter, and it covers four things:

- **The studs:** the API contracts between bricks.
- **The baseplate:** the data that the company owns.
- **The shared knowledge:** the specs and the business knowledge that every team reads (Chapter 10 names them).
- **The checks:** code review, security review, and quality automation (the automatic tests that run on every change).

Chapter 10 puts the baseplate and the shared knowledge together in one part of product development, the *Business Layer*.

Each team keeps its own *build system* (the agents and tools that turn an approved change into code). The aim is that a developer who moves to another team finds the same shared parts, and only the inside of the bricks is new.

## Test each new model on real work

The shared studs are what let one brick take the place of another. A new brick with the same studs fits where the old one stood. An AI model is one such brick, and *providers* (the companies that train and serve AI models) release new ones often.

In the demo shop, AI agents build each change, and each agent's job is a short prompt that names no provider. The shop's design notes once said that changing the AI model took "one line". That was true of the prompts, but no agent step could yet send its work to a different model. The fix gave the AI model brick its studs. One script now sets which AI model each agent uses, and where its work goes. A check fails if any agent step sets the AI model itself or skips the script.[^2]

Then came the real runs. The job was *triage*: an agent reads a new bug report and decides what kind of work it is. Gemini 2.5 Flash, an AI model from Google, did the job with no other change. The OpenAI model `gpt-5` failed on every call, because each request carried four fields that OpenAI does not accept. After a fix to those four fields, `gpt-5` did the same job. The shop's check that reads every triage answer accepted the answers of both models. Each one called the report a bug, as the shop's usual model did.[^3]

The claim of "one line" was written before any run, and it was wrong. The script let the work reach another AI model, but only the runs showed that the new models could do it. The runs prove the swap for triage alone. They show nothing about other jobs, speed, cost, safety, or a second run of the same case.

## Buy common parts, but own your data

A brick that can be swapped does not have to be built by your own team. Every company needs an identity provider, which handles login and accounts. It also needs a database and a *rules engine* (a service that holds the business rules outside the code). These bricks do the same job in every company, so a team gains little by building its own.

In 2024, my team asked one question about each part: if we built the best version of this, would it win customers from our competitors? For parts like login, the answer was no. Customers do not choose a product for its login screen, so we bought those parts.

For the core service of the product, the answer was yes, because the team judged that speed would win customers. No low-code tool could reach the speed that the core service needed. So the core service stayed the team's own code, in a separate brick.

The rules engine was the hard case, because good rules can set a company apart. We bought the engine anyway, because it gave us most of what we needed, with no code of our own to maintain.

At that time, hand-written code was expensive to keep, so we bought even some parts that could have set us apart. Agents changed that cost. When agents write the code against your specs and contracts, a part that makes you different costs much less to build. So buy the parts that every company needs, and use agents to build the parts that make you different.

Every bought brick stands on your baseplate. If your data lives only inside a bought tool, that tool has become part of the baseplate. You cannot lift it off and put a better one in its place. The data must stay in a place that you own, whatever bricks you buy to stand on it, as Chapter 7 explains.

## The LEGO comparison has limits

Every idea in this chapter, from the shared studs to the baseplate, rests on the LEGO picture. The picture helps, but it is not exact. It stops working in three places:

1. **You write the studs yourself.** Every LEGO brick has the same studs, and the quote at the start of this chapter shows how long that standard has lasted. In a system, each team writes the contract of its own brick, and two bricks fit only when their contracts agree. Someone must write each contract and keep it stable while the inside changes.
2. **A brick that fits can still behave differently.** Two AI models that fit the same studs can give different answers to the same case. A LEGO brick never surprises you this way. That is why each swap needs a run on a real case, as in the demo shop.
3. **Software bricks change, and each use has a price.** A software brick gets new versions, so each team must choose which version of a shared brick it uses. Each call to an AI model also costs money. Every job reaches its AI model through the same studs, so each job can use a different model. A cheap model can do the work that a check confirms, and a strong one can do the judging that no check covers.

Later chapters use the plain words: component, API contract, the data you own, and the product. They name a LEGO part only as a short reminder.

## For leaders

When a team says that it can swap an AI model, ask for the run that proved it.

Look again at the parts that you bought only because custom code was costly to keep. If a part makes your product different, consider building it with agents, against your own specs and contracts.

Keep the shared standard as small as the list in this chapter. Leave the rest to the team that owns each part: its build system, its tools, and its AI models. Each extra standard is one more thing that every team must fit, so each one needs a reason that you can name. Ask for that reason before you add one.

A rewrite of a whole system can hold up new features for months, as the rewrite in this chapter did. Before you approve one, ask which part can move first, behind its own contract, while the rest keeps running.

Chapter 3 asks why you should divide an architecture into layers.

---

[← Previous](../chapter-1/) · [Contents](../README.md) · [Next →](../chapter-3/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**

[^1]: The LEGO Group, ["Celebrating 60 years of LEGO® bricks and endless creativity"](https://www.lego.com/en-us/aboutus/news/2019/october/lego-60th-anniversary), 2018.

[^2]: [Commit 8aeccd1](https://github.com/raunakkathuria/adlc/commit/8aeccd16ab17b890d225c91a91eb082431ca5986) records the claim of "one line". It changed the one script, the check, and each step that runs an agent. The reason for the check is on [line 157 of the shop's notes on running another AI model](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/docs/any-model.md#L157).

[^3]: [The commit that records the failed calls to OpenAI](https://github.com/raunakkathuria/adlc/commit/5b3970b9b191c47557a3e446fcfbf0655e7267ac), [the commit that records the run with `gpt-5`](https://github.com/raunakkathuria/adlc/commit/478828c1fcb8df19700e2d6d1a7178f25a83f3fb), and [the results of both runs](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/docs/any-model.md#L102-L138).
