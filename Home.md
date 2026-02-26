# About

This project is not meant to be a finished product with every possible feature. The goal was to design something clean, predictable, and logically consistent. Every decision during development was intentional. Nothing was added just to follow trends or make it look more complex than it needs to be.

The system is designed to be deterministic, understandable, and logically consistent rather than visually impressive or trend-aligned.

## Idea behind project

This project is based on a idea of social network that encourages people to do useful things.

All “activities” refer to productive actions such as training, studying, working, building skills, practicing instruments, learning languages, or any effort that improves a person. The goal is not entertainment. The goal is growth.

The production vision of the app is a structured social platform where productivity is visible, measurable, and shareable.

## Concept Overview

The application would have a navigation structure similar to modern social apps, but content behind it will be focused entirely on discipline and self-improvement.

Planned main sections:

* Activities – log completed activities

* Feed – share meaningful posts related to effort

* Leaderboard – compare progress with friends

* Search – find users

* My Profile – personal overview

For the demo version, only the core logic behind Activities and Leaderboard is implemented.

## Activities

The Activities page is conceptually similar to a calendar interface.

A user selects a time and logs a completed activity. The system evaluates that activity based on type, duration, and intensity, and assigns XP accordingly.

Users can review their past activities and see how their effort accumulates over time.

## Leaderboard

Leaderboard ranks users based on XP.

Ranking can be calculated for:

* Daily 
* Weekly
* Monthly
* All-time

Users are sorted by XP and assigned rank. Tie logic is handled deterministically. This introduces a competitive layer without artificial scoring.

## Feed (Planned)

The feed would allow users to post only meaningful content related to productive activities.

Examples:

* Workout progress photo 👍
* Study session summary 👍
* Skill milestone 👍
* Party photo ❌

The intention is to create an environment where effort is normalized and visible.

For the demo version, feed functionality is not implemented.

## Search & Profile (Planned)

Search would allow finding users by username.

Profile would display:

* User statistics
* XP totals
* Activity history
* Achievements (future feature)

> [!NOTE]  
> Currently not implemented.

## Why Would Users Use This App?

The purpose of the app is not distraction. It is structured motivation.

### 1. Competitiveness

Some people want to be the best.
Some don’t want to be the worst.
Some just want to stay above average.

Seeing how others progress creates pressure. That pressure can be toxic in some contexts, but when directed toward productive action, it can push people forward.

Users can compare themselves to others and adjust effort accordingly.

### 2. Motivation

Seeing someone consistently study or train creates a natural reaction:
“I should start too.”

Real example: seeing visible progress in someone who started training recently can trigger action. Motivation is not permanent, but sometimes it only needs to last long enough to start again.

The system makes effort visible. Visibility creates influence.

### 3. Discipline

Logging daily activities increases awareness.

Users can track:
* Daily effort
* Weekly consistency
* Routine adherence

Yes, this can be done in a planner. But a planner is isolated. This system connects discipline with visibility, structure, and measurable progression.

If someone is close to quitting and sees a disciplined friend continuing, that can be enough to stay consistent.

If someone falls off, friends can notice and encourage them.

## Future Additions for Consistency

One important feature to introduce is streak tracking, similar to Duolingo.

Users could see a visible streak counter that tracks consecutive productive days.
Breaking the streak would reset it.

This adds long-term consistency pressure in a simple but effective way.

## Current Demo Scope

For the demo application, the focus is backend logic.

Implemented:

1. Clojure domain functions
2. Activity evaluation
3. XP calculation
4. Leaderboard logic
5. Input validation
6. Basic tests
7. Initial HTMX + Hiccup frontend exploration

The frontend is being built with HTMX and Hiccup because it integrates naturally with Clojure. Everything runs in the REPL. There is no NPM, no heavy frontend tooling, and no unnecessary complexity.

The demo proves that the core idea works on a structural level.

## Closing

This project is an exploration of how a social system can promote discipline instead of distraction.

If you find the idea interesting or see potential in developing it further, feel free to reach out.
