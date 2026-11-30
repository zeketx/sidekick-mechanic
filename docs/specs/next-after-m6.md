# Spec: maintenance schedule and trouble-code lookup (next after M6)

Owner: Product Lead · Tool: T3 Code (Engineer builds) · Mode: HARD (adds a new vehicle-fact surface and touches the answer contract, where a wrong citation costs trust) · Needs Zeke's yes: each build PR before merge, any deploy (preview first), and any paid eval run.

Revision 2, 2026-11-29: updated after Engineer's fresh-eyes review. The slot is now #173 only, and #172 is parked (D2).

**Status: APPROVED by Zeke, 2026-11-29.** #173 is the next build slot, #172 is parked, and the donor ECU is OBD-II. Spec approval doesn't approve a merge or a deploy.

Issues: [#172](https://github.com/zeketx/sidekick-mechanic/issues/172) (schedule), [#173](https://github.com/zeketx/sidekick-mechanic/issues/173) (code lookup). Roadmap: "Next after M6" in `ROADMAP.md` (merged in #179). Do not start until M6 ships.

## Problem

In the garage, Zeke has two questions the chat answers poorly today: "what's due?" and "what does this code mean?" Both answers sit in the manuals, but finding them means scrolling a 1,959-page PDF on a phone. Forum answers are quick but untrustworthy for a swapped truck. This slot gives each question its own screen. Every value on those screens cites a manual page, and when the loaded books don't cover something, the screen says so.

What we have to work with (from `docs/MANUALS.md`):

- `2jz-ge-rm` is ingested and searchable through the FTS5 index. It's a mixed compilation: pp. 1–740 are stamped "2004 LEXUS IS300 (RM1054U)", and pp. 741–1959 are stamped "2005 LEXUS IS300 (RM1140U)" (Engineer's local check, 2026-11-29). `docs/MANUALS.md` lists it as RM1054U only, and the first build PR corrects that entry.
- `is300-engine-wiring` (EWD451U) is also ingested. It covers the engine harness only and is not a source for intervals or code meanings.
- `lj78-wiring` (EWD117F) is blocked: AES-encrypted and image-only.
- No LJ78 chassis FSM is in the inventory. Axles, transfer case, steering, brakes and body intervals therefore have no source today.

## User stories

Stories 1–3 (schedule) are parked under D2 and kept here so we can pick them up later. Stories 4–5 are this slot.

1. **Schedule from the book.** Zeke opens the app on his iPhone before a weekend job and wants the engine service items RM1054U lists, so he can plan from the book instead of from memory. (#172 MS-1)
2. **Know which book an interval came from.** He wants each row tagged with its source, so he never mistakes an IS300 engine interval for an LJ78 chassis interval. (#172 MS-2)
3. **See the gaps.** He wants chassis and body items shown as "no source loaded" instead of missing or guessed, so he knows what he still has to look up himself.
4. **Type a code, get the page.** With a code from his OBD-II scanner, he types it at the truck and gets the meaning, the cited page, and the next diagnostic step from that page. (#173 TC-1)
5. **Honest miss.** If the code isn't in the loaded manuals, or he mistyped it, he gets a plain "not in your manuals" or "check the characters", never a guess. (#173 TC-2)

## Acceptance criteria

Schedule (parked, D2)

- Every row that shows an interval carries `doc_id` and page from `docs/MANUALS.md` and shows the interval exactly as printed on that page: the same units, and both time and distance when the book gives both. No conversion and no rounding.
- Tapping a row's citation chip opens that exact page in the existing citation page viewer (`CitationPageView`, backed by `/manuals/{doc_id}/pages/{page}.png`).
- Each row shows a source label: "2JZ-GE engine · RM1054U".
- A fixed "Chassis and body" group lists each item with no value and the state "No source loaded: needs an LJ78 factory service manual." It never shows a number. The item names in this group come from a reviewed list that is committed with the code (see decision D4), not from the model.
- The schedule data is extracted once, reviewed, and committed with doc ID and page per row. It is not generated live by the LLM. A test fails if any committed interval value is missing from its cited page's text, using the same rule as `spec_guard.py`.
- The schedule list renders with no network once installed. The cited page image opens offline if it was cached before; otherwise the viewer shows the existing offline error.

Code lookup

- Lookup uses a committed, reviewed code-to-page table (code, printed detection item, `doc_id`, page, first diagnostic step), extracted once the same way as the schedule data, not generated live. A test fails if any row's code or printed text is missing from its cited page's text.
- Input grammar: one letter from P, B, C or U followed by 4 hex digits. Only case and whitespace are normalized. Leading zeros are not stripped, so P011 is malformed, not P0011.
- A hit shows the detection item as printed, the first step of that code's diagnostic procedure quoted with its citation, and at least one citation chip (doc ID + page). Tapping the chip opens that page. Results are labeled "IS300 ECU codes (OBD-II)" (D1).
- Each code row records the book its cited page is stamped with, RM1054U (2004) or RM1140U (2005), and shows it on the citation chip. A stamped page must match its stamp. An unstamped page takes the range rule: pp. 1–740 are RM1054U and pp. 741–1959 are RM1140U. The row records whether its book came from a stamp or from the range. A test fails on a mismatch, and a fixture exercises that test (D6).
- A well-formed code that is printed in the manual but isn't a reviewed row (for example ABS/VSC sensor-check codes, or a P code mentioned in passing) returns a "mentioned" state: "Mentioned on p. N, but not a reviewed code entry. Open the page to read it." Each page opens the viewer. No meaning, cause or step is shown. Today there are 22 such codes (D8).
- C codes from the IS300 ABS/VSC ECU (PDF pp. 622–738) are included and labeled with their system, e.g. "ABS/VSC" (D7).
- An optional plain-words line may be added under the printed text. If it is, the existing spec guard runs on it: any torque, pin, wire color or other value not on the cited page is dropped, and the reply says so.
- A code that isn't in the loaded manuals returns a refusal with `not_found_in_manual`, worded "Not in your loaded manuals (IS300 repair manual, RM1054U/RM1140U)." No meaning, cause or test step is shown.
- Malformed or partial input gets "Check the characters and try again." No match is attempted on fragments.
- Golden eval: add code-lookup cases next to `dtc-p0011` (p. 244), with at least one known hit, one known miss and one malformed input. Engineer pre-verifies expected pages by FTS, and Zeke spot-checks them. Report recall and the honest-miss rate from the eval harness. No target numbers are set until the first run.
- Latency: a code lookup, including any plain-words line, returns in p95 ≤ 8 s (the `AGENTS.md` backend bound), measured with the existing eval runner (D5).

## Edge cases

- The same service appears in more than one section or at more than one interval: show every cited row, not a merged one.
- Twelve DTC monitor-matrix pages in RM1054U are scans with no text layer (PDF pp. 210–215 and 528–533, printed DI-19–DI-24 and DI-337–DI-342, per `docs/oxr-manual-extraction.md`). FTS can't see codes that appear only there. Under decision D3, those codes come back as an honest miss with a pointer to the scanned code-table pages. A meaning is never read off the image.
- The same code appears on two pages with different printed detection text: show both rows with their citations. No conflict flag.
- Chassis electrical codes that would need EWD117F: the miss names that manual as blocked.
- Blink codes: out of scope, because the donor ECU is OBD-II (D1).

## Out of scope

Mileage and MPG tracking (parked). Reminders, push notifications or odometer auto-check-off. Smog and emissions readiness (dropped). Reading or clearing codes over the dongle (M8, #44/#45). Intervals or code meanings from forums, generic 70-series lists or online DTC databases. Unblocking `lj78-wiring` or sourcing an LJ78 FSM.

## Open questions

None. Zeke answered both on 2026-11-29.

## Decisions (Product Lead, 2026-11-29, reversible)

- **D1. ECU code set.** Build against the `2jz-ge-rm` OBD-II codes now and label results "IS300 ECU codes (OBD-II)," with the 2004 or 2005 book named per row. **Confirmed 2026-11-29: Zeke says the donor ECU is OBD-II.** Blink codes are out of scope.
- **D2. Schedule parked. Confirmed by Zeke, 2026-11-29.** Engineer's review found that RM1054U's maintenance sections point to the owner's manual supplement and contain no interval table. Engineer's local FTS check on 2026-11-29 confirmed it: "maintenance schedule" hits only pp. 46, 47 and 49, which point to the supplement, and interval phrases return nothing. So #172 would ship with every row showing "no source loaded," so this slot is #173 only. #172 comes back if Zeke OKs adding the IS300 Owner's Manual Supplement as a new doc. Rows would then be engine items only, because IS300 driveline intervals don't apply to the LJ78.
- **D3. Codes found only on scanned pages.** A well-formed code that isn't in the table gets the standard "not in your manuals" miss, plus one line: "RM1054U's code tables on PDF pp. 210–215 and 528–533 (printed DI-19–DI-24 and DI-337–DI-342) are scans we can't search. Open them to check by eye." Each page number opens the viewer. A specific page is named only where a text page index actually lists the code. We don't OCR the pages, transcribe them, or show a meaning. This needs no new data and stays honest. *Revisit if* misses from the golden eval or real use point mostly at those pages. The next step would then be a hand-reviewed list of code IDs and pages from those twelve pages, with Zeke's OK.
- **D4. Chassis and body item names.** Product Lead drafts the list from the M-series roadmap items, with names only and no values or intervals, and Zeke confirms it in his spec review. This applies when #172 returns. *Revisit when* an LJ78 chassis FSM is ingested. Those rows then become cited rows.
- **D5. Latency bound.** p95 ≤ 8 s, the `AGENTS.md` backend bound. With a committed table the lookup itself is local, so the bound mostly limits the optional plain-words line. *Revisit if* that line can't fit. Then show the printed row first and the line after it, rather than loosening the bound.

- **D6. Unstamped pages.** 218 pages have no book stamp, including p. 244. They take the page-range rule. *Revisit if* a stamped page ever contradicts the range.
- **D7. C codes in scope.** "Not in your loaded manuals" would be false for codes that are in the manual, so the 48 ABS/VSC C codes are included, labeled with their system. *Revisit if* Zeke finds the IS300 ABS codes confusing on the LJ78, whose ABS setup differs. They would then be answered as "IS300 ABS/VSC code, may not apply to your truck."
- **D8. Codes that are only mentioned.** These get the "mentioned" state, not "not in your loaded manuals," which would be false. A code can be promoted to a reviewed row later with Zeke's OK. *Revisit if* it confuses him in use.
- **Sequencing (2026-11-29).** The "don't start until M6 ships" gate stands unless Zeke lifts it, and only he can. If he does, the recommended order is PR 1 (docs plus the MANUALS.md and test_manifest fix) first, then PR 2 (backend, no model) after #167, #168 and #169 merge. PR 3 (iOS) waits until #41's project-file edits are committed. Eval cases go into `golden.jsonl` after #167 and #168 merge, so the existing runner measures recall and latency. This spec supersedes the text in issue #173.

Fresh-eyes review: done by Engineer, 2026-11-29. Points 1–7 accepted, with point 7 merged into D3.
