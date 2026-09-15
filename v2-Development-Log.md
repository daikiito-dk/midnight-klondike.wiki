# Development Log

## Midnight Klondike — v1 → v2

This page records the development process behind Midnight Klondike, from the released Classic version to the planned Daily Deal experience.

The goal is not to document every commit, but to preserve the important product and engineering decisions that shaped the project.

---

## v1 — Classic Klondike

Midnight Klondike was initially created as a small, self-contained browser game.

The goal of v1 was simple:

> Create a quiet, polished Klondike experience that can be opened and played immediately.

The released version focuses on:

* Classic Klondike gameplay
* Draw 1 / Draw 3
* Drag, click, and double-click controls
* Undo
* Hint
* Auto-finish
* Statistics and records
* Sound design
* Japanese / English support
* Desktop and mobile support
* GitHub Pages deployment
* No build step
* No required account
* No tracking

The visual identity was deliberately designed around a late-night card room:

* Petrol / dark teal felt
* Brass accents
* Letterpress-inspired card faces
* Editorial typography
* Quiet, restrained UI
* Synthesized card-room sound effects

The result was intentionally kept small rather than expanded with unnecessary features.

---

# Reviewing v1

After v1 reached a polished state, the next question was:

> What should Midnight Klondike become next?

The conclusion was that simply adding more solitaire features would not necessarily make the game more interesting.

More game modes, more settings, or more UI features could make the project larger, but they would not create a strong reason for players to return.

The opportunity was instead to introduce a recurring shared challenge.

---

# The Daily Deal Concept

The next version was defined around a simple idea:

> **One deal. Every day. Everyone gets the same cards.**

Every day, Midnight Klondike publishes one fixed Klondike deal.

All players receive the same initial board and compete to clear it as quickly as possible.

This changes the experience from:

> "Play another game of solitaire."

into:

> "Can I beat today's deal?"

---

# The Daily Loop

The intended player loop is:

```text
Visit
  ↓
Play Today's Deal
  ↓
Clear
  ↓
Enter Name
  ↓
See Ranking
  ↓
Return Tomorrow
```

The objective of v2 is to make this loop work reliably before adding additional systems.

---

# Why v2 Is a Separate Evolution

Daily Deal is more than a new button or game mode.

The feature requires:

* Deterministic deal generation
* Shared game state
* Server-side timing
* Score storage
* Leaderboards
* Basic result validation
* Protection against obvious score manipulation

Because of this, v2 represents an architectural evolution of the project.

The existing v1 remains the Classic experience, while v2 introduces the first online service components.

---

# v2 Development Principles

## Preserve v1

The existing gameplay and visual identity should not be unnecessarily redesigned.

The goal is to extend Midnight Klondike, not replace it.

## Anonymous First

Players should be able to play without creating an account.

The intended flow is:

```text
Play → Clear → Enter Name → Submit
```

## Same Deal for Everyone

A Daily Deal must be deterministic.

The same Daily Deal ID must always produce the same initial board.

## Server-Side Trust

Client-provided completion times should not be trusted.

The server should be able to validate the session and determine whether the submitted result is legitimate.

## Minimal Data Collection

Only information required to operate the Daily Deal should be collected.

Private keys and seed phrases must never be requested.

## Small, Reviewable Changes

Development should proceed through small Issues and Pull Requests.

Large, unrelated changes should be avoided, especially when using AI-assisted development.

---

# v2.0 Scope

The first v2 release focuses on the core Daily Deal experience.

### Must Have

* Daily Deal
* Fixed daily board
* Same deal for every player
* Daily timer
* Clear detection
* Display-name entry
* Daily leaderboard
* Classic / Daily Deal separation
* Deal ID management
* Basic server-side validation

### Should Have

* Player rank
* Past Daily Deals
* Daily result page
* Basic score validation
* Result sharing

---

# Deliberately Deferred Features

Several ideas were discussed but intentionally excluded from v2.0.

These include:

* Email notifications
* Web Push notifications
* User accounts
* Social login
* Solana rewards
* Meme coin distribution
* Wallet management
* SOL donations
* PR / advertising board
* Complex player profiles
* Full anti-cheat system

These features may be introduced after the Daily Deal core loop has been proven.

The project should not add complexity before the fundamental experience is working.

---

# Future Direction

The planned evolution is:

```text
v1
Classic Klondike
    ↓
v2.0
Daily Deal + Leaderboard
    ↓
v2.x
Sharing + Streaks + Notifications
    ↓
v2.x
Community / PR / Donation
    ↓
v3
Optional Solana-based Rewards
```

The order is intentional.

The game comes first.

The community layer comes second.

The economic layer comes later.

---

# AI-Assisted Development

AI tools are being used as part of the development process for:

* Product ideation
* Requirements definition
* Specification writing
* Architecture planning
* Issue decomposition
* Implementation
* Testing
* Documentation

However, product direction and scope decisions remain explicit project decisions.

For example:

* v1 remains a stable Classic release
* Daily Deal becomes the central v2 feature
* Anonymous play is preferred
* Crypto rewards are deferred
* Existing visual identity should be preserved
* v2 should be developed incrementally

The purpose of documenting these decisions is to make the reasoning behind the project visible, rather than presenting only the final code.

---

# Development Records

The detailed v2 decisions are tracked through GitHub Issues.

* [[v2 Daily Deal Specification](https://chatgpt.com/issues/2)](../issues/2)
* [[v1 → v2 Product Evolution](https://chatgpt.com/issues/3)](../issues/3)
* [[v2 Daily Deal Implementation Plan](https://chatgpt.com/issues/4)](../issues/4)

Future implementation work should continue to reference these records.

---

# Current Status

**v1 — Released**

Classic Klondike is available as the stable baseline.

**v2 — Planning / Development**

Daily Deal is the primary development target.

The next major milestone is to implement the deterministic Daily Deal engine and the infrastructure required to support a shared daily leaderboard.

---

## Core Principle

Midnight Klondike does not need to become a large game.

It needs to become a game that gives players a reason to come back.

> **One deal. Every day. Everyone gets the same cards.**