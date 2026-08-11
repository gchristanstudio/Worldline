# Worldline
 
A single-page tool that shows what time it is for everyone you're trying to schedule with, all at once, so you stop doing timezone math in your head.
 
<img width="1568" height="760" alt="image" src="https://github.com/user-attachments/assets/200962b6-0541-4d3f-90f1-e05a18be620f" />

**[Try it](https://raw.githack.com/gchristanstudio/Worldline/main/Worldline.html)**. It's one HTML file, just open it in a browser. No install, no server, nothing to break.
 
## Quick start
 
There's nothing to install. Download `Worldline.html` and double-click it, or open it from the browser's file menu. That's the whole quick start.
 
## Features
 
- Drag one slider, see everyone's local time update live, color-coded so you can tell at a glance if it's a decent hour for them
- Set working hours per person instead of assuming everyone's on a 9-to-6 schedule
- "Find a good time for everyone" scans the day and suggests a few windows that work best
- One click copies a ready-to-paste "Proposed time: Name (Timezone): Day, Time" message for Slack or email
- Full timezone search (every zone the browser knows about, not just a shortlist)
- Your people list is remembered automatically, and you can copy a shareable link to send your list to someone else
- Enter key adds a person, so you don't have to reach for the mouse
## Running it locally
 
There's no local dev setup because there's nothing to build. It's a single `.html` file with inline CSS and JS, no dependencies, no `npm install`. Open it in any modern browser (needs `Intl.supportedValuesOf` for the full timezone list; Chrome, Edge, and recent Firefox all have it, older browsers fall back to a shortlist of about 30 common zones automatically).
 
If you want to host it somewhere so the "copy shareable link" button actually makes sense across devices, just drop the file on any static host (GitHub Pages, Netlify, whatever). It doesn't need a backend.
 
## How it works
 
The trickiest part was avoiding a real backend or timezone library. The trick: JavaScript's `Date` constructor builds a date at midnight in your browser's own timezone when you don't pass a `Z` or offset. So I anchor everything off your local midnight, then use `Intl.DateTimeFormat` with a `timeZone` option to read that same instant back out in anyone else's zone. It handles DST correctly for free because the browser's `Intl` implementation already knows the DST rules for every zone, so I don't have to.
 
The "find a good time" feature is just a brute-force scan: check every 30 minutes of the day, score how many people land in "good," "okay," or "bad" hours based on their own working-hours setting, and return the top few non-overlapping windows. Nothing clever, just a loop.
 
## Credits
 
Built by me, for me, because I was tired of converting "3pm PT" into four other timezones by hand every time I scheduled something.
 
I used Claude along the way, mainly for debugging a DST-related bug where everyone's time except mine was drifting by an hour on certain dates, and for most of the actual CSS and visual styling, since left to my own devices this would've been black text on a white background with default browser buttons. The timezone conversion logic, the slider behavior, and the overall feature decisions are mine.
 
## Notes on what's rough
 
- No dark/light toggle, it's just dark (personal preference, not a decision)
- "Good time" scoring is still fairly simple, working hours per person but no concept of actual weekends or holidays yet
- Editing someone's working hours uses a plain `prompt()` popup instead of a proper form, because building a modal felt like more effort than it was worth for v1
 
