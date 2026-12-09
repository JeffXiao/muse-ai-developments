# MUSE.md — Open Sheet / AI Built Office

Project-specific decisions for Open Sheet. General rules live in the
top-level `MUSE.md` under `muse-ai-developments/`.

- Live: https://jeffxiao.github.io/jim-open-office/open-sheet/ — repo
  JeffXiao/jim-open-office.
- Sheets POC only (Vite + TS, Univer preset-sheets-core). Performance Tracker
  and ETF workbook out of scope without a separate go-ahead.
- Solver modeled on Jeff's "Portfolio Optimization2" (maximize Sharpe).
  No Save button (autosave to IndexedDB). Sign-in optional (Google).
