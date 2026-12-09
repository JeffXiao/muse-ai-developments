# MUSE.md — Sudoku

Project-specific decisions for Sudoku. General rules live in the top-level
`MUSE.md` under `muse-ai-developments/`.

- Live: https://jeffxiao.github.io/sudoku/ — repo JeffXiao/sudoku. Artifact
  "Sudoku", slug `sudoku`.
- 9×9, four difficulties, generator verifies exactly one solution. Landing
  page (Daily/Practice cards, Register at bottom), same registration gate and
  Daily calendar flow as the Cross Math game.
- Tests: 192/192, only behind `#/tests` — players must never see the test cases.
