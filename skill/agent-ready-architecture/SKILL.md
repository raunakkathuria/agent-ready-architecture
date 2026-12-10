---
name: agent-ready-architecture
description: Check how ready one product is for AI agents to change it, with the ten questions from the book Agent-Ready Architecture, and plan the team's first 30 days. Use it when someone asks to scan a repo for agent readiness, asks whether their repo or product is agent-ready, wants their count on the ten questions, wants a plan to start building with agents, or asks for the agent-ready badge.
---

# Agent-ready architecture

This skill comes from the book *Agent-Ready Architecture* by Raunak Kathuria. It helps a team see how ready one product is for AI agents to change it safely, and what to do first. The whole book is free to read at https://raunakkathuria.github.io/agent-ready-architecture/.

The skill does three things:

- **Scan:** answer the ten questions for a repo, with proof.
- **Plan:** turn the answers into a plan for the team's first 30 days.
- **Badge:** write one line for the README that shows the count and the chapter to read next.

## Rules for every task

- **Read only.** Read the files and the git history. Do not run the project's code, its tests, or its build, and do not install anything.
- **No network unless the user allows it.** You may offer to use it, for example to read the branch settings with `gh api`, and you use it only after the user says yes.
- **Never show a secret.** Search the files and the git history for secrets, such as API keys, tokens, and private keys. If you find one, report its file and line, never its value.
- **Ask before you write.** You may show any text in the chat. Write no file, comment, or badge into the repo until the user says yes.
- **Proof, or not yes.** Answer yes only when you can point to the proof: a file, a check, a setting, or a name. If the honest answer is "mostly", the answer is no. Both rules come from the book.
- **No pass mark.** The count shows where the team starts. Do not grade it, rank it, or call it good or bad. Write as a colleague who helps, not as a judge.

Each question gets one of three answers:

- **yes:** you can point to the proof.
- **no:** the repo shows that the answer is not yes. Either the proof belongs in the repo and is missing, such as a CI step or a contract. Or the repo shows the opposite, such as a document that says the check is not required.
- **ask:** the proof often lives outside the repo, such as a branch setting, a list of owners, or a record of a restore, and the repo shows nothing either way. Ask the user for the proof. Count the answer as not yes until they show it. Never guess yes.

## Scan: answer the ten questions

Answer the questions for one product and one team. Before you start, settle the scope:

- If the repo holds more than one product, ask which one to scan.
- If the product spans several repos, ask which repos belong to it. Scan each repo that you can read, and ask about the others.

| # | Question | Read |
|---|---|---|
| 1 | Does every change, bug fixes included, start as a written change to the spec? | [Chapter 9](https://raunakkathuria.github.io/agent-ready-architecture/chapter-9/) |
| 2 | Does a named person approve what to build before any code is written? | [Chapter 8](https://raunakkathuria.github.io/agent-ready-architecture/chapter-8/) |
| 3 | Does a check that the agent did not write decide whether the work is done? | [Chapter 1](https://raunakkathuria.github.io/agent-ready-architecture/chapter-1/) and [Chapter 11](https://raunakkathuria.github.io/agent-ready-architecture/chapter-11/) |
| 4 | Does every repo run the same basic checks: tests, lint, a build or type check, a secrets scan, and review before merge? | [Chapter 11](https://raunakkathuria.github.io/agent-ready-architecture/chapter-11/) |
| 5 | Can you name the check that stops a change with a security problem? | [Chapter 11](https://raunakkathuria.github.io/agent-ready-architecture/chapter-11/) and [Chapter 18](https://raunakkathuria.github.io/agent-ready-architecture/chapter-18/) |
| 6 | Do the parts of the system reach each other only through documented APIs? | [Chapter 4](https://raunakkathuria.github.io/agent-ready-architecture/chapter-4/) and [Chapter 5](https://raunakkathuria.github.io/agent-ready-architecture/chapter-5/) |
| 7 | Does each business rule and business fact, such as a fee, live in one place outside the code? | [Chapter 6](https://raunakkathuria.github.io/agent-ready-architecture/chapter-6/) |
| 8 | Do you test, on a schedule, that you can restore your data without the service that holds it? | [Chapter 7](https://raunakkathuria.github.io/agent-ready-architecture/chapter-7/) |
| 9 | Does every agent have a named owner? | [Chapter 18](https://raunakkathuria.github.io/agent-ready-architecture/chapter-18/) |
| 10 | Has someone tested the switch that stops your agents? | [Chapter 17](https://raunakkathuria.github.io/agent-ready-architecture/chapter-17/) |

For each question, look for the proof below. These places to look are this skill's suggestions. The questions and the rule of proof come from the book. The book has no "not applicable": every question gets yes, no, or ask.

Questions 3, 4, and 5 need checks that are *required*: a setting stops a merge while the check fails. A check that is not required stops nothing. The branch settings are not in the repo. So a yes needs the setting, which the user shows you, or which you read with `gh api` after the user allows it. Two things in the repo show a no: documents that say the check is not required, and commits that reached the main branch without a pull request.

1. **Every change starts as a spec change.** Find the *spec*: the written description of what the product must do, such as a `specs/` folder or the API contracts. Then read the last 20 merged pull requests. Answer yes only if each one, bug fixes included, changed the spec, or carries a spec change that a person approved before the code was written. A commit that a job makes after a person's approval, such as folding an approved spec change into the spec, is part of that change. Any other commit that reached the main branch without a pull request did not start as a spec change, so it makes the answer no. If you cannot see the approvals without the network, say so under the table.
2. **A named person approves what to build.** Look for an approval that must happen before the code is written. Examples are a required approval on each spec change, an issue label that a named person sets, or a `CODEOWNERS` entry for the spec folder. A review of the code after it is written does not count. The approver must be a named person, not only anyone with write access.
3. **A check that the agent did not write decides when the work is done.** Look for a CI workflow that runs on every pull request and blocks the merge when it fails. Then look at who controls the check. The agent that builds a change must not be able to change the check that judges it, such as the test command or the CI file. If it can do so in the same change, with no person seeing it, the answer is no.
4. **Every repo runs the same basic checks.** The book calls them the *floor of checks*: tests, lint, a type check or a build, no secrets in the code, and review before merge. Find each of the five as a CI step, or for review, as a required review, in every repo of the product. A missing step makes the answer no. So does a step that covers only part of the code, such as lint on some folders only. Your own search for secrets does not count, because the floor needs a check that runs on every change.
5. **You can name the check that stops a change with a security problem.** Name the CI step that fails the build on a security finding, such as a dependency audit or a code scan. A scan that only reports, or that an agent or a person runs by hand, does not count.
6. **The parts reach each other only through documented APIs.** Look for a documented API for each part: an OpenAPI file, or a spec that lists each endpoint with its inputs and its errors. Then look for ways around the APIs: a part that reads another part's database, a database that two parts share, or code that imports another part's internals. A library that the parts share on purpose is not a way around. If the product has only one service, look at how its apps reach it. One way around the APIs makes the answer no.
7. **Each business rule and business fact lives in one place outside the code.** A *business rule* is a decision that the company makes, such as who pays which fee. A *business fact* is a value that it decides, such as the fee itself. The home is one place that the code asks when it runs, such as a rules engine that other services call through an API. A rule that is written in the spec and also copied into the code has no single home, because the copies can drift apart. Look for the same limit or fee in more than one place, or in the code of a web or mobile app.
8. **The team tests, on a schedule, that it can restore the data without the service that holds it.** Look for a scheduled job that restores a backup of the data to a place that does not depend on the service that holds it. A backup alone does not count, and neither does a restore that was never run. Data that lives only in memory and is thrown away on a restart, such as a demo's sample data, is not data to restore. If the product stores no data of its own, ask where the data that it depends on lives, such as issues in a hosted tool. Then ask about the restore of that data.
9. **Every agent has a named owner.** An *agent* is anything that acts on the repo with an AI model. List each one: each workflow or job that calls a model, each local script that runs one, and each bot account that an agent acts through. A bot that calls no model, such as a bot that only opens update pull requests, is not an agent. Configuration files, such as skills and prompts, are not agents of their own. They belong to the agent that reads them. Answer yes only if each agent on the list has a named person as its owner, written down.
10. **Someone has tested the switch that stops the agents.** Find the switch, such as a credential or a flag that turns the agents off. *Tested* means that someone used the switch and saw the agents stop, and wrote down when. A test that only checks that the switch is wired in does not count. The switch must stop every agent from question 9.

### Report the scan

Show one table with four columns: the question's number, the answer (yes, no, or ask), the proof or what is missing, and the chapter to read. Link each chapter to the free edition. Under the table, add one line that says what you could not see, such as the branch settings or the repos that you could not read. Then give three things:

- **The count:** the number of yes answers, out of 10. Count each "ask" as not yes, and say what proof would turn it into a yes.
- **Read next:** if question 3 or question 4 is a no, start with Chapter 11, because the checks come before the agents. This rule comes from the book. Otherwise, name the chapter of the first no.
- **Keep the count:** suggest that the team writes down the count and the date, and scans again after its first 30 days.

## Plan: the first 30 days

Read `references/first-30-days.md`. It is the book's plan for one team and one product. If there is no scan yet, run the scan first. Then fit the plan to the scan:

- Keep the book's order: name the owners, put the floor of checks in, write the spec and the standards down, and run one small change through the spec.
- For each week, say which of the team's no answers it works on. Leave out a step when the team already does it, and say so. Keep the steps that match no question, such as writing the standards down and the three stop rules.
- List the no answers that no week covers, with their chapters, as work for after the first 30 days. Question 10 is not one of the four topics that the plan says can wait: those are about releasing without a person, not about the switch.
- Keep the one number that the book asks the team to measure from the first day: the days from a customer's problem to its fix in production.
- Say that the order and the number of days are the author's suggestion, and that nobody has measured them, as the book says.

## Badge: one line for the README

After a scan, offer the badge in one sentence. When the user asks for it, show one line for the README in the chat, such as:

`[Agent-ready: 6/10 · next: Chapter 11](https://raunakkathuria.github.io/agent-ready-architecture/ten-questions/)`

The link goes to the page "Ten questions show where you stand". If the user asks for an image, give a shields.io badge. Use the same neutral color for every count, because the count has no pass mark:

`[![Agent-ready: 6/10 · next: Chapter 11](https://img.shields.io/badge/agent--ready-6%2F10%20%C2%B7%20next%3A%20Chapter%2011-blue)](https://raunakkathuria.github.io/agent-ready-architecture/ten-questions/)`

Tell the user that a badge in the README makes the count public, and ask before you add it.

## About this skill

© 2026 Raunak Kathuria. This skill comes from the book *Agent-Ready Architecture*, and it is licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). You may share and adapt the skill, also at work, if you credit the author and link to the book. The book itself is licensed under CC BY-NC-ND 4.0. Read the book free at https://raunakkathuria.github.io/agent-ready-architecture/, or get the PDF and EPUB at https://leanpub.com/agent-ready-architecture.
