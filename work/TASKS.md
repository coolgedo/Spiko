# Tasks (Maged edits this file; Claude reads it at the start of every run)

Read `work/RULES.md` first.

## Current task: Hospital and Home sections — drafts DONE (H01–H17, E01–E13), waiting for Maged's review
Status: hospital drafts in `work/drafts/hospital/` (review page `work/review/hospital.html`); home drafts in `work/drafts/home/` (review page `work/review/home.html`). Maged reviews and sends changes.

### Next run should do (only for episodes Maged marks as approved or asks to change):
1. Apply Maged's change requests to the drafts (edit the JSON in `work/drafts/hospital/`), keep RULES.md.
2. For approved episodes: fill `missing-words.csv` (def, ex, emoji only if one clear meaning), then convert to `data/stories/*.json`, add to `data/sections.json` and the dictionary, run `node tools/check_dictionary.js`, test on a phone-size screen. Mention the gown note in LOG.md.
3. Update `work/LOG.md` after every run.

APPROVED: stage 1 outline approved on 2026-12-11 (drafts written). Individual episodes are approved only when Maged says so.

## Later tasks (do not start without instructions)
- Episodes H04-H17.
- Convert approved drafts to `data/stories/*.json` and `data/sections.json`.
- Compare the word bank with YouTube transcripts when Maged adds them to `work/input/`.
