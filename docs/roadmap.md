# Roadmap

## Now
1. **Mock-ups.** New screens in the pencil-pastel marbles style, as needed.
2. **Fix the week mismatch in the demo.** Home says "week 6 · thursday" but the shelf shows 12 weeks. Pick one story (12 weeks fits the marketing) and update the hub tag and the shelf history.
3. **Turn on GitHub Pages** so the demo is live: Settings → Pages → `main` / root. George does this; the API is blocked from Claude's sessions.

## Next: shop front
4. **Waitlist landing page.** Built (draft): `waitlist/index.html` and `waitlist/privacy.html`. Once Pages is on, it lives at `/bare-minimum/waitlist/`.
   - **To do (George):**
     - Set `GHOST_URL` and `NEWSLETTER` at the top of `waitlist/index.html`. Until then the form says "Not open yet". Adding `?preview` to the URL fakes a successful sign-up for testing.
     - Test one real sign-up end to end: the confirm email arrives, and the member appears in Ghost with the right labels.
     - Fill in the highlighted bits of `privacy.html`.
   - The form posts to Ghost's members API with double opt-in. It labels members `bare-minimum-waitlist`, plus optional `kit-*` and `why-*` labels from the 2 questions.
   - No trackers or Google Fonts are loaded (fonts are self-hosted), so no cookie banner is needed yet. Adding the Meta or TikTok pixel means adding a consent banner and updating the privacy page first.
   - Original brief:
   - Same style. Hero line, three marbles explained, a short demo video, and George's credentials.
   - "Coming soon · join the waitlist". No fake numbers or reviews.
   - Sign-up via **Ghost's embeddable sign-up form**, into a new Ghost newsletter called "Bare Minimum early access".
   - Needs a privacy page that covers the waitlist.
5. **Ghost set-up** (George): add the "Bare Minimum early access" newsletter, make it the default for new sign-ups, and stop new Satellite Weekly sign-ups.
6. **One last Satellite Weekly email** (George reviews and sends): it's paused, and here's an *optional* link to join the Bare Minimum waitlist. Never move subscribers over without opt-in.
7. **Content:** screen recordings of the demo, TikTok clips in the house pencil style, and social carousels.
   - Done (draft, awaiting George's review): the phone-led carousel (feed and 9:16 sizes), promo video v1 and the Instagram logo. See `decisions.md`, 19 Dec.
   - Promo video v1 still shows the number 4. Re-cut it once the marble count is decided.
   - To do: add a voiceover and music, check claims (see below), and add the waitlist link once the landing page is live.
   - Claims to check: "You need about 40 minutes a week" (consider "Start with…") and "completely free" (true for the waitlist; the app's price isn't decided).
8. **Maybe:** a founding-member price test.

## Open product questions
- How many marbles fill a jar (hard sets per muscle per week)? Not decided. The demo uses 4; the copy should avoid a number until it's settled.
- Session length, sessions per week and the short or 7-minute modes? Not decided. The copy should avoid them too.

## Later: the real app
- Choose the stack (PWA first, or native) and plan the data model: users, plan, sessions, sets, marbles, weeks.
- Exercise library and session generator ("built from what your jars are missing"), with kit filters and time modes.
- Progression rules: shiny marble when you beat last time; feel check adjusts next week.
- Reminders, streaks counted in weeks, holiday weeks.

## Open admin
- Privacy page.
- Check whether an EU representative is needed.
- Separate Anthropic API key for Bare Minimum.
- Domain and Ghost plan renewals.
