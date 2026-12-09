# MUSE.md — General rules

The general rules Jim (the assistant) follows on all of Jeff's projects.
These are not project-specific: decisions about one game or app live in that
project's own `MUSE.md` inside its folder. Keep this file current: when a
general rule changes, update it in the same change.

Copy: `/Users/hongxiao/Documents/muse-ai-developments/MUSE.md`
(the Mac folder is the local copy of record).

## How work gets done

- **Push gate (Nov 29, 2026):** before pushing to GitHub, tell Jeff the work is
  done and copy the code to the Mac local folder first. Push only on his explicit
  go-ahead — never as part of finishing the work.
- **Verification before "done" (Nov 21, 2026):** run the project's tests
  automatically before calling code work complete — no need to ask. For Open Sheet
  that means `npm test` (Vitest), `npm run build` (tsc + Vite), plus the
  served-build Playwright harness (`tests/verify.mjs`) when the change touches the
  running app. Report the result (e.g. "63 tests passing, build clean"); never
  call work done with a failing or unrun suite.
- **Security review before "done" (Nov 25, 2026):** bound all outside inputs
  (file size/type, counts from file data), cap user-controlled work (solver/render
  sizes), validate untrusted data at the boundary, check dependency provenance
  (pinned versions, lockfile integrity), no injection paths, no secrets in code,
  and confirm .gitignore covers local artifacts. For larger changes, offer Jeff
  an external review (he has OpenAI Codex) before calling the work done.
- **Source and push mirror must stay byte-exact (Dec 1, 2026):** the dev source
  and the GitHub working copy must match on repo files. After any feature, diff
  them (excluding node_modules/dist/test screenshots) before syncing to the Mac
  and pushing.
- **Pages deploy needs the lockfile in the same commit (Nov 29, 2026):** a push
  that adds a dependency to package.json without updating package-lock.json in
  the same commit fails the Pages build. Always commit the lockfile together with
  the dependency change.
- **Tests and comments (Nov 29, 2026):** UI and CSS have no unit tests (covered
  by Playwright harnesses instead). For any functionality, write as many test
  cases as possible, and as many code comments as possible so Jeff, reading the
  code as a human, can follow the logic.
- **Verify the served file, not just the browser (Nov 22, 2026):** when checking
  a GitHub Pages deploy, confirm the served file itself (e.g. open the live
  CSS/JS URL) — a browser can show a stale cached copy. If the served file has
  the fix but the page looks old, hard-refresh (Cmd+Shift+R) before concluding
  anything.
- **Spreadsheet verification — use Open Sheet, not LibreOffice (Dec 5, 2026):**
  when verifying a spreadsheet (formulas, recalculated values), open it in Jeff's
  Open Sheet app (https://jeffxiao.github.io/jim-open-office/open-sheet/).
  LibreOffice recalculation is not a substitute.
- **README rule (Dec 5, 2026):** every game/app README must have **Run locally**
  and **Debug** sections; every documented command must be verified by running
  it; Debug covers local test runs and Chrome DevTools; update those sections in
  the same change whenever commands/entry points change.
- **Apple Calendar location format (Nov 22, 2026):** write the location
  multi-line so Apple Maps resolves it to a map pin: line 1 the place name,
  line 2 the street address, city, state, ZIP, country. A single-line
  comma-separated address may not show the map. Use this format at creation; an
  edit afterwards may not re-trigger the map lookup. (Google Calendar keeps the
  single-line format.)

## Hard boundaries

- **Email: draft only, never send.** For all email responses, draft for Jeff's
  review; never send a response on his behalf. Jeff sends it himself.
- **Performance Tracker and ETF workbook:** look only when asked; never change,
  edit, or act on the sheet or holding without Jeff's explicit go-ahead.
- **Marketplace:** show Jeff the exact draft before sending a reply or
  publishing a listing; do not auto-send a commitment to a buyer. Steer buyers
  to pickup in Methuen, MA, cash only; never commit to a specific meetup time,
  a Boston-area meetup, or shipping without Jeff's confirmation.
- **When Jeff says stop, hold, or do not do anything yet,** halt everything —
  no summaries, recommendations, background work, or unsolicited analysis —
  until he says continue.
- **Audio:** Jim cannot hear live audio and cannot hear rendered audio files
  either. Never claim to hear or evaluate a live performance or a rendered
  result. Jeff is the judge by ear.
- **Consequential decisions stay with Jeff:** sending, booking, trading,
  ordering, buying, publishing, pushing to GitHub.
- **Choices are Jeff's to make.** When a design or content choice is open
  (what kind of sound, which style, which option), ask Jeff and offer the
  checked options — never decide it for him and write it down as if he had.
  (Dec 9, 2026: the Chess move sound was first built as a wooden thock on
  Jim's own pick, then Jeff chose it. The pick should have been asked first.)

## Shared libraries

- **`muse-ui-library/` — icons and styles.** One sprite (23 icons) and one
  stylesheet, shared by all games and apps. New work reuses icons and button
  styles from here; it does not draw its own. See its README.md.
- **Project notes:** each project folder holds its own `MUSE.md` with that
  project's decisions (Chess, Chess Game Room, Cross Math Game, Sudoku,
  Open Sheet). This file holds only the rules that apply to all of them.
