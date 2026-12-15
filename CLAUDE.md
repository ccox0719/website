# In the Word — overview site

A one-page product site introducing three Scripture apps by the same author. It is plain static HTML (`index.html`, with inline CSS and JS) and has no build step.

- Live: https://in-the-word-apps.netlify.app
- Netlify site id: `881f206e-ffc3-4b05-8146-8bf75374520c`. Deploy with `netlify deploy --prod --dir .` from this folder.
- Repo: `iowacyp/in-the-word` (private), branch `main`. Commit and push only when the user asks.

## The three apps (facts to keep accurate)

| App | Tagline | Accent | URL | Notes |
|---|---|---|---|---|
| Daily Lite | "Read." | amber | https://dailylite.netlify.app | Morning/evening daily readings |
| Daily Mercies | "Reflect." | plum | https://devobase.netlify.app/daily-mercies | Requires sign-in. The phone shown on the page is a CSS mock ("To Know Him", John 17:3) |
| Treasured | "Remember." | olive | https://treasured-word.netlify.app (share the `/listen` link with others) | Hands-free audio Scripture memorization (Memory Drive / Memory Walk), BSB, starts with Psalm 23. Only the owner records narration; `/listen` is listen-only |

## Current page (`index.html`)

- Parallax: elements marked `data-speed` move through the CSS `translate` property. Reveals use separate `translate` and `rotate` properties so the two never conflict.
- Section background colors change through `data-bg`, with reveal-on-scroll.
- On screens under 860px, parallax is scaled down to 0.35. Reduced motion is respected.
- Sections:
  - hero with three phones
  - one product section per app, each with feature chips and specs
  - "Hear the narrator" (`audio/verse.mp3`)
  - Better together
  - Install tabs that detect iPhone or Android
  - Share button
- Assets:
  - `shots/dailylite.jpg` and `shots/treasured.jpg` are real screenshots
  - `icons/*.png` are the app icons
  - `audio/verse.mp3` is a Treasured narration sample

## Next task: restyle toward the iowacyp.com "product look"

The user likes the look of https://iowacyp.com (their own site; repo `iowacyp/website`). Borrow its style, not its content.

- **Type:**
  - Headings use "League Spartan": bold, and in heroes uppercase with wide letter-spacing.
  - Body text uses "Source Sans 3".
  - Section headings are centered, in bold dark navy (around `#1e2a3a`), with a muted subline.
- **Background:** cream (`#faf7f0`).
- **Nav:**
  - a solid deep-green bar with a gold underline on the active link and a white round logo badge
  - optionally a thin announcement bar above it
- **Hero:**
  - a full-bleed photo or video with a dark overlay
  - centered uppercase headline and a short subline
  - a pale-gold pill button (around `#f5dca0`, dark text) beside a white outline pill
- **Feature panels:**
  - nearly full-width media panels with about 24px rounded corners
  - a centered frosted-glass card (`backdrop-filter: blur`, translucent dark) on each panel
  - each card holds a small gold uppercase eyebrow, a big uppercase headline, a line of copy and two pills
- **Cards:**
  - photo or screenshot cards with large rounded corners and white bodies
  - soft shadow, in a three-column grid
- Keep the parallax and the smooth transitions, but make them quieter so they match this calmer style.
- Each app should still read as a "product", and each can keep its own accent color inside this shared system.

## Constraints

- Don't put private devotional content from Daily Mercies on the page, and don't get around its sign-in to capture screenshots. Use mocks instead.
- No API keys or secrets in this repo. Never commit `.netlify/`.
- The DevoBase and DailyLite repos (`ccox0719/*`) have open "More apps" PRs (#20 and #1). Don't push to their `main` branches without approval.
