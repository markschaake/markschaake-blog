---
title: "Small Enough to Judge"
description: "The ground under AI tooling moves every few months, so I build my own. The harness I run now answers what eforge left open - it hands models judgment only after the work has its own definition of done."
pubDate: 2026-12-01
draft: false
llms: ["claude-opus-5-5"]
tags: ["ai", "harness-engineering", "agentic-engineering", "thinking-layer"]
---

In May I wrote in my journal that the ground under AI development tools shifts every three to six months - models, SDKs, the primitives everything else sits on. A tool built on today's primitives inherits migration debt and someone else's roadmap. Engineers who build their own move at the speed of the primitives underneath; everyone else moves at the speed of whatever they adopted.

At the time I thought eforge was the proof of that. Its repository is archived now. It turned out to prove something narrower. In <a href="/posts/what-eforge-proved" target="_blank" rel="noopener noreferrer">What eforge Proved</a> I wrote that handing off the mechanics worked and handing off open-ended judgment didn't - a merge conflict arrives with its own definition of done, and a feature doesn't. Something has changed since then, and it changed right at the line the retrospective drew.

## The discipline of a good day

Earlier this year I drafted a post I never published, about what harness engineering actually names. On the days I was sharp, I wrote the plan before I coded, read the diff in the morning, ran the tests even when the change felt too small to break anything, and didn't merge tired. A harness is the discipline of those best days made executable, so it runs every day - on Friday afternoon, on the third feature of a long day, when the urge to skip validation is strongest.

I still believe that. eforge codified a lot of it: blind review in a fresh context, evaluators that compared the diff to the plan, validators that failed closed. What it didn't codify was the first thing I do on a good day, which is decide how big the work is and what finished looks like before anything gets built. eforge handed that to a planner. The planner had to decide what the work was, then the builder had to carry it across a long horizon where each decision shaped the next, and that's where it thrashed.

## Built for one

<a href="/posts/taped-together" target="_blank" rel="noopener noreferrer">Taped Together</a> describes the arrangement I was running through October, and I've already moved past part of it. This month I built my own workspace, Grove - a bespoke, agent-first harness that runs on my own machine, that I can reach when I'm away from it, and that I change almost every day. It isn't a product, and it isn't a framework for anyone else. It's closer to a long-lived Emacs configuration than to eforge: shaped around how I work, and expected to change as that does.

That's the build-your-own idea in the form I'd stand behind now. eforge was going to be a reference implementation for other engineers, which meant it had to be general, legible, and stable enough to follow. This one only has to fit me, and only for as long as the primitives under it hold still. When they move, I change it. The lesson from Taped Together still holds - other people's focused tools do the heavy engineering underneath, and I own the connections - but the connections now live in something I built for myself rather than in a handful of terminal panes.

## Bounded by construction

The center of it is an ordered queue of small work items with dependencies between them. Each item is sized so one agent can finish it in one pass, and each carries its own definition of done - what has to be true, and how that gets checked - before any code is written. When an item needs a decision that belongs to me, it comes to me as a card, and I approve it, change it, or send it back. Items that depend on it wait; items that don't keep moving.

Hold that up against the retrospective. Merge conflicts didn't work for eforge because they were mechanical. They worked because they were tightly scoped and short-horizon, the intent was present in the inputs, and checking the result was cheap. A small item with its definition of done written on it has the same shape. The open-ended judgment that broke eforge - deciding what the work is - hasn't been handed to the model. It's been broken into pieces and pushed into the queue, where I settle each one on a card, at a size I can actually judge. What reaches the model is bounded judgment, and bounded judgment is where models were already doing well.

The retrospective ended on deciding what done means being the judgment I had handed away. I took it back, one card at a time.

That's half of it. When I ask myself what changed about judgment, my first answer is better harness and better models. The harness is built with the right level of gating and the right amount of flexibility for models to have judgment freedom - inside an item, the model decides how to get to done, which tests prove it, and when a design needs another pass, and it makes those calls well. Right now I'm using Claude Opus 5.5 exclusively, back end and front end both, which is itself a change from the split I described in Taped Together. At least that's how it feels today, with the model I'm using today.

## Receipts

The volume moved first. My <a href="https://github.com/markschaake" target="_blank" rel="noopener noreferrer">GitHub contribution calendar</a> shows 1,500 contributions from November 14 to 19 - an even 250 a day. The four weeks before that averaged about 28 a day. Those are contributions, not commits - GitHub counts pull requests, issues and reviews in the same number. November ended at 3,297 contributions on the calendar. My busiest stretch before this was in eforge's early weeks, around 86 a day over the seven days ending April 2, and my best single day was 137, on March 24. Every day from November 14 through 22 topped that.

Volume is the receipt I trust least. eforge put 125 commits into its repository on a single day in June, and the retrospective is mostly about how little that said about whether the output was any good. Two other things carry more weight.

The first is where I sit in the loop. eforge's review vacuum came from giving up review entirely. Here I'm not back to reading every diff, but every decision the harness can't settle inside an item's definition of done comes to me, as a card small enough to read in a minute. The brake eforge was missing is built into the queue.

The second is an independent signal, which eforge never had. The workspace builds itself, and that's the same entangled loop that misled me last time. But I'm also running the same mechanism on a production project for a community I belong to - real users, a codebase that existed before this harness did, and work that wasn't chosen to make the harness look good. If the queue only worked on its own source code, that project would show it. So far it's working out there too.

## At the speed of the primitives

A few weeks isn't four months. In early June eforge looked like it was converging, from inside the loop it was measuring, and six weeks later the momentum was gone. The production project is the part of this setup I trust to tell me if the same thing is happening again.

What's different is the posture. I'm trusting my automation, my harness and my model at a whole new level, and I'm doing it with a system I can change the same afternoon I find a problem in it. The discipline of my best days is still what's being codified. The piece eforge missed was the first one - size the work and say what done looks like, then build. Codified, that turns out to be a queue of items small enough for me to judge, and small enough for the model to be trusted with.
