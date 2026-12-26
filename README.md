# Nebulae

**Billboard-grade particle motion, without a motion team.**

A generative 3D particle engine: 150,000 particles, built in one week.

<a href="https://nebulae-finance.vercel.app/"><img src="https://saravana.dznrfolio.in/github-profile/nebulae.gif" alt="Nebulae" width="100%"></a>

**[Try the live demo →](https://nebulae-finance.vercel.app/)**

## The problem

Motion that feels alive usually needs a 3D pipeline, a motion designer and days of renders. I wanted to shape, light and export a shot myself, in minutes.

## What it does

- Customizable particles and shaders
- Lighting and presets
- Preview and export shots for billboards and social

## Run it

The whole engine ships as one self-contained file, [`index.html`](index.html): open it in a modern browser, no install or build step. It is the single-file build of the app, with presets, inspector controls, undo and redo, save and load, and PNG and WebM export.

## How I built it

I design the way I'd brief a team, then let AI do the typing.

1. **Direction first.** The look came first: the kind of shot a billboard needs, and the controls a designer reaches for.
2. **Procedural passes.** Particles and shaders first, then lighting and presets, then export. Each pass is checked in the browser before the next one starts. No one-shot mega prompts.
3. **Decisions saved, not re-explained.** Every choice I approve goes into a saved decisions file and a reusable skill, so the next session starts from them instead of re-deciding. Fewer wasted tokens, and the design direction holds from the first pass to the last.
4. **Verified by running it.** Each pass is checked live in the browser for look and smoothness before the next control is added.

---

<sub>Designed and built by [Saravanakumar](https://github.com/saravanakumar-ux), with AI as a building partner. MIT licensed.</sub>
