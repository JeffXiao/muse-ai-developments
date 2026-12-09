# MUSE.md — Cross Math Game

Project-specific decisions for the Cross Math Game. General rules live in the
top-level `MUSE.md` under `muse-ai-developments/`.

- Live: https://jeffxiao.github.io/number-board-game/ — repo
  JeffXiao/number-board-game. Artifact "Cross Math Game", slug
  `shu-xue-shi-zi-mi`.
- Random arithmetic crosswords (Easy/Medium/Hard/Expert), timer, hints,
  drag-and-drop, undo. Results never prefilled; at most one prefilled number
  per equation, must be an operand; 5 mistakes ends the round.
- Daily goes straight to today's game while unfinished; calendar only when
  today is done. Register (name, localStorage only, no duplicates) gates
  Daily and Practice — no name, no play.
- Tests: 176/176, only behind `#/tests` — players must never see the test
  cases (Jeff, Dec 3, 2026).
- WeChat Mini Game rebuild: on hold since Dec 7, 2026 — no registration,
  filing, or build work. Decision brief at
  `~/workspace/goals/number-board-game-code-rewrite/files/wechat-mini-game-decision-brief.md`.
