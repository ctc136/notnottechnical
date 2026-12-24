---
title: "Does your city crush beers, 5Ks or both?"
date: 2026-12-24
entry: 5
summary: "A tiny web app: pick your city, tip its beer bottle off the bar, and watch it fall through real public data into Fit, Fun or Both."
tags: [web, ai-tools, fails]
draft: false
scoreboard:
  hours: 4
  shipped: 1
  broken: 4
  whatDoesThatMean: 3
---

The idea for this one started on a run. Which cities drink the most, which ones run the most, and which ones somehow pull off both? Four days later it was live.

You pick your city, its beer bottle tips off the bar, falls through a Plinko board made of real public data, and lands on a verdict.

The first version said Las Vegas wasn't a fun city. Every check in my PRD had passed. That's when I learned that passing the checks and being right are two different things.

**Play it:** [fit-fun.vercel.app](https://fit-fun.vercel.app)

<figure>
  <video controls playsinline preload="metadata" width="720" height="1280" poster="/images/pittsburgh-fall-poster.jpg" aria-label="The Pittsburgh beer bottle tips off the bar, falls past glowing data pegs and lands on Both">
    <source src="/videos/pittsburgh-fall.mp4" type="video/mp4">
  </video>
  <figcaption>Pittsburgh, all the way down. Sound on.</figcaption>
</figure>

## What I built

- **Fit, Fun or Both:** a one-page web app for funsies and sharing
- **325 US cities,** each with its own beer bottle on a bar
- Pick a city and its bottle slides to the middle, wobbles, tips off the bar and drops through a Plinko board where every peg is a real stat
- Strong stats shove the bottle hard toward their side, weak ones barely nudge it
- **Fun** is 60% nightlife jobs (bars, casinos, casino hotels), 20% breweries and 20% binge drinking
- **Fit** is 60% exercise and 40% walking or biking to work.
- **Four ways to land:** Fit, Fun, Both, or Neither. I'll let you find out what happens to Neither
- The 50 cities people are most likely to look up get signature labels with their city flag
- Sound is on, and it works on a phone even in silent mode
- **The final tally:** 109 Both, 108 Neither, 54 Fun and 54 Fit.

## The tech stack

- **Claude Code:** I wrote a PRD on Dec 17, built it in six steps (data, a plain version, the bar and bottles, the fall, the landings, polish) and launched Dec 21.
- **Python:** one script that downloads the public data and scores every city ahead of time, no API keys
- **Public data:** CDC PLACES for exercise and binge drinking, Census business data for nightlife jobs, Census commute data for walking and biking, and Open Brewery DB for breweries
- **React and Vite:** the page itself
- **three.js:** real 3D glass bottles, lit by a free 360 degree photo of a bar from Poly Haven
- **Vercel:** hosting

## What broke

- **Las Vegas came out Neither.** I don't know about you but I would definitely categorize Las Vegas as a Fun city. Every automated check passed but breweries were half the Fun score, and Vegas sits near the bottom for breweries. Even a perfect bar score couldn't get it over the line. My guess was right: the Strip's clubs are inside casino hotels, which don't count as bars. Fix: Fun became mostly nightlife jobs, with breweries and binge drinking at 20% each.
- **Then the suburbs took over.** The Vegas fix put Arvada and Lakewood, Colorado at #1 and #2 for Fun, ahead of Denver at #12, because a 15 mile circle around each suburb scooped up downtown Denver. And the Strip isn't technically in Las Vegas. It's in an unincorporated place called Paradise. Fix: every bar and every resident counts once, for the nearest city, and unincorporated suburbs fold into the big city next door. Denver ended up #1 and the Strip went back to Vegas.
- **None of the bottles looked like beer.** The first one was drawn from Claude Code memory, with a skinny neck and wine bottle shoulders. I sent a photo of a 12 oz longneck and said "none of these look like real bottles of beer." Fix: Claude traced the photo row by row and rebuilt it in real 3D glass.
- **My private preview was public for about 20 seconds.** I asked for a private link to test on my phone. Vercel makes a new project's first deploy public no matter what you ask for. Claude caught it by loading the address as a stranger would and took it down. Fix: the first deploy is now an empty page.

## The phone test

- **The share button worked, and I still wouldn't have shared it.** The message said "Tulsa, OK is Fun." next to a tiny bottle. I told Claude Code that the message doesn't really inspire me to share it. Tests can tell you a share works. Only a person can tell you it's worth sending. The new share picture leads with the verdict and more engaging copy.
- **No sound with my phone on silent.** Instagram doesn't make me flip a switch, so neither should this. It took two tries to fix.
- **Nobody knew what to do.** The plan said no headline to align with my vision of a clean page. Days before launch I realized that if someone just forwards the link, nobody will know what's supposed to happen. Sometimes it takes fresh eyes to catch a glaring mistake. It got a headline.

## Tips and resources

- Check results against your gut and against published lists, not just the spec's own pass or fail checks. "Vegas isn't a fun city?" was the best test I ran
- When a result looks wrong, work out the best score it could possibly get. If that still falls short, the weights are the problem, not the data
- Give the AI a reference photo for anything that has to look real
- Test on your own phone, and look at the page as a stranger would
- Data: [CDC PLACES](https://www.cdc.gov/places/) and [Open Brewery DB](https://www.openbrewerydb.org)
- 3D: [three.js](https://threejs.org) and free bar photos and textures from [Poly Haven](https://polyhaven.com)

## Starter prompt

Want to rate your own cities? Paste this into Claude Code in an empty folder.

```text
I want to build a small, fun one-page web app that uses free public data to rate US cities, and I'm not a developer. Help me plan it first, then build it in small steps.

My idea: [describe it in a sentence, like "pick your city and find out if it's fit, fun or both"].

Suggested stack: a Python script that downloads public data and scores every city ahead of time, and a static React and Vite page that reads the results. No live data calls from the page. If something simpler would work, say so and tell me why.

How I want to work:
1. Ask me questions one at a time, then write a short PRD in steps for me to approve. Include what the page should look like, not just what it does.
2. Build one step at a time, and tell me what you tested and what I should check on my own phone.
3. Keep a MISSTEPS.md file of everything that breaks and how we fixed it.
4. Explain new terms in plain language the first time you use them.

Watch out for these:
- Before calling the data done, show me the results for 10 cities I know, and check them against my gut and against published rankings. If a city looks wrong, work out the best score it could possibly get.
- Use free bulk download files where you can, so we don't need API keys.
- Don't trust a city's official center point. Work out where people actually live.
- Ask me for a reference photo of anything that has to look real.
- Open one pull request at a time, always into main, and check main has the code after I merge.
- After every change, look at the page as a first-time visitor would, and on a real phone.
- If we host on Vercel, the first deploy is public, so make it an empty page.

Start with your first question.
```

## What I learned

- Passing every check isn't the same as being right. My gut caught the biggest bug, not a test
- I was happy to see my own city, Pittsburgh, rightfully land on both: Fun and Fit!
- Next up: Sharing this app for feedback with friends and strangers on the internet
