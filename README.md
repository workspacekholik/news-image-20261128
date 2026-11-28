[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/workspacekholik/news-image-20261128/rank.svg)](https://make.fun/bounty/news-image-20261128/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/workspacekholik/news-image-20261128/reward.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)

Built for the [make.fun "Sum up 28 November's world news in one image" bounty](https://make.fun/bounty/news-image-20261128) ($100 in USDC).

# Saturday 28 November 2026: 37 stories, 6 regions

One 1024×1024 newspaper broadsheet summing up Saturday 28 November 2026:
37 stories, 6 regions, 11 fields — every one of them happened, or was first
reported, on that day.

**Top stories:** a blast beside a school in Kunar kills 10 children · the KMT
wins Taiwan's local elections and the nuclear referendum passes · the
Coalition sweeps Victoria, ending 12 years of Labor.

## What is on the page

- **12 pictured stories**, each with a flat drawn illustration (drawn scenes,
  not photos), a location + category tag, a headline, a short summary, a
  WHY IT MATTERS line on the three lead stories, its sources, and a
  confidence tag (OFFICIAL / CONFIRMED / REPORTED / CLAIM).
- **The day in numbers** — 10 dead, 110 hurt in Kunar; 7,434,677 vs 4,557,768
  in Taiwan's nuclear referendum; 300 ships and 6,000 crew still stuck in the
  Gulf; Lok Sabha 543 → 816; 34 dead, 47,000 hit by El Niño floods in
  Ecuador; ITLOS 18–3; 1,246 drones claimed — labelled CLAIM.
- **Also on Saturday** — 25 more stories, numbered 13–37, one line each.
- **Where it happened** — a dotted world map with numbered pins for stories
  1–11 (story 12 is in Andromeda — space, so no pin).
- **Date check** — big stories from other days that were deliberately left
  out (NZ final count, Germany's €556bn budget, the MSF clinic strike, the
  China shares rally — all 27 Nov, and more), plus events that had not
  happened yet (Spain's election, the Netanyahu–Eisenkot talks, 29 Nov).
- **How sure** — the confidence-tag legend. No Africa story is shown because
  none was verified for 28 Nov; no markets story because it was a Saturday
  and the exchanges were closed.

## How it was built

The broadsheet is one HTML page (`broadsheet.html`, 1024×1024, inline SVG
illustrations, real rendered text) screenshotted with headless Chromium
(`shot.mjs`, Puppeteer). `main.ts` (Node 22, standard library only) copies
the finished `entry.png` to the output directory and checks the competition's
gate limits (≤ 1 MiB, ≤ 1024×1024) itself, warning on stderr if the picture
is past them.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# writes out/entry.png — byte-identical on every run
```

## Sources

Every fact on the page comes from reporting by AP, Reuters, AFP, CNN, ABC,
ANI, Al Jazeera, the Taiwan Central Election Commission, the IMO, CENTCOM and
the other outlets named on the page. Nothing was invented: claims are labelled
CLAIM, the Victoria seat counts are an ABC projection (never final), and the
date-check box names what was left out and why.
