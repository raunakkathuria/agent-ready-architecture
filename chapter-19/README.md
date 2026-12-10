# 19. One-shot product development

**How agents design and build a new product from a problem statement**

*Why a new product needs a different strategy from the spec delta. How a council of agents makes, attacks, defends, and judges a whole design. How a person steers the run through its inputs. Why every round must end on a check. How agents build from the specs, and who answers their questions. Why agents attack the product during every build step.*

<p align="center">* * *</p>

> "He who knows only his own side of the case, knows little of that."[^1]
>
> John Stuart Mill

The line of Part 2 changes a product through spec deltas (changes to its living spec). A new product has no living spec yet, so there is nothing for a spec delta to change.

A *one-shot build* makes the whole first version from one *problem statement*: what the product must do, what a good result looks like, and what the agents may read. The name says what comes out: one complete product from one set of specs. It does not mean one try. A *council* (a group of agents with separate jobs) writes and checks the design in rounds, and then agents build the product in steps. In the terms of Chapter 8, the problem statement does the work of Discover and Define, and the council does the work of Design. A person writes none of the design or the code, but approves the plan and each build step. The person also steers the run through its inputs, and answers the few questions that the specs cannot settle.

The approach rests on three ideas. The inputs are clear: a short problem statement and public documents. Agents check agents: the agent that made the work is not the one that judges it. And people make few choices. Each one is written down, and a question that waits for a person gets a default.

Here is the run in five steps:

1. **Write the problem, not the design.** A person writes the problem statement and names the inputs that the agents may read.
2. **Design: make, attack, defend, and judge.** Researchers collect facts, and an architect writes the design. A critic attacks it, an advocate answers each attack, and a judge decides. A fresh agent checks the judge's result, and the final design becomes the specs that builders read. For a product that moves money, a later round adds attackers and a formal model of the money.
3. **Approve the plan, then prepare the build.** A person approves the build plan, which stands in for Gate 1. Then reader agents list each point where the Builder would have to guess, and an agent called the *principal* answers each point from the specs.
4. **Build: one build step of the plan at a time.** The Builder agent builds it, and checks look at each change. A question that the specs cannot settle goes to a person with a default, and the build goes on.
5. **Merge: a person approves each build step.** A build step reaches the main branch only after a person approves it and merges it. The next build step starts in a new session.

Figure 19.1 shows the five steps. A person writes the problem, approves the plan, and merges each build step. Agents do the design and the build. After the last build step comes the first version. In the book's design, its specs then become the living spec, and spec deltas change the product from there.

![Figure 19.1. The one-shot build, step by step.](figure-19-1.svg)

Figure 19.1. The one-shot build, step by step.

The run in this chapter is the design and build of a cashier: the part of a product where customers put money in and take money out. The money moves through *payment providers* (the companies that process cards, bank transfers, and other ways to pay). This chapter uses the cashier as an example of a critical part of a product: a mistake in it can lose money. The example shows how a one-shot build handles such a part. In the run, I was the person who decided. Agents designed the cashier and wrote its specs, and the build follows those specs. The main lesson of the run is that in a one-shot build, the design, the plan, and the checks matter more than writing the code.

## The problem statement is the main input

The cashier run started from two files. The first was a problem statement of about 600 words. It listed five things that the cashier must do, such as taking deposits, paying withdrawals, and checking each payment for fraud. It described a good result as outcomes, such as "Money is never lost, and never moved two times." The second file listed the payment providers, with a link to the public API documents of each one that had them.

The statement also said what the agents must not read:

- Any other branch, or the Git history of the repo;
- Any private documents, systems, chat, code, or memory.

It gave no architecture. Its section "Not given" begins: "No architecture and no admin tools are given. The design decides these."

These limits had two purposes. First, the design must fit any company, so it may rest only on facts that anyone can read. Second, the limits keep each claim checkable. Each agent had to mark every claim as a decision with its reason, a fact with its source, or an open question. A design that rests on a private memory cannot be checked, and a second run cannot repeat it.

So the first job of the person is the problem statement. It says what the product must do, and how to know that it works. It leaves the design out on purpose. A design that the person writes into the statement would reach the build without any agent attacking it.

## Separate agents design, attack, defend, and judge

The council read only those two files and public web pages. Each agent in it had one job, so that different agents made the design, attacked it, defended it, and judged it. Chapter 14 gives the reason, and it holds for a design too: the agent that made the work is a poor judge of it.

The council had five roles:

- Two researchers, who worked in parallel. One studied the market, and the other read the API documents of the payment providers.
- An architect, who wrote the design.
- A critic, who attacked the design with concrete cases.
- An advocate, who answered each attack.
- A judge, who decided each point and wrote the final design and the build plan.

Each *round* of the council runs this work once. Inside a round, the debate between the architect, the critic, and the advocate can go back and forth more than once before the judge decides. In the second round, a fresh agent also read the judge's result as a final check.

Figure 19.2 shows one round from the top down. The person sets the inputs at the top. In the middle, the architect, the critic, and the advocate debate. Then the final check sends each problem back to the judge on the red dashed arrow, and the fix is checked again. At the bottom, the person approves the plan, and that approval stands in for Gate 1.

![Figure 19.2. A council of agents writes and attacks the design.](figure-19-2.svg)

Figure 19.2. A council of agents writes and attacks the design.

In my experience, few teams of people give anyone the job of defending a design. Its instructions say: "Be honest: defend a choice only when it is correct, and accept an attack when it is right. A judge decides each point." Without the advocate, the judge hears only the attack, and the critic wins every point. The quote at the start of this chapter gives the reason: a judge who knows only one side of a case knows little even of that side.

In the second round, the final check and a review from outside the council found 22 problems in the design, and the judge fixed all of them. Most findings came from agents that had not written the text that they checked.

A single agent that writes a design and then checks it mostly confirms what it already thinks. So split the jobs, and give the defense its own agent.

## The person steers by changing the inputs

The council made every design decision. I still had to steer it, and I did so in one way only: by changing what went in.

The first problem statement said that the cashier runs on the managed services of one cloud provider, so that nobody would run servers by hand. The first design followed it and put the core of the cashier on the serverless functions of that provider. That statement named no programming language and no database, and it tied a product meant for any company to one cloud provider. I did not edit the design. I changed the statement: it named a programming language and a database, and it asked for a design that needs no single cloud provider. The second round adapted the first design to the new statement rather than starting again.

A rule about money went the same way. A *payout* is money that the cashier sends out to a customer, as a withdrawal or a refund. After the second round, I decided one rule for payouts that fail. That rule became an input, and a short third round applied it. The critic and the judge then tested the rule against its edge cases.

Each of the person's decisions becomes an input or a line in a record. Then the council can apply it, a later check can test it, and a second run starts from the same decisions. An edit that the person makes directly in the design leaves a part that no agent attacked and no record explains.

## Each check found one more problem

The design had passed its checks, but the judge was honest about what those checks could show. The rule for failed payouts showed why. A final check of its round found 12 more problems, 7 of them in the new rule. A check of those fixes found two more, and the round fixed them too. At the end of that round, the judge wrote in its summary that it had called the rule safe twice. Each time, a check had found one more problem. From then on, the judge claimed only that it knew of no problem that was left. It no longer claimed that it could prove this.

A check that reads a design finds one problem at a time. That is enough for most features, but not for money. A payout paid twice is a loss for the company, and a lost deposit is a loss for the customer.

So the run added a fourth round, with new agents and one subject: how money could be lost, by mistake or by attack. This book calls it the *money safety council*. It started with principles, not attacks. Agents drafted a short list of *money safety principles*, and a person approved them before any attacker started. The first one is "Paranoia by default". The design turns it into the first of its *money safety rules*: the rules that no company, setting, or deadline may change:

> Trust MUST NEVER move money. Every input is hostile until the cashier's own check proves who sent it. When a check cannot decide, money MUST NOT move.

Then three attacker agents read the design. One played an outside attacker, and one a customer who commits fraud. The third played a part of the system under an attacker's control, such as the part that connects the cashier to one payment provider.

## A model checker tries every order of the steps

The attackers read the design, as the earlier checks did. The new part of the round was a *formal model*: an exact description of the states that money can be in, and of the steps that move it between them. An agent wrote it in TLA+ (a language for this kind of description). Then a *model checker* (a tool called TLC) tried every order of events up to a size limit, such as three payouts for one customer. It reported each rule that broke, with the exact order of events that broke it.[^2]

The model checker found 12 rules of the design that broke in some order of events, and it gave the exact order for each one. The round fixed each one in the design.

A model check is only as good as the rule that it checks. So each new money safety rule gets a *known bad version*: a copy of the formal model with one mistake made on purpose. TLC must fail on each known bad version, and there are 22 of them. Chapter 11 calls this red before green: a check counts only after you have seen it fail.

At the end of the round, the formal model had 84 runs. Of these, 21 checked the fixed design, and each one passed. The other 63 were meant to fail, and each one did. Each of those checks a known bad version, a rule of the old design that broke, an assumption that is broken on purpose, or a cost that the design accepts.

The formal model does not prove that the cashier never loses money. No formal model can prove that about a real system. It proves the rules of the design, inside its size limits and its stated assumptions. So each assumption has an alarm, which tells the people who run the cashier when the assumption breaks. For example, the design assumes that each payment provider does what its documents say. An alarm compares the cashier's records with the provider's reports, and it fires when the records and the reports differ.

The plan also adds tests that drive the real code with the same orders of events as the formal model, so that the code must follow the design. The build check runs the model checks and those tests on each pull request. Without that check, the rule above would be only text, as Chapter 11 warned.

## Check again after every fix

The money safety council also showed how a council can fail. Each fix changed the design, so each fix could introduce a new problem of its own. At first, the judge fixed the problems that a check found, and the next check read the fixes and tested every attack again. For more than 13 hours, each check found a new *critical* problem (one that could lose money or let one person move it). Often the problem was in a recent fix. Every one of these problems was in the design, before any code existed. That is the cheapest place to find a money problem.

The round's instructions allowed three checks, and the third still found a critical problem. So I set five rules for every later round:

1. **End on a check.** The last step of a round is a check of the last fix. If that check finds a critical problem, a short check of only its fix follows, or the problem goes to a person.
2. **Model each input of a new rule.** Several of the new problems came from an event that a new rule did not cover. So a new money safety rule lists each event that changes the values it depends on, and the formal model includes each one. The rule also gets a known bad version, which must fail.
3. **Check the change, not everything.** After the first check, each check reads only what the last fix changed. Then each check finds the problems of that fix, and the count can fall.
4. **Keep the round fast.** Run again only the model runs whose files changed, and split a large judge step into agents that work at the same time.
5. **For insiders, ask for missing controls.** A *control* is a rule or a check that stops a person from misusing their access, such as a second person who must approve a payout. An *insider* is a person inside the company, such as a staff member with access to the money. For each kind of insider, the round lists the missing controls, not attack paths.

With these rules in place, the problems got less serious with each check. After four more checks, no critical problem was left, and no high one (the next level down). So the round ended.

Then one more check came from outside the council. A code reviewer on a model from another provider read the round's pull request and found one more problem that could lose money. The case ran through events outside the cashier, and no check by the council had followed that order of events.

The fix got its own known bad version, and one more check read only that fix. That check found only four minor points.

Chapter 14 made this point about a single agent, and it holds for a whole council. The council's own checks read the design in the same way that the council wrote it. A reviewer from outside the council reads it differently, and that is how it found a case that every check of the council had missed.

## The money safety rules shape the design

After these rounds, the design is more than a drawing of parts. Its main aim comes from the problem statement: money is never lost, and never moved two times. That aim decides most of the architecture, through its short list of money safety rules. Each rule says what the cashier must do, and a check holds the build to it. Some rules say where the record of each payment lives. Others say when the cashier may trust a message from outside, and which actions need two people.

The design also splits the cashier in two, because it must fit any company. A shared core holds no facts about one company. Each company adds what is its own, such as its settings and its contracts with payment providers. Chapter 2 describes the same idea with LEGO® bricks: a standard core, with the parts that differ plugged in around it.

## An agent answers the Builder's questions

Between the design and the build stands an approval. The judge's summary of the second round ended with a list of decisions for the person, and the first was to approve the build plan. Before that round ended, I had already decided to build from its plan, and to build its first build steps in one pass. That decision stands in for Gate 1. Unlike Gate 1 in Chapter 8, it came with no working preview to try.

With the plan approved, agents built the first build step. A builder that meets a gap in the spec guesses, and as Chapter 8 explains, a guess reads well, so a reviewer may not spot it. So the run looked for the gaps before any code existed.

The design is the council's long text, with the reason for each decision. The specs are the documents that builders read: a product spec in plain words, and a technical spec of the parts, the data, and the states of each payment. Two agents read the specs as the Builder would and listed each point where it would have to guess. They found 66 such points.

The principal answered each point. It takes its name from a team's principal engineer (the person who answers the hard design questions). In the line of Chapter 9, a gap in the spec goes to the Planner, which writes a new spec delta for Gate 1. A one-shot build meets its gaps all at once, before the first release, so the principal answers them from the specs that exist. It writes each answer into the *decision log* (the one file of numbered decisions, each with its reason and the parts of the specs that it comes from). During the build, each agent writes its new questions to a file and keeps working, and the principal answers them.

When the specs cannot settle a question, the principal does not choose. It sends the question to a person as an *escalation*, with the options, a recommendation, and a default. The build uses the default until the person answers, and the answer goes into the decision log too. This is a different rule from the stop rule of Chapter 9, where the line stops and asks instead of guessing. Here the build does not stop, but the default is written down with its reason before the build uses it, and the person can change it.

The person still has to answer each escalation, and agents work through the night. The cashier has a principal so that the build does not wait for the person at night. Later, the run also added an agent that answers escalations while the person is away. A written list keeps some choices for the person, such as any choice that makes a money safety rule weaker or changes how money moves. That agent may never merge to the main branch, release, deploy, spend money, or delete data.

Figure 19.3 shows one build step. The Builder reads the specs and asks the principal what the specs do not answer. What the specs cannot settle goes on to a person. Two checks look at each change. One is the build check, with no AI model in it. The other is a code reviewer (an agent that did not write the change) on a model from another provider, as Chapter 14 asks. The two checks send their problems back to the Builder. When both checks pass, a pull request goes to a person, who approves and merges the build step. The line of Chapter 14 has four checks, and a build step in this run used two of them. The full checks come before the first release, as the end of this chapter explains.

![Figure 19.3. Agents build from the specs.](figure-19-3.svg)

Figure 19.3. Agents build from the specs.

Nine agents built the first build step of the cashier in one day. The principal answered 115 questions from the specs. Only 9 questions needed a person. That build step runs with three simulated payment providers, and one command runs all of its tests.

Each later build step starts with a *kickoff*: before any code, three reader agents read it. One checks that the build step is ready, one reads the money safety rules, and one plays an attacker.

## Each answer becomes part of the spec

Each of the principal's answers changes, in a small way, what the product does. That makes the decision log part of the spec.

In a one-shot build, the specs reach the main branch before any code, unlike the rule of Chapter 9. On the line, a spec delta describes a change that is not built yet, so it waits for the code. In a one-shot build, the specs are the input that every build step reads, so they must be there first.

The cashier run keeps a frozen copy of the design and the specs on its own branch, so that anyone can build the product again from the specs. During the first build step, the principal kept answering questions after that copy was made. Two of those answers fixed money safety rules, after a review from outside the council. A rebuild from the frozen copy would have missed both answers, so it could have built a product without those two fixes.

The first fix copied the new answers into the frozen copy. The lasting fix is a rule that every build agent reads: a rebuild starts from the frozen copy and then takes the decision log from the main branch. The lesson for any one-shot build is wider. The specs and every answer about them are one spec, so freeze and copy them as one unit.

A decision log is also only as good as what a person checked. After one call about the cashier, the AI summary of the call listed a decision with one condition that the people on the call had not agreed. A person who was on the call saw it and pointed out the mistake. If nobody had checked, the wrong decision would have gone into the spec, and every agent after it would have built on it. So treat an AI summary of a meeting as a draft. A person checks it before it goes into the decision log.

## Building still finds what the design missed

The checks of the money safety council proved the money safety rules of the design. The build showed what those checks could not prove: how much detail the design had left open.

After the money safety council, the money safety rules changed by only a few lines in the first weeks of the build. The technical spec grew by about 1,800 lines, from about 7,100, and the formal model changed twice. In the first two weeks, the decision log grew to 560 decisions. The principal made 454 of them, a person made 65, and the other agents of the build made the remaining 41. So a person made about one decision in nine, and the principal took most of the load.

One part of the third build step shows how a gap grows. The Builder planned it as three commits. It took 46 commits in about 19 hours, and the Builder asked 26 questions about it. Three reviews of that work each found a problem, and each problem was fixed before the merge.

During the build, the principal answers each gap from the specs, and the decision log keeps each answer with its reason. The reviews catch the mistakes that remain, and a person reviews the plan of each new piece of work before agents start it.

Plan a one-shot build for both kinds of work: prove the risky rules before the build, and answer the detail during it.

The people who will run the product find another kind of gap. The checks test what the specs say. They cannot find a feature that the specs leave out, or one that works in a way the staff do not expect. The payment operations team (the staff who handle payments each day) tried the cashier after a build step. They found several basic features that did not work as they expected. So write the operating needs into the problem statement, such as the volume of payments and the daily work of the staff. And let the people who will run the product try the product after each build step, long before the first release.

## Attack the product during every build step

The reviews of the build look for mistakes. A cashier moves money, so the run also attacked the product while agents built it, not only before its release.

Three kinds of attack ran during the build:

- **A security agent on every change.** In the later build steps, a security agent joined the two checks of Figure 19.3. It reviewed each task, and wrote *exploit tests*: tests that try to break the change in the way that an attacker would. A change was accepted only after it held against them.
- **A penetration test of the product.** A *penetration test* is an attack that the owner allows, to find the holes before an attacker does. AI security tools attacked the product after its first build steps.
- **A group of attacker agents.** Many agents attacked an isolated copy of the cashier, with test money only. Their aim was to take money or data out of the system in any way they could find.

These attacks do not replace the tests. The cashier's tests of each money flow are fixed tests, as in Chapter 15: they run the same steps with every change, and they give the same answer each time. So they prove that the rules the team wrote down still hold. An attack starts from a goal, such as "take the money out", and the agents choose their own steps. Each run can try a path that nobody wrote a test for. Chapter 15 splits the work in the same way: the attackers find problems, and each confirmed problem becomes a fixed test. A cashier needs both, because each kind finds what the other cannot.

The problems that the attacks found were logged as an issue, and their fixes were planned into the next build steps. After the first build steps, the team decided to make these attacks part of every later build step.

The cashier run started its attacker agents in two ways, and you can do the same. One group had no context, only the goal, as an outside attacker would have. It looked for new problems. Another group had the kinds of attack that worked on earlier systems, because attackers try those first. It checked that the new cashier had not brought back an old problem.

Compliance needs the same early start, and so do the rules that a regulator sets. Write them into the problem statement and the money safety rules. Then the council attacks them with the rest of the design, and the attackers test them in each build step.

A problem that an attack finds during the build becomes one more task for the next build step. Close to the release, the same problem can hold up the release. A security review by someone outside the build should still come before the first release, but it should find little that is new.

## After version one, build in small changes

One-shot and delta-driven work fit two different moments in the life of a product. In delta-driven work, most of the effort goes into splitting the work into small changes. A one-shot build does not split the work, because its unit is a whole product. Its effort goes into proving that the whole design holds, which is what the checks and the formal model of this chapter did.

In the cashier run, each build step works on its own branch, and a person approves and merges its work. As in the demo shop of Chapter 8, that merge stands in for Gate 2. The first release to production is a separate decision. A cashier moves money, so in the terms of Chapter 11 all of it is a protected path. Before its first release, it needs the full checks of Part 2, a security review by someone outside the build, and a person's approval at Gate 2.

In the book's design, the strategy changes after the first release. The specs of the first version become the living spec. From then on, each change is a spec delta that moves along the line of Part 2, with a person at Gate 1 and at Gate 2. So one-shot work fits a new product, or a full rebuild, because neither one has a living spec to change.

New requirements do not wait for the first release. The rule is to keep them out of a running build until that build is complete. Then agents check whether the architecture already handles each one.

## For leaders

Name one person who owns the problem statement and the principles. In a one-shot build, they decide what every agent after them works toward. A weak statement gives a design that answers the wrong question, and each agent after it builds on that answer.

Plan the cost before the first run. The first council round of the cashier was estimated, before it ran, at 4 to 5 million tokens and several hours. Nobody measured the real cost of the whole run, so measure yours from the first round.

Plan for the time of the person who decides, too. In the cashier run, agents often waited at night for an answer. Give the agent that answers while that person is away a written list of the choices that it may not make, and keep those choices with the person.

When a team says that a design is proven, ask three questions:

- What does the formal model leave out?
- Which known bad versions fail?
- Which alarm fires when an assumption breaks?

A good answer names its own limits, as the cashier's judge did.

Treat the decision log as part of the spec, with the same review and backup.

Ask who attacks the product while it is built, and when the people who will run it first try it. If the answer to either question is "just before the release", the problems will come when they cost the most to fix.

Chapter 20 asks what agents that design and build whole products mean for the future of teams, and why you should keep building.

---

[← Previous](../part-3/) · [Contents](../README.md) · [Next →](../chapter-20/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**

[^1]: John Stuart Mill, [*On Liberty*](https://archive.org/details/onlibertyxero00milluoft), 1859, chapter 2, "Of the Liberty of Thought and Discussion".

[^2]: TLA+ and its model checker TLC are described on [the TLA+ home page](https://lamport.azurewebsites.net/tla/tla.html) of Leslie Lamport, who created the language.
