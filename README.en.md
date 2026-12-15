[한국어](README.md) | **English**

# Hi, I'm Junkyeong Kim 👋

I'm a university student learning how to build services through team projects.
In the fall 2026 semester, I worked on the backend of two team projects.

## Area of interest: building services with AI

I'm still exploring which specific role fits me, but I'm interested in building services that use AI to make everyday tasks easier for people.

| Experience | How it connects |
|---|---|
| Chaekdami | Built the reward part of a working service's server and collaborated with a team |
| Pocket Arcade | Built one of the games and the backend for scores and rankings |
| Both projects | Set the rules, built with AI, then read and checked the code |

## Projects

### 📚 [Chaekdami](https://github.com/soo123123/chaekdami)

A mobile app that helps people read regularly through streaks and rewards · Capstone design team project · Sep 2026 – Dec 2026

**My part: backend — rewards, shop, quests, D-day, weekly rankings (10 APIs)**

| Problem | Solution |
|---|---|
| Overlapping or repeated requests could give the same reward twice | Lock the reward account, check the reward history, and use a DB UNIQUE constraint so each reward is given only once |
| If the app's reward request failed, the user never got the reward for that reading session | The server gives the missed reward the next time the user opens their rewards or D-day |
| If the photo verification lookup failed, the basic reward was canceled too | Moved the photo verification lookup outside the transaction |

`Java 21` `Spring Boot` `Spring Data JPA` `PostgreSQL` `JUnit`

[Reward code](https://github.com/soo123123/chaekdami/tree/main/backend/src/main/java/com/chaekdami/reward) · [D-day code](https://github.com/soo123123/chaekdami/tree/main/backend/src/main/java/com/chaekdami/dday) · [My commits](https://github.com/soo123123/chaekdami/commits/main?author=junkyeong-kim)

### 🎮 Pocket Arcade

A mobile app with four mini games · Mobile programming team project · Nov 2026 – Dec 2026 · Private repository

**My part: a vertical shooting game and the Firebase backend**

- Shooting game: movement and auto-fire, enemies that get stronger over time, items, bombs, and shields
- Backend: saving game scores and rankings with Firebase

`Unity` `C#` `Flutter` `Firebase`

## How I develop with AI

I rely on Claude Code for much of the coding. Deciding what to build and checking the result are my job.

1. **Decide first:** I write down the rules and edge cases of a feature.
2. **Build with AI:** I create the code and tests based on those decisions.
3. **Read and check:** I read the code to understand how it works, and I ask about and fix anything that looks wrong.
4. **Share with the team:** I share my work through pull requests and keep the documents in line with the code.

You can see how our team worked in Chaekdami's [work plans](https://github.com/soo123123/chaekdami/tree/main/docs/specs) and [rules for working with AI](https://github.com/soo123123/chaekdami/blob/main/AGENTS.md) (both in Korean).

## Technologies I've used

| Area | Technologies |
|---|---|
| Server | Java, Spring Boot, Spring Data JPA |
| Data | PostgreSQL, Cloud Firestore |
| App and game | Flutter, Unity (C#) |
| Collaboration | Git, GitHub Pull Requests, Notion |
| AI tool | Claude Code |
