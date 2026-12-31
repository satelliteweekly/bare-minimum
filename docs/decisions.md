# Decisions log

Newest first. Record what was decided, and what was tried and dropped, so it isn't re-proposed.


## 2026-12-31
- **Marble rules decided:**
  - Users rate their reps in reserve after each set. RIR ≤ 3 earns a marble.
  - Shiny means beating their RIR-adjusted e1RM best of the last 8 weeks (reps + RIR for bodyweight moves, seconds for holds).
  - RIR 4+ is a grey "practice" marble that rests beside the jar and never fills it.
  - **Small marbles are dropped.** Bare minimum means fewer hard sets, not easier ones.
  - The lid drops a notch per marble (no side ticks, no fill line).
  - Setup teaches failure and RIR with interactive lessons.
  - Parked: learning weeks for complete beginners.
- **Plan reveal:** the 12-week shelf time-lapse (option D of four).
- **The real app is being built** in a separate private repo: `satelliteweekly/bare-minimum-app`.
  - Stack: Expo (React Native, TypeScript) + Expo Router, for iOS first, with Android later from the same code.
  - Data: an append-only log of what the user did. Jars, marbles and the shelf are calculated from it, so rules can change with no migration.
  - Rules and the exercise library are data files. A Lab tab tunes them live.
  - Local-first for now. Later: Supabase (UK/EU region, Sign in with Apple and email), RevenueCat on Apple in-app purchases, TestFlight for the beta, then Sentry and PostHog.
  - George tests in Expo Go via EAS Update (Expo account `bareminimum.app`, channel `preview`).
  - Chosen over a web prototype, so nothing has to be rebuilt later.
- **Keep the original jars and marbles.** Five redesigns were mocked up on the home screen: mason jar, biscuit jar, watercolour, jam jar with a gingham cloth top, and sticker. George chose the original pencil-hatch jars and marbles. Don't re-propose these.
## 2026-12-19
- **Ad carousel is the phone-led set** (this replaces the 14 Dec "statement" pick):
  1. "The workout app for people who hate working out." (home screen)
  2. "Every hard set drops a marble." (log a set, shiny marble)
  3. "2 × 20 minutes a week. That's the plan." (plan reveal)
  4. "Fill every jar. That's your week." (every jar lid on)
  5. "Built by an exercise scientist." (science screen, waitlist CTA)
  - Rendered at 1080×1350 (feed) and 1080×1920 (TikTok, Reels and Stories).
- **Instagram logo: "bm" monogram** in Fraunces italic, with a peach marble as the full stop, on cream (option C of five).
- **The marbles-per-jar number is not decided.** Marketing must not say "4 marbles". Ads now say "fill a jar" and "a few hard sets per muscle". The demo still uses 4 for now.

## 2026-12-21
- **Waitlist moves to its own address: `waitlist.joinbareminimum.com`** (GitHub Pages custom domain; Ghost keeps `www.`).
  - The waitlist is now the site's homepage.
  - The demo moved to `/demo/`. It's not linked anywhere, but it's still live for screen recordings.
  - Old `…/waitlist/` links redirect to the new pages.

## 2026-12-19 (later)
- **No timing or frequency in marketing yet.** Session length, sessions per week and the 7-minute mode aren't decided (the app isn't built), just like the marble count.
  - The landing page now has no minutes or sessions per week. The app screens on it were re-captured without session times.
  - It still uses the weekly jar idea ("fill a jar for every muscle, every week", the shelf of weeks) and the cited frequency study.
  - The ad carousel and promo video still mention "40 minutes", "2 × 20" and "2 short sessions". They need re-cutting before they run.
- **Waitlist landing page built** in the same style, as a custom page rather than the Ghost embed, so it matches the ads.
  - Hero: "The workout app for people who hate working out."
  - Sections: how it works (3 steps), the 7-minute version, the shelf, the science (3 cited cards plus credentials, no name), an FAQ (it says the waitlist is free and the app's price isn't set yet), and a closing CTA.
  - It doesn't mention "4 marbles".
  - Sign-up goes direct to the Ghost members API, with 2 optional research questions saved as labels.
  - Fonts are self-hosted and there are no trackers yet.

## 2026-12-14
- **First ad carousel chosen: the "statement" style.** Big left-aligned Fraunces headline, short Inter Tight sub, a small hand-drawn doodle, no phone except on slide 4.
  1. "You don't need a 6-day split." (seven empty jars)
  2. "Most plans are too big to stick to." (overflowing jar)
  3. "4 hard sets. Per muscle, per week." (Schoenfeld et al., 2017)
  4. "Every hard set drops a marble." (the log-a-set screen, shiny marble)
  5. "Do the least that still works." (seven full jars, waitlist CTA)
- Made in two sizes: Instagram 1080×1350 (4:5) and TikTok 1080×1920 (9:16, with the bottom and right edges kept clear for TikTok's UI).
- **Positioning widened** from "beginners" to anyone who doesn't want to overcomplicate getting stronger. Hooks lean provocative.
- **Ads don't name George.** "Exercise scientist" only.
- **Promo video v1:** 21 s, 9:16, follows George's script ("What if the gym was a game?…"). Fast zooms into the demo, marble clink sound effects, no voiceover yet.
- Explored and not taken forward: the phone-led carousel (with "hate working out", "hate the gym", "doing too much" and "stop overcomplicating" covers) and the minimal jar-only carousel.
- **Context lives in this repo** (`CLAUDE.md` + `docs/`). Build and deployment move to Claude Code, working from this repo.

## 2026-12-11
- **Final direction: the original marbles in jars, pencil-pastel style**, exactly as in `index.html`. George: "I absolutely love all of this. This is what we will work from."
- **Satellite Weekly paused**, possibly indefinitely.
  - The Sunday workflow is disabled.
  - The secrets and the Ghost Contributor user are kept, in case they're needed later.
  - Ghost is kept, to collect Bare Minimum pre-sign-ups as a separate newsletter.
- Explored and dropped the same day:
  - **"Dawn glass"** (frosted gradients, glossy marbles) with seven glass columns. George liked the session screens and the **radar "balance" chart**, but went back to pencil-pastel. The radar idea is worth keeping for progress.
  - **Ships in the sea** (each muscle a ship that sinks if neglected). Five styles mocked up, not taken forward.
  - **Five other marble looks:** arcade neon lanes, Swiss typographic, toybox clay, apothecary shelf. Not taken forward.

## 2026-12-10
- Explored and dropped:
  - A **3D pencil-style body**, dragged to turn, with muscles filling as sets are logged. It was built as a live WebGL renderer, published as an artifact ("Bare Minimum: clickable demo v2").
  - **Ultra-minimal body-only screens.**
  - A **3D mini city** and a **medieval river town** (building per week, floor per set).
  - **Stack-style skyscraper.**
  - **Five marble-like alternatives:** stamp card, macarons, beads, fairy lights, blocks.
- Earlier still, also dropped:
  - A **dark 3D theme.**
  - Garden / climb / rings / trail progress ideas. George liked only the marbles.
- The name settled as **Bare Minimum**. It was briefly "mini muscle".

## Principles that came out of the exploration
- **Simplicity beat spectacle every time.** One clear metaphor, drawn by hand.
- **Progressive overload must be visible:** the shiny marble.
- **A missed or short week is never punished:** small marbles, holiday weeks on the shelf, sense checks.
