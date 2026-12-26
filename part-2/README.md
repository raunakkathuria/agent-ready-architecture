# Part 2: The assembly line

## Introduction to Part 2

Part 1 described a system that agents can change without breaking the rest. Part 2 is about the work of changing it: how a request becomes a released change when agents do most of the steps. The book compares that work to an assembly line in a factory, and calls it *the line*. Agents build each change, and a check tests the result after each step. People make two decisions: what to build, and whether to release it.

The chapters start with the line as a whole, and with one change that goes along it. Then they cover what every team shares, the agents that work on the line, and the checks that test their work. Security runs through every step of the line, and the last chapter shows how to enforce it at each step.

- **Chapter 8, Product development as an assembly line.** In my experience, when agents write the code, the build takes little time. Deciding what to build and checking the result takes most of it. Every request becomes one issue, and the issue moves through fixed stations, each with a check. People decide at two gates.
- **Chapter 9, The agentic development life cycle.** Every change, bugs included, starts as a change to one living spec. The spec joins the main branch only after the change is released. Stop rules tell the line when to ask a person.
- **Chapter 10, The four parts of product development.** Code can be rewritten, so the code is no longer the thing you keep. What you keep is the Business Layer, which holds the truth about the product. You also keep the checks that prove the product does what it should. A team may swap its build system, but the new one must pass the same checks.
- **Chapter 11, The non-negotiables of product development.** A rule counts only when a check blocks the changes that break it. Two parts hold the rules that no team may change, and their checks must go in before the line grows.
- **Chapter 12, Skills: standards that every agent reads.** An agent follows only the standards that it reads. So a team writes its standards once, as plain files in one shared repo. Each repo pins one exact version of them instead of keeping a copy, because copies drift.
- **Chapter 13, Three agents: one plans, one builds, one verifies.** Who does which job on the line? The Planner turns a request into a change to the spec, the Builder writes the code, and the Verifier checks the result. Each one has a clear limit on what it may do.
- **Chapter 14, The Independent Verifier.** All the tests can pass while the product still does the wrong thing. A separate agent (the Verifier) starts in a new session, reads the spec before the code, and uses the running product the way a customer does.
- **Chapter 15, Finding bugs that nobody thought of.** Some problems appear only when a real customer uses the whole product. A discovery agent uses the live product like a new customer, and a bug that it reports counts only with proof.
- **Chapter 16, Self-healing loops.** A problem that is fixed only where it shows up can come back. In the book's design, the line sends each finding to the place that can fix its cause: the change, the spec, the product, or the line itself.
- **Chapter 17, No human in the loop for building.** Everything between the two gates should run with no person, and a manual step there counts as a defect. A path of changes can earn release without a person at Gate 2, but only after evidence. That part is still a design.
- **Chapter 18, Security and compliance.** Attackers use AI too, and every agent that builds is also a target. So a security check runs on every change, and every agent gets its own identity and only the access that its job needs.

Together, these chapters build a line that changes an existing product, with people at two decision points and security at every step. Part 3 asks what agents can do when there is no product yet.

Chapter 8 starts where every change starts: how does a request become a released change when agents do the work?

---

[← Previous](../chapter-7/) · [Contents](../README.md) · [Next →](../chapter-8/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**. The [paperback](https://www.amazon.com/dp/B0HXFSWSWS) and the [Kindle edition](https://www.amazon.com/dp/B0HXFZ4DN3) are on Amazon.
