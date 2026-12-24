---
layout: post
title: "Eleven days to pilot: building a meeting assistant for Teams"
date: 2026-12-24 00:00:00 +0000
summary: "How a Teams bot that writes up meetings and tracks the actions went from an empty repo to a pilot, and what I got wrong along the way."
minutes: 11
---

>TL;DR - The assistant is a .NET Azure Function app with a Teams bot on the front. When a transcribed meeting ends, it asks Claude for a summary, decisions and owned actions, and posts them back where the meeting happened. The first commit was on 23 October 2026 and it was running for a pilot group on 3 November. Most of the awkward parts were in Teams and Microsoft Graph.

I'm CTO at TruRating, where we ask shoppers one anonymous question at payment. This post is about a meeting assistant I built for our own meetings.

It started with our CEO. She wasn't happy with the accuracy of the meeting notes we were getting, and actions only reached our work tracker if somebody remembered to type them in afterwards. Some did and some didn't, so she couldn't trust the list she was looking at.

The obvious question is why build it at all. Teams already shows attendees a meeting recap with the transcript, and Copilot will summarise it if you are licensed. The plan in the repo gave two reasons to build anyway: the summary should appear where people already look, and people without Copilot should get one too. It needs only the transcription that comes with our standard Teams licences. The plan also had a second half beyond the summary: following up what people had said they would do.

There was a third reason, which was money. We didn't want another SaaS subscription. The work tracker we already pay for has a notetaker of its own, but the platform as a whole is underused here, and a notetaker inside a tool people rarely open doesn't solve the problem. I had the skills and I knew the systems, so building it was the easier route.

## What it does

You hold a Teams meeting with transcription switched on. A few minutes after it ends, a card arrives in the meeting chat (or as a reply in the channel) with:

- a paragraph saying what the meeting was for and what was concluded
- the decisions
- the actions, each with an owner where one is clear, and a due date if anyone said one
- the questions nobody answered
- a button to view the transcript

Owners are @mentioned, so Teams notifies them. They press **Accept** to take an action on, or pass it to someone else. An action only counts as committed once its owner has accepted it, and nobody can accept on their behalf.

In a 1:1 chat with the bot you can ask for "my actions", add your own, mark things done and ask questions about your meetings. Later additions let it answer from some of our other internal systems, send each person their open actions at 9am in their own time zone, and send a daily digest of blocked, stalled and finished actions to a short list of recipients.

## The eleven days

"Eleven days" flatters me in one direction and undersells me in another. The repo has four commits on 23 October, one each on 1 and 2 November, and then 22 on 3 November.

| Date | What landed |
|---|---|
| Fri 23 Oct | A spike: read a meeting's transcript, post a test card. Plans for the bot and for the follow-up agent. |
| 1-2 Nov | The bot gets a name, and the build plan becomes a week-by-week timeline ending on 30 November. |
| Tue 3 Nov | Graph subscription, queue, the first real cards, channel meetings, calls from chats. Pilot live by the evening. |
| Thu 5 Nov | Claude summaries (off by default at first), opt-outs, the action ledger, the transcript viewer. |
| Fri 6 Nov | Private cards when outsiders are present, and a per-person view of each card. |
| 9-10 Nov | Questions in chat, data retention, the 9am message, export and erasure of one person's data. |
| Mon 16 Nov | On for everyone, two weeks ahead of the plan. |

The gap between 23 October and 1 November has a dull explanation: the day job.

The reaction was better than I expected. Several people got in touch to say how much they liked working from one accurate list of what had been agreed, without going into several systems to piece it together.

The first card was deliberately dull. It showed the meeting, the time and who spoke, and told you the transcript was in the recap. There was no AI in it at all. That proved the plumbing worked before anything clever depended on it.

## How it works

```text
Meeting ends
  -> Graph sends a "new transcript" notification
  -> HTTP function checks it and puts it on a queue
  -> Queue function reads the meeting, applies the skip rules,
     downloads the transcript (VTT)
  -> One Claude call, returning JSON to a fixed schema
  -> Bot posts an Adaptive Card and writes actions to a ledger
     in Table Storage
```

The HTTP function does very little, because Graph expects a reply within a few seconds. A timer keeps the subscription alive, since transcript subscriptions expire after a few days and a missed renewal would stop the bot without any error at all. The bot authenticates with its managed identity, including to Claude through workload identity federation, so there is no Anthropic API key to store.

Getting transcripts out of Teams had its quirks:

- Ad hoc calls have their own subscription, and Graph in our tenant rejected it on v1.0 although the documentation listed it. Calls run on the beta endpoint.
- A call doesn't tell you which chat it came from. The bot finds it by matching the call's system message in the caller's recent chats, which needs a much broader read permission than I would like. That went into the impact assessment.
- A channel meeting gives you the channel but no route to its team, so the bot works backwards through the organiser's teams and caches the answer.
- "Meet now" meetings report a start date of 1 January 0001, which the card printed faithfully.

Installing the bot into a meeting chat took a fair slice of 3 November. The narrow "let this app install itself" permission returned 403 however I set it up, including with a separate app registration created for the purpose. The one that worked is wider than I wanted, so it lives on that separate identity and is written down as a risk.

### The app package

A Teams app is a zip file holding a manifest and two icons, and it took more attention than something that small deserves. Anything the manifest describes, such as the bot's command menu, only changes when a new package is uploaded, and Teams won't take a version it has already seen. In the first three days I bumped the version by hand six times. One of those was purely because 0.1.0 had gone up with placeholder icons.

On 6 November the pipeline took over. A build job fills in the production IDs, stamps the version from the build number and publishes the zip as an artifact, so every run leaves a package that is newer than the last. The major version had to become 1 on the way, because Graph rejects versions that start with 0.

The upload itself is still done by a person. Graph accepts a new app version only from a signed-in Teams administrator, never from a pipeline's own identity. A script fetches the latest artifact, checks its version against the one in the catalogue and uploads it, and I run that by hand after a release that changes the manifest.

### Keeping the summary honest

The worst thing the bot can do is tell the company you agreed to something when you didn't. The prompt asks for only what the transcript supports, an owner only when it is clear that person took the action on, and empty fields where nothing was said. "Can someone look at this?" produces an action with no owner. It also leaves out health, HR and performance talk, and treats the transcript as data to be summarised, so instructions spoken in a meeting are ignored.

A prompt is a request, so the code checks the answer. An owner has to be someone in the meeting. That check was not enough on its own: on a real meeting Claude returned my name with another account's ID, and the card would have @mentioned the wrong one. Now the name and the ID have to agree, and if the bot can't settle it, the name appears as plain text and nobody is notified.

## Privacy before features

A bot that reads meetings has to be careful about which ones, and who sees the result. The pilot was narrow on purpose. It covered three organisers, me included, with Microsoft's access policy granted to only those three. Any meeting with a guest in the chat was skipped, and the first card held no summary and kept no copy of anything.

The plan put a data protection impact assessment in week one, because it was the slowest job and it blocked launch. Before summaries went to everyone, the controls looked like this:

- Only meetings where someone had chosen to start transcription.
- Meetings with a sensitivity label are skipped before the transcript is read.
- Anyone can opt out of their own meetings, a team can opt out its channel, and `[no transcript]` in a title skips that meeting.
- If you have opted out and attend someone else's meeting, you are never given an action.
- With people from outside the company present, nothing is posted where they can see it. Internal participants get a private copy.
- The organiser can delete a card and its actions.
- Logs hold IDs and counts, never meeting content.
- Ledger data is deleted after 36 months, with a warning a week beforehand, and one person's data can be exported or erased on request.

The opt-out rule took two goes. The first version skipped a meeting if any participant had opted out, which lets one person switch the bot off for everybody else. It now follows the organiser, who decides whether to transcribe in the first place. That is a judgement call, and I put it in the assessment for someone other than me to challenge.

By default, people can only ask the bot about meetings they could already see the card for.

Everyone was told what the bot does and how to opt out, and it went through our normal data protection process.

## What went wrong

**The guest who wasn't in the chat.** My first test for outsiders looked at the members of the meeting chat. Someone who joins from a link and is admitted from the lobby isn't added to that chat, so an external guest could be missed and the card posted anyway. The bot now reads the attendance report too, and counts an attendee as internal only when it can show they are.

**Waiting for that report.** Attendance reports turn up some time after transcripts. I gave it five tries, two minutes apart, then fell back to sending the card privately. In production, 10 of the 17 meetings that had to wait ended up private. The retries now back off over about an hour, and the bot checks again for hours afterwards and posts the card properly if the report arrives.

**Recurring meetings dated years ago.** For a recurring meeting, Graph's start time is the first occurrence of the series. November meetings were filed under dates going back to 2023. With a 36-month retention job running, one of them was in line for a deletion warning and then deletion a week later. Meetings are now dated from their transcript.

**Changing my mind about transcripts.** On day one of the pilot I decided the bot would keep no copy, and would fetch the transcript from Teams each time someone asked to view it. Thirteen days later I reversed that. It now keeps a copy for 36 months. The cards, the help text and the plan all had to be brought into line, which is a good reason to be slow about printing privacy promises on every card.

The reason was the follow-up half of the plan. We wanted a "chief of staff" that could unpick a complicated blocked action, and a summary is the wrong material for that. Summarising compacts a conversation, and the nuance it drops is often the reason the action is stuck. To work that out, the bot needs what was said.

**Retries that weren't.** Graph occasionally fails a perfectly good request. With no delay between queue retries, all five attempts were used up in about half a second, and every poisoned message we had came from this. Backing off fixed it.

**Teams being Teams.** Editing the "Looking into it..." message into an answer doesn't notify anyone, so answers now arrive as new messages. Per-person cards need Teams' own user IDs, which differ from the directory IDs. Much of the queue delay was the default polling interval, which checked an idle queue once a minute.

If I started again, I would test with a link-joined guest and a recurring meeting on the first day. I would also set out the retention and copy decisions before writing any card text.

## Working with coding agents

289 of the 290 commits in the repo carry a Claude co-author line. My job was mostly directing, testing in Teams and deciding.

The deciding is the part that didn't go away. Should this be opt-in or opt-out? Can the meeting organiser accept an action for someone? (They could, briefly, until a test showed how odd that was.) What happens to a meeting with a customer in it? Each of those is a choice about how people here want to be treated, and an agent will build whichever one you describe.

What helped:

- A written plan in the repo before most of the code, with the decisions recorded and dated.
- Commit messages that say why, and what was actually checked.
- Unit tests run by the pipeline before anything reaches production, with over 2,000 test cases by the end. At least one feature started with failing tests.
- Read-only diagnostic endpoints, because permissions can only be tested once deployed.

There is only one Microsoft 365 tenant, so a test environment would have been reading the same real meetings. It runs in production only, which made the off-by-default switches important. Summaries stayed off until I had read real outputs.

The first week went straight to master. From 10 November the larger changes went through pull requests with review fixes.

Day to day, that meant one Opus 5.5 session acting as orchestrator, with a swarm of Sonnet subagents each working on an individual feature.

Cost is controlled by a spend limit on the Claude workspace, a budget for each chat question and a daily cap per person. The plan estimated a few cents per meeting summary.

The estimate held. Over the last 30 days, with the whole company using it, the bot's Claude bill came to about $10, and no single day reached a dollar.

## Closing thoughts

The model call that writes the notes is one small piece of the repo. The rest is about who is allowed to see them, what happens when Graph has a bad minute, and making it easy to say "that isn't mine".

Meetings are noticeably more efficient for it, the recurring ones most of all. The actions from last time are there in the chat, along with where each one stands, so the meeting starts from that.
