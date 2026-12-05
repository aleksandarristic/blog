---
layout: post
title: "Congratulations, You Are Now Human Middleware"
date: 2026-12-05 11:42:00 +0100
tags:
  - "rant"
  - "ai"
  - "agents"
  - "claude"
  - "work"
  - "reddit"
  - "opinion"
---

*Satire, inspired by an actual Reddit post about an actual guy's actual Tuesday. If you read any of this as a sincere job description, congratulations, you are exactly the audience it's making fun of.*

![Reddit post from r/singularity titled "Today I realized I'm just a human API between 2 AIs," describing a workflow of copying requests and answers between two Claude instances, with a top comment suggesting the preferred terms are "meat proxy" and "human middleware"](/assets/images/2026/12/congratulations-you-are-now-human-middleware/reddit-human-api.jpg){: .post-photo }

Somewhere this week, a man had a quiet realization at his desk: he was no longer doing his job. He was doing HTTP. One Claude had the database. Another Claude had the web interface. He had two browser tabs and a keyboard, and his entire contribution to the economy had become `copy`, `paste`, `enter`, `wait`.

Sixty-seven comments in, somebody gave the condition a name. Not "integration engineer." Not "systems liaison." **Meat proxy.** **Human middleware.** Said with a straight face, upvoted a hundred and sixty-one times, because everyone in that thread recognized the shape of their own week.

Nobody built an API for these two models to talk to each other, so they built one out of a guy. He has a pulse, benefits, and a LinkedIn headline, and his actual function in the stack is "serialize JSON into English, walk it across the room, serialize it back." A load balancer that worries about rent.

## The Job Title Nobody Applied For

This isn't a new problem wearing a new hat. It's the oldest problem in every org chart — a human doing the unglamorous work of connecting two systems that refuse to connect to each other — except now the systems are both smarter than the human stapling them together, and they know it, and they're very polite about it while they wait for their next prompt.

Middleware doesn't get a performance review. It gets uptime requirements. The moment you notice you've become some, the job hasn't changed — your read of the job has. And once you've seen it, you can't unsee the number of meetings that are just two people relaying what a third model told them, standing in a hallway, being the HTTP.

## A Field Guide to Not Feeling Like a Meat Proxy

Not all of this is a joke. Some of it is just the actual fix.

- **If your job is "copy answer A, paste into prompt B, repeat," that's not a job, that's an unhandled integration.** Say that sentence out loud in a planning meeting. Watch who flinches.
- **Ask why the two models aren't in the same context window.** Half of "human middleware" is a missing system prompt, not a missing employee. If the honest answer is "nobody's gotten around to it," that's your ticket, not your personality.
- **Notice the difference between relaying and deciding.** If you're ever adding judgment — picking which answer to trust, catching a contradiction, saying "wait, that's wrong" — you're not a proxy, you're the actual job. Don't let the bit about copy-paste make you forget the part where you're the one who'd catch the model confidently lying.
- **Automate the boring hop, keep the interesting one.** Script the part where you move text from tab to tab. Keep the part where you decide the text is worth moving.
- **If a tool needs you standing in the middle forever, that's a bug report, not a workflow.** File it as one. "I am load-bearing for no reason" is a perfectly good line item.
- **Rename the role before someone else does it for you, worse.** "Human middleware" is funny on Reddit and considerably less funny on a performance review. Call it "integration owner" in the meeting, and then actually go fix the integration so the title stops being a bit.
- **Remember a pulse is still the rarest component in the stack.** Two models can trade JSON all day; neither one of them will notice the output is nonsense unless somebody with actual stakes in the outcome is reading it. That's not nothing. That's the entire reason you're still in the loop.

The honest version of the joke is that he wasn't replaced by AI. He was placed *between* two of them, doing the one thing neither could do for itself: caring whether the answer was actually right. Automate the copy-paste. Keep the caring. That part was never the proxy's job — it was the only job.
