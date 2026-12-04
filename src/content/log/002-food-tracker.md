---
title: "Calorie free socks and other adventures with my new calorie tracking app"
date: 2026-12-04
entry: 2
summary: "A personal calorie tracker that estimates meal calories from photos and nudges me if I go 6 hours without logging so I never forget to make an entry."
tags: [web, ai-tools]
draft: false
scoreboard:
  hours: 4
  shipped: 1
  broken: 2
  whatDoesThatMean: 3
---

First true test was the new McDonald's Home Alone Meal. The app counted the fries and thankfully ignored the free Kevin McCallister socks that came with the meal, but it undercounted the burger. It saw a regular cheeseburger (490 calories) when it was really a Double Quarter Pounder with Cheese (740 calories).  Admittedly my photography could have been better though! 

![A McDonald's burger and fries on a table next to red Home Alone socks with Kevin McCallister on them, a plaid gift box and a Little Nero's Pizza McShaker bag](/images/food-tracker-home-alone-meal.jpg)
*The Home Alone Meal, socks included.*

<figure>
  <img class="phone-shot" src="/images/food-tracker-estimate.jpg" width="890" height="1600" alt="The app's Estimate screen for the meal photo: 830 kcal, AI estimate with medium confidence, a cheeseburger at 490 and medium fries at 340, with Confirm and Edit buttons">
  <figcaption>The estimate. Zero calories for the socks.</figcaption>
</figure>

## What I built

- A calorie tracker made to live on the iPhone home screen (a Progressive Web App, not an App Store app)
- Goal from the PRD (product requirements document): logging a meal takes under 10 seconds, because if a calorie tracking app isn't easy to use it isn't used at all.  
- Three ways to log: type or dictate a saved meal name ("standard breakfast"), type free text ("turkey sandwich and an apple"), or take a photo of the plate
- Free text and photos go to Claude, which returns items, calories, macros, a confidence level and its assumptions; nothing is saved until Confirm is tapped
- Saved meals show up as one-tap chips and are also handed to the AI as context, so "standard breakfast plus a banana" reuses the saved numbers
- A Trends tab: today's total against a goal, 7 and 30 day bar charts, weekly averages, logging streak
- Push reminders when nothing has been logged for 6 waking hours, with quiet hours while I sleep and one reminder per gap

<figure class="phone-row">
  <img src="/images/food-tracker-log.jpg" width="780" height="1964" alt="The Log screen: a 'What did you eat?' box with a camera button, one-tap saved meal buttons like Standard breakfast and Turkey sandwich, today's total of 1,350 of 2,000 kcal, and today's three entries">
  <img src="/images/food-tracker-trends.jpg" width="780" height="1688" alt="The Trends screen: a 19-day streak badge, today's total, and a 30-day bar chart of daily calories against a 2,000 kcal goal line, averaging 1,723 a day">
  <img src="/images/food-tracker-meals.jpg" width="780" height="1688" alt="The Meals screen: seven saved meals, each with its calories, nicknames and how many times it was logged">
  <figcaption>Log, Trends and Meals, filled with made-up meals (my real diet stays private).</figcaption>
</figure>

## The tech stack

- **PRD**: the spec written up front; goals, non-goals, data model, API table, nudge rules, and four build phases each with a "done when" test
- **Claude Code**: wrote the code phase by phase; every commit is co-authored by Claude
- **React + Vite + TypeScript**: the phone-sized frontend (designed for a 390px screen)
- **FastAPI (Python)**: the backend API for entries, saved meals, trends, settings, push
- **Supabase**: Postgres database plus email magic-link sign-in; Row Level Security so each row is only readable by its owner
- **Anthropic API (Claude)**: turns text or a photo into a structured calorie estimate; structured outputs keep the JSON in the agreed shape, with one retry and a manual-entry fallback
- **Vercel**: hosts frontend and API as two services on one domain; every PR gets a preview deployment
- **Web Push + service worker + web app manifest**: makes the app installable and lets it receive reminders
- **GitHub Actions**: runs tests on every PR, and a scheduled job that calls the API to decide whether to send a reminder
- **Recharts**: the bar charts on the Trends tab, loaded only when that tab opens
- **PGlite, pytest, vitest**: tests for database rules, API and frontend

## What broke

- **Sign-in code email was not possible on the free plan**: the first plan was a 6-digit code in the email, because iOS opens email links in Safari, which does not share storage with the home-screen app. Supabase's free plan cannot customize email templates without a custom SMTP provider, so the code email could not be sent. Fix: the installed app signs in by copying the emailed link (press and hold, Copy Link) and pasting it into the app; the unused email template was deleted.
- **First manual run of the reminder job returned 503**: right after merging Phase 4, the Nudge workflow failed three tries in a row with an error saying a Supabase secret key wasn't configured. A second manual run six minutes later passed. The cause: three secrets were supposed to go into Vercel and I only entered two.  Oops! Fix: added the missing one and redeployed.
- **The "hourly" reminder job does not run hourly**: the workflow is scheduled for minute 17 of every hour, which should be about 730 runs a month, but GitHub showed significantly less, with gaps of 4 to 8 hours between runs. So the hourly reminder ran late. Fix: unfortunately none, just living with this one as it is just an issue when using GitHub Actions.
- **The spec's reminder rule had a hole**: read literally, "no nudge since the most recent entry" means a day with nothing logged after one ignored reminder never gets another. Fix: each waking day starts a new gap; flagged in the PR as a judgment call.

## How it's going on a real phone

- Push notifications reached my phone AND my Apple Watch, which was super cool
- Very easy to use and quickly captures nutritional value for my meals at home
- Coming up: I'm going to run some evals to really test this out and write them up as a follow-up article

## Tips and resources

- Write the PRD before the code, split it into phases, and give each phase a "done when" you can test on your own phone; then ask for one pull request per phase
- On iPhone, a home-screen app and Safari do not share sign-in storage, so a magic link opened from Mail will not sign in the installed app; plan for that early: [Supabase passwordless email login](https://supabase.com/docs/guides/auth/auth-email-passwordless)
- Check what the free plan allows before designing around it; custom sign-in emails on Supabase need your own SMTP provider: [Supabase custom SMTP](https://supabase.com/docs/guides/auth/auth-smtp)
- Turn on Row Level Security for every table, even in a one-user app, and test that a second user cannot read the first user's rows
- Push notifications on iPhone only work after the app is added to the Home Screen, and the permission prompt has to come from a tap
- Do not count on GitHub Actions cron running on time; scheduled runs can be delayed or dropped

## Starter prompt

Use this prompt to get started on making your own calorie tracker:

```text
I want to build a personal calorie tracker just for me, and I'm not a developer. Help me plan it first, then build it in small steps.

What it should do:
- Live on my phone's home screen as a web app (PWA), no App Store.
- Let me log a meal in under 10 seconds by picking a saved meal, typing what I ate, or taking a photo of my plate.
- Send text and photos to Claude to estimate calories and macros, with a confidence level and its assumptions. Save nothing until I tap Confirm.
- Let me edit an estimate or type the numbers in myself.
- Show today's total against my goal, plus 7 and 30 day charts.
- Remind me if I haven't logged anything in a while, with quiet hours.

Suggested stack: React + Vite + TypeScript, FastAPI, Supabase for the database and sign-in, the Anthropic API for estimates, and Vercel for hosting. If something simpler would work for me, say so and tell me why.

How I want to work:
1. Before writing any code, ask me questions one at a time (my phone, my goal, my budget, which accounts I already have). Then write a short spec in PRD.md with goals, non-goals, the data we store, and 3 or 4 build phases. Give each phase a "done when" I can test on my phone.
2. Stop and let me approve the spec.
3. Build one phase at a time, each on its own branch. After each phase, tell me what you tested and what I still need to check by hand. Wait for my OK before starting the next one.
4. Explain new terms in plain language the first time you use them.

Watch out for these:
- A home-screen app on iPhone doesn't share sign-in with Safari, so plan how an emailed sign-in link will work before building it.
- Check what each free plan allows, and what the Claude API will cost me, before designing around it.
- iPhone push notifications only work once the app is on the home screen, and I have to tap something to allow them.
- Scheduled GitHub Actions can run hours late. Suggest something else if my reminders need to be on time.
- Never put secrets in the code or ask me to paste them in this chat. Give me a checklist of every secret, where it goes, and when I need to redeploy. Set up a secret scanner before the first commit.
- Make sure only I can sign in and only I can read my data, and test it.

Start with your first question.
```

## What I learned

- Acquired some new knowledge about iPhone push notifications and GitHub Actions. 
- Next up- Evals on this app/testing if I can run it on a cheaper AI model
