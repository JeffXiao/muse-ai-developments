# MUSE.md — Chess game

Project-specific decisions for the Chess game. General rules live in the
top-level `MUSE.md` under `muse-ai-developments/`.

- Live: https://jeffxiao.github.io/chess-game/ — repo JeffXiao/chess-game.
  Artifact "Chess", slug `chess`.
- **Dec 9, 2026: GitHub-only and player vs computer only.** No mode selector,
  no Share icon, no New game icon. Reset stays. Online two-player play lives
  only in the Chess Game Room. The Dec 7 share + two-player GitHub push stays
  held and must not go to GitHub.
- Difficulties Easy/Medium/Hard/Expert; icon-only buttons; EN/中文 globe menu
  persisting in localStorage; Hint shows only the player's next move.
- **Pieces (Dec 9, 2026):** black-and-white set cut from a checkerboard photo
  Jeff sent. Sources in `~/workspace/checker-pieces/`; saved set in
  `~/workspace/your_files/chess-pieces-black-white/` (+ zip). All pieces
  shifted up 7px; both kings 8px shorter. Earlier sets saved, not live: matte
  gray in `~/workspace/gray-pieces/`, glossy 3dicon in `~/workspace/3dicon-pieces/`.
  Pieces are PNG, not SVG; Jeff asked Dec 9 whether they are SVG and did not
  ask to convert them.
- **Sound:** Jeff chose the wooden thock Dec 9, 2026 — a clearly audible
  thock after every move (player and computer), heavier on captures, chime
  for check/checkmate. Respects the sound/mute toggle, default on.
- **Icons:** reuse the exact icons and button styling from the shared
  `muse-ui-library/` — do not draw new ones.
