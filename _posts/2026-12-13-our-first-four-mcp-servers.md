---
layout: post
title: "Our first four MCP servers"
date: 2026-12-13 00:00:00 +0000
summary: "What I learnt building MCP servers for our docs, our AI analyst, our back-office admin tool and our sales proposals, in the order it happened."
minutes: 12
---

>TL;DR - Between July and December 2026 we put MCP servers on four of our systems: the developer docs portal, TruDI (our AI analyst), our back-office admin tool and our sales proposals site. The protocol was the easy part. Getting our sign-in server to satisfy each new AI client took longer, and the later work was mostly about what a model is allowed to see and change.

I'm CTO at TruRating, where we ask shoppers one anonymous question at payment. This post is about the MCP servers we built this year.

An MCP (Model Context Protocol) server is a way of handing an AI assistant a set of tools, each with a name, a description and a list of arguments. The assistant decides which to call, and your code does the work and answers. For us it means a partner, a merchant or a colleague can use our systems from their own assistant, without us building another chat window.

We kicked it off in July because our staff had just moved from ChatGPT to Claude. We wanted everyone to have our technical specs to hand, so they could give third parties better answers without finding an engineer first. It was also a bit of future-proofing: when partners were ready to read our documentation through their own assistant, it would already be there. That's since happened.

Here's the order they arrived in.

| Started | Server | Who it's for | Tools at first | Tools now |
|---|---|---|---|---|
| 16 July | Developer docs portal | Our staff, then partners | 3 | 15 |
| 14 August | TruDI | TruRating customers | a handful | about 16 |
| 19 October | Back-office admin tool | Our operations team | 12 | 90 |
| 12 December | Sales proposals | Our sales team | 10 | 10 |

All four are hand-written JSON-RPC on a single HTTP endpoint, with no session held on the server. TruDI borrows the message types from the official C# SDK, and that's as far as we went with SDKs. There isn't much to a basic one: `initialize`, `tools/list`, `tools/call`, and a polite refusal for anything else.

## 1. The developer docs portal

Partners build integrations against our protocol, and our own staff field their questions. The first server let an assistant list, search and read that documentation. Three tools. Public docs needed no sign-in, and the secure sections needed one, scoped to whichever sections your account could see.

Within a week it was growing. It can validate an integration message against the real schema, walk the schema and compare versions of it, hand back worked examples, estimate bandwidth, build a Postman collection and generate a draft technical scope of work. Generated documents come back as a short-lived download link, so a Word file never has to travel through the model.

The hard part was sign-in. MCP clients expect to register themselves with your authorisation server, and ours had never heard of that. My first answer was to make the docs portal pretend to be an authorisation server: it registered Claude, sent the human off to the real identity server to log in, then issued its own tokens. It stored nothing, because every bit of state was packed into signed or encrypted tokens that the client carried back and forth.

It worked. It was also a pile of security code that only one app could use, and a second server was coming. Four weeks later I moved the job into the identity server, where it belonged, and deleted most of it: 676 lines out, 150 in.

What I'd keep is a dull little tool called `check_docs_access`. It tells the model whether you're signed in and which sections you can see, so it can explain why something failed instead of guessing.

## 2. TruDI

TruDI answers questions about a merchant's own checkout data. A colleague built the proof of concept, I led the production build, and others on the team have done plenty of work on its MCP server since.

The first version was a wrapper. You called `ask_trudi` with a question, TruDI did its usual thinking behind the scenes, and you got an answer back with tables and charts. The catch is that a proper analysis can take longer than anyone wants to hold a request open. So a week later we added the MCP tasks extension: the server hands back a ticket straight away and the client polls it. There's also a plain `get_trudi_answer` tool for clients that don't do tasks.

It still meant one AI waiting for another AI, which is slow. In September we added a second way in, where TruDI's own analytics tools appear in the tool list and your model does the analysis itself. It starts with `start_analysis`, which checks who you are and hands back a briefing: the date window, the currencies, the rules for reading the data and which guidance to load first. Then the model writes SQL, we check it and scope it, and it can draw charts inline in the chat.

The briefing matters. A model given only the tools and their descriptions produces confident wrong numbers. So it's told to read the briefing first and to compute every derived figure in the SQL.

As for keeping one customer's data away from another, the model never gets to say what it's allowed to see. The server works that out from the signed-in token, rebuilds it and checks it again on every tool call, and the tool arguments can't widen it. Results come back aggregated, with small numbers suppressed. Results too big to read in the chat come back as a short-lived file link.

Not every client can do a browser sign-in. A merchant's own server has no person to click a button, and some tools can only send a fixed header. At the end of October we added both a machine-to-machine route and an API key for those.

`ask_trudi` is now switched off in production, so the direct tools are the only way in. We're live with a few pilot merchants.

## 3. The back-office admin tool

This is the one our operations team use to manage the set-up behind each deployment: stores, terminals and question sets. The idea was that routine changes could be made by asking in plain English.

It was part of a bigger effort to automate our back-office ticket management, helpdesk and support. AI now gets that work about 95% of the way there, and a human gives the final approval.

It started with 12 tools, three of which could change something. It now has 90, and 55 of them write. Most of the growth is one fiddly job after another getting its own tool. It can also search the tool's own help pages, so "how do I close a store?" gets the real steps and a link to the right screen.

Writes work in two steps. Call a tool once and you get a preview of exactly what would change, plus a confirm token. Only a second call with the same arguments and that token does anything.

```text
update_store(id: 42, closes: "2027-01-31")
  -> preview: what changes, warnings, confirmToken
update_store(id: 42, closes: "2027-01-31", confirmToken: "...")
  -> applied
```

(That's a made-up tool, but it's the shape.) The token is signed, lasts ten minutes and is tied to you, the arguments and the data the preview was built from. If somebody else edits the record in between, the apply is refused and the model has to preview again. The server doesn't have to store anything.

Access is by role, with a separate role for writing. If your account can only read, the write tools aren't even listed. A tool counts as a write unless it's explicitly marked read-only, so if someone forgets the label, it's locked down. Changes are recorded against the person who asked for them.

Live testing on the first day found some good ones. Searches returned deleted records, because I was filtering on the wrong field. A sentence such as "how was the service today" broke question search, because every word added to the query and the service underneath has a limit. My estimate of how many words would fit was generous, so I ended up measuring the cost of each one.

## 4. Sales proposals

We publish sales proposals as private web pages. Visitors sign in with a code sent to their work email, and only approved addresses get in. At first, publishing one meant asking a developer to run a script. The connector lets sales do it from Claude: create a proposal, choose who can see it and until when, and check who's looked.

Not just anyone on the sales team's Claude, though. You sign in with your TruRating account, and creating or changing a proposal needs a separate role on top of that. Without it you don't see those tools at all. Every change is previewed before it's applied and logged against whoever made it, and the server checks the sign-in itself on every call.

The whole connector was designed, built, deployed and connected on one Saturday in December. By then there was a sign-in server that already knew how to do this, and a preview-then-confirm pattern to copy. The hosting was what bit me. Azure Static Web Apps replaces the `Authorization` header before your code sees it, which is awkward when that's where Claude puts its token. We ended up putting a proxy in front. A temporary probe on the live platform showed the problem before I'd built on top of it.

The other problem is that a model can't upload a multi-megabyte page through a tool call. So the connector hands you an upload link. Only someone with that role can ask for one, and it works once, for 30 minutes, for that one proposal. You download your page from Claude as a zip, drop it on that link, check the summary and press Publish. It's a slightly manual step in an otherwise chatty flow.

It's too early to say how sales will get on with it. For a day's work, though, it was huge bang for buck.

## Sign-in

If you've got a modern identity provider, you may get most of this for free. We had an OpenID Connect server that was perfectly good at signing people in and knew nothing about MCP clients. These are the pieces involved. Much of it went in on one day in August, and the rest as each new client turned up and complained.

- **Protected resource metadata (RFC 9728)** lives on each MCP server. It tells the client which authorisation server to go to.
- **Authorisation server metadata (RFC 8414)** is where the client looks to find the endpoints. We only published the OpenID Connect version. Claude was happy with that. VS Code asked for the other address, got a 404 and reported that we didn't support registration at all. The fix was to serve the same document at both.
- **Dynamic client registration (RFC 7591)** lets a client introduce itself. We keep a tight rein on which clients are accepted, so strangers can't fill the clients table.
- **PKCE (RFC 7636)** stops a stolen sign-in code being any use to whoever stole it.
- **Native app redirects (RFC 8252)** cover desktop tools, which listen on a local port they can't predict, so the port is allowed to differ. Cursor uses its own `cursor://` address instead, which we refused until September.
- **Issuer identification (RFC 9207)** adds the server's name to the sign-in response. ChatGPT only uses its stable callback address if the server does this, so registration failed until December, when we added it.
- **A consent screen** that says who's asking for access. These appear in a small popup, so we had to make it fit, and then show which account you're signed in as, with a way to switch.

The clients also disagree about when to sign in. The docs server lets you read public pages anonymously and only challenges you when you ask for something secure. Claude handles that. Cursor connected, told the user it had authenticated without ever opening a browser, and then failed every secure call. Now the server challenges Cursor at the door.

Two smaller ones cost time as well. A server with no event stream has to answer a GET with a 405 and nothing else, and ours said 404, which some clients treat as broken. And Claude asks for exactly the permissions your metadata advertises, so if the client isn't allowed one of them, the whole sign-in is refused.

So test with every client you intend to support. Passing with one tells you very little about the next.

## Tool design

A few things held up across all four.

**Preview before you write.** The admin tool and the proposals connector share the pattern. An early fix was making the preview refuse whatever the underlying service would refuse, because a preview that promises a change which then fails is worse than none.

**Descriptions are the documentation.** It's all the model has. On the docs server, one form-filling tool described its options in a single crowded sentence, and clients had to guess and retry. Listing each accepted value against its own field fixed it. On TruDI the descriptions pass through word for word, because they hold the score definitions, and trimming them to save space would remove the guard rails.

**Say when you've cut something off.** Lists come back with a total, the number returned and whether there's more. The schema tool names whatever it left out. Otherwise the model will tell you, with confidence, that there are 25 of something.

**Take plain arguments.** Ids, names and text. The query language underneath stays underneath, and errors come back as a sentence the model can act on.

**Leave things out.** The safest way to keep a secret away from a model is never to fetch it. TruDI also keeps several of its own helper tools out of the list, because a model that can write SQL doesn't need a second route to the same number.

**Offer fewer tools to people who can do less.** A read-only account sees only read tools, and the instructions change to match, so the model doesn't suggest things that will be refused.

## What I'd do differently

**Sort out sign-in in the identity server first.** The gateway in the docs portal was a detour.

**Pick role names once.** The admin tool's access roles changed three times in just over three weeks. First came a separate role for writing, then we stopped requiring full admin, then they were all renamed. Each change meant keeping old names working for people who had them.

**Write the transport tests on day one.** The docs server's protocol handling got a proper set of 80 tests in October, nearly three months in, written by a colleague. The later servers had specs from the start.

**Expect the tool list to grow.** 90 tools is a lot to put in front of a model, and every one costs context whether or not it's used. We haven't had any problems so far. My advice is to fill in every tool description and keep each one terse.

**Try it on the real host early.** Proposals went well because I probed the platform before designing around it.

## Closing thoughts

The first server needed a home-made authorisation server and the fourth took a Saturday. Most of that difference is the sign-in work and a couple of patterns that are now ours to copy. If you're starting, I'd spend your effort on who can call what and what happens before a write. The JSON-RPC will look after itself.

A lot of our internal systems are now self-service. People get what they need without escalating to a developer or a subject matter expert.
