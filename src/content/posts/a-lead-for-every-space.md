---
title: "A Lead for Every Space"
description: "Grove is the bespoke agentic workspace I built for myself, with a long-lived lead for each space and me in the loop by exception. Three projects show how it works: a portal in production, an app agents built largely on their own, and my home."
pubDate: 2026-12-02
draft: false
llms: ["claude-opus-5-5"]
tags: ["ai", "agentic-engineering", "harness-engineering", "thinking-layer"]
---

In the middle of November, about a week after I started building Grove, it had a lead for my Christmas shopping sitting next to the ones running code. That was when I stopped thinking of it as a coding pipeline. Grove is a bespoke agentic workspace for all the different kinds of spaces I want to manage, software engineering among them. It isn't a product, and I don't intend it to be one. I've set up instances for two people in my family, but otherwise it fits one person.

I first built it to run my software projects, and that turned out to be one use of a small set of building blocks, which are where the usefulness is. Three of my projects show them best, because each leans on something different: a member portal in production, a greenfield app that agents built largely on their own, and the app that runs my home.

## Spaces and leads

Every project or area of my life gets a space, and each space is run by one long-lived lead agent with its own memory, its own rules and its own access, so a grocery list can't see client email. At the end of November there were about 16. Above them, an overseer agent proposes a new space when work doesn't fit an existing one, and I create it.

![Grove sidebar listing spaces including Greenfield app, Reading list, Club portal, Home, Blog, Holiday shopping, Garden and Travel, with unread markers and a New space button.](./grove-spaces-sidebar.webp)

_Every project or area of my life gets a space, each run by its own lead. (sample workspace)_

Leads mostly hand bounded tasks to specialist agents with limited tools, and for code that means an issue lead working in its own worktree, followed by an independent reviewer. Each lead also keeps notes - memory that survives its context being compacted - which is what lets a lead pick up across weeks where it left off.

## A portal with real users

The oldest of the three is a member portal for a club I belong to, which I wrote about in <a href="/posts/the-next-operating-system" target="_blank" rel="noopener noreferrer">The Next Operating System</a>. Its repository dates from late December 2025, and real members use it every day. Grove took it over on November 16, and by late November 195 pull requests had merged, 103 of them in a single week, and 214 issues had closed.

The portal's lead writes no code. It places and orders the work, writes the briefs, picks the reviews, and merges small changes with nothing visible, no money, permissions or data migrations in them. The work runs on what Grove calls a build train - parallel tracks by theme, each an ordered queue, with dependencies between issues, and work on different tracks runs side by side only when it doesn't touch the same files. The portal has 12 tracks with up to six issues moving at once, and one full run passed 3,364 integration tests.

![Build train view with Now, Next and Later columns across two tracks, Posts and Site: one issue marked startable with an Ask to start button, and one blocked issue that waits for it.](./grove-build-train.webp)

_Parallel tracks: what's ready to start, what's next, and what waits for what. (sample workspace)_

A rule in Grove is a plain sentence I state once - the lead proposes it, and it takes effect only when I confirm it. The portal has about 18, including no production write without approval of that exact operation, tests chosen by risk, no access change as a side effect, and one way to do each thing. Whatever members can do through the in-portal AI assistant, they can do from their own AI tools, and a flaky test gets fixed, not rerun.

Some things always wait for my click - sensitive connections, new routines and rules - and my rules add more per space: visible changes, permissions, data migrations, spending. An agent's word never counts as approval. Those reach me as decision cards with options, a recommendation, and screenshots or clickable mockups, all in one inbox I can answer from my phone, and the agent keeps working on whatever doesn't depend on the answer. For the portal, cards cover design choices, any pull request that's visible, moves money, changes permissions or sign-in, or migrates data, and every production write, which gets its own card separate from the pull request.

![Decision card from the Club portal space asking which login page layout should ship, with a recommended split layout option showing a mockup thumbnail, a centered card option, a needs-more-discussion option and a Send answer button.](./grove-decision-card.webp)

_Options, a recommendation and an attached mockup, answered in one tap. (sample workspace)_

On November 27 I saw the assistant refuse a staff request to sign people up for a ladder. A card came to me with options, and I chose "both". Partway through, the issue lead hit a path that wasn't safe and stopped to ask rather than improvise around it. The lead had the logic moved into one shared function, so there was still one way to do it, and the reviewer confirmed that access got narrower, not wider. I approved two cards, the pull request and the production push, and the change was live about two hours after I made my choice.

Another time the logs blamed missing access, and the lead brought me a card built on that. During the build, checking production showed a silent permissions failure instead, and a few-line fix replaced the workaround I had approved, for a problem that didn't exist. Since then, the lead verifies the premise in production before it asks me.

Routines let a space act without me starting it. They run on a schedule, and I approve each one. The portal has five - an hourly check of the feedback inbox, health checks every two hours on weekdays, a daily review of the AI assistant, and two weekly reviews - and each keeps a running note so it never raises something it has already reported. When a member emailed that they couldn't add the portal to their home screen, the hourly routine drafted a reply, and a fix merged the same day. One-time follow-ups work the same way: a lead says it will check on something later, and Grove wakes it then.

![Routine named Weekly gift check, scheduled Mondays at 09:00 Los Angeles time, with Run now, Pause and Delete controls and the prompt each run gets: go through the gift list, mark what has shipped, and flag anything that may not arrive before the holidays.](./grove-routine.webp)

_A routine is a schedule plus a prompt. (sample workspace)_

## An app agents built

The second project is a greenfield app in a specialist, regulated field. I'm the only human developer, and I work on it entirely through agents. It isn't deployed yet - it runs locally, on synthetic data.

Foundations came first: strong sign-in, data isolation enforced in the database, a tamper-evident audit log, and a design system. Then the core workflow was built stage by stage, one issue and one pull request per stage. After the current milestone, voice capture is next, and it starts with design.

The rule that shapes this space is that agents set technical defaults themselves, label them as defaults, and record each one in a decision record. What reaches me is direction, money, accounts or outside contact, and compliance, and those arrive batched through a sister planning space. The schema, the security model, the migration discipline and the test strategy were all decided without me, and as of late November there were 28 decision records, 23 database migrations, 737 unit tests and 291 end-to-end tests. I approve user-facing pull requests from screenshots, and through late November I had approved every one, because the review rounds fix most problems before a card reaches me.

Most of what happens in this space happens without me. A reviewer found a database guard weaker than its decision record claimed, and the lead rewrote the record to say what the guard actually does and added a test that fails if other code writes to that table. An agent proposed including an identifier the rules say to minimise, and the lead overruled it, citing a decision I'd made earlier, and recorded the call as a reversible default. Two issues ran in parallel knowing they'd claim the same migration number, and the standing procedure decided it: whichever merged second renumbered itself and re-tested on top of the other.

The spec is voice-first, so the agents built "suggest, then a person accepts" into the data model before any voice code existed. Document storage hadn't been chosen, so they proposed recording where a document lives rather than storing the file and deferring the storage decision, and I agreed.

The clearest time this space got it wrong was in how it asked me. The lead sent the next milestone as five separate cards. I settled the scope myself in one pass and cut it down, and the lead withdrew the cards. The batching rule above came out of that. Most of my rules arrived that way - learned from use, at the moment something went sideways, rather than written in advance.

![Rule proposal card from the Club portal space proposing "Use plain language on member-facing pages: no jargon.", with Confirm and Dismiss buttons, above a collapsed decision card.](./grove-rule-proposal.webp)

_Rules arrive as proposals I confirm or dismiss. (sample workspace)_

## The house

The third is my home's control and monitoring app, reachable only on my private network. It puts the home network, the cameras, the smart-home system and the server's health on one screen across my phone, iPad and computer, where those used to be separate apps. It's laid out like a touch panel: the controls I use most, recent camera and doorbell events, favourite lights, and a small "things to check" button. It's read-only except for a short list of actions I approved, each one gated, and any change to its safety rules comes to me word for word.

The home lead merges back-end, test and docs work itself. Every visible change comes to me as screenshots, layouts come as clickable mockups, and safety-rule changes come with the exact wording. A separate server lead handles deploys and can roll back. The two cooperate over a channel - one I open between two spaces, so their leads can send each other notes and tasks; each does its part with its own access, and neither gets the other's.

![Channel opened with the Server space, followed by a note from Server saying the new Home build is deployed and healthy and the previous version is kept for a one-step rollback.](./grove-channel-note.webp)

_Server tells Home its new build is live, and that it can roll back in one step. (sample workspace)_

When a control landed on the wrong page, I chose "Requested changes" on the screenshot card and then picked one of three live mockups of a new home screen, and it was built, reviewed twice and deployed the same day. The doorbell went in one morning. I set it up myself, the server lead checked what it offered, and the home lead put the safety-rule changes to me on one card. The reviewer caught a stale-event bug and a memory cap that didn't hold, and it was switched on within a few hours. The app has had 46 issues merged across 11 parallel tracks, and about 2,360 automated tests run against it.

## Simple parts

Grove builds itself the same way. Its own lead files issues from my ideas, runs builders and reviewers, merges its own pull requests once they pass review, waits for my approval on the visible or risky ones, and restarts on the new code. In its first three weeks that's 1,146 commits, 290 merged pull requests and 308 issues, with about 1,680 tests passing. Grove keeps a durable record of each space's activity and spend, so I can see what each lead did and what it cost. This post came together over channels too - the blog's own lead gathered its facts from the three projects' leads.

The design underneath is agentic first, with simple parts. Code supplies tools, facts and a few hard rules, and judgment stays with the agents, guided by the rules I've confirmed. I'm in the loop by exception, and when I am, it's on a card with a recommendation. The portal, the greenfield app and the house need very different amounts of me, and their rules are what set that.

## Earned autonomy

The piece still in progress is decision tracking. Leads will record the decisions they make without asking, with the alternatives, the reasoning and a confidence score. Answered cards will record whether I took the recommendation, I'll be able to mark any decision "I'd have decided differently", and a view for each space will show how often I agreed.

From there, each space keeps a confidence threshold as a rule, and a review routine proposes raising it when my agreement supports it, so autonomy grows one space at a time, at the pace that space has earned. The greenfield app, where I approved every screenshot through November, may move quickly. The portal, where a mistake reaches real members, should move slowly, and the house's safety rules may never move at all.
