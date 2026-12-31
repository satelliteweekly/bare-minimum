# Bare Minimum

A beginner strength app built on the **minimum effective dose**: the least training that still builds muscle, with the behavioural barriers taken out. Founder and editor: George Mills (exercise scientist, PhD in skeletal muscle physiology in progress).

This file is read at the start of every session. Keep it current: when a decision is made, update the docs here, not just the chat.

## Status (14 Dec 2026)

- **Design direction is final:** the original *marbles in jars* concept in the *pencil-pastel* style. See `docs/showcase/bare-minimum-marbles-showcase.png`.
- **Waitlist page (live):** `index.html` at the repo root, served at **https://waitlist.joinbareminimum.com** (GitHub Pages, custom domain). Sign-ups go to Ghost (www.joinbareminimum.com, newsletter "Bare Minimum waitlist"). The thank-you page is `thanks.html`.
- **Clickable demo:** `demo/index.html` (single file, vanilla JS, installable as a PWA). It is the shop front for screen recordings, TikTok and a waitlist page. It is not the real app yet.
- **The real app:** being built in `satelliteweekly/bare-minimum-app` (Expo). George tests it in Expo Go. See that repo's `CLAUDE.md`.
- **Next:** build out the app (exercise library, rules, accounts), then a free feedback beta via TestFlight. See `docs/roadmap.md`.
- **Satellite Weekly** (the muscle-science newsletter in `satelliteweekly/satellite-pipeline`) is **paused**. Its Sunday workflow is disabled. Its Ghost site will host the Bare Minimum waitlist.

## Where things are

| What | Where |
|---|---|
| Product brief, mechanics, science | `docs/brief.md` |
| Design system (colours, type, jars, marbles, components, voice) | `docs/design.md` |
| Screen-by-screen walkthrough (16 screens) | `docs/screens.md` |
| Decisions, and directions tried and dropped | `docs/decisions.md` |
| Roadmap and known issues | `docs/roadmap.md` |
| Final showcase and screen captures | `docs/showcase/` |
| The waitlist page | `index.html`, `thanks.html`, `img/`, `fonts/`, `CNAME` (`waitlist/` only redirects old links) |
| The demo | `demo/` (`index.html`, `manifest.json`, `icon-*.png`), live at `/demo/` but not linked anywhere |
| Marketing plan | `docs/marketing.md` |

## Running the demo

- Open `demo/index.html` in a browser (phone-sized window). No build step.
- `?start=setup` opens the setup wizard, `?start=hub` opens home. Holding the "bare minimum" wordmark resets the demo.
- Live via GitHub Pages from `main`, root folder. URL: https://waitlist.joinbareminimum.com/demo/ (was satelliteweekly.github.io/bare-minimum/).

## Standing rules (from George, always apply)

- **Never publish or post anything without George's review.**
- **Commit or push only when George asks.**
- **No fake reviews, testimonials or user counts.** Marketing says *coming soon* or *join the waitlist*.
- **No "guaranteed" claims** (UK ASA). Health and science claims must be backed by a cited study, or reworded so they don't overclaim.
- **Keep subscriber and waitlist data out of AI tools.** George exports and handles member lists himself.
- **Never paste API keys or tokens into chat.** Use the Ghost *Contributor* token, never the Owner token.
- **Consent:** Satellite Weekly subscribers signed up for a newsletter, not the app. Never add them to Bare Minimum lists without opt-in.
- Use a separate Anthropic API key for Bare Minimum, not the Satellite pipeline's key.

## Working style

- George often works from his phone. Send visuals as images, and keep replies short and plain.
- He likes to see several options, then picks. Show options side by side.
- Write in British English.
