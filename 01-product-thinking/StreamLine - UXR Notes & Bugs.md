Role: You are a Lead Product Manager. You have been provided with raw user
interview notes and bug reports.

Task: Perform a thematic synthesis of the provided data into a professional
"Product Health & Insights Summary." Your goal is to transform raw, fragmented
data into an executive-level overview.

Instructions for Output:
- Executive Summary: a 3-sentence summary of overall product health, focusing on
  the tension between technical stability and the user experience.
- Thematic Synthesis: group all issues into logical categories (e.g., Technical
  Stability, Discovery/UX, Algorithmic Curation, Platform Sync). Do not use raw
  data tables. For each category, give a concise narrative summary, then use
  bullet points to list specific pain points with their severity
  (Critical / High / Medium / Low).

Constraints:
- Do NOT include a "Roadmap" or "Actionable Recommendations" section.
- Synthesize recurring issues rather than listing every individual bug report.
- Maintain a professional, objective, analytical tone.
- Aggregate low-priority items into a single line titled "Minor Technical Debt."

Input Data:
USER RESEARCH NOTES
UXR-01 · Priya, 34, heavy viewer (14 yrs)
"I open the app, scroll for like twenty minutes, and close it without watching anything. There's 15,000 titles but nothing I actually want. I ended up going back to a DVD."
UXR-02 · Marcus, 41, film buff
"The 'Because you watched' row is a joke, it recommended three more action sequels because I watched one. I'm not a genre, I'm a person. I miss when a human curator would surface a hidden gem."
UXR-03 · Aisha, 27, casual
"Honestly I just re-watch the same four comfort shows. Discovering anything new feels like a chore, so I don't."
UXR-04 · Tom, 52, lapsed subscriber
"I cancelled last year. It became a warehouse. Volume went up, quality of my evenings went down. A competitor emails me two hand-picked films a week and I watch both."
UXR-05 · Dana, 30, power user
"The autoplay trailer starts blasting before I've even read the title. I've muted my whole TV because of it. Five times in one session last night."
UXR-06 · Ken, 38
"I added a film to My List on my phone on the train. Got home, opened the TV app, gone. Not there. So I never found it again."
UXR-07 · Lucia, 45
"Search is useless unless I know the exact title. I typed 'slow quiet French drama' and got a Fast & Furious film. How?"
UXR-08 · Raj, 29
"It froze on the loading spinner for a full minute, then kicked me to the home screen. I gave up and opened YouTube."
UXR-09 · Beth, 60
"Everything on the home screen is loud and new. I want 'quiet Sunday' or 'something my book club would like'. There's no way to browse by mood."
UXR-10 · Sam, 33
"I trust a recommendation from a friend more than the algorithm. The algorithm just wants me to keep scrolling, not to actually find something good."
UXR-11 · Nadia, 48
"I paused a documentary at 40 minutes on my tablet. Next day on the TV it started from zero. Couldn't find where I was. Never finished it."
UXR-12 · Older focus group (aggregate)
"Three of six participants said the sheer number of choices made them anxious and they'd rather someone 'just tell me what's good tonight.'"
BUG REPORTS
BUG-1042 · Sev: High
Playback drops to home screen after ~60s buffering on Smart TV app (Samsung Tizen 2021+). Repro 7/10. Users report "gave up, switched app."
BUG-1058 · Sev: Critical
"My List" / watchlist does not sync between mobile and TV. Items added on one device do not appear on another. 340+ support tickets this quarter.
BUG-1061 · Sev: High
Resume-playback position not saved across devices; title restarts at 0:00 on a different device. Top driver of "couldn't finish" complaints.
BUG-1077 · Sev: Medium
Autoplay trailer audio plays at full volume ignoring the user's last volume setting; no way to disable autoplay in settings.
BUG-1080 · Sev: Medium
Search returns irrelevant results for natural-language / descriptive queries; only exact-title matching works.
BUG-1091 · Sev: High
"Because you watched" recommends near-duplicate titles from the same franchise; low diversity, users flag as "repetitive."
BUG-1099 · Sev: Low
Subtitle timing drifts ~2s out of sync on titles longer than 90 min. Intermittent.
BUG-1104 · Sev: Low
Cover-art thumbnails occasionally fail to load on slow connections, showing grey placeholders on the home rows.
BUG-1110 · Sev: Medium
App cold-start time on older TVs averages 11s; users perceive the app as "slow to open."
BUG-1121 · Sev: Low
Continue Watching row shows already-finished titles for up to 48h after completion.
