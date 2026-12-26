# Part 1: The architecture

## Introduction to Part 1

The Introduction described how a few rules let Deriv build a new system and move its customers to it. Part 1 gives five of those rules a chapter each, after two chapters that give the reasons for them. Each chapter shows what its rule asks of a team, and what the rule protects when AI agents write the code.

- **Chapter 1, Why architecture matters more than ever.** AI agents write code fast, but they are non-deterministic, and a stronger model does not change that. So the architecture around an agent decides what you get. A person decides what to build, the system keeps each change small, and a check that the agent did not write decides whether the work is done.
- **Chapter 2, Parts that fit together, like LEGO bricks.** Why can a system built from standard parts change one part at a time, when a system built as one piece cannot? The chapter maps LEGO® bricks onto the parts of a system, and shows which few parts every team must share.
- **Chapter 3, The three layers.** The data, the API logic, and the user applications change at different speeds, so each one gets its own layer. An agent that changes one layer should need to read only that layer and the API next to it.
- **Chapter 4, API-first architecture.** A person approves the API contract before anyone builds. Agents that work in separate repos share no session, so the contract is the one thing that they all read.
- **Chapter 5, The API mandate.** A rule that people must remember does not hold when a deadline is close. The chapter shows how the architecture closes the paths around the API, such as a direct read of another part's database. A test tries each path to find the ones that are still open. One shared check is designed to stop a change that breaks the rule.
- **Chapter 6, Business rules outside the code.** When each system keeps its own copy of a rule, the copies drift apart, and a customer gets two answers to one question. One rules engine is meant to give every system, and every agent, the same answer.
- **Chapter 7, Data sovereignty.** You can rent every tool and still own your data. The chapter shows how, and why an agent must say "unknown" instead of guessing a number.

Together, these chapters describe a system that agents can change without breaking the rest. Part 2 builds the assembly line that makes those changes.

Chapter 1 begins with the question beneath all of these rules: why does the architecture matter more when agents write the code?

---

[← Previous](../introduction/) · [Contents](../README.md) · [Next →](../chapter-1/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**. The [paperback](https://www.amazon.com/dp/B0HXFSWSWS) and the [Kindle edition](https://www.amazon.com/dp/B0HXFZ4DN3) are on Amazon.
