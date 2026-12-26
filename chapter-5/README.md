# 5. The API mandate

**How to make every part of the system use only the API**

*Why a rule that people must remember does not hold. How the architecture closes every path except the API. Why you should test the path that you think is closed. How one shared check makes the rule hold in every repo. Who may merge a change that fails the check.*

<p align="center">* * *</p>

> "There will be no other form of interprocess communication allowed: no direct linking, no direct reads of another team's data store, no shared-memory model, no back-doors whatsoever."[^1]
>
> Kong's account of Amazon's API memo

The *API mandate* is the rule that the parts of a system talk to each other only through their APIs, as the three layers in Chapter 3 do. No part reads another part's data directly, and that includes AI agents. The rule holds only when the wrong path is closed. A rule that people must remember is ignored when a deadline is close.

So you enforce the mandate in two places. When the system runs, the architecture closes every path except the API, and a test tries each path to prove that it is closed. When the code changes, one shared check stops any change that breaks the mandate before it merges. An *org ruleset* (a GitHub setting for the whole organization) makes that check required in every repo.

Here is each step in a few words:

- **Close every path around the API.** The platform team, which runs the parts that every team shares, takes the database passwords away from apps and agents. It closes the network paths that go around the API. It leaves two doors open, as in Chapter 3: the API gateway for API calls, and the identity provider for login and sign-up.
- **Test that each closed path is really closed.** A test sends a call around the API and expects it to fail.
- **Write the API rules as one check.** The platform team writes the rules that the network cannot enforce as a single check, with no AI model in it. One example is the rule that every API has an API contract (Chapter 4). The check lives once, in one *org repo* that the whole organization shares. Putting all the API rules into one check is this book's own design.
- **Require the check in every repo.** The org ruleset requires the check on every pull request in every repo. A pull request that fails the check cannot merge, and no team can remove the check from its repo.
- **Roll out a new check in steps.** The check blocks changes in one pilot repo first, so that a new check does not block every team on the same day. The other repos join after their teams are told. There, the check only reports at first. Then it blocks in every repo.

## Close every path around the API

The quote at the start of this chapter forbids "back-doors whatsoever". A back door, as Chapter 4 called it, is any path to the data or the logic that goes around the API. Chapter 3 forbade two of them: an app that queries the database, and database credentials that two layers share. A network path around the gateway is a third. A team in a hurry can use a back door that exists, and so can an agent that takes the shortest path it can reach.

Code review cannot close a back door. Every change would need a reviewer who remembers the rule, and that stops working once there are many changes. A culture of following the rule also fades as teams change, while an architecture that removes the back door keeps holding.

An architecture that holds the mandate lets API calls in only through the API gateway. A single setting can enforce this: the service that runs the API logic accepts a call only if the call comes from the gateway. With such a setting, an app cannot call the API logic directly. No reviewer has to catch such a call, because the service refuses it. Sign-in rules, network rules, or both protect every other layer.

Login and sign-up do not go through the gateway. They go to the identity provider, as in Chapter 3.

The mandate binds AI agents too. An agent reaches data only through the API, like any other service, so it never gets a database password. An agent with a database password could read any table directly. It would then bypass both the access rules that the API applies to every call and the logs that the API keeps.

## Test the paths you believe are closed

The settings in the last section are meant to close the paths around the API. But a team can believe that a path is closed while it is still open. Only a test that tries the path shows which is true.

So for each path that you believe is closed, write a test that sends a call around the API, and expect the call to fail. A call that succeeds shows a path that is still open, so close that path.

If you cannot close a path, write it down as an assumption in the team's *threat model* (the list of ways that an attacker could cause harm). Then nobody counts on a protection that does not exist.

## Only a required check stops a merge

The network rules and the missing passwords protect the running system. They cannot see a change before it runs. A change can add a new API with no contract, or make a service public without a list of its *routes* (the addresses that the service answers). Only a check on every change can stop such a change before it merges.

A check that is written down but not required stops nothing. A team's documents can list the checks that every change must pass, from tests to an AI review and a security scan. Three gaps can still open between the documents and the repos:

- The workflow that the documents name was never written. A *workflow* is the file that tells GitHub which checks to run, and when, such as on each new pull request. Without that file, a check runs only when a developer runs it by hand.
- Each service repo keeps its own copy of the build workflow. Any copy can drift from the others.
- No setting requires the checks, so a pull request can merge while a check fails.

Then the documents list careful checks, but no change has to pass them.

Three actions close these gaps. Keep the checks in one shared workflow. Let each service repo keep only a short workflow that calls the shared one. Then use one GitHub setting to make the *fixed checks* required, so that a pull request that fails one of them cannot merge. A fixed check has no AI model in it, so it gives the same answer for the same change.

The shared API check works in the same way: the check lives in one place, and one setting makes it required. A *golden path* (the one standard way to build, deploy, and run a service) can be set up like this too.

Figure 5.1 shows how the shared check and the org ruleset stop a change that breaks the mandate, in any repo. It also shows the order in which the check starts to block.

![Figure 5.1. One shared check, required in every repo.](figure-5-1.svg)

Figure 5.1. One shared check, required in every repo.

## Check every API change with fixed rules

The shared check at the top of Figure 5.1 is a fixed check, so it is safe to let it block a merge. It runs in *CI* (the checks that run on every pull request). Each of its rules is a yes-or-no question about the *API surface* (the part of a service that other parts can call).

The shared check can ask four questions about every pull request:

- **Does every API have a contract?** The check fails if an API has no contract. A *linter* (a tool that checks a file against fixed rules) then checks each contract.
- **Does the code still match its contract?** A *contract test* calls the API and compares each answer with the contract.
- **Does every public service list its routes?** A script can read the service's settings file, and fail a public service that does not list its routes.
- **Does every group of APIs say how callers sign in?** When a low-code tool writes the code, a scanner can read that code and check this rule.

If the answer to any question is no, the pull request cannot merge. All four questions sit in one shared check, so every repo gets every rule.

No question in the list needs a person to judge it. Each one asks about a fact that a tool can check, so there is no argument about the answer.

## Keep one shared copy of the check

Keeping the rules in one check also avoids a second problem: two copies of one rule that disagree. The check is code, so it can drift like any other code.

The demo shop shows how fast copies disagree. It wrote one rule twice on the same afternoon: once in its CI workflow, and once in a script that runs the same work on a laptop. Within the hour, the two copies disagreed. One copy was stricter than the other, so the same AI review report passed in CI and stopped the run on the laptop.[^2]

The fix moved the rule into one script that both places call. A test fails if any workflow or script holds its own copy of the rule.

For the shared API check, the same kind of test costs only a few lines. It fails when any repo holds its own copy of an API rule.

## Only a few named people may skip a shared check

One copy of each rule does not help if a team can turn the check off. A team can delete a workflow from its own repo, or turn off the setting in its repo that requires a check. Only the owners of the organization can change an org ruleset. So make each shared check required in an org ruleset, not in each repo.

The next question is who may *bypass* the check, that is, merge a pull request while the check fails. Some standards let a team bypass a rule whenever it has a good reason. In my experience, teams under pressure learn to click past a check that only warns. A bypass that a team can grant itself turns the check into a warning.

So set strict rules for a bypass of the shared API check:

- No team can give itself a bypass, not even with a written reason.
- Only a few named people may bypass the check.
- Each bypass is logged, so that someone can ask why.

## Roll out a new check in steps

Once the org ruleset makes a check required, the check blocks every team on the same day. A change that would have merged yesterday can fail today, in every repo at once. So making a check required is a *breaking change* for the teams: a change that makes their existing work fail, like a breaking change to an API.

A plan in steps avoids blocking every team on the same day. It brings in a new required check in three steps:

1. **Block in one pilot repo.** The check blocks changes in one repo from its first run. A mistake in the check then stops one team, not every team.
2. **Report in the other repos.** The other repos join after their teams are told. There the check only reports, so that each team sees what would fail before the check blocks its work.
3. **Block in every repo.** Then the check blocks changes in every repo.

## For leaders

Whoever owns the org ruleset can change the checks of every repo, so decide who that is. Keep the list of people who may bypass the shared API check short, and read the log of each bypass.

As in Chapter 4, an agent uses the same APIs as every other consumer. So when an agent needs data that no API offers, building that API is part of the cost of the agent.

Ask each team which paths it believes are closed, and which test tries each one. When a team cannot close a path, treat that path as a risk that a named person accepts, not as a rule that you enforce.

Chapter 6 asks why business rules should live outside the code, so that every system gets the same answer.

---

[← Previous](../chapter-4/) · [Contents](../README.md) · [Next →](../chapter-6/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**. The [paperback](https://www.amazon.com/dp/B0HXFSWSWS) and the [Kindle edition](https://www.amazon.com/dp/B0HXFZ4DN3) are on Amazon.

[^1]: Augusto Marietti, ["The API Mandate: How a mythical memo from Jeff Bezos changed software forever"](https://konghq.com/blog/enterprise/api-mandate), Kong, 2022. Kong quotes the rule from Steve Yegge's account of 2011, not from the memo itself.

[^2]: [Line 169 of the demo shop's design notes](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/docs/design.md#L169) tells the story of the two copies. [The test that fails on a second copy](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/test/shared-rules.test.js#L45-L53) is in the same repo.
