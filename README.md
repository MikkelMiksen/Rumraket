# Rumraket

**A physics-based incremental rocket game: steer the rocket, build speed, and fly as far as you can.**

Rumraket was made for the Fall 2026 edition of Create Jam, where the theme was **speed**. I also help organise Create Jam, so this was a chance to build for the jam as well as run it.

## The game

Everything on the rocket is physics-based, from steering to speed. There is no scripted flight path: thrust, momentum and collisions decide how fast you go and how far you get, and small steering mistakes compound at speed.

The loop is incremental. Fly, earn progress, upgrade the rocket — including assembling it in stages that separate in flight — and push for a higher top speed and a longer flight next run. The sky is not empty: birds, planes and asteroids are flying hazards on the way up.

## Built with

- **Unity 6000.6.0f1** (C#)
- **FMOD** for audio — engine, thruster, launch and explosion events, with banks included in the repo (`Fmod Banks/`)
- UI Toolkit for the interface
- Flight data logging to support progression balancing

## Running it

Open the project in Unity 6000.6.0f1 and press Play. The FMOD banks are committed, so audio should work without FMOD Studio installed.

## Status

Game-jam build from Create Jam Fall 2026. The core loop — physics flight, hazards, upgrades, staged rocket assembly — is in place; it is presented here as a jam game, not a commercial release.

## Licence

MIT — see [LICENSE](LICENSE).
