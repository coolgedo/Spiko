# Spiko content rules (read this first, every session)

These are Maged's decisions. Do not change them without asking. Anything not covered here: take the most reasonable reading, note it in LOG.md, and carry on.

## The idea
Spiko teaches English by "living" a place (hospital, home, job market...). Each section has ~10-17 short stories. The story carries the words of that place. Learners listen, read, tap words, say phrases, answer questions. It is not a TV series: the story is a vehicle for words.

## Story rules
- **First person ("I ...")**, short monologue style, like a "Daily Routine in English" video. No narrator "he said / she said". No dialogue between characters (quote a line only inside the monologue if needed).
- The "I" can change between stories: the patient, a parent with a child, a son or daughter with a parent, a husband or wife, a friend. This gives learners I / my father / my wife / he / she naturally.
- Length: about 300-380 words, about 45-55 short sentences, in about 10 short paragraphs (same size as the approved Story 1).
- Language: simple, graded easy to hard across the section. Early episodes A1-A2; later ones can reach B1, with a few B2 words. Short sentences. Present tense by default (like Story 1).
- Use the words of the episode's word bank (wordbank.csv). Cover as many of the episode's words as is natural. Do not force a word where it sounds unnatural. Never explain a word inside the story.
- Include real feelings and real situations (nervous, relief, worry, joy), not only procedures.
- Meanings are in **simple English** (A1-A2 words, max 12 words). No Arabic, except very hard words (decided case by case).
- Hard topics (cancer, ICU, death, birth complications): gentle, hopeful, respectful, no graphic details. The story is for learning English, never medical advice. No drug names with doses.
- Names: use names that English voices pronounce well (Adam Fares, Lina, Sami, Mona, Nadia, Sara). Avoid Omar, Karim, Nour.
- Existing cast: Adam Fares, his sister Lina, their parents, friend Sami. OPEN DECISION: the app's mascot as the hero of the stories (asked for on Dec 7). Until decided, use "I" with no name where possible.

## What every story needs (same structure as data/stories/my-graduation-day.json)
1. `paragraphs`: list of paragraphs, each a list of sentences.
2. `phrases`: 8 key phrases: `{ "phrase", "meaning", "ex" }`.
3. `choice`: 5 multiple-choice questions, 3 options, `answer` = index.
4. `questions`: 5 open questions with a model answer `a`. The last one is personal (no right answer).
5. `yourTurn`: a prompt using 4 of the phrases + an example answer.
6. `notice`: one small grammar point seen in the story (title, rule, pairs, fromStory).
7. `senses` (only when needed): `"senses": {"call": {"def","ex","emoji"}}` when a word means something different in this story than in the general dictionary.

## Words and pictures
- Every word in the story must exist in `data/dictionary.json` (run `node tools/check_dictionary.js`). New words are added with `def` (simple English), `ex` (example), and `emoji` only if the picture has ONE clear meaning for the word. No emoji is better than a confusing one. Real pictures can use `"img"` (file in img/words/).
- Do not give two different words the same emoji if that would confuse (e.g., cap vs ceremony).
- Keep the master word sheet in mind: Oxford 3000 + 5000 words (https://claude.ai/artifact/MYRnSTobFSQMKMHX6KGBwp). A word is "covered" only when its episode is approved as final by Maged.

## Safety rules for unattended work
- Work ONLY inside `work/` (drafts, notes). **Never edit the live app** (`js/`, `css/`, `index.html`, `data/stories/`, `data/dictionary.json`, `data/sections.json`) unless TASKS.md explicitly says so.
- Drafts go to `work/drafts/<section>/`. Maged reviews, then approves. Only approved episodes are converted to `data/stories/*.json`.
- If something is unclear, write the question in `work/LOG.md` under "Questions for Maged" and continue with the best guess, marked clearly as a guess.
- Do not delete files. Do not rewrite files you did not create.
- Do not store personal data. Do not copy text from websites; write original text.
