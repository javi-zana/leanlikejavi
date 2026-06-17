# Lean

An AI personal fitness trainer that encodes one coach's philosophy.

This repository is the **prototype**. Right now it's a file-based "fitness second brain":
the owner logs workouts, calories, and food photos by talking to Claude Code, and Claude
acts as the coach — tracking progress and giving data-grounded recommendations.

The **long-term goal** is a web app where clients can:
- Track calories (incl. logging food by photo)
- Log workouts
- See their progress over time
- Chat with an AI assistant kept contextually up to date on their goals, weight,
  workouts, and diet — giving recommendations and programs based on that.

## How to use it today

Open this folder in Claude Code and just talk:
- "Logging breakfast: 3 eggs, 80g oats, a banana" → it computes and records macros.
- Send a food photo → it estimates calories + macros and logs it.
- "Did push day: bench 3×8 @ 80kg, ..." → it records sets and notes progression.
- "Weighed in at 82.3 kg" → it appends to the bodyweight log and reports the trend.
- "How's my week looking?" → it reviews your data and tells you.

Claude reads [CLAUDE.md](CLAUDE.md) for its role and conventions each session.

## Layout

```
profile/      Athlete profile, current stats, and coaching philosophy
logs/
  nutrition/  One markdown file per day of food + macros
  workouts/   One markdown file per day of training
  bodyweight.csv   Running bodyweight log (kg + lbs)
photos/food/  Food photos referenced by the nutrition logs
programs/     Training programs designed for the athlete
reports/      Weekly/monthly progress reviews
```

## Roadmap to the app

1. **Prototype (now):** file-based logging + coaching via Claude Code. Validate the
   philosophy and the data model on a real user (the coach himself).
2. **Structured data:** firm up schemas (nutrition entries, workout sets, weight, goals)
   so the markdown logs map cleanly onto database tables.
3. **App:** web dashboard (auth, multi-client), calorie/workout tracking UI, progress
   charts, and a contextual AI assistant powered by the same philosophy and data model.
