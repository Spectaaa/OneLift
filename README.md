<div align="center">

# OneLift

**A training app, built and refined every day for almost a year.**
Strength training · progression · nutrition · friends. Installable on iPhone and Android. App Store release planned.

![Status](https://img.shields.io/badge/status-in%20active%20development-2ea44f)
![Versions](https://img.shields.io/badge/versions%20shipped-273-blue)
![Tests](https://img.shields.io/badge/automated%20tests-150%2B%20files-brightgreen)
![Languages](https://img.shields.io/badge/languages-FR%20%C2%B7%20EN%20%C2%B7%20ES-orange)

</div>

<p align="center">
  <img src="images/onelift-1.png" width="31%" alt="Progression: bodyweight, total volume, best lift">
  <img src="images/onelift-2.png" width="31%" alt="Ranking: strength map by movement pattern">
  <img src="images/onelift-3.png" width="31%" alt="End of session: records of the day">
</p>
<p align="center">
  <img src="images/onelift-4.png" width="31%" alt="Training: intensity gauge and muscles worked">
  <img src="images/onelift-5.png" width="31%" alt="History: sessions, volume and records">
  <img src="images/onelift-6.png" width="31%" alt="Goals: level, weekly quests and XP">
</p>
<p align="center">
  <img src="images/onelift-7.png" width="31%" alt="Health: rest-day advice from fatigue signals">
  <img src="images/onelift-8.png" width="31%" alt="Nutrition: daily targets and hydration">
  <img src="images/onelift-9.png" width="31%" alt="Programs">
</p>

<p align="center"><img src="images/stats.svg" width="100%" alt="273 versions shipped, 260+ documented decisions, 150+ test files, 85k lines, 248 exercises, 3 languages"></p>

## The story

For almost a year, I have worked on OneLift **every day**: using it, finding what is slow, wrong or missing,
and adding the features that make it different from every other training app.
Six major versions later, it is the app I actually rely on.

I decide what the app should do and how it should feel, I test every change on the real app,
I track down the bugs, and I review every decision.

## Progress

<p align="center"><img src="images/versions.svg" width="100%" alt="Versions shipped: 5 in August, 190 in September, 211 in October, 266 in November, 273 in December"></p>

## What it does

- **Live workout session**: sets, reps and loads in a few taps, rest timers that survive the phone locking, unilateral exercises, typo-proof input.
- **Workout builder** and a catalogue of 248 exercises with anatomy silhouettes showing the muscles worked.
- **Progression and ranking engine**: how strong you are on each lift compared with your bodyweight.
- **Coaching engine**: advice built from your own history, designed so it can never give generic tips.
- **Intensity gauge**, levels, weekly quests and XP, calendar and goals.
- **Health**: rest-day advice built from fatigue signals in your own data.
- **Nutrition**, including an **estimate of a meal from a photo**.
- **Friends**: shared sessions, workout sharing, gyms and their equipment.
- **Cloud sync** across devices; installable as an app (PWA).

## How I work on it

```
     use the app    →  notice what's wrong  →  describe the fix precisely  →  implement
        ↑                                                                         ↓
  ship it      ←      build green + full test run      ←      I test it on the real app
```

Rules I hold the project to: never rewrite what works, never lose a user's history, one step at a time,
and **only announce what has really been observed** (no feature counts as done until it is verified on the real app).

## Tech

Vanilla JavaScript (ES modules, no framework) · Vite · PWA · Supabase (auth and sync) · Netlify · automated tests and in-browser checks · built with Claude Code.

---

<sub>Source code is private (App Store release planned). Demo available on request. © 2026 Specta, all rights reserved.</sub>
