# Beep Engineering Hiring Task — Job Feed

A small Python job-feed cleanup module plus a mobile-first static frontend for the supplied fictional listings.

- **Live site:** https://aadibhaskaruni.github.io/beep-job-feed/
- **Public source:** https://github.com/aadibhaskaruni/beep-job-feed

## What is included

- Fixed the supplied Python feed behavior without changing the provided tests or existing function names: experience ranges use the lowest listed value; city aliases match case-insensitively; duplicate company/title/city combinations are removed case-insensitively.
- Frontend track: responsive fresher-oriented feed with keyword search across role/company, city filter, newest-first ordering, and each supplied job URL as a “View role” link.
- Separate index.html and styles.css; the page reads the original data/jobs.json and does not invent role descriptions, skills, or company facts.
- NOTES.md records what broke, what changed, and what was discarded (within the 10-line limit).

All companies and listings in the starter dataset are fictional. The frontend is a static page; the backend track/API was not implemented.

## Run and verify

Run tests from the repository root:

    python -m pytest -q

The author ran this locally and reported 3 passed. To view the frontend locally, run python -m http.server 8000 from the repository root and open http://localhost:8000/ (the JSON fetch needs HTTP, not file://).

## Repository layout

- jobfeed/feed.py — feed loading, city normalization, experience parsing, fresher filter, and deduplication.
- tests/test_feed.py — original tests, unchanged.
- data/jobs.json — supplied fictional job data (325 posts).
- index.html, styles.css — static frontend.
- ISSUE.md — supplied task issue; NOTES.md — implementation notes.

## AI-use disclosure

AI assistance was used to debug the Python feed and develop/review the frontend. Prompt summary: fix the supplied feed bugs without editing tests or renaming functions; implement a distinctive mobile-first frontend with fresher feed, city filter, and search; use only ZIP-provided job details and preserve the supplied role URLs; document changes and discarded work within the required NOTES.md limit. The detailed prompts can also be pasted into the submission form as requested by the task.
