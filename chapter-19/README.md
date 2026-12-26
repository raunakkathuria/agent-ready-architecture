# 19. One-shot product development

**How agents design and build a new product from a problem statement**

*Why a new product needs a different strategy from the spec delta. How a council of agents makes, attacks, defends, and judges a whole design. How a person steers the run through its inputs. Why every round must end on a check. How agents build from the specs, and who answers their questions. Why agents attack the product during every build step.*

<p align="center">* * *</p>

> "He who knows only his own side of the case, knows little of that."[^1]
>
> John Stuart Mill

The line of Part 2 changes a product through spec deltas (changes to its living spec). A new product has no living spec yet, so there is nothing for a spec delta to change.

A *one-shot build* makes the whole first version of a product from one *problem statement*. The statement says what the product must do, what a good result looks like, and what the agents may read. A *council* (a group of agents with separate jobs) writes and checks the design. Then agents build the product in steps. "One-shot" does not mean one try, because the council works in rounds.

A person writes none of the design or the code, but approves the plan and each build step. The person also steers the run through its inputs, and answers the few questions that the specs cannot settle.

The approach rests on three ideas. The inputs are clear: a short problem statement and public documents. Agents check agents: the agent that made the work is not the one that judges it. And people make few choices. Each choice is written down. When a question about the specs waits for a person, the agents continue with a default that is written down, and the person can change it.

Here is the run in five steps:

1. **Write the problem, not the design.** A person writes the problem statement and names the inputs that the agents may read.
2. **Design: make, attack, defend, and judge.** Researchers collect facts, and an architect writes the design. A critic attacks it, an advocate answers each attack, and a judge decides. A fresh agent checks the judge's result, and the final design becomes the specs that builders read. For a product that moves money, a later round adds attackers and a formal model of the money.
3. **Approve the plan, then prepare the build.** A person approves the build plan, which takes the place of Gate 1 (the approval of what to build, in Chapter 8). Then reader agents list each point where the Builder would have to guess, and an agent called the *principal* answers each point from the specs.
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

So the first job of the person is the problem statement. In the terms of Chapter 8, it does the work of Discover and Define, and the council does the work of Design. It says what the product must do, and how to know that it works. It leaves the design out on purpose. A design that the person writes into the statement would reach the build without any agent attacking it.

## Separate agents design, attack, defend, and judge

The council read only those two files and public web pages. Each agent in it had one job, so that different agents made the design, attacked it, defended it, and judged it. Chapter 14 gives the reason, and it holds for a design too: the agent that made the work is a poor judge of it.

The council had five roles:

- Two researchers, who worked in parallel. One studied the market, and the other read the API documents of the payment providers.
- An architect, who wrote the design.
- A critic, who attacked the design with concrete cases.
- An advocate, who answered each attack.
- A judge, who decided each point and wrote the final design and the build plan.

Each *round* of the council runs this work once. Inside a round, the debate between the architect, the critic, and the advocate can go back and forth more than once before the judge decides. In the second round, a fresh agent also read the judge's result as a final check.

Figure 19.2 shows one round from the top down. The person sets the inputs at the top. In the middle, the architect, the critic, and the advocate debate. Then the final check sends each problem back to the judge on the red dashed arrow, and the fix is checked again. At the bottom, the person approves the plan.

![Figure 19.2. A council of agents writes and attacks the design.](figure-19-2.svg)

Figure 19.2. A council of agents writes and attacks the design.

The advocate defends the design. In my experience, few teams of people give anyone this job. Without the advocate, the judge hears only the attack, and the critic wins every point. The advocate must also be honest. Its instructions say: "Be honest: defend a choice only when it is correct, and accept an attack when it is right. A judge decides each point."

In the second round, the final check and a review from outside the council found 22 problems in the design, and the judge fixed all of them. Most findings came from agents that had not written the text that they checked.

A single agent that writes a design and then checks it mostly confirms what it already thinks. So split the jobs, and give the defense its own agent.

## The person steers by changing the inputs

The council made every design decision. I still had to steer it, and I did so in one way only: by changing what went in.

When I wanted a different design, I changed the problem statement, not the design. The first statement tied the cashier to one cloud provider, and the first design followed it. But the product was meant for any company. So I changed the statement to ask for a design that needs no single cloud provider. The second round then adapted the first design to the new statement.

A rule about money went in the same way. A *payout* is money that the cashier sends out to a customer, as a withdrawal or a refund. After the second round, I decided how the cashier treats a payout that fails. The council got that rule as an input, and a short third round applied it. The critic and the judge then tested the rule against its edge cases.

Each of the person's decisions becomes an input or a line in a record. Then the council can apply it, a later check can test it, and a second run starts from the same decisions. An edit that the person makes directly in the design leaves a part that no agent attacked and no record explains.

## Passing a check does not prove a design safe

A design that passes its checks can still have a problem. The rule for failed payouts shows this. The judge called this rule safe twice, and each time the next check found one more problem, which the round fixed. So the judge changed its claim. It said only that it knew of no problem that was left.

When agents only read a design, the next check can still find another problem. Most features can accept that. Money cannot: a payout paid twice is a loss for the company, and a lost deposit is a loss for the customer.

So the run added a fourth round, with new agents and one subject: how money could be lost, by mistake or by attack. This book calls it the *money safety council*. It started with principles, not attacks. Agents drafted a short list of *money safety principles*, and a person approved them before any attacker started. The first principle is "Paranoia by default".

The design also has *money safety rules*, which no company, setting, or deadline may change.

Then three attacker agents read the design. One played an outside attacker, and one a customer who commits fraud. The third played a part of the system under an attacker's control, such as the part that connects the cashier to one payment provider.

## A model checker tries every order of the steps

The attackers read the design, as the earlier checks did. The new part of the round was a *formal model*: an exact description of the states that money can be in, and of the steps that move it between them. An agent wrote it in TLA+ (a language for this kind of description). Then a *model checker* (a tool called TLC) tried every order of events up to a size limit, such as three payouts for one customer. It reported each rule that broke, with the exact order of events that broke it.[^2]

The model checker found 12 rules of the design that broke in some order of events, and it gave the exact order for each one. The round fixed each one in the design.

A model check is only as good as the rule that it checks. So each new money safety rule gets a *known bad version*: a copy of the formal model with one mistake made on purpose. TLC must fail on each known bad version, and there are 22 of them. Chapter 11 calls this red before green: a check counts only after you have seen it fail.

At the end of the round, every run of the formal model gave the expected result. Each run of the fixed design passed, and each run that was meant to fail did fail.

The formal model does not prove that the cashier never loses money. No formal model can prove that about a real system. It proves the rules of the design, inside its size limits and its stated assumptions. So each assumption has an alarm, which tells the people who run the cashier when the assumption breaks. For example, the design assumes that each payment provider does what its documents say. An alarm compares the cashier's records with the provider's reports, and it fires when the records and the reports differ.

The plan also adds tests that drive the real code with the same orders of events as the formal model, so that the code must follow the design. The build check runs the model checks and those tests on each pull request. Without that check, the code could move away from the design.

## Check again after every fix

A fix can bring a new problem. In the money safety council, the judge fixed the problems that a check found, and the next check read the fixes and tested every attack again. For more than 13 hours, each check found a new *critical* problem (one that could lose money or let one person move it), often in a recent fix. Every one of these problems was in the design. A problem costs less to fix there than in a released product.

The round's instructions allowed three checks, and the third still found a critical problem. So I set five rules for every later round:

1. **End on a check.** The last step of a round is a check of the last fix. If that check finds a critical problem, a short check of only its fix follows, or the problem goes to a person.
2. **List every event that a new rule must handle.** Several of the new problems came from an event that a new money safety rule did not cover. So each new rule lists the events that affect it, and the formal model includes each one. The rule also gets a known bad version, which must fail.
3. **Check the change, not everything.** After the first check, each check reads only what the last fix changed. It looks for problems that the fix brought in, so each check can find fewer problems than the one before.
4. **Keep the round fast.** Run again only the model runs whose files changed, and split a large judge step into agents that work at the same time.
5. **For insiders, look for missing controls.** An *insider* is a person inside the company, such as a staff member with access to the money. A *control* is a rule or a check that stops a person from misusing their access, such as a second person who must approve a payout. For each kind of insider, the round lists the controls that are missing, not attack paths.

With these rules in place, the problems got less serious with each check. After four more checks, no critical problem was left, and no high one (the next level down). So the round ended.

Then a code reviewer from outside the council read the round's pull request, on a model from another provider. It found one more problem that could lose money, which every check of the council had missed. The fix got its own known bad version, and one more check read only that fix. That check found only four minor points.

So add a reviewer from outside the council. The council's own checks read the design in the same way that the council wrote it. A reviewer from outside reads it differently.

## The money safety rules shape the design

The design has one main aim, which comes from the problem statement: money is never lost, and never moved two times. The money safety rules turn this aim into things that the cashier must do. Some rules say where the record of each payment lives. Others say when the cashier may trust a message from outside, and which actions need two people. A check holds the build to each rule.

The design also splits the cashier in two, because it must fit any company. A shared core holds no facts about one company. Each company adds what is its own, such as its settings and its contracts with payment providers. Chapter 2 describes the same idea with LEGO® bricks: a standard core, with the parts that differ plugged in around it.

## An agent answers the Builder's questions

Before agents build, a person approves the build plan. Gate 1 in Chapter 8 also has a working preview to try, but the cashier run had none.

The next risk is a gap in the spec. A builder that meets a gap guesses, and as Chapter 8 explains, a guess reads well, so a reviewer may not spot it. So the run looked for the gaps before any code existed.

The design is the council's long text, with the reason for each decision. The specs are the documents that builders read: a product spec in plain words, and a technical spec of the parts, the data, and the states of each payment. Two agents read the specs as the Builder would and listed each point where it would have to guess. They found 66 such points.

The principal answered each point from the specs. It takes its name from a team's principal engineer (the person who answers the hard design questions). It writes each answer into the *decision log*: one file of numbered decisions, each with its reason and the parts of the specs that it comes from. During the build, each agent writes its new questions to a file and keeps working, and the principal answers them.

When the specs cannot settle a question, the principal does not choose. It sends the question to a person as an *escalation*, with the options, a recommendation, and a default. The build uses the default until the person answers, and the answer goes into the decision log too. This is a different rule from the stop rule of Chapter 9, where the line stops and asks instead of guessing. Here the build does not stop, but the default is written down with its reason before the build uses it, and the person can change it.

Agents keep working when the person is away. So the run later added an agent that answers escalations during that time. A written list keeps some choices for the person, such as any choice that makes a money safety rule weaker or changes how money moves. That agent may never merge to the main branch, release, deploy, spend money, or delete data.

Figure 19.3 shows one build step. The Builder asks the principal what the specs do not answer, and what the specs cannot settle goes to a person. Two checks look at each change. One is the build check, with no AI model in it. The other is a code reviewer (an agent that did not write the change) on a model from another provider, as Chapter 14 asks. Both send their problems back to the Builder. When both checks pass, a pull request goes to a person, who approves and merges the build step. The other checks of Chapter 14 come before the first release.

![Figure 19.3. Agents build from the specs.](figure-19-3.svg)

Figure 19.3. Agents build from the specs.

The specs answered most of the questions. In the first build step, the principal answered 115 questions from the specs, and only 9 questions needed a person. Nine agents built that step in one day. That build step runs with three simulated payment providers, and one command runs all of its tests.

Each later build step starts with a *kickoff*: before any code, three reader agents read it. One checks that the build step is ready, one reads the money safety rules, and one plays an attacker.

## Each answer becomes part of the spec

Each of the principal's answers changes, in a small way, what the product does. That makes the decision log part of the spec.

In a one-shot build, the specs reach the main branch before any code, unlike the rule of Chapter 9. On the line, a spec delta describes a change that is not built yet, so it waits for the code. In a one-shot build, the specs are the input that every build step reads, so they must be there first.

To build the product again, agents need the specs and the decision log together. The cashier run keeps a frozen copy of the design and the specs on its own branch for this purpose. After that copy was made, the principal kept answering questions. Two of its answers fixed money safety rules, after a review from outside the council. A rebuild from the frozen copy alone would have missed both fixes.

So a rebuild now starts from the frozen copy and then takes the decision log from the main branch. In any one-shot build, the specs and every answer about them are one spec, so never use one without the other.

Decisions from meetings go into the decision log too, so a person must check them first. After one call about the cashier, the AI summary of the call listed a decision with one condition that the people on the call had not agreed. A person who was on the call saw the mistake. If nobody had checked, every agent after it would have built on the wrong decision. So treat an AI summary of a meeting as a draft until a person has checked it.

## Building still finds what the design missed

The checks of the money safety council proved the money safety rules of the design. The build showed what those checks could not prove: how much detail the design had left open.

After the money safety council, the money safety rules changed by only a few lines in the first weeks of the build. The detail around them grew much more: the technical spec grew by about 1,800 lines, from about 7,100. The principal made most of the new decisions in the first two weeks, and a person made about one in nine.

A short plan can hide a lot of missing detail. The Builder planned one part of the third build step as three commits. It took 46 commits, and the Builder asked 26 questions about it. Three reviews of that work each found a problem, and each problem was fixed before the merge.

A person reviews the plan of each new piece of work before agents start it, and the reviews catch the mistakes that remain.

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

Use a one-shot build for a new product or a full rebuild, because neither one has a living spec to change. After the first release, work in small changes. The specs of the first version become the living spec. From then on, each change is a spec delta that moves along the line of Part 2, with a person at Gate 1 and at Gate 2.

A merge is not a release. In the cashier run, each build step works on its own branch, and a person approves and merges its work. The first release to production is a separate decision. A cashier moves money, so in the terms of Chapter 11 all of it is a protected path. Before its first release, it needs the full checks of Part 2, a security review by someone outside the build, and a person's approval at Gate 2.

New requirements can come before the first release. Keep them out of a running build until that build is complete. Then agents check whether the architecture already handles each one.

## For leaders

Name one person who owns the problem statement and the principles. In a one-shot build, they decide what every agent after them works toward. A weak statement gives a design that answers the wrong question, and each agent after it builds on that answer.

Plan the cost before the first run, and measure it from the first round. The first council round of the cashier was estimated, before it ran, at 4 to 5 million tokens and several hours. That is an estimate, not a measured cost.

Plan for the time of the person who decides, too. If an agent answers while that person is away, give it a written list of the choices that it may not make, and keep those choices with the person.

When a team says that a design is proven, ask three questions:

- What did the proof leave out?
- Did the check fail when you put a mistake in on purpose?
- What warns you when an assumption turns out to be wrong?

A good answer also says what the team does not know.

Treat the decision log as part of the spec, with the same review and backup.

Ask who attacks the product while it is built, and when the people who will run it first try it. If the answer to either question is "just before the release", the problems will come when they cost the most to fix.

Chapter 20 asks what agents that design and build whole products mean for the future of teams, and why you should keep building.

---

[← Previous](../part-3/) · [Contents](../README.md) · [Next →](../chapter-20/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**. The [paperback](https://www.amazon.com/dp/B0HXFSWSWS) and the [Kindle edition](https://www.amazon.com/dp/B0HXFZ4DN3) are on Amazon.

[^1]: John Stuart Mill, [*On Liberty*](https://archive.org/details/onlibertyxero00milluoft), 1859, chapter 2, "Of the Liberty of Thought and Discussion".

[^2]: TLA+ and its model checker TLC are described on [the TLA+ home page](https://lamport.azurewebsites.net/tla/tla.html) of Leslie Lamport, who created the language.
