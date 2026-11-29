# Skip to 10K

A Droober & RC rock-skipping saga. In 2017 somebody made 100 rocks. They do nothing. Droober found one by the lake.

Throw it, skip it across eleven years of crypto history, and try to break $10K. The chart goes sideways a lot.

- Throw: drag back anywhere and let go (further = more power, aim into the green skip zone), or UP/DOWN + hold SPACE.
- New here? Hit HOW TO PLAY on the title screen and watch a good run.
- Fly: SPACE (or tap) as the rock hits the water for a perfect skip. UP/DOWN tilt. X bounces off thin air. C (or SPACE while the rock is in the air) calls RC.
- Spend gwei at the dock shop between runs: upgrades, Ether Rocks (each costs more than the last), missions and ranks.

[Play Skip to 10K](https://skip-to-10k.vercel.app/) · [Portfolio](https://droober.me/) · [CI runs](https://github.com/droo4you/skip-to-10k/actions/workflows/ci.yml)

## My role and the design

I direct the game concept, characters and feel, working with AI coding agents on implementation and iterating through playtesting. The central choice is timing: a well-timed skip keeps a run alive, while upgrades and RC's assists give you more ways to recover.

The [simulation](src/sim.js) is separate from drawing and menus, so runs can be checked without a browser. The checks exercise finite physics, progression, missions and the screen flow. The standalone game and its versioned Token Arcade adaptation are separate releases.

## Checks

```bash
node tests/sim.mjs
node tests/meta.mjs
node tests/harness.mjs
node tests/progress.mjs
```

CI runs these headless checks on pushes and pull requests. Phone visuals, audio and physical touch feel still need hands-on testing.

Run it locally: `node serve.mjs` then open http://localhost:5178. By droober.
