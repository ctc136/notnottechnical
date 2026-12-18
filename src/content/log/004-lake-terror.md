---
title: "Lake Terror: When the hunter becomes the hunted!"
date: 2026-12-18
entry: 4
summary: "A 3D browser game I built with Claude Code in June: you're the monster hunting 5 villagers, while an even bigger monster hunts you."
tags: [web, ai-tools, fails]
draft: false
scoreboard:
  hours: 4
  shipped: 1
  broken: 3
  whatDoesThatMean: 6
---

One lake, 5 villagers, and 2 monsters with separate agendas.

This is a throwback post to my first 3D game I made 6 months ago with Fable.

**Play it:** [ctc136.github.io/lakewalk](https://ctc136.github.io/lakewalk/)

## What I built

- **Lake Terror:** a third-person chase game that runs in a browser tab, around a low-poly lake in the mountains
- **You're the monster:** tag all 5 villagers before the Hunter catches you
- Tagging your first villager wakes the Hunter, and the screen edges glow red as it closes in
- Sprinting drains a stamina bar; run it empty and you drop to a slow "tired jog"
- Tagged villagers vanish in a cartoon smoke poof
- **Extras nobody asked for:** 64,000 blades of wind-blown grass and fish that jump out of the lake
- Works on a phone too, with a touch joystick and attack and jump buttons

This game was a lot of fun to play and nerve-racking once you tag your first villager and realize there is now a bigger monster out there hunting you while you track down more villagers.

<figure>
  <video autoplay muted loop playsinline preload="metadata" width="1264" height="508" poster="/images/lake-terror-poster.jpg" aria-label="The monster walks by the lake, the Hunter wakes up and chases him, and the screen edges turn red as it catches up">
    <source src="/videos/lake-terror.mp4" type="video/mp4">
  </video>
  <figcaption>A quiet walk by the lake, until the Hunter wakes up.</figcaption>
</figure>

![The Lake Terror start screen over a blurred lake: tag all 5 villagers before the Hunter catches you](/images/lake-terror-start.jpg)

![The monster at the lake shore as the banner reads THE HUNTER HAS AWOKEN](/images/lake-terror-hunter-awakens.jpg)

![The screen edges glowing red as the Hunter closes in](/images/lake-terror-danger.jpg)

![The Caught screen: the Hunter got you, 1 of 5 villagers tagged in 0:04](/images/lake-terror-caught.jpg)

## The tech stack

- **Claude Code:** built it in three phases (the world, then the life in it, then the game), one milestone at a time with a screenshot check after each
- **Three.js:** the 3D engine, in plain JavaScript, with no game engine or physics engine
- **Vite:** the dev server and build tool
- **Mixamo:** free animated characters for the monster, the villagers and the Hunter
- **Playwright:** a robot that opens the game, presses keys, takes screenshots and fails if anything errors
- **A playtest bot:** a script that actually plays the game to check whether it can be won

## What broke

- **The game was mathematically unwinnable:** villagers fled almost as fast as you sprint, so a full stamina bar only closed 5 meters of a 12 meter gap. The playtest bot tagged 0 of 5. Fix: slower villagers, and an ambush window where they don't notice you until you're close.
- **Then the Hunter won every single run:** every time you stopped to get your stamina back, it gained more ground than your sprint had won. Claude's own notes call it "death spiral by design." Fix: the tired jog, so running on empty is slow but doesn't hand the Hunter the game.
- **The monster had no attack move:** so it borrowed a villager's. Mixamo characters share the same bone names, so one character's animation works on another.
- **The Hunter got stuck at the lake:** when the water was between us, it just paced the far shore instead of coming around. Fix (Dec 14): it now circles the lake to get to you, and it wades out deeper so the shallows aren't a safe spot anymore.
- **Villagers kept freezing in a T-pose,** arms straight out. Their 3D models came with two copies of the skeleton, and some body parts were attached to the copy that never moves. Fix (Dec 14): Claude reattached every part to the skeleton that actually animates. Don't be surprised if a villager still sneaks in a T-pose while you play.

## How it's going

This game is still fun to revisit and play from time to time. AI capabilities have advanced far in the past six months, so the graphics here now look fairly basic. I gave a recent model, GPT Astra 6.3, access to a video of the gameplay and had it add more detail to the grass, trees, and water and, well, look for yourself.

<figure>
  <video autoplay muted loop playsinline preload="metadata" width="1280" height="640" poster="/images/lake-terror-side-by-side-poster.jpg" aria-label="Side by side: the original low-poly Lake Terror on the left, and a remake with detailed grass, trees and water on the right">
    <source src="/videos/lake-terror-side-by-side.mp4" type="video/mp4">
  </video>
  <figcaption>Original on the left, the remake on the right.</figcaption>
</figure>

**Play the original:** [ctc136.github.io/lakewalk](https://ctc136.github.io/lakewalk/)

## Tips and resources

- Put every number you might tweak (speeds, distances, stamina) in one settings file, so tuning is a one-line change
- Have Claude build a bot that plays your game, so you find "impossible" before your friends do
- Make it check its own work with screenshots after every step
- Free characters and animations: [Mixamo](https://www.mixamo.com)
- [Three.js examples](https://threejs.org/examples/) to see what's possible
- [Playwright](https://playwright.dev) for the robot that plays and screenshots your game

## Starter prompt

Want to make your own? Paste this into Claude Code in an empty folder.

```text
I want to build a small 3D game that runs in a web browser, and I'm not a developer. Help me plan it first, then build it in small steps.

My game idea: [describe it in a sentence or two, like "you're a monster who has to tag 5 villagers before a Hunter catches you"].

Suggested stack: Three.js and Vite, plain JavaScript, free characters from Mixamo. If something simpler would work, say so and tell me why.

How I want to work:
1. Ask me questions one at a time about the game, then write a short plan in phases for me to approve.
2. Start with a plain gray world and a moving cube, and add art later.
3. After each step, take a screenshot to check it worked, and tell me what I should try.
4. Explain new terms in plain language the first time you use them.

Watch out for these:
- Put every speed, distance and timer in one settings file so we can tune it easily.
- Build a simple bot that plays the game, and use it to check the game can actually be won.
- Run any test that needs smooth movement in a real browser window, not a hidden one.

Start with your first question.
```
