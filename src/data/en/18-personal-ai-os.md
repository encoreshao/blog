---
title: "Building a Personal AI Operating System"
date: 2026-11-20
tags: [AI, Agents, DevEx, Product]
excerpt: "I wanted to spend my attention only on work that needs my judgment. It took three tools to get close, and the third one needed something under it that looked a lot like an operating system."
draft: false
---

Our team runs on GitLab issues. Before I write any code there's a thread to read, a question to answer, a plan to agree on. By the time I've caught up on one, two more have moved.

Most of that reading doesn't need me. Someone has to work out what the issue is about, find where the problem lives and draft a first answer. Then there's a small part at the end where a person has to decide. I wanted my day to be mostly that last part.

That's the whole goal. I've been chasing it for two years, through three tools, and only recently did it start to feel like one system.

![Three tools compared: the GitLab extension analyzes issues but needs me to open the issue and click, encore-skills goes from root cause to merge request but needs me to ask, and LoopX works the queue on schedule and needs me to review the result](/images/18-personal-ai-os/timeline-en.png)

## The assistant that waited for me

The first tool was a Chrome extension. It read an issue with all its comments and told me what was going on, who was on what, which questions were still open and what to do next. On a long thread that saved me a lot of scrolling. It's part of [RanBOT](https://ranbot.online), my multi-agent platform.

![The settings page of the GitLab extension: fields for the GitLab URL, access token and OpenAI key, a GPT-4o model picker, and a row of theme colors over a blue background with confetti](/images/18-personal-ai-os/summarizer-settings.png)

As you can see, I also gave it thirteen theme colors and some confetti. Priorities.

It was useful, and it had a hole I didn't notice for a long time. I had to open the issue first. By then I'd already found it, judged it worth my time and switched context. The tool was helping with the part after the expensive part.

Then came [encore-skills](https://github.com/encoreshao/encore-skills), where I wrote down how I actually work an issue, so an agent could follow the same steps from root cause to merge request. That was a much bigger jump. But I was still the one starting it, every time, one issue after another. I'd gone from doing the work to dispatching it, and dispatching is also a job.

## Taking myself out of the first step

So [LoopX](https://github.com/encoreshao/loop-x) starts on its own. Every weekday morning it goes through the issues assigned to me, fixes what it can, asks when something is unclear, and leaves the result for me to look at. I've [written about how it works](/en/16-loop-x-engineering/), so I'll skip that here.

What I didn't expect was how much I'd been doing without noticing. When I start an agent by hand, I know which project this is and what we tried last time. I'd also stop it if it did something stupid. Nobody designs for that, because the person is just there.

Take the person away and you have to build those things. Something has to decide what runs and when. Something has to remember. Something has to say no. That list is roughly what an operating system does for programs, which is the only reason I'm comfortable with such a big name for a thing that lives on my Mac.

The model isn't on that list. I rent the model, and I can switch it in a dropdown. The parts around it are mine, and they're where nearly all the work went.

## Memory I can trust

An agent that wakes up on its own knows only what's written down. So I need it to remember how each project works and what we learned from the last fix.

My first idea was the obvious one: let the agent keep its own notes. I've refactored that more than once since. Writing notes is easy for an agent. The trouble is that it believes them. If it draws a wrong conclusion today and saves it, tomorrow's run starts from there, with full confidence, and nobody is in the room to say "wait, that's not right."

Now every project has a profile the agents read before they start. They can suggest changes to it, and I approve them. If I wrote a section myself, they can't overwrite it. It's slower than letting them write freely, and I'm fine with that. I review code before it goes into a repo. Memory changes how the next piece of code gets written, so it gets a review too.

## Deciding what it can never do

I think about this one the most, and email is the clearest example.

Anyone who has my address can put text in front of my agent. Some of that text could be instructions. Simon Willison has a [good test](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) for this: be careful when an agent can see private data, reads content from strangers, and has a way to send things out. An inbox gives you the first two before you've written any code.

So I took away the third. With Claude, the model that reads my mail has no tools. It can say "this is urgent" and draft a reply, and that's the end of its reach. Sending is my click. A clever email can fool the model, and the model still can't do anything about it.

I can't be that strict with code, because fixing a bug needs a real shell. There I rely on narrower limits: only the projects I list, a separate copy of the repo for each fix, and no merging. It's a weaker guarantee and I'd rather say so. The merge button stays with me for exactly that reason.

## If you want to build one

Don't start with the system. I didn't, and I think that's the one thing I got right by accident.

Start with a job you do every day and are a bit tired of. Do it together with an agent until you can explain the steps without thinking. Write those steps down. Only then let it run without you, and before you do, decide what it needs to remember and what it must never touch. Those two answers are most of the design.

Other people have gone further with this. Daniel Miessler's [setup](https://danielmiessler.com/blog/personal-ai-infrastructure) covers far more of his life than mine does. I don't want that much, at least not yet. I want to open my laptop in the morning, see what's been done, and spend my time on the few things that need an actual opinion.

Some mornings it works like that. Other mornings the agent has asked me a question I can't answer either, and I go and read the thread.
