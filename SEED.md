# Seeded from the completeness restore

`country:us/state:nj/sessions/221/` (11795 bills, 25506 files) was put in by hand on 2026-12-08, before this pair's first run,
from the completeness audit's restore of NJ 221 (`scratch/completeness/restore/nj-221/` on the project SSD).
No old data repo holds NJ 221, so `jurisdictions.py seed` had nothing to copy from.

**What the restore is:** the raw scrapes in `nj-legislation` (the 186 scrapes from
`fcf7121df192fd792d4877a61f999eb10185d72c` to `28b55578db9ffcc0a83aa3b31145c40e0831e1c8`,
2025-11-27 to 2026-10-29), replayed through govbot's formatter (govbot `3f60afc8`, built 2026-11-27)
with `first_seen` filled in. Only the session folder was copied; the restore's `.windycivi/errors/` was not.

**What it holds, and what it doesn't:** all 18,581 actions in it are dated before 2025-11-27 and carry
`first_seen` 2025-11-27, when the raw history begins. None of the later scrapes added an action (they
froze during NJ's lame duck), so this seed is NJ 221 as of about 2025-11-24. Everything after that comes
from this pair's own scraper, starting with its one last run.
