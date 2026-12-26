# Glossary

This list explains the terms that this book uses, in alphabetical order. Each entry ends with where the book explains the term in full.

**ADLC (agentic development life cycle).** The book's way to carry each change from a request to production when agents do the building. Each change passes through fixed stations, and a person decides at two gates. Chapters 8 and 9.

**Agent-ready architecture.** A system that AI agents can change safely. A person decides what to build, each change stays small, and a check that the agent did not write decides whether the work is done. The page "What this book is", before the Introduction.

**Agentic org chart.** One org chart that holds both people and agents. Each agent appears under the person who owns it. Chapter 20.

**API contract.** The written description of how other parts may call a component. Chapters 2 and 4.

**API-first.** The rule that the API contract is approved before anyone builds the code. Chapter 4.

**API-last.** Code that comes first, with the contract written afterwards, so that the contract only describes what the code happens to do. Chapter 4.

**API mandate.** The rule that the parts of a system talk to each other only through their APIs. No part reads another part's data directly, and that includes AI agents. Chapter 5.

**Back door.** Any way to the data or the logic that goes around the API. Chapters 4 and 5.

**Blast radius.** How much damage an attacker could do from one way into your systems. Chapter 18.

**Build check.** The one fixed check that decides whether the work is done: a command with no AI model in it. Chapter 11.

**Build system.** The agents and tools that turn an approved change into code. Each team keeps its own, and it can swap it for another. Chapter 10.

**Builder.** The persona that writes the code and its tests. It may not change the spec. A one-shot build also uses a Builder. Chapters 13 and 19.

**Business fact.** A value that the company shows customers or runs on, such as a fee amount or a limit. Chapter 7.

**Business Layer.** The part of product development that holds the truth: the specs, the business facts, the customer data, the design, and the goals. It is not a layer of the system. Chapter 10.

**Business rule.** A decision that the company wants to make the same way everywhere, such as who pays which fee. Chapter 6.

**Canary.** A step in a move to a new part: a small share of real customers goes to the new part first, while the team watches for errors. Chapter 20.

**Check.** An automatic test or review of the work. In Chapter 6, a check can also be code in the product that tests a request while it runs, such as a payment check. Chapter 1.

**Code reviewer.** The helper agent that reads each code change. It should use a model from a different provider from the Builder's. Chapters 13 and 14.

**Code-to-spec.** The first step for an old product with no spec: agents write its spec from its code. Chapter 10.

**Compliance escape.** A compliance problem that got past every check and reached production. Chapter 17.

**Consumer.** Any program that calls an API, such as a partner's app, an internal tool, or an AI agent. Also called a caller. Chapter 4.

**Context and intelligence.** The center of the product cycle. The context is what the company knows about its customers, its business, and its standards. Intelligence is the AI model that uses the context at every stage. Chapter 8.

**Council.** A group of agents with separate jobs that writes and checks a design in rounds. Chapter 19.

**Customer journey.** A customer's goal and its main steps, such as signing up and placing a first order. Chapter 15.

**Data sovereignty.** Owning your data, even when you rent every tool around it. You have it only when you can restore the data without the service that holds it. Chapter 7.

**Database trigger.** Code that the database runs when a row changes. In the book's design, events come from the API, not from database triggers. Chapter 3.

**Decision log.** A record of each decision, who made it, and the reason. In a one-shot build, the principal agent makes most of the decisions. Chapters 10 and 19.

**Demo shop.** A small online shop that runs the line in public, with its records open. Many examples in the book come from it. Introduction.

**Discovery agent.** An agent that uses the live product like a new customer, to find problems that appear only in the whole product. Chapter 15.

**Error code.** A fixed name for an error, such as `invalid_max_price`. Consumers act on it, never on the error message, because a message can change. Chapter 4.

**Event.** A message saying that a record has changed. In Chapter 19, an event is also anything that happens to the money, such as a payout or a payment provider's reply. Chapter 3.

**Exploit test.** A test that tries to break a change in the way that an attacker would. A security agent writes it, and the change is accepted only after it holds. Chapter 19.

**Facts register.** An index that points each business fact to its one home: the live system that owns the value. It keeps a checked copy of each value, but it is never the home. Chapter 7.

**Fan-out.** The step in which one feature becomes one pull request for each repo that it touches. Chapter 9.

**Feature drift.** A gap between the spec and the product. Chapter 14.

**Feature spec.** The spec of one feature, for engineers. A spec delta changes it. Chapter 10.

**Fixed check.** A check with no AI model in it, so it gives the same answer for the same change. The build check is one fixed check. Chapter 5.

**Fixed test.** A test with no AI model in it that gives the same result every time. Each problem that the discovery agent confirms becomes one. Chapter 15.

**Floor.** The short list of checks that every repo must pass. Chapter 11.

**Formal model.** An exact description of the states that money can be in, and of the steps that move it between them. A tool then tries every order of those steps, up to a size limit. Chapter 19.

**Four parts.** The four parts of product development: the Business Layer, the build systems, the line, and the Verification Layer. Chapter 10.

**Gate 1.** The decision by a person on what to build. The person approves the product spec, a working preview, and the spec delta together, before any code is built. Chapter 8.

**Gate 2.** The decision by a person to release a change to production. Chapter 8.

**Golden path.** The one standard way to build, deploy, and run a service. Chapter 5.

**Hard limits.** The non-negotiables that are legal, regulatory, or ethical duties. A change that breaks one is rejected, whatever it gains. Chapter 11.

**Helper agent.** An agent that does one small job on the line, such as triage, the spec reviewer, or the code reviewer. It is not a persona, because it does not carry the change forward. Chapter 13.

**Kill switch.** A switch that blocks every new automatic run of the line and pauses each running one. Chapter 17.

**Known bad version.** A copy of the formal model with one mistake made on purpose. The model checker must fail on it, which shows that the check works. Chapter 19.

**Layer.** One of the three layers of a system: the data layer, the API logic layer, and the user application. In this book, a layer of the system means only these three. The Business Layer and the Verification Layer are parts of product development, not layers of the system. Chapter 3.

**LEGO mindset.** Building a system from bricks. Each brick does one job, and it joins the other bricks only through its studs, a contract that stays the same. Chapter 2.

**Line, the.** The book's short name for the ADLC: the assembly line of agents that carries each change from a request to production. Chapter 8.

**Living spec.** The one spec of a product, which describes what the product does today. It is kept in Git next to the code. Chapter 9.

**Moat.** A lasting advantage that competitors cannot easily copy. In this book, the moat is your data and your customers' trust. Chapters 7 and 10.

**Model checker.** A tool that tries every order of events in a formal model, up to a size limit, and reports each rule that breaks. Chapter 19.

**Money safety council.** The round of a one-shot build with one subject: how money could be lost, by mistake or by attack. Its agents set the money safety principles and rules, attack the design, and check it with a formal model. Chapter 19.

**Money safety principles.** The short list of principles for keeping money safe, such as "Paranoia by default". Agents draft them, and a person approves them before any attacker agent starts on the design. Chapter 19.

**Money safety rules.** The rules that no company, setting, or deadline may change, made from the money safety principles. They decide the parts of a design, and a check holds the build to each one. Chapter 19.

**Non-negotiables.** The rules of product development that no team may change on its own. A rule counts only when a check blocks the changes that break it. Chapter 11.

**One-shot build.** A build of the whole first version of a product from one problem statement. Chapter 19.

**Org ruleset.** A GitHub setting for the whole organization. In this book, it makes a check required in every repo at once. Chapter 5.

**Path.** One class of changes, such as changes to the help pages. A path can earn release without a person at Gate 2, after evidence. In Chapters 4 and 5, a path around the API means a back door. Chapter 17.

**Penetration test.** An attack on a system that its owner allows, to find the holes before an attacker does. Chapter 19.

**Persona.** A role on the line with one job, its own rules, and a clear limit on what it may do. The line has three: the Planner, the Builder, and the Verifier. Chapter 13.

**Planner.** The persona that turns a request into a spec delta. It may not write code. Chapter 13.

**Principal.** In a one-shot build, the agent that answers the Builder's questions from the specs, so that the Builder does not have to guess. Chapter 19.

**Problem statement.** The input to a one-shot build: what the product must do, what a good result looks like, and what the agents may read. Chapter 19.

**Product spec.** The business document that says what the product must do and why, for leaders. It starts with the brief, and a person approves it at Gate 1. Chapter 10.

**Prompt injection.** Orders hidden in text that a model reads, such as an issue title or a web page. Chapter 18.

**Proof of red.** The Builder's list of each test that it saw fail before the fix. The person at Gate 2 reads it. Chapter 11.

**Protected path.** A risky part of the product, such as payments or login. Changes to it need more checks, not fewer, and a higher bar before they may release without a person at Gate 2. Chapters 11 and 17.

**Quality station.** The station after the Verifier. It scores each page and reviews its usability. Chapter 8.

**Red before green.** The rule that a test must fail before the code is written, and pass after it. Chapter 11.

**Release.** Putting a change into production, so that customers get it. A person approves each release at Gate 2. For the rules engine, a release is also a numbered snapshot of the rules that does not change (Chapter 6). Chapter 8.

**Requirement coverage.** The link between each requirement in the spec and the tests that name it. Chapter 11.

**Route.** An address that a service answers. In Chapter 16, a route is also one of four ways to fix a finding: in the change, the spec, the product, or the line itself. Chapter 5.

**Rules engine.** A service that holds the business rules and answers questions about them. Chapter 6.

**Skill.** A folder of instructions that teaches an agent one practice: what to do, the rules, and what good work looks like. Chapter 12.

**Software factory.** A name that some teams use for a line of agents that builds software. On this book's line, agents design and build, and people decide what to build and whether to release it. Chapter 8, and the page on related work.

**Spec.** The written description of what the product must do. Chapter 1.

**Spec delta.** One proposed change to the spec. Chapter 3.

**Spec reviewer.** The helper agent that checks each spec delta. Chapter 13.

**Stage.** One of the eight parts of the product cycle in Figure 8.2, such as Design or Build. The line covers only some stages, and inside them a change moves through stations. Chapter 8.

**Standardized flexibility.** Every team shares a small standard: the studs (the API contracts), the company's data, the specs and business knowledge, and the checks. Each team is free to choose the rest, such as its languages, its tools, and its AI models. Chapter 2.

**Station.** One fixed step on the line. A check follows every station. Chapter 8.

**Status code.** The HTTP number that comes with every answer, such as `400` or `503`. It tells the consumer what to do next. Chapter 4.

**Steering documents.** Files that hold the rules that every repo shares, such as the naming rules for APIs. Chapter 12.

**Stop rules.** Rules that tell the line when to ask a person, so that the line can run without a person watching. Chapter 9.

**Triage.** The helper agent that reads each new issue and decides what kind of work it is. Chapter 8.

**Verification Layer.** The set of checks that did not build the work, such as code review, security review, the Verifier, and the quality station. It is not a layer of the system. Chapter 10.

**Verifier.** The persona that checks the finished feature against the spec. It starts in a new session, and it may not write code. Chapter 14.

**Vibe coding.** Building with AI, with no spec, no plan, and no checks. Chapter 1.

**Workflow.** The file that tells GitHub what to run, and when, such as the checks on each new pull request. In the demo shop, each station of the line is one workflow. Chapter 5.

---

[← Previous](../related-work/) · [Contents](../README.md)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**. The [paperback](https://www.amazon.com/dp/B0HXFSWSWS) and the [Kindle edition](https://www.amazon.com/dp/B0HXFZ4DN3) are on Amazon.
