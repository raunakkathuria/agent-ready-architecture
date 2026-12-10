# 12. Skills: standards that every agent reads

**How company standards and judgment reach every agent and every team**

*Why an agent follows only the standards that it reads. How a team writes its standards and judgment once, as plain files. Why copies drift, and why each repo pins one exact version instead. Which standards must fail CI, and which only guide. Who owns each rule.*

<p align="center">* * *</p>

> "Civilization advances by extending the number of important operations which we can perform without thinking about them."[^1]
>
> Alfred North Whitehead

Chapter 11 listed the non-negotiables and the checks that block a change that breaks them. A check catches a mistake after an agent makes it. Avoiding the mistake is cheaper than catching it. To avoid it, every agent must know the standards before it starts to work. Written standards tell the agent what good work looks like, and the checks catch the mistakes that remain.

An agent knows only what it reads. So a team writes its standards and its judgment down once, as plain files that every agent reads before it acts. These files live in one shared repo, and each rule has an owner. Each repo refers to one exact version of the files and never keeps a copy, because copies drift. A repo moves to a new version through a pull request that a person reviews. And a *CI check* (an automatic check that runs on every pull request) fails a repo that breaks a required standard.

Figure 12.1 shows this flow from the top down. The standards are written once, in one shared repo. Each repo *pins* one version: it names one exact version of the standards and uses only that one. Every agent reads the pinned version before it acts, and a CI check in each repo fails when a required standard is missing. In the figure, the shared repo holds two versions of the standards. One of the three example repos has moved its pin to the new version, through a pull request that a person reviewed.

![Figure 12.1. Standards written once, and each repo pins one version.](figure-12-1.svg)

Figure 12.1. Standards written once, and each repo pins one version.

## An agent follows only what it reads

A new developer learns the team's standards over months, from reviews, meetings, and mistakes. An agent does not learn over months as a person does. It starts each session with no memory of the last one. If a standard is not in a file that the agent reads, the agent does not follow it. Where the files say nothing, the agent guesses, and each run can guess differently.

Teams use three kinds of file to give agents their standards:

- *Steering documents* hold the rules that every repo shares, such as the engineering philosophy, the naming rules for APIs, and the rules for money code. A rule says what must be true.
- `AGENTS.md` (the instruction file from Chapter 11) is the one file in each repo that every agent reads first. It holds that repo's own rules, and it points to the shared ones.
- A *skill* is a folder of instructions that teaches an agent one practice: what to do, the rules, and what good work looks like. A review skill, for example, says how to review a change and what to look for.

A skill is about how to do a job well, such as a review. It does not say how to build a feature. How to build stays the choice of the build system, as Chapter 10 explains: the spec says what to build, never how.

The demo shop from Chapter 8 (the small public shop that runs the line) keeps its standards in one `AGENTS.md`. Each coding tool has its own file name for instructions, such as `CLAUDE.md` for Claude Code and `GEMINI.md` for Gemini CLI. In the demo shop, each of those files is only a short pointer to `AGENTS.md`. The repo explains why: "so every agent reads the same thing and there is nothing to keep in sync."[^2]

A skill works the same way across tools. I wrote a skill for clear writing, with its rules and a script that checks a text against them. The skill is kept once, in one folder. Claude Code, Codex, and Cursor each read it from there, some of them through a link to that folder. Every chapter of this book is checked with that skill. When a rule in the skill changes, every tool uses the new rule in its next session.

I often say that skills are the new programming language. Code still runs the product. But the team's practices, such as how to review a change or how to handle money, now live in skills, and agents apply them.

## Keep standards in one shared repo

Once a team writes its standards down, it must decide where to keep them. Copying them into each repo works at first, but the copies drift over time.

A pilot once copied the same rules into three places, and each of the three copies drifted. The design notes say that the case for one source was "made by the pilot rather than by argument".

So each repo refers to one shared skills repo and never keeps a copy that a person edits. Each shared rule has one home. An agent can help to keep it that way. The demo shop uses a *cleaner* skill from my build tool. The cleaner sweeps a whole repo for problems that no single change brought in, such as a rule stated twice. Its instruction is to give each thing one home. A duplicate becomes a pointer to that home, never a second copy.

There is one exception. Some agents run in a sandbox (a closed space with no network), so they cannot read the shared repo. A machine can make a copy from the source for such an agent. The copy comes with a hash (a short code that changes if even one character of the file changes). With the hash, the machine can check that the copy still matches its source. The rule is that a copy made and checked by a machine is allowed, and a copy kept by hand is not.

## Each repo pins one exact version

A repo that refers to the shared skills repo must say which version it uses. Table 12.1 compares the three ways to share a skill.

Table 12.1. Three ways to share one skill.

| How each repo gets the skill | What happens when the skill changes |
|---|---|
| It keeps its own copy. | The copies drift apart, and nobody notices. |
| It always uses the latest version. | Every repo changes at once, without a review. |
| It pins one exact version. | Each repo moves to the new version on purpose, in a pull request. |

The third way is the rule. Each repo pins the shared skills repo to a full commit ID (the long code that names one exact state of a Git repo). A tag, such as `v1`, can be moved to point at another commit. A full commit ID cannot be moved.

Pins do not move by themselves, so a bot can open a pull request when a new version is ready. Keep auto-merge off for these pull requests, so that a person reviews each move.

A new version must also work for the repo that uses it. So before a repo moves its pin, it should run tests that show the new version still works there.

The demo shop shows why shared files must be tested from the side of the repo that uses them. Other teams can adopt the demo shop's line by copying a few short files that call the shared steps. The demo shop itself called the steps in another way, so those short files had never run anywhere. I tested adoption in a new repo by following the README. Every step waited for a lock that its own caller held, so the line failed on its first issue. The fix added a test that reads the short files and fails if one of them repeats the mistake.[^3]

Those short files still call the shared steps by the tag `v1`, to keep the demo simple. A real repo should pin a full commit ID, as the rule above says.

## Only required standards block a change

Not every file that an agent reads must block a change. The non-negotiables from Chapter 11 must, so each one has a check that fails CI. Most of a skill only guides the agent, and its findings add comments, as Chapter 11 explained for model findings. The rule for the required part is short: a standard counts only when a CI check enforces it and fails on each break.

A required check must also reach many repos at once. The readability check from Chapter 11 shows how. It started as two skills in one product repo. One skill held the team's standard for documents. The other found filler (the empty words that make a text long without saying more). Within two days, the skills moved to the shared skills repo with their check scripts. Then an *org ruleset* (a GitHub setting that makes a check required in many repos at once) could require the check on every pull request.

A new check of this kind blocks changes in one pilot repo from its first run. The other repos join later, in report-only mode, after their teams are told, and block after that. That is the order from Chapter 5 for a new check: block in one pilot repo, report in the others, then block everywhere.

## A person owns each rule

A check makes agents follow a standard closely. That is the goal, but it also means that a bad rule spreads as fast as a good one. So each rule needs a person who owns it.

One engineer found a money rule that had come into the steering documents from generic advice. It said to store money as whole numbers of the smallest unit, like the demo shop's cents from Chapter 11. That rule fits a shop, but the engineer found that it did not fit every product that the agents worked on. The engineer warned that generic advice like this, once it is in a skill, can be worse than having no skill at all.

So a named owner reviews each steering rule and each outside skill before the team adopts it. The owner also chooses which rule fits which kind of product. A skill that one person wrote for their own work becomes a standard for the whole company when it is added to the shared skills repo. Then each repo moves to it after its own tests pass.

There is no fixed number of rules. But each rule must be worth the cost that it adds to every build, as Chapter 11 explains for the non-negotiables. When a result is wrong, the owner fixes the rule that caused it. The cleaner skill finds the rules that are stated twice, or that no check enforces, so that the owner can remove them.

## For leaders

Ask your senior engineers to write their judgment down as skills. Their reviews then reach every change, not only the changes that they have time to read.

One shared skills repo is enough. You do need a named owner for each rule, because a bad rule from outside advice reaches every agent that reads it.

Each move to a new version is a pull request that a person reviews, so plan that time.

Chapter 13 asks which agents work on the line, and what each one may and may not do.

---

[← Previous](../chapter-11/) · [Contents](../README.md) · [Next →](../chapter-13/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**

[^1]: Alfred North Whitehead, [*An Introduction to Mathematics*](https://archive.org/details/introductiontoma00whitiala), 1911, chapter 5, "The Symbolism of Mathematics".

[^2]: [Line 3 of the demo shop's `AGENTS.md`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/AGENTS.md#L3), and [`CLAUDE.md`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/CLAUDE.md), one of the short pointers.

[^3]: [The commit that fixed the short files for adopting teams](https://github.com/raunakkathuria/adlc/commit/6396a025145993e808e4cb16b3d624a4732894e3). Its message explains why the files had never run.
