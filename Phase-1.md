# Scope (MVP)

Phase 1 focuses on validating the **core continuity loop** of Go Back App.

The goal is not feature completeness or polish, but to:
- understand the problem deeply
- build a minimal working product
- practice engineering thinking end-to-end
- create a base that can evolve intentionally

---

## Phase 1 goal

Enable a user to:
- return to their work after a break
- reconnect with context
- decide one small next action
- leave with a sense of clarity

If Phase 1 achieves this, it is successful.

---

## What Phase 1 includes

### Core concepts
- **Threads**: ongoing areas of work (e.g. marketing, learning, a project)
- **Check-ins**: short reflections or notes that capture where the user is now

### User can:
- see a list of threads
- select a thread
- view past check-ins for the selected thread
- write a new check-in
- have data persist locally (browser storage)

### Technical scope
- Frontend-only application
- React + TypeScript
- Local state + localStorage persistence
- No authentication
- No backend API
- Simple, calm UI

---

## Phase 1 is *DONE* when…

Phase 1 is considered complete when:

- A user can select a thread
- Write a short check-in
- Refresh the page
- See their past check-ins still there
- Switch threads and see different histories

If this flow works reliably, Phase 1 is done.

---

## What Phase 1 intentionally does NOT include

These are **explicitly out of scope** for Phase 1:

- User authentication
- Accounts or multi-device sync
- Creating, editing, or deleting threads
- Projects inside threads
- Tasks, to-dos, or deadlines
- Metrics, streaks, or productivity tracking
- Payments or subscriptions
- Mobile-first optimisation
- Visual customisation
- Accessibility deep work
- AI features

These may be explored in later phases, but are not required to validate the core idea.

---

## Why this scope is intentionally small

Phase 1 prioritises:
- clarity over completeness
- behaviour over features
- learning over speed

A smaller scope allows:
- faster iteration
- clearer learning signals
- fewer assumptions
- better decisions in later phases

---

## How this page should be used

This page acts as:
- a boundary for scope decisions
- a reference point when adding features
- a shared understanding between builder and mentor

If a new idea arises, the guiding question is:

> **Does this help validate the Phase 1 continuity loop?**

If not, it belongs in a later phase.