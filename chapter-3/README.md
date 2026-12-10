# 3. The three layers

**Why a system in three layers is easier to change**

*What each layer holds, and what it must never hold. How the layers talk to each other only through APIs. Why an AI agent has less to read when the layers keep their rules.*

<p align="center">* * *</p>

> "By separating these elements I narrow the scope of my thinking in each piece, which makes it easier for me to follow what I need to do."[^1]
>
> Martin Fowler

Divide the system into three layers, counted from the bottom: data, API logic, and user application. Each layer has one job, and the layers talk to each other only through APIs. The design lets each layer change at its own speed, so the user application can be replaced while the company's data stays put.

The same split is meant to help AI agents. To change one thing, an agent should need only one layer and the API contract next to it, not the whole system.

Here are the three layers from the bottom up, then the contracts that join them and the agent that changes them. In this book, the word "*layer*" means only one of these three. Two names in Part 2 contain the word: the Business Layer and the Verification Layer. They name parts of product development, not layers of the system (Chapter 10).

- **Keep the data in the data layer.** The data layer holds the records that the company owns, such as customers, accounts, and payments. Only the API logic layer reads and writes this data. The user application never does.
- **Put the business logic in the API logic layer.** The services in this layer hold the *business logic*: the rules that decide what the business allows, such as what a customer may do. Every call from the user application enters this layer through one of two parts. The *identity provider* handles login and sign-up, and the *API gateway* takes every other call.
- **Keep business logic out of the user application.** The user application is made up of the apps and pages that customers use, such as the web app and the mobile app. These apps show what the API returns and send what the customer enters. They hold no business logic and no *business facts*: values that the company decides, such as a fee or a limit.
- **Connect the layers only through APIs.** One layer reaches the next only through its API (the calls that it offers to the layer above it). The API contract from Chapter 2 describes those calls, and it is all that one layer knows about the other.
- **Change one layer at a time.** An AI agent is not part of any layer. It works on one *spec delta*: one proposed change to the spec. For each layer that the change touches, the agent reads that layer and the contracts at its edges. It looks up anything else only when it needs it.

Figure 3.1 shows the whole model during one change to the user application. The blue band marks what the agent reads for that change. The rest of the system stays outside the band on purpose. The API contract tells the agent all that it needs to know about the layers below, so the agent does not read their insides.

![Figure 3.1. For one change, an agent reads one layer.](figure-3-1.svg)

Figure 3.1. For one change, an agent reads one layer.

## Each layer changes at its own speed

The three layers in Figure 3.1 are stacked by how long each one lasts.

The Introduction described how my team designed these layers at Deriv, for low-code tools, before agents could write the code. The data was the part that Deriv owned and would keep. The API logic could move to other tools. The user application was the easiest part to replace. In the LEGO® terms of Chapter 2, the data layer is the baseplate, and the bricks above it join through their studs (the API contracts).

Then the user application and the API logic layer changed at different speeds. AI agents rewrote the web app and the mobile app as code. The design of the apps was already final, so the agents kept it, and the new apps replaced the low-code apps. The Introduction describes the next step: rebuilding the apps from the spec, on the line of Part 2. The API logic layer changed piece by piece. Agents kept the low-code services running, while services written as code began to replace them, as Chapter 4 explains.

So put parts that change at different speeds in different layers. Then one layer can be rebuilt as a whole while the layer under it changes one part at a time.

## One service decides what its data means

Splitting the system into layers also splits the work. Each piece of work must go to one layer, including the work of deciding what the data means.

When a customer's status changes, other services need to know what the change means for them. In this design, the service that owned the customer data told them through an *event* (a message saying that a record has changed). Two questions decided which layer did the work:

1. **Where does the event come from?** The API raises it. A *database trigger* (code that the database runs when a row changes) does not.
2. **What does the event carry?** If it carried the raw status, every service that read it would have to work out what that status allows. The same business logic would then live in each of those services. So we asked the service that owned the data to work out what the customer may now do, and to put those permissions in the event.

So the status stays a plain record in the data layer. Its meaning is worked out once, by the service that owns the data, and the other services do not repeat that work.

## Gateway and identity provider each do one job

The event story kept the business logic inside one service of the API logic layer. Every call from the user application reaches the services of that layer through one of two parts, and the design gives each of them one job:

- The **identity provider** takes login and sign-up. It stores as little personal data as it can. The customer's profile and the results of identity checks live in the data layer.
- The **API gateway** takes every other call. It limits how often a caller may call, checks which websites may call, and sends each call to the right service. It holds no business logic.

Every call depends on these two parts, and either part may be replaced one day. Keep business logic out of the gateway, and keep only the personal data that login needs in the identity provider. Then either part can be replaced on its own, with no logic or data to move.

## Apps never hard-code fees or rules

The gateway and the identity provider each keep to one job. The user application (the layer that customers see) has a rule of its own: it holds no business logic and no business facts. Those facts live in the API logic layer, for example in the rules engine (the service that keeps rules and facts as data, outside the code). The API contract declares the facts, and the web app and the mobile app only show them.

Reviewers can use one test for this rule. If changing a limit, a fee, or an eligibility condition needs a new release of the user application, that fact or rule is in the wrong layer.

The test works because a fact in the wrong layer shows itself when it changes. A fee that the API contract declares changes in one place, and both apps show the new fee. A fee that is written into the web app changes only when someone finds every copy and releases the app again.

## Layers connect only through their APIs

The rules so far keep each layer to its own job. They hold only if the calls between the layers keep to one fixed path. The design's rule is that every call between two layers goes through an API that is documented, versioned, and authenticated:

- **Documented:** an API contract describes every call of the API.
- **Versioned:** a change that would break the callers gets a new version.
- **Authenticated:** every caller proves who it is.

The same design also forbids shortcuts around the contract, such as the user application querying the database, or two layers sharing database credentials. Each shortcut joins two layers outside the contract. A change on one side can then break the other side, and the contract gives no warning, because it does not describe the shortcut.

A caller that knows only the contract keeps working when the part behind the contract changes, as long as the contract stays the same.

## Agents change the system from the spec

The layers and their contracts describe the system. The AI agents that change the system do not sit in any of the three layers. They work one level above them, from the spec, one spec delta at a time.

The spec describes the product as a customer meets it, not layer by layer. The demo shop writes one spec for each *capability*. A capability is one thing that the product does for the customer, such as the catalog or orders. The demo shop's instructions for writing specs say: "A capability is a slice of the product, not a layer of it."[^2] So the spec of each capability covers both the API and the page that the customer uses.

One spec delta can therefore touch more than one layer. A new field on a page may need a change to the API as well. Each part of the change still needs only its own layer and the contracts at its edges. If the contract itself must change, it changes first, and both sides build against the new contract, as Chapter 4 explains.

The agent can still reach everything that the company has written down, through a small map of where each document lives, which Chapter 10 describes. The agent uses the map the way a reader uses the index of a book. It looks up what the change needs, rather than reading everything at once.

## With layers, an agent reads less of the system

Reading only one layer and its contracts is the main reason layers suit agents. A system split in this way is called *modular*, and it gives an agent *less context to manage*.

*Modular* means that the system is built from separate parts, and each part has a fixed way in: its API. *Less context to manage* means less for the agent to read. To make one change, the agent reads the spec delta, the code that it changes, and the API contracts at the edges of that code. For a change to a screen, that is the user application and the contract below it, as the blue band in Figure 3.1 shows. The agent does not need the insides of the API logic layer or the data layer.

So far this is a claim of the design. No one has yet measured how much less an agent reads in a layered system, or whether it then makes fewer mistakes.

The saving lasts only while the layer rules hold. If a fee is copied into the web app, the agent that changes the fee must read both the web app and the API logic layer. If the user application reads the database, the agent that changes a table must read the user application as well. Each broken rule makes the blue band in Figure 3.1 wider.

## For leaders

Plan each layer for its own lifetime. Expect to replace the tools of the user application and the API logic, and choose them with that in mind. Expect to keep your data, and the way you store it, much longer. Before you buy a tool for the user application or the API logic, ask what it would cost to leave it.

The shortcuts that join two layers, such as the user application reading the database, are quick to build. Each one ties two layers together, so that neither can be replaced alone. Refuse them in review, before they reach production, because removing one later means changing both layers.

Chapter 4 asks what API-first means.

---

[← Previous](../chapter-2/) · [Contents](../README.md) · [Next →](../chapter-4/)

**[Buy the book as a PDF or EPUB on Leanpub](https://leanpub.com/agent-ready-architecture)**

[^1]: Martin Fowler, ["Presentation Domain Data Layering"](https://martinfowler.com/bliki/PresentationDomainDataLayering.html), 2015.

[^2]: [Line 40 of the demo shop's instructions for writing specs, `prompts/spec.md`](https://github.com/raunakkathuria/adlc/blob/2fba9c063f97813d754cf4f2103cd35a57da5b5a/prompts/spec.md#L40). The demo shop is the public repo raunakkathuria/adlc.
