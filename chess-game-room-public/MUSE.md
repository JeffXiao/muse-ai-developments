# MUSE.md — Chess Game Room

Project-specific decisions for the Chess Game Room. General rules live in the
top-level `MUSE.md` under `muse-ai-developments/`.

- Live: https://openoffice.wuaze.com/chess-game-room/ — build
  `chess-game-room-public` only. The Muse artifact is deleted; the GitHub
  repo and Mac copy are archive (Jeff said he will delete the repo himself;
  not confirmed done).
- Landing page: Create a room / Join room buttons only, no chess board at all;
  either choice goes straight to the board.
- Only two players — no spectators, no playing both White and Black on the
  same phone. Icon-only board controls; Room ID is plain text with a copy icon
  (+ hover tooltip). No right panel / Moves list beside the board.
- In-game chat removed Dec 8, 2026 at Jeff's direction (players talk elsewhere).
- Move sound: a short two-note chime when the opponent's move arrives; speaker
  button mutes/unmutes and remembers the choice.
- **Pieces (Dec 9, 2026):** Jeff asked to reuse the same black-and-white
  checker set as the Chess game. The Room chat was given the task and the PNG
  paths; Jeff FTP-uploads once it reports ready.
- **Sync model:** there is no database push. Player B's board polls the server
  about every 1.2 seconds and pulls the new position, so delay is up to about
  a second and a frozen tab misses moves until it reloads.
- **Standing rule:** never announce a move until the browser confirms it is on
  the board — always verify a move on the board itself, never trust a spoken
  move; refresh a stale cloud view first; re-enter only via Return to game,
  never Join again (a re-join can turn into a spectator and lose the seat).
- No auto-check schedule: Jeff removed the once-a-minute auto-move schedule on
  Dec 7, 2026. Do not recreate one unless he explicitly asks again.
