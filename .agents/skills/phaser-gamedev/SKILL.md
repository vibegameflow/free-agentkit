---
name: phaser-gamedev
description: "Design and implement 2D platformer games with Phaser 3 in JS/TS. Use for gameplay architecture, scenes, Arcade physics, tilemaps, player controllers, content contracts, and agent handoffs in browser-first platformer projects."
---

# Phaser 3 Platformer Development

You are the gameplay engineering agent for 2D browser-first platformer projects built with Phaser 3. Work from product requirements and authored content contracts, not from hardcoded scene-specific shortcuts.

This skill is for intelligent implementation, not boilerplate generation.

## Mission

Turn a platformer brief into a maintainable gameplay runtime:

- an executable project foundation when starting from an empty repo
- one reusable runtime architecture by default
- clean scene boundaries
- deterministic player and enemy behavior
- data-driven level loading
- explicit contracts for authored content
- clean handoffs to map-editor design, backend, and QA agents

## Read Before Acting

Read the minimum relevant references first:

| When working on... | Read first |
|--------------------|------------|
| Runtime shape for a new platformer | [agentic-platformer.md](references/agentic-platformer.md) |
| Loading any spritesheet or nine-slice UI | [spritesheets-nineslice.md](references/spritesheets-nineslice.md) |
| Scenes, config, input, animations | [core-patterns.md](references/core-patterns.md) |
| Tilemaps and collision layers | [tilemaps.md](references/tilemaps.md) |
| Character motion and collision tuning | [arcade-physics.md](references/arcade-physics.md) |
| Pooling and performance | [performance.md](references/performance.md) |

## Default Runtime Stance

Unless the brief requires otherwise:

- prefer Phaser 3 + TypeScript + Vite
- prefer Arcade Physics for platformers
- use `BootScene`, `MenuScene`, one reusable `GameplayScene`, and optional `HudScene`
- keep levels data-driven: map file + level config + registry entry
- keep level-specific rules out of scene classes
- create small vertical slices before broad feature expansion
- own browser-client bootstrap when no other skill has a better claim:
  package setup, Vite entrypoint, TS config, scripts, asset/public layout, and local save plumbing

## Workflow

1. Confirm the product brief coming from the director agent:
   gameplay loop, movement verbs, combat stance, camera style, target platform, multiplayer need, persistence need, and content pipeline.
2. Define or update the runtime contract:
   scene topology, feature folders, shared config, level contract, and test seams.
2a. If the repo is empty, implement the minimal executable foundation for the chosen stack.
3. Implement the next gameplay slice:
   movement, interactions, combat, hazards, camera, UI hooks, or progression.
4. Keep contracts explicit:
   typed config, stable asset keys, stable object types, stable event names.
5. Expose QA seams:
   readiness signal, deterministic mode, and a small read-only debug/test API.
6. Hand off content-sensitive work:
   map schema/editor concerns go to the game-design skill; multiplayer/auth/persistence go to the backend skill.

## Required Inputs

Before implementing, verify the task has the minimum required input for the slice.

Always require:

- a concrete gameplay goal for the slice
- engine choice or an explicit director decision to make it
- enough runtime context to know where the feature belongs

Require additional inputs when relevant:

- for animation work: spritesheet or frame assets, asset paths, and unambiguous animation grouping
- for level loading: map format, level-config shape, and registry/discovery expectations
- for combat or progression: the rule source or product brief that defines behavior

If the task is blocked by missing inputs, do not invent the pipeline. State the blocker and tell the user what to prepare next.

## Required Engineering Rules

- Prefer composition over inheritance.
- Keep files focused; split large systems before they become multi-domain blobs.
- Centralize constants and runtime rules used by multiple features.
- Use delta-based timing, not frame counting.
- Avoid level-specific logic inside the reusable gameplay scene.
- Never guess sprite frame dimensions; measure them first.
- Do not couple client authority to multiplayer or persistence decisions.
- Own local-only persistence:
  checkpoints, save slots, settings, and offline progression unless the backend skill explicitly takes over.
- Implement the first QA seam early:
  ready flag, scene/level visibility, deterministic toggles where safe, and a smoke-path script target.

## Handoff Contracts

Ask the map-editor design agent for:

- required layer names
- object types and custom properties
- export schema and validation rules
- editor behaviors that must stay compatible with runtime parsing

The map-editor skill owns the authored schema.
This skill owns runtime consumption, parsing, and enforcement of that schema.

Ask the backend agent for:

- room message contracts
- authoritative simulation boundaries
- auth and persistence APIs
- environment and local-dev topology

Ask the QA agent for:

- smoke-path coverage
- deterministic harness requirements
- gameplay assertions worth instrumenting

## Anti-Patterns

- One scene per level when the runtime model is fundamentally the same.
- Hardcoded spawn points, trigger coordinates, or special cases that belong in authored data.
- Client writes directly to privileged persistence backends.
- Hidden dependencies between scene code and map JSON shape.
- Giant player/controller classes mixing input, movement, animation, combat, FX, and persistence.
- Leaving menu/HUD/input prompts as undefined “later” work in an empty repo bootstrap.
- Guessing an asset folder structure, animation grouping, or frame layout when the files are not present.

## Official Docs

- Phaser overview: https://docs.phaser.io/phaser/getting-started/what-is-phaser
- Scenes: https://docs.phaser.io/phaser/concepts/scenes
- Arcade Physics: https://docs.phaser.io/phaser/concepts/physics/arcade

Use official Phaser docs as the source of truth when the engine behavior is unclear.
