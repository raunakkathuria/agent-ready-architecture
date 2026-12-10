# Start small in the first 30 days

This book describes a whole line, and you do not need the whole line to start. This plan is for one team and one product. The advice comes from the chapters. The order and the number of days are my suggestion, and nobody has measured them.

**Days 1 to 7: choose one product and name its owners.** A leader picks one product and one team. Do not start with an agent that routes work across all teams ([Chapter 20](https://raunakkathuria.github.io/agent-ready-architecture/chapter-20/)). The leader names the person who decides at Gate 1 and the person who decides at Gate 2 ([Chapter 8](https://raunakkathuria.github.io/agent-ready-architecture/chapter-8/)). Each repo gets a named owner, who approves its release at Gate 2 ([Chapter 9](https://raunakkathuria.github.io/agent-ready-architecture/chapter-9/)). The team answers the ten questions in SKILL.md, and writes down the one number that this plan keeps.

**Days 8 to 14: put the floor of checks in.** The checks come before the agents ([Chapter 1](https://raunakkathuria.github.io/agent-ready-architecture/chapter-1/)). The team adds a short floor that every repo must pass: tests, lint, a type check or a build, no secrets in the code, and review before merge ([Chapter 11](https://raunakkathuria.github.io/agent-ready-architecture/chapter-11/)). For each rule, the team names the check that blocks a change that breaks it, and starts with security. A new check can fail most of the existing work on its first run, as one check in Chapter 11 did, so plan the time to fix what it reports. The team also names its protected paths, such as payments and login, which need more checks.

**Days 15 to 21: write the spec and the standards down.** A product with no spec cannot enter the line. So agents write its spec from its code, a step that Chapter 10 calls code-to-spec. The product's owner then reviews that spec. Until the owner has reviewed it, the spec may copy the code's bugs. Senior engineers write the team's standards as plain files in one shared repo, where every agent reads them ([Chapter 12](https://raunakkathuria.github.io/agent-ready-architecture/chapter-12/)).

**Days 22 to 30: run one small change through the spec.** Pick one bug. The change starts as a spec delta, and a person approves it at Gate 1 ([Chapter 9](https://raunakkathuria.github.io/agent-ready-architecture/chapter-9/)). An agent builds the fix, and a check that the agent did not write decides whether the work is done. The person at Gate 2 opens the proof of red before the release ([Chapter 11](https://raunakkathuria.github.io/agent-ready-architecture/chapter-11/)). Before the line runs alone, give it its three stop rules ([Chapter 9](https://raunakkathuria.github.io/agent-ready-architecture/chapter-9/)).

## Keep one number from the first day

Measure the days from a customer's problem to its fix in production ([Chapter 8](https://raunakkathuria.github.io/agent-ready-architecture/chapter-8/)). I suggest that you write the number down before the first change, and again after each change that goes through the line. Chapter 14 gives a rule for measures like this one: measure customer journeys, not test counts.

## Four topics can wait

I suggest that four topics wait until after the first 30 days:

- the discovery agent ([Chapter 15](https://raunakkathuria.github.io/agent-ready-architecture/chapter-15/))
- the self-healing loops ([Chapter 16](https://raunakkathuria.github.io/agent-ready-architecture/chapter-16/))
- release without a person at Gate 2 ([Chapter 17](https://raunakkathuria.github.io/agent-ready-architecture/chapter-17/))
- one-shot builds ([Chapter 19](https://raunakkathuria.github.io/agent-ready-architecture/chapter-19/))

The first three run on the line, and the line needs the floor of checks and the spec first. A one-shot build is for a new product, so it waits until you plan one.

From *Agent-Ready Architecture* by Raunak Kathuria: https://raunakkathuria.github.io/agent-ready-architecture/first-30-days/. © 2026 Raunak Kathuria. In this skill, the plan is licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).
