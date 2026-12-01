# 🎄 Forcier Family Christmas Day

Sign-up site for Christmas Day: 12/25 @ 11:30am, 56 Old Fort Ln, Dunbarton, NH.

- Each visit picks a new Christmas-movie theme (🎞️ button to shuffle, or `?theme=griswold|elf|grinch|homealone|polar|wonderful|diehard|sadtree|frosty|hallmark|rudolph|carol|miracle|puppets`)
- Claim, change, release, or add dishes; RSVP with adult/kid counts
- "Is Die Hard a Christmas movie?" live family poll (`xmas_votes`, one vote per device)
- Add to Calendar (`christmas.ics` for Apple/Outlook with a day-before reminder, or Google Calendar)
- No theme repeats within 10 views (per device)
- Theme gadgets build up from zero on every visit (tap to replay); one-time "every dish is covered" celebration
- Extras (extras.js): secrets tracker (7 secrets), shake for a snow globe, rare falling treasures to catch, Director's Cut (hold 🎞️), 12 Days banners (Dec 13–24), Christmas Eve Santa tracker, Christmas-morning gift wrap, ugly sweater mode
- Sign-ups v2: several people per dish with "How many" (×2), "1 of 3 → Covered", hosts' dishes locked (xmas_claims table, enforced by RLS)
- Live updates via Supabase Realtime: "X just signed up for Y" + gold highlight (falls back to polling)
- 📝 My list: personal packing checklist; pops up on Christmas morning after unwrapping
- 8th secret: tap the countdown days 3× → "Yes, Virginia" (1897 Sun editorial, virginia.html)
- Sticky jump bar (Food · RSVP · Walk, plus Debate in the Die Hard theme)
- Live countdown, directions button, and walk forecast (unlocks ~16 days out, via Open-Meteo)
- Sign-ups are stored in Supabase (`xmas_items`, `xmas_rsvps`) and refresh automatically every few seconds
- 3 hidden secrets 🤫

Plain static HTML/CSS/JS, no build step. Host it on GitHub Pages from the repo root.
