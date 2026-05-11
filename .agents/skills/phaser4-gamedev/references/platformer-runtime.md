# Phaser 4 Platformer Runtime Blueprint

Use this reference when building a Phaser 4 platformer from scratch or when migrating a Phaser 3 runtime.

## Default Runtime Shape

Prefer a reusable runtime:

```text
src/
  game/
    config/
    scenes/
    systems/
    rendering/
    entities/
    content/
    contracts/
```

Phaser 4 deserves an explicit `rendering/` boundary when filters, GPU layers, render textures, or custom shader-driven effects are involved.

Default stack when bootstrapping from zero:

- Vite
- TypeScript
- Phaser 4
- one web entrypoint
- shared config/constants
- smoke-testable script targets

## Scene Model

- `BootScene`
- `MenuScene`
- `GameplayScene`
- optional `HudScene`

Avoid one scene per level unless the runtime model changes materially.

## Rendering Path Checklist

Decide these early:

- plain sprite/tilemap path vs GPU-layer path
- pixel-art rounding policy
- filter and lighting budget
- whether effects are gameplay-critical or cosmetic

## Migration Reminder

A good migration keeps intent, not just filenames.

Re-check:

- masks
- tints
- lighting
- texture orientation assumptions
- custom rendering code
- post-processing usage

## Schema Ownership

The authored map/editor skill defines the content schema.
The gameplay skill consumes and validates that schema at runtime.

## Docs To Create In New Projects

- `docs/architecture/runtime.md`
- `docs/rendering/decisions.md`
- `docs/maps/map-contract.md`
- `docs/testing/qa-plan.md`

## Official Docs

- Phaser 4 overview: https://phaser.io/phaser4
- Phaser docs hub: https://docs.phaser.io/
