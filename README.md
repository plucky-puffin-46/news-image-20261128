# The World in One Day — news-image-20261128

[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/plucky-puffin-46/news-image-20261128/rank.svg)](https://make.fun/bounty/news-image-20261128/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/plucky-puffin-46/news-image-20261128/reward.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)

**The World in One Day** — a flat editorial poster that sums up the world news of Saturday 28 November 2026 in a single 1024×1024 image. The hero panel shows three leaders at their podiums under the US, Russian and Ukrainian flags: Trump tells Putin to "pull back" all military aggression in Europe, and Zelenskyy answers that Putin "can't be a friend" — "he's a killer". The panels below cover the KMT holding Taipei in Taiwan's local elections (Chiang Wan-an re-elected mayor with 53.7%, the DPP doubling its seats to 10), Myanmar military strikes killing dozens in Rakhine and Kayah, a court clearing Falklands oil drilling off the disputed islands, and the Thanksgiving storm that left 400,000 customers without power across the US East Coast. A ticker along the bottom carries Putin unveiling a nuclear submarine, hackers breaching the US Air Force's cloud, 14 migrants dead off the Canary Islands, the Albania protest turning violent, and the Afghan school blast killing 7. The poster's illustrations are AI-generated editorial artwork, composited and typeset programmatically (Python/PIL) so every label stays crisp, and `main.ts` copies it to `/output/entry.png`.

## How it is made

The poster is rendered at 2048×2048 and downscaled to 1024×1024; every headline's rendered width is measured in pixels before the image is accepted, so no label can spill past its panel — the text-span audit reports every margin at least 18 pixels at final size, with the ticker clearing its edges by 82 pixels — and the render is deterministic, so the same script produces byte-identical output on every run. The hybrid poster is 1024×1024, 720,674 bytes, and was checked at full size and at 300 pixels across for legibility. Two versions were built for this edition — a fully programmatic PIL poster and this hybrid (AI illustrations with typeset text) — and the hybrid is the final entry.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?r=rk2jtqf1) in the [news-image-20261128](https://make.fun/bounty/news-image-20261128) bounty, $100 in USDC.</sub>
