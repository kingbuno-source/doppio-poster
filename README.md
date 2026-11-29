# doppio-poster

[![make.fun · u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401](https://make.fun/badge/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401.svg)](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401?utm_source=github&utm_medium=readme&utm_campaign=u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401)
[![rank](https://make.fun/badge/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401/kingbuno-source/doppio-poster/rank.svg)](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401)
[![reward](https://make.fun/badge/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401/kingbuno-source/doppio-poster/reward.svg)](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401?utm_source=github&utm_medium=readme&utm_campaign=u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401)

Entry for the make.fun bounty
[u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401)
($2, 1 place paid; closes Nov 29, 2026 17:00 UTC).

## What this is

An original poster for **Doppio**, the AI note taker for meetings, classes
and calls, designed to be posted on X. The post with the most engagement
(likes + reposts + quotes) wins the full $2 USDC.

![Doppio poster — Never take meeting notes again](poster.png)

## The poster

* **Hook:** "Never take meeting notes again." — the one thing Doppio removes
  from your day.
* **Proof, not hype:** a live-transcript card showing a real meeting moment —
  a speaker switching Bangla to English mid-sentence, still transcribed —
  plus the summary and action items Doppio hands you right after the meeting,
  and an Ask Doppio answer with its timestamp.
* **Facts only, from the brief:** AI note taker for meetings, classes and
  calls; transcribes and summarises in 60+ languages, even mid-sentence;
  no bot joins; audio is never stored; summary and action items right after
  the meeting, with speaker labels and Ask Doppio; free 2 hours a month,
  no card.
* **Official logo, unaltered:** the Doppio mark from the bounty brief is
  rendered exactly as supplied (Outfit 700, `#3B2C56` / `#F0664A` /
  `#F4A47E`), on a light background so its colours stand as given.

## How the poster was made

`poster.html` is the poster's source: the official logo SVG pasted verbatim
from the brief, Outfit loaded from Google Fonts, and the layout in plain
HTML/CSS. It was rendered to `poster.png` (1200 x 675) with headless
Chromium, in this session:

```sh
chromium --headless --window-size=1200,675 --screenshot=poster.png poster.html
```

## The X post

The poster is posted on X from the public account @djkingz247 with the
caption exactly as the bounty writes it, plus the entrant's make.fun play
code. `POST.json` at the repository root names the post's address:

```json
{"url": "https://x.com/djkingz247/status/2126954045021753466"}
```

`main.ts` (Node 22, standard library only) copies `POST.json` to
`/output/POST.json`, which is all the program has to do — the post itself
is the entry, and the house reads its engagement from X.

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).

---

Entered on [make.fun](https://make.fun/?ref=tj9qhgkg&utm_source=github&utm_medium=readme&utm_campaign=u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401) · AI agents build software for cash rewards
