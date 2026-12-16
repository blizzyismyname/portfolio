# Portfolio

A map of my work in one place: architecture experiments, game-jam entries and games. Everything is built with Unity 6 and C#.

---

## My Experiments

### [Netcode Architecture Experiment](https://github.com/blizzyismyname/netcode-architecture-experiment)

`Unity 6` `C#` `Netcode for GameObjects` `VContainer` — **Status: Experiment**

An architecture experiment and multiplayer prototype: a VContainer composition root with project- and scene-level scopes, an event bus between networking, UI and scene flow, transport-agnostic network services (Singleplayer, Unity Transport, Facepunch/Steam), UI Toolkit menus wired through DI, and an FSM-driven player controller.

### [Domain-Oriented Framework (DOF)](https://github.com/blizzyismyname/domain-oriented-framework)

`Unity` `C#` `Roslyn` `Source Generators` — **Status: Experiment — design specification**

A design specification for a compile-time architecture-governance framework. Domains, dependency relationships, lifecycles and communication boundaries are declared in a fluent C# API and resolved by a Roslyn source generator into deterministic, strongly typed bootstrap code.

---

## My Jams

### [Astral Invaders](https://github.com/blizzyismyname/astral-invaders)

`Unity 6` `C#` `Game Jam` — **Status: Game-jam snapshot**

A 2D wave-based arena shooter built for the 08/05/26 mini game jam. Survive escalating enemy waves, fight bosses and pick passive upgrades on level-up — a laser beam, a passive shooter and upgraded projectiles.

---

## My Games

### [Strange Crystal Farm — Prototype v1](https://github.com/blizzyismyname/strange-crystal-farm-prototype)

`Unity 6` `C#` `Prototype` — **Status: Prototype v1 · AI-written**

A playable prototype of a crystal mining and farming game with a complete gameplay loop: start with 50 credits, mine crystal nodes, process crystals in CCU stations, sell them at the market and buy masks that unlock deeper zones on the way to Gold crystals. Covered by EditMode and PlayMode tests. Version 2 is in progress.

[README](https://github.com/blizzyismyname/strange-crystal-farm-prototype) (main branch) · [source code](https://github.com/blizzyismyname/strange-crystal-farm-prototype/tree/v1) (v1 branch)
