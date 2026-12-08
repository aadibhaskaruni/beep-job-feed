# Notes
- Broken: experience ranges used the upper bound, hiding eligible freshers; city aliases and duplicate keys were case-sensitive.
- Fixed `min_years` to use the first number; city aliases now match case-insensitively.
- `dedupe` now compares normalized company/title/city, so casing and URL tracking variants cannot create duplicate listings.
- Added mobile-first “First Mile” UI (`index.html` + `styles.css`) with search/filter, newest-first sorting, source URLs, and fictional-data notice; removed unsupported role/skills copy and fixed card layout.
- The page reads the supplied `data/jobs.json`; run it through a local HTTP server (not `file://`).
- Threw away: no framework/build pipeline or extra dependency; kept the starter’s data and function names.
- User reported `python -m pytest -q`: 3 passed. Live deployment has not been done; deploy the folder as a static site.
- AI prompt used: “Fix the Python feed issues without changing tests, and build a distinct mobile-first fresher-job page with city filtering and search; keep it lightweight and honest about limitations.”
