# 20. The future: what to keep as tools change

**Every build is temporary, so keep what lasts and let people own it**

*Why every build that you make today will be replaced. What lasts when agents can write the code again. How to rebuild one part at a time, beside the old one. How people's work changes when agents join the team as staff.*

<p align="center">* * *</p>

> "The best way to predict the future is to invent it."[^1]
>
> Alan Kay

Chapter 19 showed agents that design a whole new product and then build it from the specs. If agents can build a whole product, they can also build it again. So what lasts when the code can be rebuilt, and what do the people on the team do?

New AI models and tools arrive often, and each one changes what agents can build. So I expect every build that you make today to be replaced, and that is a reason to keep building. Build so that the next rebuild is cheap: keep the spec, the API contracts, the checks, and the data, and let agents write the code again.

The steps below use the terms of Part 2. *The line* is the assembly line of agents that builds each change. A *spec delta* is one proposed change to the *living spec* (the spec that describes what the product does today). People decide at two gates: *Gate 1* (what to build) and *Gate 2* (what to release).

Here is the whole idea in six steps:

1. **Keep the spec, contracts, checks, and data.** The team keeps the spec, the contracts, and the checks in its repos, under review, and the data in a place that it controls. These outlive every build. From them, agents can write the code again.
2. **Rebuild one part at a time.** The team rebuilds one part beside the old one, behind the same contract. Agents build the new part through the line, as a series of spec deltas.
3. **Move customers, then shut down the old part.** Customers move to the new part in steps, while checks compare the two parts. When no customer uses the old part, a person approves its shutdown.
4. **Let people own the decisions and the standards.** A product owner decides what to build at Gate 1, and a code owner approves the release at Gate 2. Experienced engineers write their judgment into skills that every agent reads.
5. **Manage each agent like a member of staff.** Each agent keeps the controls of Chapter 18: its own identity, a role, named owners, and a record. A new role needs a new approval. People and agents appear on one org chart. An agent that routes work across teams comes last, when every repo has the same form.
6. **Try each new tool on one part.** When a new model or tool arrives, the team tries it on one part first. If the run shows that it is better, the next rebuild uses it.

## Every build you make is temporary

As the Introduction described, Deriv replaced an old system that had become slow to change with a new one. It built the new system with low-code tools, where people build apps mostly by visual setup. That was a bet, made because agents could not yet write the code well.

The bet did not last. When agents could write the code well, Deriv started to replace its low-code services with code that agents write, one service at a time. Each rebuilt service kept its API (Chapter 4), so the apps that called it did not change.

Expect the same for what you build today: better tools will come, and you will want to replace it. Security is a second reason to be ready. As Chapter 18 showed, attackers use AI to find old flaws quickly, and code that nobody can change safely cannot be fixed quickly. So make your next rebuild cheap.

## Keep four things when you rebuild

A rebuild is cheap only if the right things survive it. The code does not need to survive, because agents can write it again. What must survive is everything that tells the agents what to build and how to check it.

Four things last:

- **The spec,** the written description of what the product must do, with the business knowledge behind it.
- **The contracts,** the APIs through which the parts call each other.
- **The checks,** the tests and reviews that decide whether the work is done.
- **The data,** which the company owns (Chapter 7). A rebuild brings new tools and new services, but the data stays where it is.

One kind of rebuild is a special case. When customers move to a whole new system, their data moves with them, and it may have to change to fit. In most rebuilds, the new part works on the same data as the old part, and no data has to move.

Keeping the spec and the checks also helps when a build fails. When agents fail to build a change, keep the spec deltas and the tests, and throw away the code. Then build again from a clean start, in a new session. The spec deltas and the tests hold what the team learned from the attempt, and the code is cheap to write again.

A spec that lasts must be good enough to build from. The public website from Chapter 10 shows the test. Agents rebuilt that website from its product documents, and the live website served only as a reference. Ask the same of every part: could agents rebuild it from its spec at any time? If they could not, the weak point is the spec, not the code.

Code with no spec behind it cannot be rebuilt this way, because nothing says what it must do. Chapter 1 called such building *vibe coding*: building with AI, with no spec, no plan, and no checks. Do not build a production system that way.

## Replace a part while the old one still runs

With these four things in place, the next question is how to replace the code. Build the new part beside the old one, and keep the old one running until customers have moved.

Chapter 2 described a rewrite that stopped. Four engineers set out to rewrite the main services of an old platform, and they stopped after eight months. The old code had no borders inside it, so the engineers could not move one part and leave the rest running.

A rebuild beside the old system avoids this problem. Deriv built its new system beside the old one and carried no code over. Customers moved in waves. A few weeks after the last wave, Deriv closed the old system.

That was one large rebuild. For a product that already has a living spec, I recommend a smaller approach. Rebuild one part at a time, behind a stable contract, as a series of spec deltas. Each delta describes what the part already does, not a new feature. So the rebuild moves along the same line as any other change, and the team can check each step and undo it.

If you replace a whole product at once, the one-shot build of Chapter 19 fits, because a full rebuild has no living spec to change.

Figure 20.1 shows the pattern for one part. Where the spec does not yet say what the old part does, agents read the old part and add it to the spec. They do not copy the old code or its form, because a faithful copy also copies its old mistakes.

![Figure 20.1. Build the new part beside the old one, then shut the old one down.](figure-20-1.svg)

Figure 20.1. Build the new part beside the old one, then shut the old one down.

The move itself happens in steps. A common way is to run both parts on the same inputs and compare the results. Then comes a *canary*: a small share of real customers goes to the new part first, while the team watches for errors. The rest move only when the results match. Last, a person approves the shutdown of the old part.

Plan the shutdown when you approve the new part. A part that is never shut down keeps its costs and its old flaws, so removing old code is part of the work.

## People own the decisions and the standards

Rebuilding often is safe only if someone owns what lasts. That owner is a person. When agents build, people move to the decisions that agents cannot make for them:

- **The intent.** A product owner decides what to build, and approves the spec delta at Gate 1.
- **The release.** The code owner of each repo approves what goes to production at Gate 2.
- **The standards.** Experienced engineers write down how good work is done, as skills (Chapter 12). Skills are the files that carry a team's standards to every agent.

Writing the standards is the new job that comes with agents. Experienced engineers can spend less time on reviews, and more on defining what a good review looks like. They put that judgment into skills. One engineer's judgment then reaches every change, not only the changes that the engineer has time to read.

Writing judgment down takes the most work. When I wrote down my own rules, most of the work was to decide what I believe. The same is true for a team. Its standards help an agent only when someone writes them down.

Specs and skills name roles, not people. People change roles and leave, and the product stays. So a rule says "the product owner approves", not the name of a person. Only the decision log, which records each decision and its reason, says who decided (Chapter 10).

## Manage agents like members of staff

When people own the intent, the gates, and the standards, agents do the rest of the work. Their number grows, and a team needs a way to manage them.

An *org chart* shows the roles in a company and who reports to whom. Put your agents on the same chart as your people, each one under the person who owns it. This book calls it an *agentic org chart*. Adding an agent to it is like hiring a member of staff to do one job.

Chapter 18 showed how an agent joins, with an approval, and how it leaves, when its identity is removed. Add one more rule for the time between. When an agent changes roles, the new role needs a new approval, as joining did.

Figure 20.2 shows one team in this chart.

![Figure 20.2. People and agents in one team.](figure-20-2.svg)

Figure 20.2. People and agents in one team.

One team's chart sits inside a company with many teams. Across teams, the shared part stays small. Every team shares the API contracts, the specs, the data, and the checks. Each team keeps its own build system (Chapter 2). A build system is made of the agents and tools that turn an approved change into code.

Do not start with one agent that routes work across all teams. Such an agent needs every repo to have the same form and to publish its skills in the same place. Agree on that form first, and add the agent after.

## Try each new tool on one part

The last step is the one that never ends. New models and tools will keep arriving, and the team must decide which ones to use.

Try each new tool on one part first. Run the same kind of change with the current tool and with the new one, and compare the results.

If the new tool is better, the next rebuild of that part uses it. Either way, the team risks one small trial, not the product.

## For leaders

Find the important parts of the product that agents could not rebuild from the spec. Each one depends on code that nobody can replace. Improve its spec first.

Budget for shutdowns, not only for new builds. When you approve a new part, approve the date and the owner for retiring the old one.

Treat agents as you treat staff, as in Chapter 18, and start early. I expect the number of agents to grow faster than the number of people.

In my experience, people resist AI more than other tools, because it challenges their skill. What helps is to explain why, show what they gain, and work alongside them.

Keep building, and start with one question for your own product: which part will you rebuild next?

---

[← Previous](../chapter-19/) · [Contents](../README.md) · [Next →](../acknowledgments/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**. The [paperback](https://www.amazon.com/dp/B0HXFSWSWS) and the [Kindle edition](https://www.amazon.com/dp/B0HXFZ4DN3) are on Amazon.

[^1]: Alan Kay said this at a meeting at Xerox PARC in 1971, as he later recalled. Quote Investigator traces it in ["We Cannot Predict the Future, But We Can Invent It"](https://quoteinvestigator.com/2012/09/27/invent-the-future/).
