# Cloud Neighbour Town

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/zxh1209/cloud-neighbour-town/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/zxh1209/cloud-neighbour-town/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

**Push the door right in — no knocking needed. Six friends, one little town, one big celebration.**

A cosy top-down open-world adventure in a single HTML file. You are
**Xiaozhang**, the blue-haired big sister with the M bow and the English book,
crossing a hand-drawn town of cottages, a rainbow bridge, a star lake, a
market, a kart track and a plaza — on foot, by kart, or (if you find the
hidden swim ring) straight through the river.

## The six friends

- **Xiaozhang** — you. Blue hair, M bow, English book, notebook of quests.
- **Xiaozhen** — pink twin-tails at Cloud Cottage, waiting for a letter.
- **Xiaohan** — mint-green curls and an orange hoodie; her letter starts it all.
- **Xiaochen** — the video maker, cream bow and camera, needs her memory card delivered.
- **Zhiwei** — quiet book-house keeper who locks lines and aligns subtitles.
- **Ache** — the welcome-pavilion guide who tours you past the landmarks.

Every NPC speaks — real speech-synthesis voices, each with its own pitch and
pace, in English or Chinese — and knows what you should be doing next, even
if you wander off-route to visit them early.

## The quest chain (about 8–12 minutes)

1. Take Xiaohan's letter. 2. Cross the rainbow bridge and deliver it to
Xiaozhen. 3. Gather three celebration stars. 4. Fetch Xiaochen's memory card
and tripod. 5. Bring them to Zhiwei to lock the lines and subtitles.
6. Find three ginkgo leaves for her. 7. Tour the English classroom, market
and rainbow bridge with Ache following you. 8. Return to Star Plaza for the
six-friend celebration under fireworks.

Along the way: 24 collectible stars, a minimap with a dashed quest route and
a glowing beacon over your target, a day that moves from morning to golden
dusk to celebration night with lamps, fireflies and lit windows, drifting
with tyre marks and nitro flames, lake ripples with a paper boat, hot-air
balloons over the market, and a hidden swim ring by the lake that lets you
swim the river instead of taking the bridge.

## Controls

- **Arrows / WASD** move · **Space** talk / pick up / ride the kart
- **Q** drift (Shift also works) · **E** nitro · **F** reset the kart
- **L** English / Chinese · **M** sound on/off · **V** character voices
- **P** pause · **R** restart

Music, sound effects and voices are all synthesised in the browser
(WebAudio + speech synthesis) — no audio files, no network, fully offline.

## Run it

Open `game/index.html` in a desktop browser. That is the whole game: one
static file, no build step, no dependencies.

For the make.fun entry, `node main.ts` (Node 22.18+) copies `game/` and
`screenshots/` to the output directory and writes `dossier.json` with the
vendored `vendor/makefun-game.ts`.

## License

MIT — see `LICENSE`.

Built in one day with an AI coding agent, playtested by its owner: every
feature here — the extra friends, the bigger map, the swim ring, the voices —
came from a round of "play it, then make it better".
