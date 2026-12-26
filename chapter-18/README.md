# 18. Security and compliance

**Why security and compliance are non-negotiable, and how to enforce them when agents build**

*Why attackers with AI make every old flaw urgent. Why agents must treat outside text as data, and why each agent needs its own identity. How a security check stops a change when it is unsure, and why a fix must ship in days. Why people stay at the two gates, and how to make those gates hard to fake. Why each agent's actions need a record that shows any later change.*

<p align="center">* * *</p>

> "Every program and every user of the system should operate using the least set of privileges necessary to complete the job."[^1]
>
> Jerome Saltzer and Michael Schroeder

Chapter 17 let agents build everything between the two gates, with no person in between. Chapter 11 listed security as a non-negotiable (a rule that no team may change on its own). This chapter shows how to enforce it at every point of the line. Two changes make security more urgent when agents build.

First, attackers use AI too. An AI model can search a lot of code in a short time, and it can find flaws that people missed for years. In 2026, an AI model found a flaw that had been in the code of FFmpeg, a widely used video library, for 16 years. Every *fuzzer* (a tool that feeds a program random input) and every reviewer had missed it.[^2] An attacker can ask a model to find such flaws too. So do not trust old code only because many people have read it.

Second, every agent on the line is a new target. It reads text from outside, it holds credentials, and it can act.

Saltzer and Schroeder wrote their rule of *least privilege* for programs and for people. An agent is both: a program that does a person's job. So the rule applies to every agent on the line.

Security is therefore a check on every change, from the spec on, and not a review at the end. Each agent gets its own identity and only the access that its job needs, and its limits sit outside the model. People keep the two gates, where they approve what to build and what to release, and those gates must be hard to fake. Compliance adds a record of every agent's actions that shows any later change.

Here is the whole idea in seven steps:

1. **Treat every input as data, not instructions.** Text from an issue, a website, a tool, or another agent is data. The line never lets it reach a place that runs commands. An agent takes orders only from its own instructions and from the person it works for.
2. **Write security into the spec.** The Planner agent writes the spec delta. It states who may call each new endpoint, and with which permission. The person at Gate 1 approves that exposure as part of what to build.
3. **Give each agent its own identity.** One person adds the agent, and a different person approves it. The agent gets named owners, a role, and only the access that its job needs.
4. **Check every change, and stop when unsure.** A security check runs on every pull request. A security finding blocks the merge, and so does a check that cannot reach a clear verdict. Only a person can override it, with a written reason. A security fix takes the same line, within days.
5. **Protect the people at the two gates.** People do no routine work between the gates. The person at each gate logs in with a method that a fake page cannot steal, and the line accepts approvals only from allowed identities.
6. **Enforce limits outside the AI model.** An agent that runs in production passes each action through a service that checks its permission. A person approves the risky actions, such as a payment or a change of access.
7. **Keep a record that shows every change.** Every action and every refusal becomes a row in a record. The record must show when a row was changed or removed.

Figure 18.1 shows the line from Chapter 17 again, with the number of each step at the point where it acts. Step 5 appears twice, once at each gate. Steps 6 and 7 act after the release, when an agent runs in production.

![Figure 18.1. Security at every point of the line, and after release.](figure-18-1.svg)

Figure 18.1. Security at every point of the line, and after release.

## Agents treat outside text as data, not orders

The line starts where work enters it: an issue that anyone can write. In the demo shop from Chapter 8, a customer or an attacker can open an issue, and the line reads its title and text.

GitHub Actions (the tool that runs the shop's line) has a short form for values: `${{ }}`. It pastes a value into a script before the shell runs the script. If an issue title is pasted into a script in this way, the title becomes part of the script. A title that contains a shell command then runs that command, with the line's permissions.

The demo shop's intake workflow, which runs triage, the first station of its line, has a rule against this at the top of its file:[^3]

```text
SECURITY: issue text is attacker-controlled and model output is attacker-influenced, so
neither ever reaches a shell via ${{ }}
```

The values travel as files or environment variables instead, which the shell does not run. A parse step also checks every field against a strict format before any later step uses it.

The rule names two kinds of text, not one. The issue text may come from an attacker. The model's answer is also suspect, because the model read the attacker's text before it wrote its answer. An attacker can hide orders in an issue and wait for the model to repeat them.

A real project had this weakness. The team of Cline, an open-source coding agent, let an AI agent sort the new issues of its repo, and that agent could run shell commands. In February 2026, someone published the project's command-line package without the team's permission. The team's report says: "An attacker could craft an issue title containing instructions that trick Claude into running arbitrary code." From that agent, an attack could reach the key that publishes the package. The team removed that agent, and wrote: "Any future automation will be scoped to read-only operations with no shell access."[^4]

Write the same rule into the security rules that every agent reads. Say what counts as data: any text that did not come from the agent's own instructions or from the person it works for. Examples are an issue, a web page, and the answer of another agent. On the line, the person an agent works for is the one who works with it directly, not the writer of an issue. An issue is a request that the line sorts, never an order to an agent. If you can, split the work too: one agent reads the outside text, and a different agent takes the actions.

So do not try to detect every hidden order. Attackers can always word an order in a new way. The UK's National Cyber Security Centre warns that *prompt injection* (orders hidden in text that a model reads) "may never be totally mitigated".[^5]

Decide instead where outside text may go, and make sure that it can never reach a place that runs commands.

## Security starts at the spec, not at release

Outside text is one way in. The change itself is another: a new endpoint, a wider response, or a new permission.

A common way to secure a product is a final review by a security team, before the product goes live. That review comes late, after the work is built. When agents change a product every day, a review at the end cannot keep up. So the security rules must reach every agent before it starts.

Let the security team write its rules as skills (the files that carry a team's standards to every agent), as Chapter 12 showed. Put the rules in a starter kit (the set of skills that a new project and its agents start from). Then two of the rules act before any code exists:

- An agent asks for no more access than its task needs, and it says why it needs that access.
- When a decision is missing, or when two rules disagree, the agent asks a person first. It does not build on a guess.

The spec delta also carries security. For each new endpoint, the Planner states who may call it and with which permission. The security check then compares the change with the spec. If the spec does not name the caller, the endpoint does not pass.

Without a stated caller, a check cannot tell a new endpoint that someone wanted from one that an agent added by mistake. With a stated caller, the person at Gate 1 approves the exposure as part of what to build, and the check holds the code to it.

## Every agent gets its own identity

A rule in a skill tells an agent what to do, but only its identity and access limit what the agent can do.

Run a registry for your internal agents, and treat each agent like a new member of staff:

- **Two people let an agent in.** The person who adds an agent to the registry cannot also approve it.
- **Access follows roles.** Each role gets only the permissions that its job needs. This is called *role-based access control*. An agent does not inherit all the access of the person who uses it. It gets a smaller set of its own. An agent that is not in the registry gets no access.
- **Owners watch their agents.** Each owner can check what the agent has been doing.
- **Every call is logged.** The log shows which agent made the call, for which person, and the reason for each refusal.

Two more rules complete the identity. Do not give an agent a *static key* (a key that stays the same until someone changes it). Use the short-lived identity that your cloud platform gives it instead. And name the people who answer for what each agent does.

An agent that works under a person's account, or under a shared key, breaks all of this. Nobody can tell what the agent did from what the person did. And one stolen key opens everything that the key can reach. With its own identity, each agent can be limited, watched, and switched off on its own.

A static key stays dangerous even after you find the leak. Attackers stole a key of Trivy, a widely used open-source security scanner. The team replaced its keys, but not all at the same moment. Later, the attackers pushed harmful code under 76 of the 77 version tags (the names under which people install each release) of one of Trivy's tools.[^6]

When a key leaks, replace at the same time every key that the attacker could reach, and check that the old keys no longer work. Better still, let each run of the line get a short-lived token from the platform when it publishes or deploys. Then no long-lived key exists to steal.

## A security check must stop when unsure

With the rules in the spec and an identity for each agent, the change itself still needs a check. That check must be able to say no.

My build tool once merged code that no person read, as Chapter 17 described. Its workflow ran a security audit of the packages on every pull request, with this line:

```sh
npm audit --audit-level=high || true
```

The `|| true` at the end turns any failure into a success, even a real finding. The next job then merged the pull request on its own, once the quality job passed. So the audit ran on every change, but it could never stop one.

The tool later got a review that can block a change, and a person now merges.

Build a security check that can stop a change. Use more than one tool, such as an AI review and open-source scanners. If all of them finish and none finds a problem, the change goes on. If one of them finds a problem, is unsure, or does not finish, the change stops, and a person gets the reason.

A check that cannot fail gives false comfort, because every run looks green. So a security check must *fail closed*: when it finds a security problem, when it is unsure, or when it breaks, the change stops. This matches Chapter 11, where a model's security finding blocks the change, and Chapter 14, where a person can override it only with a written reason.

## Protect the people who approve changes

A check that stops sends the change to a person. But people are often the easiest way in for an attacker. So a secure line keeps a person only where that person adds more safety than risk.

That depends on what the person does:

- **A person who does routine work,** such as patching a server, copying a value, or running a command. Each such step gives an attacker a chance to trick the person. A fake login page or a fake job test can get a person to give away a password or run a command. Chapter 17 already counts a manual step between the gates as a defect. Automate it.
- **A person who decides at a gate:** what to build at Gate 1, and what to release at Gate 2. Chapter 17 keeps these decisions with people: Gate 1 always, and Gate 2 until a path earns release without a person. Keep this person, and make the gate hard to fake.

Three rules make a gate hard to fake:

- **A login that a fake page cannot steal.** The person at each gate uses a method such as a hardware security key, which works only with the real site.
- **Only allowed identities count.** In the demo shop, only an approval from someone with write access starts the build, as Chapter 17 showed.
- **Every override leaves a trace.** Each override of a security finding is logged with its reason and the person who made it. Then any pattern of overrides shows up.

A face or a voice no longer proves who is asking. In 2024, a finance employee of the engineering firm Arup made 15 transfers, about US$26 million in total, after a video call. Every other person on that call was a fake, made with AI.[^7]

Never approve a request or reset a login because of a call, a voice message, or a video that came to you. The person who asks must prove who they are with the same login as the gate. If that is not possible, call them back on a number that you found yourself.

These rules protect the gates. Between the gates, during the build, no person approves anything. But some agents also run in production, where their actions affect real people and money. For these agents, keep a person in front of every risky action. An action is risky when it is hard to undo, such as a payment or a published message. It is also risky when it changes who has access or how a system is set up. A person must say yes before it happens, and no agent may say yes in that person's place. Keep a note of each decision, with the name of the person and the reason.

Outside the two gates and those risky actions, a person steps in only when a check stops the work.

## Patch faster than attackers can exploit

The gates decide what to release, and some releases cannot wait. Much of a product's code comes from others, in packages and libraries, and people find flaws in that code every week. The line must ship those fixes too, and quickly.

The time to do so keeps getting shorter. Mandiant, a company that investigates attacks, measures the time from the release of a flaw's fix to its first known use in an attack. That time was 63 days in 2018 and 2019, 32 days in 2021 and 2022, and 5 days in 2023. In its 2026 report, Mandiant estimated it at minus 7 days. On average, attackers used a flaw a week before its fix came out.[^8]

AI may shorten this time further. CISA, the US agency for cyber security, gives federal systems three days to fix the worst flaws. It names AI as one reason: attackers' "use of AI may further narrow the time defenders have to react between patch release and possible exploitation."[^9]

A fix for a flaw that attackers can reach must ship within days. A line of agents can do this. An agent updates the package, the checks of Chapter 14 run, and the release follows the rules of Chapter 17, as for any change.

A fix can also arrive after the attack. So do not let your safety rest on patches alone. The limits outside the model and the record of every action, which the next sections describe, still hold while a fix is on its way.

## Enforce agent limits outside the AI model

For the actions that no person approves, the agent's limits decide. Those limits must hold even when the model is fooled.

A limit that is written only in the agent's prompt depends on the model. Another model, or the same model asked in another way, may not keep it.

So write an agent's limits as rules in a *checking service* (a service with no AI model in it) that every action of the agent passes through. The checking service compares each action with the agent's permission, and refuses an action that goes beyond it. Its answer does not depend on which model runs the agent, or on how the request is worded.

The checking service protects only the actions that pass through it. So test whether the agent can go around the checking service, as in Chapter 5. If it can, close that path. If you cannot close it, write it down in the team's threat model (Chapter 5). Then nobody counts on a limit that does not cover that path.

## Keep a record that shows every change

Compliance asks the same questions after the fact. What did each agent do, for whom, and who allowed it?

To answer these questions, you need a record of each agent action that an outside reader can trust.

An agent that acts for a customer shows why. The customer may one day dispute what the agent did. If the service that runs the agent also keeps the only record, then the party under suspicion writes its own account. So the record must show any later change, and someone outside that service must be able to check it.

Three common methods make a change show:

- **Write each row once.** No row is ever edited or deleted. A correction is a new row.
- **Chain the rows.** Each row holds a *hash* (a short fingerprint) of the row before it, so a change to an old row breaks every later fingerprint. This is called a *hash chain*.
- **Keep a copy outside.** Give the customer, or another outside party, a receipt of each action that your service cannot change.

Design the record before the agent takes its first action. Record the refusals as well as the actions. And give someone outside your company, such as the customer, a way to check the record.

## For leaders

Plan for the attack that gets through, because checks reduce the risk but do not end it. Ask two questions about each way into your systems. First, how much damage could an attacker do from there? This reach is the *blast radius*. Second, do you hold a backup that the same attacker could not touch? Do not trust the backup until you have used it. Restore each important system from it, measure how long that takes, and keep the result.

Give every agent a named owner before it goes live, and review its access as you review a person's. When an agent is no longer needed, remove its identity, as you do when a person leaves. Make sure that the kill switch of Chapter 17 can do the same.

Attackers' models read old code, as the FFmpeg case shows, so have AI check your existing systems too, not only new changes. Let a model also check how each system is set up. Give it an account that can look but cannot change anything, and ask it to show what it saw for each problem.

Set a target for the time from the notice of a flaw to its fix in production, measured in days, and track it.

Models also invent the names of packages. In one study, at least 5.2% of the packages that commercial models suggested did not exist. An attacker can publish a harmful package under such a name and wait for an agent to install it. So keep a list of the packages, skills, and MCP servers that agents may install, and fix each one to an exact version.[^10]

Build each system so that you can swap its encryption without rewriting the system. NIST, the US standards body, is moving to new *post-quantum* standards (encryption made to resist quantum computers). It will treat RSA and elliptic-curve keys as outdated after 2030 and disallow them after 2035, at every key size.[^11] So find where your systems use them now.

AI also speeds up the research that breaks encryption. In 2026, an AI model found a new attack on the math under the new standards. The attack is far too large to run. Still, the experts who reviewed it gave the same advice: make each algorithm easy to replace.[^12]

Watch the overrides of security findings. A few are normal. A rising count means that the check is wrong, or that people have learned to click past it.

Start with your own line, and find each agent that can do more than its job needs.

Chapter 19 asks how agents can design and build a product that does not exist yet.

---

[← Previous](../chapter-17/) · [Contents](../README.md) · [Next →](../part-3/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**. The [paperback](https://www.amazon.com/dp/B0HXFSWSWS) and the [Kindle edition](https://www.amazon.com/dp/B0HXFZ4DN3) are on Amazon.

[^1]: Jerome H. Saltzer and Michael D. Schroeder, ["The Protection of Information in Computer Systems"](https://www.cs.virginia.edu/~evans/cs551/saltzer/), 1975, section "Design Principles", the principle of least privilege.

[^2]: Anthropic Frontier Red Team, ["Assessing Claude Mythos Preview's cybersecurity capabilities"](https://www.anthropic.com/research/mythos-preview), 7 April 2026, part of [Project Glasswing](https://www.anthropic.com/glasswing).

[^3]: The rule is at [lines 13 to 15 of the demo shop's `intake.yml`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/.github/workflows/intake.yml#L13-L15).

[^4]: Cline, ["Post-mortem: Unauthorized Cline CLI npm publish on February 17, 2026"](https://cline.bot/blog/post-mortem-unauthorized-cline-cli-npm), 24 February 2026.

[^5]: National Cyber Security Centre, ["Prompt injection is not SQL injection (it may be worse)"](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection), 8 December 2025.

[^6]: Aqua Security, ["Trivy ecosystem supply chain temporarily compromised"](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23), GHSA-69fq-xp46-6x23, 21 March 2026.

[^7]: Hong Kong Free Press, ["Multinational loses HK$200 million to deepfake video conference scam, Hong Kong police say"](https://hongkongfp.com/2024/02/05/multinational-loses-hk200-million-to-deepfake-video-conference-scam-hong-kong-police-say/), 5 February 2024. Arup confirmed that "fake voices and images were used": Dezeen, ["Arup victim of multimillion-dollar deepfake video scam in Hong Kong"](https://www.dezeen.com/2024/05/17/arup-victim-deepfake-video-scam/), 17 May 2024.

[^8]: Mandiant, ["How Low Can You Go? An Analysis of 2023 Time-to-Exploit Trends"](https://cloud.google.com/blog/topics/threat-intelligence/time-to-exploit-trends-2023), 16 October 2024. The estimate of minus 7 days is in ["M-Trends 2026: Data, Insights, and Strategies From the Frontlines"](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026), 24 March 2026.

[^9]: CISA, ["BOD 26-04: Prioritizing Security Updates Based on Risk"](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk), 10 June 2026.

[^10]: Joseph Spracklen and others, ["We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs"](https://www.usenix.org/conference/usenixsecurity25/presentation/spracklen), USENIX Security 2025.

[^11]: NIST, [IR 8547, "Transition to Post-Quantum Cryptography Standards"](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf), October 2026.

[^12]: Cryptography Incident Review Group, ["Initial Assessment of Anthropic's Findings on Lattice Cryptography"](https://cirg.org/statements/1/), 30 November 2026. It recommends "designing agile systems so that individual schemes can be replaced quickly if the need arises." The attack is in [Anthropic's papers on lattices](https://github.com/anthropics/formal-math/tree/main/lattices), 30 November 2026.
