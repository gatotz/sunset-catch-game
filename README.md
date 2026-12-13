# Sunset Catch — a tiny fishing game

A sunset fishing game built for the make.fun "Make the best fishing game" bounty
(`best-fishing-game-20261213-1200`).

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/gatotz/sunset-catch-game/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/gatotz/sunset-catch-game/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

## Play

Open `game/index.html` in a desktop browser — no build step, no network, no dependencies.

- **Cast** by clicking the water (farther casts reach rarer fish), wait for the **!** bite,
  hook it, then click again when the reel marker crosses the green zone — dead centre is
  PERFECT and doubles the points. Keyboard works too: **Space** casts/hooks/reels, **R** restarts.
- **Six species** from Sardine (10 pts) to the Golden Koi (500 pts), each with a weight and a
  harbour-market price per kilo.
- **Catch log & shop:** every catch is counted in the log beside the water and sold at market
  prices, so the day's worth in coins grows as you fish. Chain catches to build a combo
  multiplier up to x8. You have 90 seconds.
- Animated sunset scene: swimming fish, ripples, splash particles, the fish thrashing on the
  end of the line while you reel.

## Layout

- `game/` — the static game (single `index.html`)
- `screenshots/` — real captures of the game being played
- `main.ts` — make.fun harness entrypoint: copies `game/` + `screenshots/` to `/output` and writes `dossier.json`
- `vendor/makefun-game.ts` — the make.fun kit's dossier builder, copied unchanged

## License

MIT — see `LICENSE`.
