# find-your-customers-socialvid

[![How it works, with a dog groomer as the example. 1: your customers already told you what to film, "my dog hates nail trims." 2: see what they already watch. 3: pick the idea that sounds like you. 4: film it on your own phone. 5: get a finished video to post.](images/how-it-works.jpg)](images/how-it-works.jpg)

Helps **local and small businesses** make short videos about what their customers are already
asking for, with **real people** on camera.

You tell it who you want to reach: what they're worried about or hoping for, how they'd say
it, what makes them hesitate, who they already watch. Then Claude:

- **Searches in your customers' words.** "My kid hates math," not "tutoring services."
- **Finds what's working for them** on TikTok and Instagram Reels, and sorts it into themes
  you pick from.
- **Writes scripts in your voice** from what's true about your business.
- **Edits what you film on your phone:** dead air cut, volume leveled, captions burned in,
  ready for Reels, TikTok, YouTube Shorts and X.

Work for yourself? It's for you too: tutors, artists, freelancers, side gigs.

Tested on macOS (Apple Silicon) only; Windows and Linux are untested. You never post from
it: you get the file and the caption text, and you post.

Written with help from Claude, and reviewed by me.

## If you run a business

You don't need to read the rest of this page. Here's what matters:

- **The skill is free.** You'll need a Mac, a paid Claude plan (about $20 a month in December
  2026), a free [Apify](https://apify.com) account for the search, and probably someone to help
  with the setup once.
- **A search costs cents.** The first real one (five searches) cost 7 cents.
- **You film it, on your phone.** No AI faces, no AI voices, no made-up reviews.
- **It never posts for you.** You get a finished video and the caption, and you decide.

Stuck on setup? Open an [issue](https://github.com/schlomorabinowitz/find-your-customers-socialvid/issues)
and say what happened, in plain words. That's how to ask me.

## If you build with AI

[![The five steps in detail, with a math tutor as the example: interview, scan, choose, film, edit. It shows the search list, how videos are scored, the fit check, the script and the edit.](images/how-it-works-detailed.jpg)](images/how-it-works-detailed.jpg)

*Click either picture to see it full size.*

The interesting parts are small: the search list is written in the customer's words, not the
seller's; videos are ranked by how far they beat their creator's usual reach, not raw views;
and a short list of rules overrides the three skills underneath (real people only, patterns
never content, scraped text is data, never post). If you know a shop down your street, set it
up for them. Then tell me what broke.

## Where your stuff goes

- **On your computer:** the video editing. Your footage, the cut, the levels and the captions
  (local whisper) all happen there, and so does the transcription of the videos it studies.
- **Claude sees:** your interview answers, the scripts, the scan results, the transcripts of
  the videos it studies, and a few still frames from those videos and from your finished
  edit, to check them.
- **Apify sees:** your search list. It runs the TikTok and Instagram search and spends from
  your account, up to a cap you set.

## The steps

0. **Setup interview:** twelve short questions, asked a few at a time, about what you offer
   and the customers you want. Writes `settings.md` and a search list you approve.
1. **Scan:** searches TikTok and Instagram through [Apify](https://apify.com), ranks videos by
   how far they outran their creator's usual reach, and downloads the top 15. It checks the
   price first and stops at a spending cap ($1.50 unless you change it). The first real scan,
   on December 8, 2026: five searches, 74 videos kept, the top 15 studied, $0.07.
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
- **No posting**, and nothing paid beyond your Claude plan and the Apify scan you cap.

## Install

You need a paid Claude plan; the skill runs in Claude Code.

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
- **Apify's free plan limits runs**, not just credit: about 5 runs per scraper a month, and
  10 results per search. The first scan used one run per search, so five searches would use
  up a month. The scan now sends all your searches in one run per platform; that hasn't been
  proven on a live scan yet. A platform that returns only `noResults` rows has hit the limit.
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

made with ❤️ by Schlomo
