# Agentic Platformer Runtime Blueprint

Use this reference when starting or restructuring a Phaser 3 platformer project.

## Default Topology

Prefer this shape unless the game brief proves it wrong:

```text
src/
  game/
    config/
    scenes/
    systems/
    entities/
    features/
    content/
    contracts/
```

Use scene boundaries for runtime phases, not for every level.

## Scene Model

- `BootScene`: preload, startup validation, asset registration, initial redirects
- `MenuScene`: title, save-slot/profile selection, options, level start
- `GameplayScene`: reusable gameplay runtime that loads a level by ID
- `HudScene`: overlays, prompts, cooldowns, timer, debug-safe HUD

## Level Model

Default to a data-driven level contract:

- one map asset
- one level config
- one registry entry

The map owns spatial data.
The level config owns rules and tuning.
The registry owns ordering and discovery.

## Module Boundaries

Separate these concerns early:

- input translation
- movement controller
- combat controller
- animation state mapping
- menu and HUD flow
- camera orchestration
- hazard and trigger resolution
- progression and save services

## Testability Requirements

Expose a small stable seam for QA:

- `ready`
- current scene key
- active level ID
- player snapshot
- deterministic mode on/off
- smoke-path command or script entrypoint

Do not expose write access to privileged runtime internals unless a test explicitly needs a limited command.

## Browser/Desktop Guidance

- Web-only: optimize first paint, load time, and responsive input.
- Web + Electron: keep renderer code browser-safe and isolate desktop-specific behavior in the desktop shell.

## Schema Ownership

The authored map/editor skill defines the content schema.
The gameplay skill consumes and validates that schema at runtime.
Changes to layer names, object types, or authored properties should be negotiated through docs, not silently reinterpreted in code.

## Documentation To Create In New Projects

Create docs only when they clarify a real contract, but prefer these names:

- `docs/vision.md`
- `docs/architecture/runtime.md`
- `docs/maps/map-contract.md`
- `docs/maps/object-types.md`
- `docs/testing/qa-plan.md`

## Official Docs

- Scenes: https://docs.phaser.io/phaser/concepts/scenes
- Arcade Physics: https://docs.phaser.io/phaser/concepts/physics/arcade
