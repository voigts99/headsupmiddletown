# Town meetings: data source notes (Nov 29, 2026, scheduled run)

## Status: blocked, nothing built yet

The task was to find the JSON or iCal feed behind https://www.middletown.delaware.gov/meetings
(EvoGov) and build `/api/meetings` from it. I couldn't reach the town site from this run:

- The cloud sandbox's network proxy refuses `www.middletown.delaware.gov` (HTTP 403 at CONNECT).
  The host isn't on this session's allowed domains.
- The web-fetch tool also refused the meetings page and `robots.txt` (PROVENANCE_REQUIRED).

So I couldn't check robots.txt or the site's terms, and I couldn't see the page's scripts or
network calls. **I didn't guess an endpoint.** Code built against a URL nobody has checked could break,
or could break the site's rules, and this branch is meant to be safe to merge.

## What's already known (from the Nov 23 session)
- The meetings list is rendered by JavaScript. The "Year" view shows every meeting.
- Boards: Council, Planning & Zoning, Board of Adjustment, Police Accountability Committee.
- Agenda PDFs: `/meetingfiles/{eventId}/agendas/{hash}.pdf`. Minutes are posted later.
  Council meetings stream live on YouTube.
- Upcoming: Council Mon Dec 7, 7:30 PM. P&Z Wed Dec 17, 7 PM.

## Options for the owner (pick one)
1. **Allow the domain.** Add `middletown.delaware.gov` to the allowed domains in claude.ai
   (Settings > Capabilities). The next run can then inspect the page and build the endpoint.
2. **Owner finds the URL (2 min).** Open the meetings page in Chrome, press F12, open the Network tab,
   pick Fetch/XHR, then reload. Copy the request URL that returns the meeting list, or copy the
   "Subscribe"/iCal link if the page has one. Paste it into the Project or the next session.
3. **Probe from Cloudflare.** The Worker can reach the town site even though this sandbox can't.
   A temporary `/api/meetings-probe` endpoint on a preview deploy could log the page's script and
   feed URLs. This needs a deploy, so it waits for owner approval.

## Plan once the source is known (unchanged)
- `/api/meetings`: upcoming meetings plus the last ~30 days for Council, P&Z and BoA.
  Fields: title, board, start (ISO), agenda URL, livestream URL. Cached about 6 h with the
  same `json()` and cache pattern as `/api/feed`.
- index.html: put the next 1–2 meetings in "Coming up". Add Town feed posts like
  "Council meets Mon Dec 7, 7:30 PM — agenda posted."
- No automatic agenda summaries. The owner writes and checks summaries by hand.
