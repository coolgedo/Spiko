# Work log (newest first)

## 2026-12-11 (night 2) — Home section drafts E01–E13 written
Maged approved the 13-episode plan ("موافق") and asked for all verbs and words of each room.
- 13 drafts in `work/drafts/home/Exx-*.json` (same structure as the hospital drafts). Outline: `outline.md`. Word bank: `wordbank.csv` (627 entries, 501 unique, my estimate).
- Review page: `work/review/home.html` (URL: .../Spiko/work/review/home.html).
- The live app was NOT changed.
- Checks (script): 8 phrases, 5 choice, 5 questions each; every phrase and every "notice" example is in the story text; answers valid.
- Word-bank coverage 60–91% per episode (average about 77%). Much higher than the hospital section, because the home vocabulary is more concrete and the lists are shorter.
- Lengths 395–485 words (above the 300–380 rule; same as hospital drafts).
- Dictionary: 749 word forms in these drafts are NOT yet in `data/dictionary.json` (`missing-words.csv`). No definitions written yet; wait for review.
- Extra episodes I added with Maged's approval: Curtains (E12) and Home repairs (E13).
- Narrators: father (E01, E09), mother (E03, E06 as a grandmother), husband (E07, E11), wife (E10), grandfather (E08), son (E05), brother (E12), plus "I" (E02, E04, E13).
- Cast in these drafts: kids Sara/Sami (E01), Yousef/Dana (E03), Nadia (E09), Zaid (E08), Ali (E12), Hassan (E04).
- Safety scenes (E05 gas smell, E13 electricity): written as "learn the lesson", no unsafe instructions. Please read E05 and E13 first.

### Notes for converting approved drafts to the live app
- Several common words may need `senses`: "plug" (E12 a plastic plug, E10/E05 plug in), "level" (E12 a tool), "tap" (water tap), "bank"? none.
- "Ali", "Hassan", "Sami", "Zaid", names: the dictionary check will list them; add them as names or skip.

## Questions for Maged
- E05 (gas smell) and E13 (small electric job): comfortable with these topics for learners?
- Keep E12 curtains and E13 repairs as separate episodes?

---

## 2026-12-11 (night) — Hospital drafts H01–H17 written
Maged said: approved everything, write all episodes, he reviews in the morning.
- Wrote 17 drafts in `work/drafts/hospital/Hxx-*.json` (same structure as Story 1: paragraphs, 8 phrases, 5 multiple choice, 5 open questions, your turn, notice). All first-person "I".
- Review page for mobile: `work/review/hospital.html` (site URL: .../Spiko/work/review/hospital.html).
- The live app was NOT changed (no edits in js/, css/, index.html, data/).
- Order: Maged's order H01–H14, then the 3 suggested ones (H15 ER, H16 Dentist, H17 Going home). Easy-to-hard order from the outline is only a suggestion.

### Decisions I made (guesses, tell me to change)
- Mascot as hero: NOT used. Stories use "I" with almost no names (only Sami in H14 and Mona in H06).
- Pharmacy: kept the idea as a short ending (prescription then pharmacy) in clinic stories H02 and H04; the full pharmacy story is H12. Other clinic stories mention the pharmacy only briefly (H05, H08).
- Length: 380–490 words, longer than Story 1 (about 380). Can be cut.
- Tense: present tense, with a few past-tense lines inside quoted speech (doctor's words).
- Grammar notes ("notice"): one per story, easy ones (questions, can/can't, need to, going to, will, don't, time words, for + time...).

### Quality checks (done by script)
- Every draft: 8 phrases, 5 choice, 5 questions; answers valid; "notice" examples found in the story text. Phrases found in the text (some as a verb form: has/have a fever, gets/get the results, takes/take an X-ray, makes/make a cast, healing/heal well, fills/fill the hole).
- Word-bank coverage is about 26–55% per episode (average about 43%). The bank is big (594 words); a 400-word story cannot hold it all. To raise coverage: two stories per place, or short exercises later. Maged to decide.
- Dictionary: 706 word forms used in the drafts are NOT in `data/dictionary.json` yet (see `missing-words.csv`). I did not write definitions yet because stories may change after review. Until then, the app would use the online dictionary for these.

### Notes for converting approved drafts to the live app
- `gown` in H10 and H13 means a hospital gown. The dictionary entry "gown" now has the graduation photo. Add `senses` for gown in those stories AND change `lookupKeyWord` in js/app.js so a sense can remove the `img` (right now senses only replace meaning, ex, emoji).
- Check `call`-type words: "call" in H15 = phone call; fine.
- H11 (ICU) and H06 (cancer) are the sensitive ones: please read them first.

## Questions for Maged
- Mascot as hero? (default used: no)
- Keep H15–H17 (suggested)?
- OK with 380–490 words per story?
- Word coverage: accept about 43% per story, or two stories per place?

---


## 2026-12-11 — Setup + Hospital stage 0
- Created `work/` structure: RULES.md, TASKS.md, LOG.md, input/, drafts/hospital/.
- Researched hospital vocabulary (reception flow, departments, symptoms, specialists) and wrote an original word bank: 17 episodes, 773 entries (594 unique words). 173 entries were already in Spiko's dictionary; 482 unique words are new.
- Wrote the episode outline (14 episodes requested by Maged + 3 suggested: Emergency room, Dentist, Discharge and follow-up).
- Level labels (A1-B2) are my estimates. They are NOT checked against the Oxford 3000/5000 lists yet.

