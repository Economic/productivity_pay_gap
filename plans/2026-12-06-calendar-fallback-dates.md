# Plan: Fallback release dates for the calendar's year-end gap

Date: 2026-12-06

## Problem

The Scheduled data update failed on December 6, 2026 with "Calendar has no upcoming Employment Situation release or next-day follow-up." The BLS iCalendar feed (`bls.ics`) covers only January 3, 2025 through December 30, 2026. Its last Employment Situation date is December 4, 2026. BLS has already published its 2027 dates on its schedule web pages, but not in the feed. A Calendar refresh fails the same validation, so the calendar can't be repaired until BLS updates the feed.

While the check fails, it also blocks the builds the saved calendar still knows about: Productivity and Costs on December 8 and CPI on December 10. The gap will come back every December. The BEA feed already runs into mid-2027.

## Goal

Keep scheduled builds working when an agency feed has not yet listed next year's dates. Tell the maintainer clearly and early when a release is about to run out of dates, and what to do about it.

## Decisions made

- Add a hand-kept file, `.github/release-dates-fallback.json`, with dates copied from the agency schedule pages. Each release lists its source page and its dates as Eastern local times (`"2027-01-08 08:30"`). This matches how BLS publishes them and avoids hand-written UTC offsets.
- Calendar refresh merges the fallback dates with the downloaded feeds. The feed is authoritative: a fallback date is used only when the feed lists no dates for that release in that Eastern calendar year. When BLS adds 2027 to the feed, the 2027 fallback dates stop being used without any edit, and rescheduled dates in the feed win.
- The fallback file can cover any of the five releases, BEA included, but this PR adds only the 36 BLS dates for 2027:
  - Employment Situation: Jan 8, Feb 5, Mar 5, Apr 2, May 7, Jun 4, Jul 2, Aug 6, Sep 3, Oct 8, Nov 5, Dec 3
  - Productivity and Costs: Feb 4, Mar 4, May 6, Jun 3, Aug 5, Sep 2, Nov 4, Dec 7
  - Consumer Price Index: Jan 13, Feb 11, Mar 10, Apr 13, May 12, Jun 10, Jul 14, Aug 11, Sep 14, Oct 14, Nov 10, Dec 10
  - All at 8:30 a.m. Eastern, from the BLS release schedule pages, checked December 6, 2026.
- An invalid fallback file (unknown release, bad timestamp, wrong shape) fails the Calendar refresh, which keeps the previous saved calendar. Same behavior as a bad feed.
- Clearer messages:
  - **Exhaustion error** (daily check and refresh): name the release, its last known date, the year whose dates are missing, the agency schedule page for that year, and the fix: add the dates to the fallback file, merge, then run Calendar refresh.
  - **Early warning** at Calendar refresh: when any release's last known date is within 45 days, emit a GitHub warning annotation and a step summary section. It says the same things as the error, before anything fails. The weekly refresh gives about six warnings before the gap.
  - **Notices** at Calendar refresh: which fallback dates were used, and when a feed now covers a year that the fallback file also covers, so the old entries can be removed.
- The daily check also emits the early warning as an annotation, so the failing or passing daily run shows it too.
- When the daily check or Calendar refresh fails on GitHub, the script also emits the reason as an error annotation. Before, the run page showed only "Process completed with exit code 1" and the reason was buried in the step log.
- Keep the security boundaries. The fallback file is read only by the read-only refresh job from the trusted checkout. The writer job, the calendar branch, and the publish job don't change.
- No changes to calculations, data, the build schedule, or notification rules.

## Open questions

- **Email on early warning.** GitHub warning annotations don't send email. Only a failure does. The refresh PR description would be a more visible place for a "calendar runs out soon" line, but the line comes from the `next` command whose format the PR tests pin down. Default: leave the PR description alone in this PR, and revisit if annotations prove too easy to miss.
- **Warning window.** 45 days gives about six weekly warnings. Default: 45.

## Implementation phase

1. Add the fallback file and the merge logic in `.github/scripts/release-calendar.py`. Validate the file. Rewrite the exhaustion error.
2. Add early warnings and notices to `refresh` and `due`.
3. Add offline tests: merge rule (feed year wins, fallback fills a missing year), invalid fallback file fails the refresh and preserves the saved file, warning window, error text, and a check that the committed fallback file parses.
4. Update MAINTAINING.md: the fallback file, when and how to update it, and the new messages.
5. Run the calendar tests, commit, run the checkpoint review, push, and open a PR. After merge, the maintainer runs Calendar refresh on `main` (dry run first) to save a schedule that includes the 2027 dates.

## Risks

- **Hand-copied dates can be wrong.** The feed overrides them as soon as it covers the year. Until then, a typo shifts one build. The next-day follow-up and the manual `refresh` remain as backstops.
- **BLS reschedules a 2027 release before the feed lists 2027.** The fallback date goes stale. Same backstops. Lapses in appropriations have done this before.
- **Timing for December 8.** The Productivity and Costs build on December 8 at 2:27 p.m. Eastern needs this PR merged and a Calendar refresh run before then. Otherwise run `refresh` by hand that day.

## Validation and results

- Added `.github/release-dates-fallback.json` with the 36 BLS dates for 2027. Checked them against tables scraped from the three BLS schedule pages on December 6, 2026. All match.
- `release-calendar.py` merges fallback dates per release and Eastern year, checks for exhaustion before dropping past dates, so errors name the last known date, and returns notices and warnings for the run summary and annotations. Workflow files, permissions, the calendar writer, and the publish path are unchanged.
- Added 11 offline tests: replay of the December 6 failure without fallback dates, the same feeds with fallback dates, feed-year override, Eastern daylight saving, the warning window, invalid or missing fallback files preserving the saved calendar, the committed file, CLI stdout and annotations, and escaping. All 38 calendar tests and the calendar writer tests pass.
- End to end against the real BLS feed (downloaded once by hand) and the live BEA feed, writing only to a scratch file: refresh succeeds, reports the three fallback notices, and gives "Next scheduled update: December 8, 2026, 2:27 PM EST, Productivity and Costs release."
- The new code run on today's saved calendar fails with the new message naming December 4, 2026, the missing 2027 dates, the Employment Situation schedule page, and the fallback file.
- Checkpoint review 793 found one issue: the committed-file test rejected BEA fallback dates. Fixed. Per-commit reviews passed.
- After merge: run Calendar refresh on `main`, dry run first, before the December 8 build at 2:27 p.m. Eastern.
