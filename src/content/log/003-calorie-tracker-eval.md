---
title: "I gave my calorie tracker a pop quiz"
date: 2026-12-12
entry: 3
summary: "My first AI eval: 12 meals, two Claude models, three tries each."
tags: [ai-tools]
draft: false
scoreboard:
  hours: 0
  shipped: 1
  broken: 3
  whatDoesThatMean: 4
---

In my last entry, I promised to find out how accurate my calorie tracker really is, and whether a cheaper AI model could do the job. So I figured out how to run my first eval and set up the battle. In one corner of the ring we had my tried and true Sonnet and in the other corner we had the small but mighty Haiku.

Short version: the cheap model almost tied on accuracy, and the first mistake it caught was mine.

## Wait, what's an eval?

An eval is like a pop quiz with an answer key. I picked 12 meals where I knew the real calories, from a banana and a Big Mac to a Chipotle burrito, a pair of Home Alone socks (zero, hopefully) and two real photos, and gave each one an acceptable range. Land inside the range and it passes. Land outside and it fails, even if it's only off by a few calories.

## Why take the quiz three times?

Ask an AI the same question twice and you can get two different answers, so every meal ran 3 times on each model. A model that's right on average but jumps around can't be trusted on any single meal.

## The scoreboard

I tested Claude Sonnet 5 (what the app uses now) against Claude Haiku 5.5 (the cheap one).

| | Sonnet 5 | Haiku 5.5 |
| --- | --- | --- |
| Passed | 33 of 36 | 32 of 36 |
| Typical miss | 2.9% | 3.0% |
| Lean (+ guesses high, - low) | +3.2% | +0.7% |
| Repeat answers agree within | about 1% | about 7.5% |
| Speed per estimate | 2.7 seconds | 1.9 seconds |
| Cost per 1,000 meals | $6.38 | $0.34 |

On accuracy it's basically a tie. One answer separates them, and 12 meals is too small a quiz to crown a winner.

Haiku is about 19 times cheaper: at 10 meals a day, a year costs about $23 on Sonnet and about $1.25 on Haiku. Significant in comparison but the actual annual difference is a day of parking in downtown Pittsburgh.

The other thing to watch is lean: does a model guess high or low on average? For a trend tracker a steady lean is mostly fine, but a model that bounces around turns the chart into noise.

## What broke

- **My answer key, twice.** My "true" number for a photo of chicken came from Google: 335 calories, for chicken with the skin on. The problem was my chicken was skinless, which meant the true calorie count was about 231. And a Big Mac is 580, not the 590 I wrote down. Oops!
- **Portions from photos.** Every miss came from two meals, the chicken photo and the Chipotle burrito. Both models knew what the food was but misjudged how much. Sonnet said 280 for the chicken all three times.
- **The RX bar.** The label says 200 calories. Both models said 210, all six times. It squeaked inside my range of 170 to 230, so the scoreboard calls it a pass, but both models got a number printed on the wrapper wrong in the same way. A range can hide a miss.

## So was it my photography?

Remember the Home Alone burger the app called a regular cheeseburger? That photo wasn't in this quiz, but the results point the same way: the AI names the food well and judges portions less well. When I added a note saying it was a Double Quarter Pounder, both models fixed the estimate every time. So: partly my photography, partly that portions are just hard.

## What I learned

I'm keeping the app on Sonnet. Haiku nearly tied and was faster, but I'd rather the same meal get the same number every time.

## Try it yourself

Want to quiz your own AI app? Paste this into Claude Code in your project folder, then paste your test cases right after it.

```text
I want to add an eval to this repo that measures how accurate the AI estimates are, and compares models. I'm not a developer, so explain new terms the first time you use them.

Work on a new branch and stop before merging.

1. Read the code that calls the AI first and reuse it as is, so the eval tests exactly what the app does. Don't change how the app works. If you need a small change, ask me first.

2. Create an eval/ folder with:
   - cases.csv, one row per test case, with the input and an expected low and high
   - run_evals.py that runs every case 3 times for each model I name
   - results/ where each run writes a CSV I can open in Excel

3. For every run, record: case, model, run number, the answer, pass or fail, percent error against the middle of the range, seconds taken, and tokens used.

4. Pass if the answer lands between the expected low and high.

5. At the end, print a summary per model: pass rate, typical percent error, average lean over or under, how much the 3 runs disagree, average seconds, and cost per 1,000 runs. Look up current prices rather than guessing.

6. Load my API key the same way the app does. Never print it.

7. Start with a dry run: 2 cases, 1 run, 1 model. Show me the output and the cost before running everything.

Here are my test cases:
```
