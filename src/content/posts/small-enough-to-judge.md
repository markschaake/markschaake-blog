---
title: "Small Enough to Judge"
description: "The ground under AI tooling moves every few months, so I build my own. The harness I run now answers what eforge left open - it hands models judgment only after the work has its own definition of done."
pubDate: 2026-12-01
draft: false
llms: ["claude-opus-5-5"]
tags: ["ai", "harness-engineering", "agentic-engineering", "thinking-layer"]
---

In May I wrote in my journal that the ground under AI development tools shifts every three to six months - models, SDKs, the primitives everything else sits on. A tool built on today's primitives inherits migration debt and someone else's roadmap, so engineers who build their own move at the speed of the primitives underneath, and everyone else moves at the speed of whatever they adopted.

At the time I thought eforge would prove that, and its repository is archived now. What it proved was narrower, and I wrote it up in <a href="/posts/what-eforge-proved" target="_blank" rel="noopener noreferrer">What eforge Proved</a>: handing off the mechanics worked and handing off open-ended judgment didn't, because a merge conflict arrives with its own definition of done and a feature doesn't. I don't count eforge as wasted - I was exploring and betting and building to see what was possible, and I learned a lot doing it. But the line it drew is exactly where things have changed for me since.

## The discipline of a good day

Earlier this year I drafted a post I never published, about what harness engineering actually names. On the days I was sharp, I wrote the plan before I coded, read the diff in the morning, ran the tests even when the change felt too small to break anything, and didn't merge tired. A harness takes the discipline of those days and runs it every day, including Friday afternoon and the third feature of a long day, when skipping validation is most tempting.

I still believe that, and eforge codified a lot of it - blind review in a fresh context, evaluators that compared the diff to the plan, validators that failed closed. What it didn't codify was the first thing I do on a good day, which is decide how big the work is and what finished looks like before anything gets built. eforge handed that to a planner, and the planner had to decide what the work was before a builder carried it across a long horizon where each decision shaped the next. That's where it thrashed.

## Built for one

<a href="/posts/taped-together" target="_blank" rel="noopener noreferrer">Taped Together</a> describes the arrangement I was running through October, and I've already moved past part of it. In November I built my own workspace, which I call Grove. It started as a scratch project while I was testing a new agent framework part-time, and within six days it had grown into something I wanted to keep. It runs on my own machine, I can work with it when I'm away from it (including by voice while I'm driving), and one of its leads builds Grove itself - it can build a new version, replace itself and restart on the new code. I change it almost every day.

It isn't a product, and it isn't a framework for anyone else. It's closer to a long-lived Emacs configuration than to eforge, in the way a hardcore Emacs user's setup ends up unique to them - shaped around how I work, and expected to change as that does. eforge was going to be a reference implementation for other engineers, which meant it had to be general, legible, and stable enough to follow. Grove only has to fit me, and only for as long as the primitives under it hold still, so what I care about most is that it stays easy to change and I don't program myself into a corner.

What I wrote in Taped Together still holds - other people's focused tools do the heavy engineering underneath, and I own the connections - but the connections now live in something I built for myself rather than in a handful of terminal panes.

## Bounded by construction

The center of it is an ordered queue of small work items with dependencies between them. Each item is sized so one agent can finish it in one pass, and each carries its own definition of done - what has to be true, and how that gets checked - before any code is written. When an item needs a decision that belongs to me, it comes to me as a card and I approve it, change it, or send it back, while the items that depend on it wait and the ones that don't keep moving.

That's the shape of the merge conflicts eforge handled well. They didn't work because they were mechanical - they worked because they were tightly scoped and short-horizon, the intent was there in the inputs, and checking the result was cheap. A small item with its definition of done written on it has all of that. Deciding what the work is, the open-ended judgment that broke eforge, doesn't go to the model anymore. It gets split across the queue, and I settle each piece on a card at a size I can actually judge, so the model is working on problems the size of the ones it was already handling well.

The other thing that changed is the models and the harness together. Grove gates the model where I need it to and leaves it room everywhere else - inside an item, the model decides how to get to done, which tests prove it, and when a design needs another pass, and it makes those calls well. Right now I'm using Claude Opus 5.5 exclusively, back end and front end both, which is itself a change from the split I described in Taped Together.

## Receipts

The volume moved first. My <a href="https://github.com/markschaake" target="_blank" rel="noopener noreferrer">GitHub contribution calendar</a> shows 1,500 contributions from November 14 to 19 - an even 250 a day - where the four weeks before that averaged about 28 a day. Those are contributions, not commits - GitHub counts pull requests, issues and reviews in the same number. November ended at 3,297 contributions on the calendar. My busiest stretch before this was in eforge's early weeks, around 86 a day over the seven days ending April 2, and my best single day was 137, on March 24. Every day from November 14 through 22 topped that.

Volume is the receipt I trust least, though. eforge put 125 commits into its repository on a single day in June, and most of what I learned from eforge is how little that said about whether the output was any good. I put more weight on where I sit in the loop, and on having a signal from outside it.

eforge's review vacuum came from giving up review entirely. With Grove I'm not back to reading every diff, but every decision the harness can't settle inside an item's definition of done comes to me, on a card I can read in a minute wherever I am.

The outside signal is something eforge never had. Grove builds itself, which is the same entangled loop that misled me last time, but I'm also running the same queue on a production project for a community I belong to - real users, a codebase that existed before Grove did, and work nobody picked to make the harness look good. If the queue only worked on its own source code, that project would have shown it by now, and it hasn't.

## What I'm watching

In early June eforge looked like it was converging, judged from inside the loop it was measuring, and six weeks later the momentum was gone, so a few good weeks with Grove don't settle much on their own. The production project is the part of this I trust to tell me if the same thing is happening again.

In the meantime I'm trusting my automation, my harness and my model at a level I wasn't willing to before, and I'm doing it with a system I can change the same afternoon I find a problem in it.
