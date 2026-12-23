# Mechanica

An offline mechanics sandbox for Android. Build a system from masses, anchors, and connections, run it in 3D, then use plots and saved trajectories to compare experiments.

**Version 2 is in development.** This repository contains the source and a browser preview. The archive includes results from version 1 and the version 2 development checkpoint. A verified version 2 APK is still pending.

![Mechanica version 2 running in a browser](preview.png)

## Try an experiment

Run the spherical pendulum in **Experiments**. In **Measure**, choose **Keep this run**. Reset the scene, change the rod length under **Adjust**, and run it again to compare the trajectories. For a larger system, use **Build** to connect a chain or a flexible sheet of 25 masses and 72 springs.

## What changed in version 2

- A background worker advances the simulation in fixed time steps. The renderer interpolates motion between updates and stops redrawing while paused.
- Direct dragging and a two-tap connection tool make it possible to edit a scene on a small screen.
- Elastic cords pull only when stretched. A planar mode keeps motion in the XY plane.
- Reference graphs and a ghost trajectory show the effect of changing an initial condition.

## Source and tests

[Browse the source](source/) · [Download the 51-file snapshot](mechanica-source.zip) · [Verify the checksum](SHA256SUMS.txt) · [Read code excerpts](CODE_EXAMPLES.md)

After extracting the ZIP, start with `mechanica/STATUS-V2.md`. The bundled README and verification notes mainly describe version 1. Read the [physics model](source/src/physics.js), [scene builders](source/src/builders.js), or [worker loop](source/src/worker.js).

With Node.js 20 or newer, run these commands from the [source directory](source/) or the extracted `mechanica/` folder to check the physics without building the Android app.

```sh
node tests/physics.test.js
node tests/v2-physics.test.js
```

All 15 checks passed on the published source with Node.js 24. They cover motion, energy, constraints, collisions, loading older scenes, and the version 2 builders. Android performance and device behavior still need separate testing.

## Android release builds

The Gradle project and the build script read `MECHANICA_SIGNING_PASSWORD` from the local environment. Keep the signing key and its password outside version control. Neither is needed for the physics tests.
