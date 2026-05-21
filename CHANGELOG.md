# CHANGELOG

All notable changes to MashgiachOS will be documented here.

---

## [2.4.1] - 2026-04-30

- Fixed a regression where meat/dairy separation alerts were occasionally firing twice on the same incident (#1337) — traced it back to the event emitter not deduplicating within the 500ms window
- Rabbinic sign-off tokens now expire at 72 hours instead of 24 after several complaints from mashgichim working multi-day kashering events
- Minor fixes

---

## [2.4.0] - 2026-03-12

- Overhauled the seasonal kashering scheduler to actually handle the edge cases around Pesach prep windows overlapping with standard monthly cycles (#892) — this was a long time coming
- Added surface interaction logging for shared-use appliances (steamers, combi ovens) so the audit trail captures utensil contact events, not just zone crossings
- Immutable audit log entries now include the supervising body's certification ID in the metadata block, which a few hotel clients needed for their OU paperwork
- Performance improvements

---

## [2.3.8] - 2026-01-09

- Patched the ingredient interaction tracker to correctly classify bishul akum exceptions when the facility has a standing rabbinic waiver on file (#441)
- Dashboard no longer hangs when loading appliance history for kitchens with more than ~800 tracked surfaces — turned out we were fetching way too much on initial render
- Minor fixes

---

## [2.3.5] - 2025-07-22

- Rewrote the real-time zone crossing alerts from polling to a proper event-driven model; latency on meat/dairy boundary violations dropped considerably in testing
- Added bulk import for appliance manifests so new hotel onboarding doesn't require entering every oven and prep station by hand
- The surprise inspection report PDF now includes a timestamped chain-of-custody section per request from a few clients who were getting pushback from their certifying agencies