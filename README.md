# Worldline
 
A one-page utility that enables you to see what time it is for all the people you are trying to schedule with (all at once) so that you can stop mathing in your head.
 
<img width="1568" height="760" alt="image" src="https://github.com/user-attachments/assets/200962b6-0541-4d3f-90f1-e05a18be620f" />

**[Try it](https://raw.githack.com/gchristanstudio/Worldline/main/Worldline.html)**.
 
## Quick start
 
There's nothing to install. Download Worldline.html and just open using the browser file or just click the live link.
 
## Features
 
- Slide a slider and watch everyones local time in an instant update live (in color, so you can check if it's a decent hour for them)
- Assign working hours per person instead of assuming a 9 to 6 work day for everyone
- "Find a time that works for all" provides you the options to select few best slots from that day
- One click copies to clipboard a message "Proposed time: Name (Timezone): Day, Time" that can be pasted in Slack or email
- Full timezone search
- Your people list is remembered automatically, and you can copy a shareable link to send your list to someone else
## Running it locally
 
No local dev setup, because there's nothing to build. It's a single . An inline CSS, JS (and fewer dependencies, no npm install) version of the svelte page in an index. In any modern browser open it (needs Intl. This full timezone list is only supported by supportedValuesOf`, and currently it exists in Chrome, Edge and some recent Firefox versions only (older browsers fall back to a shortlist of around 30 common zones without any problems, i think).
 
## How it works
 
The trickiest part was avoiding a real backend or timezone library. Luckily for me, JavaScript has a constructor called `Date`. The only problem was that constructor builds a date at midnight in your browser's own timezone when you don't pass a `Z` or offset. So I had to anchor everything off your local midnight, then use `Intl.DateTimeFormat` with a `timeZone` option to read that same instant back out in anyone else's zone. It handles DST correctly for free because the browser's `Intl` implementation already knows the DST rules for every zone, so I don't have to. Yay.
 
The "find a good time" feature is just a simple brute-force: check every 30 minutes of the day, score how many people land in "good," "okay," or "bad" hours based on their own working-hours setting, and return the top few non-overlapping windows. Nothing clever, just a loop. Not the most efficient, but hey it works. 
 
## Credits
 
Built by me, for me, because I was tired of converting "3pm PT" into four other timezones by hand every time I scheduled something.
 
I used Claude along the way, mainly for debugging a DST-related bug where everyone's time except mine was drifting by an hour on certain dates, and for most of the actual CSS and visual styling, since left to my own devices this would've been black text on a white background with default browser buttons. The timezone conversion logic, the slider behavior, and the overall feature decisions are mine.
 
## Notes on what's rough
 
- No dark/light toggle, it's just dark (personal preference, not a decision)
- "Good time" scoring is still fairly simple, working hours per person but no concept of actual weekends or holidays yet
