# find-your-customers-socialvid

A Claude skill for **anyone looking for customers** (a freelancer, a shop owner, a tutor,
an artist, a therapist, a side gig, a small team) to make short social videos with **real
people** on camera.

The first time you use it, it asks about you and, mostly, about the customers you want:
who they are, what they're worried about or hoping for, how they'd say it, what makes them
hesitate, who they already watch. From that it builds a search list in **their** words,
finds what's working for them on TikTok and Instagram Reels, turns it into themes you choose
from, writes scripts in your voice, and edits your phone footage (dead air cut, volume
leveled, captions burned in) for Reels, TikTok, YouTube Shorts and X.

Tested on macOS (Apple Silicon) only; Windows and Linux are untested. Everything except
the scan runs on your own computer. You never post from it: you get the
file and the caption text, and you post.

## The steps

0. **Setup interview:** twelve short questions, asked a few at a time, about what you offer
   and the customers you want. Writes `settings.md` and a search list you approve.
1. **Scan:** searches TikTok and Instagram through [Apify](https://apify.com), ranks videos by
   how far they outran their creator's usual reach, and downloads the top 15. It has a spending
   cap: a five-search scan cost $0.07 in December 2026.
2. **Teardown:** transcribes each video with a local whisper model and reads its frames:
   hook, structure, pacing, captions. The downloads are deleted afterwards.
3. **Concept board:** 5–8 themes with examples, why they work, what your version would be,
   and an honest note on fit. You pick.
4. **Script:** 2–3 scripts per theme in your voice, each aimed at a named kind of customer,
   using only what's true about you, plus a shot list.
5. **Test run (your choice):** before you film, the computer's own voice reads your chosen
   script over a test pattern, and step 6 edits it. You see the real length, how the
   captions break, and that the tools work. Free, about a minute, never posted.
6. **Edit:** trims the pauses, levels to -14 LUFS, and burns captions timed to your words.
   A 36.6-second test take came out at 28.5 seconds in about 15 seconds.

## What it won't do

- **No AI presenters, voices or testimonials.** Only you, or real people who've agreed, on camera. In the US,
  the FTC's 2024 rule bans fake testimonials, AI-generated ones included.
- **No copying.** It takes patterns from other videos, never their words, footage or music.
- **No posting**, and no paid APIs beyond the Apify scan you cap.

## Install

It wraps three skills from [machina-exm/machinas-ugc-studio](https://github.com/machina-exm/machinas-ugc-studio)
(MIT): `ugc-teardown`, `ugc-scriptwriter` and `ugc-montage`. Only these three are needed; the
studio app, its VidLab steps and its other APIs are not used.

1. **The three upstream skills:** each one is also its own repo, so you can clone just what you
   need into your skills folder (`~/.claude/skills/` for Claude Code):
   [ugc-teardown](https://github.com/machina-exm/ugc-teardown),
   [ugc-scriptwriter](https://github.com/machina-exm/ugc-scriptwriter) and
   [ugc-montage](https://github.com/machina-exm/ugc-montage).
   ```bash
   cd ~/.claude/skills
   for s in ugc-teardown ugc-scriptwriter ugc-montage; do git clone https://github.com/machina-exm/$s; done
   ```
   Or copy the same three folders from `skills/` in the main repo; they're identical.
2. **This skill:** copy `find-your-customers-socialvid/` into the same folder. `settings.md` gets filled in by
   the setup interview the first time you use it.
3. **Tools:** Python 3, `ffmpeg`, Google Chrome, `npm i -g playwright-core` (no browser
   download), and a local whisper: `mlx-whisper` on Apple Silicon, or `openai-whisper`.
4. **Apify:** a free account gives $5 of credit a month. Put your API token (it starts with
   `apify_api_`) in `~/.config/find-your-customers-socialvid/apify.env` as `APIFY_TOKEN=...`. Never commit it.

Then tell your agent: "let's make a video."

## Notes from the first run

- **Do a test run before you film.** On the first run, the Mac's voice read the chosen script
  over a test pattern before anything was filmed, and the edit took that 36.6-second take to
  28.5 seconds. It showed the real length and the caption breaks, and proved the tools
  worked, at no cost. That's now step 5, offered as a choice once you've picked a script.
- **Apify's free plan limits runs**, not just credit: about 5 runs per scraper per month, and
  10 results per search. The scan is designed to send all your searches in one run per
  platform to stay under it (not yet proven on a live run; the first scan used one run per search). A platform that returns only `noResults` rows has hit that limit.
- **Use the html caption renderer.** Homebrew's ffmpeg is built without libass, so
  `--renderer ass` fails at the caption step.
- **Upstream teardown transcript bug:** with `mlx_whisper`, `teardown.py --prep-only` looks
  for `<name>.16k.json` but whisper writes `<name>.json`, so the transcript comes back empty.
  The skill reads it from the `work/` folder instead. One-line fix in `try_local_transcript`:
  fall back to `work_dir / f"{video_path.stem}.json"`.

## Questions, comments, concerns

Open an [issue](https://github.com/schlomorabinowitz/find-your-customers-socialvid/issues) on
this repo. I read everything, and I'd especially like to hear what broke, what confused you,
and what you made with it.

One ask: don't be evil. Use this to show real people the real work you do, not to fake
customers, copy someone else's videos, or mislead anyone.

## License

MIT; see `LICENSE`. The scan's scoring and field mapping are ported from machinas-ugc-studio
(MIT, Copyright (c) 2026 Machina); see `NOTICE`.
