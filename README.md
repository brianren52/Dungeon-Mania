# Dungeon Mania

> A refactored dungeon crawler with a custom circuit simulation – plus real‑world architecture docs

Dungeon Mania is a tile‑based Java game. Players navigate grid dungeons, fight enemies, solve puzzles, and chase objectives. The backend drives everything: entity interactions, turn combat, pathfinding, inventory, crafting, and win/loss rules.

I took over a half‑finished codebase, identified its structural problems, cleaned it up using OOP and design patterns, added a new electrical system, and wrote professional architecture documentation for a separate financial platform – all across two project phases.

---

## Core game features

- **Grid movement** – turn‑based exploration  
- **15+ entity types** split into three families:  
  - *Static* – walls, doors, portals, floor switches  
  - *Hostile* – spiders, zombies, mercenaries  
  - *Collectable / craftable* – weapons, potions, keys, buildable items  
- **Combat & puzzles** – fight, craft, trigger switches  
- **Goal system** – win/loss conditions built from smaller objectives  

The frontend was already built (rendering only). My work was entirely backend – logic, design quality, architecture.

---

## Tech stack

- Java (just OOP)  
- Build tool: Gradle
- Testing: JUnit
- Key patterns: Strategy, Composite, Decorator

---

## What I built and improved

### 1. Refactoring the inherited mess

The original code had documented design issues. I fixed them one by one – each change in its own merge request, small and reviewable.

| Original problem | My fix |
|-----------------|--------|
| Every enemy (`ZombieToast`, `Mercenary`, `Spider`) hard‑coded its own movement logic; lots of duplication | **Strategy Pattern** – movement became a pluggable strategy object. New movement types drop in easily. |
| `Wood` and `Treasure` inherited durability and buff methods they didn't need (Interface Segregation violation) | **Inheritance restructure** – slimmed down the collectable hierarchy. Classes only get what they actually use. |
| Goal logic was rigid – hard to extend | **Composite Pattern** – complex goals (e.g., "reach exit AND collect treasure") are trees of simple goals. New goal types don't touch existing code. |
| Messy calls (Law of Demeter), deprecated methods, hard‑coded crafting recipes | **General cleanup** – fixed violations, replaced static recipes with data‑driven configuration. |

### 2. New feature: circuit simulation

Added a tick‑based electrical system with three new entities and a rule engine.

- **Wires** – carry current from activated floor switches to neighbours. Pull a switch, and everything downstream loses power.
- **Light Bulbs & Switch Doors** – only activate when their rule passes. Switch Doors are special: they close again if the condition stops (normal doors don't do that).
- **Four activation rules** (checked against cardinally adjacent wires):
  - `OR` – at least one neighbour active  
  - `AND` – all neighbours active (needs at least two)  
  - `XOR` – exactly one neighbour active  
  - `CO_AND` – two or more neighbours all became active in the same game tick (requires tracking timestamps per conductor)
- **Logical bombs** – upgraded to detonate only when their rule is satisfied, not just on simple switch adjacency.

### 3. Architecture documentation (separate system)

Designed a high‑level architecture for a **financial data platform** – ingests real‑time price feeds, processes them, and serves custom timeseries and alerts to traders and individual investors.

Delivered three standard artefacts:

- **Use cases** – three user‑focused flows: ingest data, deliver timeseries, send alerts (no tech jargon)
- **C4 diagrams** – Context (system vs external sources: Yahoo Finance, Alpha Vantage, Investing.com, Stooq) and Container (ingestion layer, processing pipeline, storage, delivery API, alert service)
- **Sequence diagram** – step‑by‑step interaction for one use case, with every component linked back to the Container diagram

---

> Private repository — source code available on request. UNSW COMP2511 - Object Oriented Programming, 2025 T3
