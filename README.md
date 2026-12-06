# Sean & Brittany — Wedding Website

One-page site. Scroll-scrubbed video hero, countdown, story gallery, details, travel, registry, RSVP, FAQ.

## Open it

Double-click `index.html`, or for the smoothest video scrubbing serve it locally:

```
cd website && python3 -m http.server 8000
```

then visit http://localhost:8000. Any static host (Netlify, Vercel, GitHub Pages) works — upload the whole `website` folder.

## The things to edit (top of the `<script>` in index.html)

| Constant | Currently | Set it to |
|---|---|---|
| `RSVP_EMAIL` | `sean@example.com` | Sean's real email. Confirmed RSVPs are emailed here **directly and automatically** via FormSubmit (free, formsubmit.co) — guests never leave the page. **One-time activation:** the very first RSVP triggers an activation email from FormSubmit to this address; click the link in it and every RSVP after that arrives normally (as a tidy table: party, each guest's answer, note). Tip: submit a test RSVP yourself right after launching to trigger and complete activation. If FormSubmit is ever unreachable, the site falls back to opening the guest's mail app pre-filled. |
| `FUND_URL` | empty | The honeymoon fund link — the Contribute button activates automatically once set |
| `WEDDING_DATE` | `2027-07-24T00:00:00-07:00` | Add the ceremony time once decided (countdown target) |
| `RSVP_OPEN` | `false` | `true` when you're ready for guests to RSVP. While `false`, an "Opening soon" veil covers the RSVP search and the search box is disabled. |
| `GUEST_LIST` | 4 sample parties | **The real guest list.** Guests search any name in their party to find their invitation and confirm per guest. Format: `{ party: "Display name", guests: ["Full Name", "Full Name"] }` — one entry per invitation/household. |

## Still marked "coming soon" on the page (per CONTEXT.md)

- Day-of schedule times · RSVP deadline · Travel/lodging details · Our Story blurb
- Gallery currently shows stills from the hero film; swap in engagement/travel photos in `assets/` and update the `<figure>` tags in the gallery
- Couple's headline one-liner (HTML comment placeholder in the Welcome section)

## Notes

- The hero film is a **frame sequence**, not a playing video: `frames/wide/` (1440×810, desktop/tablet/landscape) and `frames/tall/` (540×960 centre crop, portrait phones), 181 JPEGs each, painted onto a canvas as you scroll. This is what keeps scrubbing smooth in both directions and reliable on iOS Safari. `hero.mp4` is only the master the frames are cut from; `poster.jpg` shows until the first frame arrives.
- If you ever swap the film, replace `hero.mp4` and rebuild both sets (then set `FRAME_COUNT` in `index.html` to the number of files produced):
  ```
  ffmpeg -i hero.mp4 -vf "select=not(mod(n\,2)),scale=1440:810:flags=lanczos" -vsync 0 -q:v 7 frames/wide/%03d.jpg
  ffmpeg -i hero.mp4 -vf "select=not(mod(n\,2)),crop=608:1080,scale=540:960:flags=lanczos" -vsync 0 -q:v 6 frames/tall/%03d.jpg
  ```
- Gallery: expanding panels on desktop, a swipe carousel on phones and tablets. Photos are 1200px wide, progressive JPEG — keep new ones around that size.
- Navigation: the current section is highlighted as you scroll; on phones the bar tucks away while scrolling down and returns on the way up.
- Respects `prefers-reduced-motion`: shows a static hero instead of the scrubbed film.
