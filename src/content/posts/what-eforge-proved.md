---
title: "What eforge Proved"
description: "Four months, 4,563 commits and 314 merged pull requests. Handing off the mechanics worked. Handing off the judgment didn't."
pubDate: 2026-11-28
draft: false
llms: ["claude-opus-5-5"]
tags: ["ai", "eforge", "harness-engineering", "agentic-workflows", "thinking-layer"]
---

<a href="https://github.com/eforge-build/eforge" target="_blank" rel="noopener noreferrer">eforge</a> ran from March 12 to July 13. In that stretch the repository took 4,563 commits and 314 merged pull requests, most of it eforge building eforge. In <a href="/posts/taped-together" target="_blank" rel="noopener noreferrer">Taped Together</a> I wrote about why I stopped and what I use now. This is the accounting - what the experiment was testing, which parts held up, and which didn't.

## The experiment

The question under eforge was whether I could stay at planning altitude while LLMs, wrapped in gates, produced trustworthy software underneath me. In March I wrote in <a href="/posts/the-handoff" target="_blank" rel="noopener noreferrer">The Handoff</a> that the build phase - the part that used to be the job - now ran in the background, and that the independent review cycle caught what I'd catch in a code review if I were paying close attention.

To test that properly I had to stop paying close attention. So I did - I gave up reviewing the code myself as a leap of faith. If the gates were good enough, reading every diff was the habit holding the system back, and the only way to find out was to let go of it.

The volume shows how hard the system ran. The repository's first twenty days, March 12 to 31, account for 1,140 commits. The first merged pull request is #4, on May 21 - before that, builds landed directly on main - so all 314 merges came in the eight weeks between May 21 and July 13, close to six a day. June 4 alone had 125 commits.

None of that says the output was good. Most of what I learned sits in the gap between those two things.

## What held: the mechanics

The part of eforge that earned its keep was code management - worktrees, stacked pull requests through <a href="https://abhinav.github.io/git-spice/" target="_blank" rel="noopener noreferrer">git-spice</a>, merge management, and landing. I wrote about that layer as it came together in <a href="/posts/the-landing-phase" target="_blank" rel="noopener noreferrer">The Landing Phase</a> and <a href="/posts/the-work-that-doesnt-demo" target="_blank" rel="noopener noreferrer">The Work That Doesn't Demo</a>. Queue a follow-up on top of unmerged work, let `main` move underneath it, and the system fetched, restacked, repaired, revalidated, and updated the pull request without pulling me back into Git.

My first read on why this layer worked was that it was deterministic and the rest wasn't. That's wrong. Merge conflict resolution used LLM judgment, and it worked well.

What made it work was the shape of the task. A merge conflict is tightly scoped and short-horizon. Both sides' intent is present in the inputs - two diffs that each made sense on their own - and checking the result is cheap, because validation runs right after. The model had everything it needed in front of it and a fast answer about whether it got it right.

So the line I'd drawn between deterministic code and LLM judgment was the wrong line. The one that held across four months was between bounded judgment and open-ended judgment.

## What didn't: open-ended judgment

The planner (which compiled my intent into a dependency graph of sub-plans) and the builder were unreliable and inefficient. The failure wasn't usually a dramatic wrong answer. It was local thrashing - whack-a-mole loops in planning and in builds, fixing one thing and breaking another, going in circles instead of converging.

The counterexample is useful. On June 23 the playbook extraction (PR #230) landed as a fully sequenced six-step plan with no thrashing - foundation contract, new package, boundary removal, console removal, host migration, then docs and regression guards. When the plan was already tight, the builder executed it. The trouble came when the planner had to decide what the work was, or when the builder had to carry a whole feature across a long horizon where each decision shaped the next.

Planning, building whole features, and unsupervised review are all open-ended, long-horizon, and compounding. Those are the places eforge underdelivered. Same models, same harness - the difference was how much of the judgment was already settled before the model started.

## Gates filter, they don't generate

I spent much of June hardening the gates. Acceptance criteria needed evidence. Validators failed closed. A build with no meaningful diff didn't count as success. In The Work That Doesn't Demo I wrote that a build that fails honestly is more useful than a build that succeeds optimistically.

That was right, but incomplete. A gate can reject a bad build. It can't make the next attempt better. When the planner or builder output sits below the bar, a conservative gate doesn't produce convergence - it turns bad generation into retry oscillation. Honesty without generation quality just makes the thrash visible.

Every one of the five runs in my April <a href="/posts/eval-eforge-harness-backends" target="_blank" rel="noopener noreferrer">backend eval</a> passed validation on both variants. That told me the gates were satisfied. It didn't tell me whether I'd want to maintain the code, and nothing in the loop was built to ask.

## The review vacuum

Giving up review had a cost I didn't price in. The gates checked whether a change passed. Nobody was checking whether it was good. Each unreviewed merge left a little quality debt behind, and the debt compounded - every landing made the next build harder, because the next build had to read and extend whatever the last one left.

A human reviewer is a brake on that. Without one, the loop had none. And because the codebase eforge was building was eforge, the debt landed in the system doing the building. By July I didn't have the energy to dig into the code, and that was the last bill from the vacuum - by the time I wanted to look closely, there was a great deal to look at.

## No independent signal

Building eforge with eforge felt like the most honest dogfooding available. It was also the least informative.

When a build went badly, the cause could be the planner, the builder, or the target codebase, which had more debt in it every week. Those three were entangled, and I had no way to separate them. The target was close to a worst case as well - a resilience-heavy orchestration daemon, full of recovery paths and concurrency, is about the hardest thing to ask an agent to change safely.

The plan had a phase two - dogfood on fresh projects with no history - and I never reached it, because phase one ran on the entangled loop and never finished. On June 4 my journal says build success rates were starting to improve and stabilize, and that the dogfood loop was converging. Six weeks later momentum was gone. That earlier read came from inside the same loop it was measuring.

This is also why I can't say how much of the thrashing was the models and how much was the architecture. A newer model on a clean target might change the verdict on the planner and builder. The way I ran the experiment is the reason I don't have the data.

## What the receipts add up to

The mechanics handed off cleanly. Worktrees, stacking, landing, and conflict repair ran for months without me, and that layer is the piece of eforge I'd build again. The judgment didn't hand off. Planning and building held up when the hard decisions were already made and fell apart when the model had to make them over a long horizon with no one checking.

A merge conflict arrives with its own definition of done. A feature doesn't - deciding what done means is the judgment, and that's the part I had handed away.

## It wasn't wasted

None of that makes eforge wasted. I was exploring, betting and building to see what was possible, and it was genuinely exciting. I learned a lot doing it. It also gave me something to write about while I was still figuring it out - most of the posts linked above came out of it - and that writing earned me some attention and some credibility I'm grateful for.
