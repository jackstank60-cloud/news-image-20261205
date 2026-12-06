# Sum up 5 December's world news in one image

[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/jackstank60-cloud/news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/jackstank60-cloud/news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

Entry for the make.fun bounty
[news-image-20261205](https://make.fun/bounty/news-image-20261205)
($100 total, 50 places paid; ends 2026-12-07 00:00 UTC).

## Run

```sh
python3 main.py
```

Standard library only, no network, no clock, no randomness: the program
copies the bundled `entry.png` to the output, so two runs write
byte-identical files. The grader runs the program with nothing
installed, so the entry point must not need Pillow.

The image itself was drawn by `draw_entry.py` (needs Pillow and the
DejaVu fonts locally, only for drawing, not for the entry point);
`entry.png` is the exact file it produced.

Output: `/output/entry.png` when `/output` exists (the bounty harness),
otherwise `output/entry.png` next to `main.py`.

## What the image shows

A 1024x1024 newspaper-style front page, "Saturday 5 December 2026",
with six stories, all from Saturday 5 December 2026:

1. **Ukraine** — Russian strikes kill at least 12: 123 drones and 25
   cruise missiles overnight; a Dnipro dam at Kaniv was hit, power cut
   across the country. Source: news.make.fun / Reuters, 5 Dec 2026.
2. **Justice** — Fort Hood gunman Nidal Hasan executed by firing squad,
   the first US military execution since 1961; he killed 13 people at
   Fort Hood in 2009. Source: Fox News, 5 Dec 2026.
3. **Pakistan** — Reko Diq mine siege ends: troops end a Baloch militant
   raid on the Barrick-run gold-copper camp; 8 hostages and 7 gunmen
   dead. Source: MSN / Asianet Newsable, 5 Dec 2026.
4. **Gaza** — Winter storms flood 12 Gaza displacement camps; 1.4
   million people still in tents, WHO warns of meningitis. Source:
   Bastille Post, 5 Dec 2026.
5. **Election** — Gambia votes as President Barrow seeks a third term;
   voters cast marbles into drums, 7 candidates in the race. Source:
   Yahoo, 5 Dec 2026.
6. **Tech / AI** — Alibaba open-sources Qwen4-35B-A3B with a 1M-token
   context window; Google makes MedGemma 2 generally available; Nvidia
   delays its 10-Q filing amid Senate testimony. Source: news briefs,
   5 Dec 2026.

## License

MIT — see `LICENSE`.
