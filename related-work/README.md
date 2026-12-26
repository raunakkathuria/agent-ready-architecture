# This book builds on others' work

Most ideas in this book have older names. If you know those names, you can place the book quickly.

## Writing specs first is not new

Writing the spec before the code, and letting agents build from it, is called *spec-driven development*. GitHub's Spec Kit is one tool for it: it turns a spec into a plan, tasks, and working code.[^1] OpenSpec is another. OpenSpec keeps the current specs in one folder and each proposed change in another. When the work is done, OpenSpec updates the specs with the change.[^2]

This book's *living spec* and *spec delta* follow the same pattern as OpenSpec. The demo shop keeps its specs with OpenSpec.[^3] The book teaches the pattern, not one tool.

## "Software factory" has a stricter meaning elsewhere

StrongDM uses the name *software factory* for a way of working with two rules: "Code must not be written by humans" and "Code must not be reviewed by humans".[^4] This book shares part of that picture. On the line, agents write the code, and a check that the agents did not write decides whether the work is done (Chapter 1).

The book differs on who decides. A person approves what to build at Gate 1, and a person approves each release at Gate 2. One class of changes, such as changes to the help pages, can earn release without a person, but only after evidence (Chapter 17).

The book also uses three checks that are independent of the agent that built the work:

- The Verifier is a separate agent. It starts in a new session, reads the spec before the code, and uses the running product the way a customer does (Chapter 14).
- The code reviewer should use a model from a different provider than the Builder, the agent that writes the code (Chapter 14).
- For a product that moves money, a model checker tries every order of the steps that move money, up to a size limit (Chapter 19).

## Objection one: approvals become theater

The Thoughtworks Technology Radar warns against *human-in-the-loop theater*: "The human approves actions, prompts or diffs they can't realistically evaluate."[^5] The warning is right, and the line is built to avoid that kind of approval.

At Gate 1, the person approves the spec delta: a text about what the product should do, written before any code is built. For a bug, the delta is short. A person can judge such a text.

Before Gate 2, tests and review agents check the work, and none of them built it (Chapter 8). So the person at Gate 2 does not decide alone. That person also enforces one rule by hand: the proof of red, which is the list of each test that failed before the fix. Chapter 11 asks leaders to give that person the time to open it for every change.

The same Radar advises a review depth that matches what a change could break.[^6] The book's protected paths, such as payments and login, follow that advice. They get more checks, and a higher bar of evidence.

## Objection two: specs bring back waterfall

François Zaninotto writes that spec-driven development "reminds me of the Waterfall model, which required massive documentation before coding".[^7] That risk is real when the spec is one large document that is written before any code.

On the line of Part 2, the spec grows by one spec delta at a time. Every change, bugs included, starts as a spec delta, and the delta for a bug is short. In the demo shop, one bug took 21 minutes from the issue to the merged code. That time includes the spec delta and the person's approval (Chapter 9). In the book's design, a gap that a check finds in the spec goes back to the Planner, and then to a person at Gate 1 (Chapter 16).

The book has two cases where a whole spec comes first. A product with no spec gets its first spec from its code, as a way into the line (Chapter 10). A one-shot build writes the specs of a whole new product before the build (Chapter 19).

---

[← Previous](../ten-questions/) · [Contents](../README.md) · [Next →](../glossary/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**. The [paperback](https://www.amazon.com/dp/B0HXFSWSWS) and the [Kindle edition](https://www.amazon.com/dp/B0HXFZ4DN3) are on Amazon.

[^1]: [Spec Kit](https://github.com/github/spec-kit), GitHub's toolkit for spec-driven development. Its page says: "Define what to build and why, then turn the specification into a plan, tasks, and working code."

[^2]: [OpenSpec](https://github.com/Fission-AI/OpenSpec), "Spec-driven development (SDD) for AI coding assistants". The current specs are in `openspec/specs`, and each proposed change is in `openspec/changes/<name>/`.

[^3]: [The demo shop's `openspec/config.yaml`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/openspec/config.yaml). The endnotes of Chapters 4 and 9 link to specs and spec deltas in the same folder.

[^4]: Justin McCarthy, ["Software Factories And The Agentic Moment"](https://factory.strongdm.ai/), StrongDM Software Factory, February 6, 2026.

[^5]: Thoughtworks Technology Radar, ["Human-in-the-loop theater"](https://www.thoughtworks.com/radar/techniques/human-in-the-loop-theater), November 2026, in the ring "Caution".

[^6]: Thoughtworks Technology Radar, ["Risk-tiered human oversight"](https://www.thoughtworks.com/radar/techniques/risk-tiered-human-oversight), November 2026, in the ring "Trial". It says: "Risk-tiered human oversight aligns review depth with what a change could break."

[^7]: François Zaninotto, ["Spec-Driven Development: The Waterfall Strikes Back"](https://marmelab.com/blog/2025/11/12/spec-driven-development-waterfall-strikes-back.html), marmelab, November 12, 2025.
