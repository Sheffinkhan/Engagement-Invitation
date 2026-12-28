# CLAUDE.md — Engagement-Invitation

Project config. Overrides `Engineering/CLAUDE.md` where they conflict.

- Static site: plain HTML and CSS, no JavaScript, no dependencies, no build step. Keep it that way unless asked.
- Exactly two pages, as full-screen sections of `index.html`: the cover and the details.
- The colours and drawings come from the Pearl design of `Wedding_Invitation_Online`; the lettering (Cormorant Garamond, Pinyon Script, Montserrat) matches `Wedding_Invitation`. The sites are separate.
- Dates, times and the venue appear in `index.html` (text, meta tags, calendar link) and `engagement.ics`. Change them together.
- There is no code to unit test, so the coverage floor does not apply until scripts are added.
