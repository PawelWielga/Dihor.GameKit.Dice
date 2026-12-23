# Changelog

## Unreleased

## 0.1.0-preview.3 - 2026-12-23

- Changed the default planning fallback of `BackgroundRollPlanner` from `"direct"` to `"synchronous"`, and applied it when a Worker fails after it was created, for example when a content security policy blocks it. Presimulated rolls then keep their logical result, but planning may briefly use the UI thread. Set `preSimulation: false` to avoid that.
- Changed `DiceOverlay` to reject a presimulated roll or reroll when the planner returns a direct plan, instead of silently replacing the logical result. This affects consumers that set `fallbackStrategy: "direct"`.
- Added a settling assist, so dice finish flat instead of stopping tilted.
- Fixed rolls that failed because a die never settled. A die propped against a wall or another die now slides flat, and a die knocked onto another face settles on that face.
- Fixed silent dice in consuming applications. The bundled sounds are now embedded in the package instead of being requested from `/dieThrow*.ogg`, which consumers do not serve, and `data:` samples are decoded without `fetch`, so they also work under `connect-src 'none'`. The overlay chunk grows by about 67 kB.

## 0.1.0-preview.2 - 2026-09-19

- Added configurable dice freezing with stable die IDs, fully-frozen and translation-only physics modes, optional frozen appearance overrides, and partial rerolls that preserve frozen values, transforms and the active dice scale.
- Added collision-driven browser audio for visible dice rolls, with bundled CC0 Kenney samples, impact-sensitive gain, stereo positioning, pitch variation, overlap limiting, first-roll preload protection, user-gesture audio unlocking and custom sample URL support.
- Changed the default audio profile so light settling contacts are silent instead of producing an artificial shuffle/rattle tail; custom `audio.samples.roll` samples remain available as an opt-in.

## 0.1.0-preview.1 - 2026-09-18

- First packaged prerelease.
- Project renamed from `PartyBeam.DiceKit` to `Dihor.GameKit.Dice`; the package identity is now `@dihor/gamekit-dice`.
- Provides D4, D6, D8, D10, D12 and D20 Three.js dice with cannon-es physics.
- Supports direct physical rolls and optional host-authoritative presimulated rolls.
- Supports configurable dice appearance, fonts, engraving effect, scale, table, camera and lighting.
- Provides replay-safe `DiceRollEvent` transport models and direct/presimulated roll-plan types.
- Includes framework-agnostic overlay and player APIs.
- Splits the package into a small recommended root API plus explicit `/appearance`, `/core`, `/events`, `/overlay` and `/advanced` entry points; the advanced entry preserves the previous full preview surface for migration.
- Includes reproducible npm installs, NodeNext consumer validation and GitHub Pages demo builds.
- Distributed as an MIT-licensed npm `.tgz` artifact through GitHub Prereleases.
