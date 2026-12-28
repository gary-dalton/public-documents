---
title: "Question: The Inverted Learning Curve"
linkTitle: "Question: The Inverted Learning Curve"
author: "Gary Dalton"
description: "AI has raised the floor and the ceiling of skill and inverted the learning curve: the hardest climb is now at the start, the reverse of how learning has always worked. How does anyone get from the general populace to expert in the age of AI?"
resources:
- src: ""
  title: ""
  params:
    byline: ""
slug: "question-inverted-learning-curve"
image: ""
keywords: "AI, learning curve, inverted learning curve, power law of practice, expertise, deskilling, education, Dreyfus model, novice to expert, ironies of automation, power law, intuition"
date: 2026-12-18
aliases: ""
expiryDate: ""
layout: ""
include_toc: true
show_comments: false
draft: true
tags: ["questions", "ai", "education"]
categories: ["thoughts"]
---

{{% pageinfo %}}
This is an open question. I have not answered it, and I am not trying to here. It is written down because it is too important to forget, and I intend to return to it.
{{% /pageinfo %}}

## The question

> AI has raised the floor and the ceiling of skill, and it has inverted the learning curve between them. The hardest climb used to come near mastery; now it comes at the very start. How do we — educators, and the people who build systems that incorporate AI — make sure people can still get from the general populace to novice, to experienced, to skilled, to expert?

If we cannot, we will run short of experts quite quickly. That shortage will hurt people, and it will hurt AI as well, because AI depends on experts to direct it, check it, and recognize when it is wrong.

## Where it came from

The question came out of a conversation with an attending physician who supervises medical students, and an enterprise architect at a large corporation.

The doctor's observation was that many medical students do not seem to be learning the basic diagnostic methods, because they rely on the apparent certainty of AI diagnostics. Yet a person with real diagnostic skill can draw important information out of a patient — knowing what to ask, noticing what does not fit — that the student relying on the machine never gets.

I noted that software engineering looks much the same. Highly skilled engineers can dramatically improve their productivity with AI agents, but it leaves a huge hole for the entry level, because the agents dramatically outperform a novice coder.

The way I put it to my wife on a walk the next day: we have greatly increased the learning curve to become a novice practitioner, while letting experts greatly improve their productivity. At the same time we have raised the capability of the general populace on basic skills. The floor went up, the ceiling went up, and the learning curve between them became steeper — at its start, a precipice.

## Why I think it matters

**The curve has been inverted.** Learning has always been easiest at the bottom and hardest near the top. Skill research calls this the power law of practice: people improve quickly at first, and each further gain costs more. The lower paths were gentle: a beginner could do useful, simple work, be paid for it, and learn from it. The steepest climbing came near mastery. AI reverses this. The hardest climb is now at the earliest stages, where a beginner must somehow become better than the machine before their work is worth anything. Once someone has made some progress, it gets easier — they can recognize the extremes, catch the AI when it is wrong, and use it to go further. The hardest part of the climb has moved to the place where people are least equipped to make it. This is an important distinction, and the opposite of how humans have learned.

**The learner carries out a plan they did not make.** The medical student trusts the AI's judgement but is still the one who has to carry out the plan. The junior engineer is in a worse spot, since the AI can often carry out the task as well. These are closely related problems. In both, the learner never owns the decision, and owning the decision is where much of the learning happens.

**Verification differs by field.** Software can be tested and verified. A failing test is fast, clear feedback. Medicine is harder: outcomes are slow, noisy, and judging them relies on the very expertise in question. So the damage may come faster in fields like medicine, where intuition was already harder to build.

**You cannot recognize the extreme if you never learned the ordinary.** AI tends to give the most probable answer — the middle of the curve. The expert's value is mostly in the tails: recognizing that *this* patient or *this* system does not fit. But a sense of normal comes from seeing hundreds of routine cases, and the routine cases are exactly what AI now handles. Novices need to learn the normal curve so they know when they are looking at an extreme event. They also need to learn that many domains are not normal at all but follow a power law, where extreme events are not rare and the tails dominate. Learning which kind of world you are in is itself a skill, and it is learned the same way. Once that footing is in place, recognizing the extremes becomes easier, and AI becomes a help rather than a crutch. Getting the footing is the problem.

**Every stage breaks differently.** The Dreyfus model of skill acquisition describes five stages, and AI seems to interfere with each in its own way — most heavily at the bottom:

| Stage | What it relies on | What AI may take away |
|---|---|---|
| *(General populace)* | Everyday skill, now AI-boosted | Raises the bar a novice must clear to be worth anything |
| Novice | Rules, free of context | The answers arrive without the rules being learned |
| Advanced beginner | Recognizing situations the rules don't cover | The routine cases that teach how situations vary |
| Competent | Choosing a plan and owning the outcome | Ownership — the learner carries out the AI's plan |
| Proficient | Seeing the whole situation intuitively | Less — the learner can now recognize when the AI is wrong |
| Expert | Intuitive grasp, acting without rules | Little at first — AI multiplies the expert's productivity — but skill may erode over time |

Unless the same solution works at every stage, each stage needs its own answer — and the earliest stages need it most.

**Intuition and depth.** What the expert has is an intuitive understanding of the subject combined with a thoughtful depth of knowledge. The intuitive part comes from practising skills. The depth may come partly from memorization and study. This splits much as Kahneman's *Thinking, Fast and Slow* describes: fast intuition and slow deliberation. AI can now supply a convincing imitation of both, which is exactly why the learner is tempted to skip building either.

## A complication

The inversion may hold for getting a footing, yet the footing itself may wear away. The colonoscopy study below is about *experienced* doctors, who got worse at spotting polyps after relying on AI. Bainbridge made the same argument forty years ago: automation erodes the skill of the experts it serves. So experts may get an easier path forward and, at the same time, a quieter risk. Does the expert who leans on AI stay an expert? I am leaving that open too.

## What I am not asking

I am not asking whether AI should be used in medicine, software, or education. It will be. Nor is this specific to doctors and coders — they are the examples in front of me. The claim is general.

## Reading for when I return

- Lisanne Bainbridge, "Ironies of Automation," *Automatica* 19(6), 1983. Automation takes over the routine work that built the operator's skill, then leaves the operator only the rare, hard cases that require that skill. Still widely cited, and recently applied directly to AI.
- Auste Simkute et al., "Ironies of Generative AI: Understanding and Mitigating Productivity Loss in Human-AI Interaction," 2024. Bainbridge's argument brought forward to generative AI.
- Stuart E. Dreyfus and Hubert L. Dreyfus, "A Five-Stage Model of the Mental Activities Involved in Directed Skill Acquisition," 1980; and *Mind over Machine*, 1986. The five stages above. An irony: the Dreyfus brothers built the model partly as an argument that expertise is not rule-following and so could not be done by the AI of their day. Today's AI does the pattern-matching — and in doing so cuts off the human path to it.
- Patricia Benner, *From Novice to Expert: Excellence and Power in Clinical Nursing Practice*, 1984. The Dreyfus model applied to clinical training.
- Daniel Kahneman and Gary Klein, "Conditions for Intuitive Expertise: A Failure to Disagree," *American Psychologist* 64(6), 2009. Intuition is trustworthy only in environments that are regular enough and give fast, clear feedback.
- Allen Newell and Paul S. Rosenbloom, "Mechanisms of Skill Acquisition and the Law of Practice," 1981. The power law of practice: fast early gains, slowing with experience — the shape of learning that AI has inverted.
- Daniel Kahneman, *Thinking, Fast and Slow*, 2011.
- Nassim Nicholas Taleb, *The Black Swan*, 2007. Normal versus power-law worlds, and why the tails matter.
- Krzysztof Budzyń et al., "Endoscopist deskilling risk after exposure to artificial intelligence in colonoscopy," *The Lancet Gastroenterology & Hepatology*, 2025. Endoscopists who had been using AI assistance detected fewer adenomas once it was removed.
