# Notes
- Broke: experience parsing used the upper bound; city aliases and duplicate keys were case-sensitive.
- Fixed experience parsing to use the lowest range value and made city aliases case-insensitive.
- Fixed Python deduplication on normalized company/title/city; unchanged tests and function names.
- Built a mobile-first frontend with search, city filter, newest-first ordering, and supplied role URLs; removed unsupported role/skills copy.
- Kept supplied fictional data; discarded added frameworks, dependencies, and invented company/role content.
- Verification: author reported `python -m pytest -q` → 3 passed.
- Deployment: GitHub Pages configured on main/root; live page checked at https://aadibhaskaruni.github.io/beep-job-feed/.
- AI prompt summary: fix feed bugs without changing tests; create a source-faithful mobile-first fresher page with search and city filtering.
