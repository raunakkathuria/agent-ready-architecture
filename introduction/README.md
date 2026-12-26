# Introduction

Deriv, founded by Jean-Yves Sireau, has run an online trading business since 1999. For most of those years, one system architecture carried that business. Customers opened accounts on it, deposited money, traded, and withdrew. The system kept growing, and the bigger it got, the slower it was to change. Each new product took more effort than the one before.

In November 2024, Deriv decided to build a new system architecture beside the old one. The old system became *V1*, and the new system became *V2*. No code from V1 was carried over. Rakshit Choudhary, Deriv's CEO, later explained the choice: Deriv bet on low-code tools and managed services because, in November 2024, AI was not ready for a project of this size. *Low-code* tools let people build apps and APIs mostly by visual or pre-defined setup, with little hand-written code. *Managed services* are services that a provider runs for you, so they help the system scale without extra work from the team.

Sixteen months after that decision, V2 went live.

## A few rules shaped V2

Before we built V2, we wrote its design down as a short list of rules:

- **The data belongs to us, not to the tools.** The design said it in one line: "The data will be owned by us, not by tools." Tools are "plugged in" for what they do well, and "plugged out" when they no longer fit.
- **The system is built in layers.** The data sits at the bottom. The *API logic*, which runs the business, sits in the middle. The apps that customers use sit on top.
- **Every function is an API first.** An *API* is a defined way for one program to call another. Each service offers everything it does through a documented API.
- **Parts talk only through APIs.** No part reads another part's data directly. We took this rule, the *API mandate*, from Amazon.[^1]
- **Business rules live outside the code.** A *business rule* is a decision that the company wants to make the same way everywhere, such as who pays which fee. All of them live in one *rules engine* (a service that holds the rules and answers questions about them).
- **Build with low-code tools and managed services.** Use no-code and low-code tools, and services that a provider runs, and avoid code written by hand.

None of the first five rules depends on AI agents. When we wrote them, agents could not yet write a system of this size.

The first real test of these rules came when the existing customers had to move. Deriv serves more than 3 million customers worldwide.[^2] New customers were the easy half. The hard half was the customers who already traded on V1, with their money, their open trades, and their identity checks in the old system.

Deriv set up a *war room*: a shared channel where the teams working on the move met day after day. Before the move began, we summed up the plan in one guiding principle: "Keep It Simple." The plan had three parts:

- Map V1's data to V2's design, almost never the other way round. V2 kept its own design, and did not take on V1's old design or the way V1 stored its data.
- Move in waves, from the simplest accounts to the hardest.
- When an account fails to move, park it for a person to review, and let the wave go on.

AI agents helped in the war room too. One agent answered the developers' questions about the move. Its instructions told it never to invent a status. Chapter 7 gives every agent the same rule: when the data does not give the answer, the agent says it does not know.

The plan held. The waves went on, and a person reviewed each account that was parked.

A few weeks after the last wave, V1 closed. Deriv kept all of V1's records.

One rule of V2 made the move much simpler. A business rule applied only if it lived in the rules engine. So the move carried the customers and their data, not V1's old rules.

## Keeping our own data mattered most

Not every rule of V2 lasted. The low-code part of the last rule was a bet, made because agents could not yet write the code. When agents could write it well, Deriv started to replace its low-code services with code that agents write, one service at a time. Each rebuilt service kept its API, so the apps that called it did not change.

The data rule is what made this replacement cheap. A low-code tool can keep the data inside itself, and then you cannot leave the tool without moving the data. V2 kept its data outside the low-code tools, in databases that Deriv controls. One of the first services that agents rewrote shows the result: it kept its API, and none of its data had to move.

We wrote the data rule before agents could write our code, to keep Deriv free of any one low-code tool. When agents arrived, the same rule let Deriv start to replace the low-code tools themselves.

AI models and tools are for sale to every company, so they cannot set one company apart. What sets Deriv apart is its own data, and the trust of the customers behind it. Chapter 7 calls these two the *moat*: a lasting advantage that competitors cannot easily copy.

## About me

I joined Deriv in 2013 as a senior engineer. Like any system that grows for years, the old system had become slow to change. Two problems showed me why.

The first problem was the business rules. Many of them were written straight into the code, in many places. We pulled them out into one module, so that each rule would live in one place. We moved many of them, but the rules had become so tangled in the code that each step took a long time.

The second problem was the data. One customer's details were stored in several tables. Every change had to update each copy, so reading and updating those details slowed down every change.

Both problems became rules of V2. Business rules live in one rules engine, and no part reads another part's data directly.

Over the years, I grew from senior engineer into the role I hold today: Vice President of Engineering. My team and I designed V2, and I led the war room that moved its customers. V2 rewrote the whole system and carried over no code and no database from V1. Real customers used both systems while the move went on. Few teams try a rewrite like that.

One decision in the war room was mine: the order of the waves. The first waves moved accounts that had no balance and no recent activity. Those accounts let us find and fix the problems in the move before it reached any active customer. Active customers moved last, once the move worked. The team worked through nights and weekends to finish the move without harm to customers.

Since then, my work has been on how AI agents can build products from specs, inside checks that the agents did not write. The same ideas run in my public projects, where readers can open and check what a company cannot show.

I have always believed in sharing what I learn. In 2024, when low-code tools were the way to build fast, I began a book about architecture for low-code tools. Before I could finish it, agents had learned to write the code and build the system.

Its ideas stayed, and this book builds on them.

## This book starts from those rules

This book is about systems that AI agents can change safely. It is for engineers who build with agents every day, and for the leaders who decide how those teams work. The book argues that whether you can trust what an agent builds depends more on the architecture than on the agent. That claim comes from Deriv's story: the rules that let Deriv rebuild its system are the rules that agents need most.

This is not the only way to build with agents. It is the way that worked for us. Each rule comes with its reason, so you can judge whether it fits your system.

The book has three parts:

- **Part 1, Chapters 1 to 7,** gives the reasons for those rules, and then devotes one chapter to each of the five rules that lasted. It shows why each rule matters more when agents write the code. It compares the parts of a system to LEGO® bricks.
- **Part 2, Chapters 8 to 18,** turns product development into an assembly line. On that line, agents build each change from a *spec*. A spec is a written description of what to build. *Checks* (automatic tests and reviews) decide whether the work is done. People make two decisions: what to build, and what to release. Deriv has started to rebuild its websites and apps this way. The last chapter of Part 2 secures every point of the line.
- **Part 3, Chapters 19 and 20,** goes beyond single changes. Agents design and build a whole new product from a problem statement. The last chapter looks at what comes next.

After the chapters and the acknowledgments come three short pages, then the glossary. The first is a plan for your first 30 days. The second has ten questions that show where your team stands. The third names the work that this book builds on, and answers two common objections.

The book does not compare AI models or tools, and it does not print whole prompts. Tools change faster than the ideas in this book, so each chapter teaches the idea and names a tool only inside an example. The endnotes link to the demo shop's prompts, if you want to read them.

The stories in this book come from three places. Most come from Deriv. Deriv's records are private, so no endnote links to them. Some come from the *demo shop*. The demo shop is a small online shop that runs the assembly line in public, with its records open.[^3] The rest come from my own public projects.

V2 took a sixteen-month rebuild and a war room. You do not need either one to start. You can apply the rules one service at a time, the way Deriv replaces its low-code services. The demo shop runs the assembly line of Part 2 on one small product. The page "Start small in the first 30 days" gives a plan for one team and one product.

---

[← Previous](../preface/) · [Contents](../README.md) · [Next →](../part-1/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**. The [paperback](https://www.amazon.com/dp/B0HXFSWSWS) and the [Kindle edition](https://www.amazon.com/dp/B0HXFZ4DN3) are on Amazon.

[^1]: Augusto Marietti, ["The API Mandate: How a mythical memo from Jeff Bezos changed software forever"](https://konghq.com/blog/enterprise/api-mandate), Kong, 2022. Kong quotes the rule from Steve Yegge's account of 2011, not from the memo itself.

[^2]: [Deriv's home page](https://deriv.com/) gives the number as "3M+ customers worldwide".

[^3]: The demo shop is the public repo [raunakkathuria/adlc](https://github.com/raunakkathuria/adlc/tree/2fba9c063f97813d754cf4f2103cd35a57da5b5a). The endnotes link most of the issues, pull requests, and files that a story mentions. Links to files point to a fixed commit.
