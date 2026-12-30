# ai-news

Per-date, per-language AI news data for the personal homepage.

Layout:

- `index.html` — standalone shell, the GitHub Pages entry point. It holds
  structure + styling + logic only (no news data embedded); it fetches
  `news/manifest.json` first, then loads only the selected date + language
  file, with a jsDelivr mirror fallback. Language/theme
  preferences persist in localStorage (keys shared across all pages of
  the site).
- `news/manifest.json` — the only trusted date list: latest date, update time,
  all dates (newest first), editions.
- `news/<date>.<lang>.json` — one file per date per language (`zh` / `en` /
  `ja`), flat single-language shape:
  `{"date","edition","items":[{"title","summary","url","source","category"}]}`.
- `radar/` — the "Play Radar" column: a daily scout for concrete, hands-on
  plays and projects (AI remote control, multi-agent orchestration,
  networking, local models and home compute). Same layout pattern as the
  news shell: `radar/index.html` (standalone shell, no embedded data),
  `radar/manifest.json` (trusted date list), and
  `radar/<date>.<lang>.json` in three languages with shape
  `{"date","items":[{"title","summary","url","source","outside"}]}`.
  The shell shows the latest three days up front and tucks older dates
  into a dropdown. Public copy only — what it is and where it comes from,
  no personal-fit commentary.
- `ai-trend/` — the "AI Open-Source Weekly" column: a weekly chart of the
  AI-related open-source repositories that gained the most stars in the
  past seven days (top 10). Same layout pattern: `ai-trend/index.html`
  (standalone shell), `ai-trend/manifest.json`, and
  `ai-trend/<date>.<lang>.json` in three languages with shape
  `{"date","items":[{"rank","name","repo","summary","stars_week","stars_total","category","url","source"}]}`.
  Weekly gains are the past seven days' new stars as counted on GitHub's
  official Trending pages; totals are measured through the GitHub API at
  publication time. (Until 2026-11-02 the gains came from OSS Insight;
  that feed broke in November 2026 and the column switched to GitHub's
  own source on 2026-11-19, so numbers across the switch are not directly
  comparable.) Jailbreak collections and
  paid-access circumvention projects are excluded.
- `ai-longevity/` — the "AI Longevity Weekly" column: a weekly digest of
  the past seven days of research where AI meets longevity and aging
  biology (aging clocks, reprogramming, senescent cells, geroprotector
  targets, foundation models). Primary sources only — journal articles,
  bioRxiv/medRxiv/arXiv preprints, PubMed, original institutional
  releases; aggregators and second-hand reporting are never used. Same
  layout pattern: `ai-longevity/index.html` (standalone shell),
  `ai-longevity/manifest.json`, and `ai-longevity/<date>.<lang>.json` in
  three languages with shape
  `{"date","window","items":[{"rank","title","summary","category","evidence","stage","ai_role","published","url","source"}]}`.
  Every item labels its evidence level (human clinical / human cohort /
  animal / cells / computational), publication stage (peer-reviewed /
  preprint / institutional release) and the AI's actual role. Weeks with
  fewer than three qualifying items are skipped rather than padded.

The homepage shell fetches `manifest.json` first, then loads only the
selected date + language file. This repo is intended to be public (GitHub
Pages serves the files); it contains only already-published news summaries —
no secrets, no credentials.
