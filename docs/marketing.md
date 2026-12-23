# Marketing plan: waitlist phase (draft, 19 Dec 2026)

**Goal:** real people who want to use the app join the waitlist and confirm their email.
**Main number:** cost per *confirmed* sign-up. Clicks and likes don't count.
**Rules that always apply:** no fake numbers, reviews or "guaranteed"; health claims cited or softened; no marble count, session length or sessions per week until they're decided; no tracking pixels without a consent banner; waitlist data stays out of AI tools.

## 0. Before spending anything
- [ ] Waitlist on its own domain: `waitlist.joinbareminimum.com` (code done 21 Dec; George to add DNS and turn it on in GitHub, see roadmap).
- [ ] Ghost newsletter sender name, email and reply-to say Bare Minimum.
- [ ] Test sign-up end to end. Labels show in Ghost.
- [ ] Ghost welcome email written (see 5).
- [x] Link tagging (done 23 Dec). Every sign-up gets a `src-…` label in Ghost, plus `cmp-…` if the link has a campaign. There are no cookies: it's read from the link (`?s=` / `?c=`, or `utm_source` / `utm_campaign`) and, failing that, from the referring site. The share buttons add `?s=share`.
- [ ] Ad carousel and video re-cut with no timing claims.

## Links to use
| Where | Link | Ghost label |
|---|---|---|
| TikTok bio | `waitlist.joinbareminimum.com/?s=tiktok` | `src-tiktok` |
| Instagram bio | `waitlist.joinbareminimum.com/?s=instagram` | `src-instagram` |
| Meta ads (Ads Manager → URL parameters) | `s=meta&c={{ad.name}}` | `src-meta`, `cmp-<ad name>` |
| TikTok ads | `waitlist.joinbareminimum.com/?s=tiktok-ads&c=<ad name>` | `src-tiktok-ads`, `cmp-…` |
| A creator | `waitlist.joinbareminimum.com/?s=creator-<name>` | `src-creator-<name>` |
| Email, newsletter, PR | `?s=email`, `?s=press-<outlet>` | `src-…` |
| Friends sharing | added automatically | `src-share` |
| No tag | none | `src-direct`, or a guess from the referrer (`src-instagram`…) |

To see results: Ghost → Members → Filter → Label → `src-…`. Count confirmed members per label each week.

## 1. Organic content (weeks 1–4, free): find the hooks that work
- Post 3–5 short videos a week on TikTok and Instagram Reels, plus 1 carousel a week.
- **Format that works:** George talking to camera, kitchen or gym, 20–40 s, captions on, one idea per video.
- **Content pillars (rotate):**
  1. **Myth-busting:** "You don't need a 6-day split." "You don't need to train to failure." "Soreness isn't the goal."
  2. **The science, one study at a time:** "A meta-analysis found…", with the paper on screen.
  3. **Show the app:** screen recordings of the demo (marble drop, lids popping). Say "coming soon" every time.
  4. **Behind the build:** "I'm an exercise scientist building the app I wish existed." Polls: "What stopped you before?"
- **End every video with** "Waitlist link in bio."
- **Each week, note per video:** 3-second hold rate, average watch time, saves, shares, profile visits and link clicks. The 2–3 best hooks become the ads.

## 2. Paid ads (from about week 3): put money behind proven hooks
- **Meta (Instagram and Facebook):**
  - Run one "Leads/Sign-ups" campaign with Advantage+ audience: UK, ages 22–45, broad targeting.
  - Use 4–6 ads: 2–3 boosted organic videos (partnership ads), the carousel, and the promo video.
- **TikTok:** Spark Ads on the best organic videos, optimised for the sign-up event (or landing page views until a pixel is allowed).
- **Starting budget:** about £20–30 a day, split roughly 2:1 Meta to TikTok.
- **Kill rule:** after about £30–50 spent per ad, pause anything clearly worse than the average cost per sign-up.
- **Scale rule:** raise a winner's budget by about 20–30% every few days, not all at once.
- **Every 2 weeks:** replace the weakest ads with new hooks from organic posts. Ads stop working as people see them repeatedly.
- **Tracking:** without a pixel, judge by UTM sign-ups in Ghost. When you're ready, add a consent banner plus Meta CAPI and the TikTok pixel, and update the privacy page first.

## 3. Small creators (from about week 4)
- **Who:** 5–10 small accounts (5k–50k followers): "lazy girl workouts", busy parents, desk workers, beginner and returner fitness, and physio or PT accounts.
- **The deal:** £100–300 each for an honest video about the problem plus the waitlist link. Labelled **#ad** (ASA rule). No scripted fake reviews.
- **Then:** run their best clip as a partnership ad (needs their permission in the contract).

## 4. Free reach
- **PR:** pitch "An exercise scientist says you're doing too much" to UK health desks (Guardian Well Actually, Men's Health, Women's Health, The i, Metro) and fitness podcasts. Have the 3 papers ready.
- **Communities:**
  - Reddit beginner and bodyweight fitness: help first, link only where the rules allow.
  - Workplace wellbeing leads, university sports clubs and running clubs ("strength for runners").
- **Your network:** past clients, colleagues and the lab. Ask them to share the link, not to sign up out of politeness.
- **Satellite Weekly:** one goodbye email with an *optional* link (never add people automatically).

## 5. Keep the list warm (Ghost)
- **Welcome email (automatic):** thanks, what Bare Minimum is, one reply question: "What's the one thing that's stopped you training before?" Replies are gold research.
- **Every 2 weeks:** one short email: a myth, a study, a build update or a screenshot. Keep it under 200 words.
- **Before launch:** beta invites in small groups. Measure who actually opens the app.
- **Watch:** open rate (healthy lists usually sit around 40%+), replies and unsubscribes.

## 6. Referral (once sign-ups flow)
- The "share with a friend" button already exists.
- Next: a personal referral link, with a real reward that you can actually give, e.g. "invite 3 friends and get into the first beta group". No fake queue positions.

## 7. Weekly scorecard
| Number | Where |
|---|---|
| Confirmed sign-ups (total, this week) | Ghost → Members (label filter) |
| Cost per confirmed sign-up, per channel | Ad spend ÷ Ghost sign-ups by UTM label |
| Sign-up rate on the page (visits → sign-ups) | Plausible or similar, privacy-friendly and cookie-free |
| Confirm rate (sign-ups → confirmed) | Ghost |
| Top answers to "what stopped you" | Ghost labels |
| Email open rate and replies | Ghost |

## 8. Budget split (example: £2,000 over about 8 weeks)
| Item | Share |
|---|---|
| Meta ads | 50% (about £1,000) |
| TikTok ads | 25% (about £500) |
| Creators | 20% (about £400) |
| Tools and kit (mic, light, Plausible) | 5% (about £100) |
Hold back about 20% of the ad money until you know which hooks win.

## 9. Avoid
- Giveaways and competitions (junk sign-ups).
- Big influencers before the hooks are proven.
- Fake numbers, made-up reviews and "guaranteed".
- Claims about how many sets or minutes until the app decides them.
- Buying or importing email lists.
