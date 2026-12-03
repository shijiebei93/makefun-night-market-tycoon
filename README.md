# 夜市大亨 · Night Market Tycoon

[![make.fun bounty](https://make.fun/badge/best-tycoon-game-20261203-0400.svg)](https://make.fun/bounty/best-tycoon-game-20261203-0400)
[![rank](https://make.fun/badge/best-tycoon-game-20261203-0400/shijiebei93/makefun-night-market-tycoon/rank.svg)](https://make.fun/bounty/best-tycoon-game-20261203-0400)
[![reward](https://make.fun/badge/best-tycoon-game-20261203-0400/shijiebei93/makefun-night-market-tycoon/reward.svg)](https://make.fun/bounty/best-tycoon-game-20261203-0400)

An original tycoon game for the make.fun "Make the best tycoon game" bounty.

Start with $600 and one empty night market. Build food stalls, hire staff, serve
customers, and grow your reputation — reach a net worth of $5,000 within 30 days
to be crowned the Night Market King.

## How to play

- Click an empty plot, then pick a building to construct:
  - 🍢 Snack Stall — $150, $8 per customer
  - 🧋 Bubble Tea Shop — $400, $15 per customer
  - 🎯 Ring Toss Booth — $700, $22 per customer
  - 🍜 Noodle House — $1,200, $38 per customer
- Click a built stall to upgrade it (up to Lv. 3), hire a helper (+50% service
  speed, $40/day), or sell it back for half its invested value.
- Press **Open for the day** — customers walk in, queue, pay and leave happy.
  Impatient customers leave angry and hurt your reputation; a better reputation
  brings more customers.
- Press **Close for the day** to see the daily profit settlement: income, tips,
  upkeep and wages, and the day's net profit.
- Win by reaching $5,000 net worth within 30 days. Go bankrupt if your money
  falls below -$200.

Keyboard: Space open/close the day, 1–4 build quickly, Esc deselect, M mute.

## Play it

Open `game/index.html` in a desktop browser, or serve the folder with any static server:

```
node serve.ts
```

then open http://localhost:8080

No network requests, no external libraries, no downloaded assets — everything
is in the one HTML file, with emoji art and WebAudio blips generated in code.
