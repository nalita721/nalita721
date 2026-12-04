# Daily content maintenance

A scheduled Claude session runs once a day to check that the learning content
is correct and to improve it a little at a time. This file is its plan and its
log. People can edit the backlog and rotation; the session appends to the log.

## Each run

1. `git pull`, then `npm ci` if `node_modules` is missing.
2. `npm run validate:content` — must end with `errors: 0` before and after any change.
3. Pick today's area from the rotation: day number = days since 2026-10-19
   (Asia/Bangkok date) mod 14.
4. **Check correctness** of that area by actually reading it: meanings and
   Thai translations, pinyin tones / kana readings / kanji, grammar
   explanations, answer keys (exactly one defensible answer), explanations
   matching the audio or passage, natural example sentences. Fix every real
   error found. Keep ids stable so learners' saved progress still matches.
5. **Update**: make one small, safe improvement in the same area (clarify a
   confusing explanation, replace a weak distractor, add a missing example).
   On Sundays instead take the top unchecked item from the backlog below and
   complete it fully, or a clear part of it.
6. `npm run validate:content`, `npx tsc -b`, `npm run lint` on changed files,
   `npm run build`. Only commit when all pass.
7. Append a log entry below (date, area, what was checked, every fix with id,
   the improvement made).
8. **Changes go through a pull request, never straight to the live branch.**
   Start from the latest `claude/toeic-vocabulary-web-gf8mya`, create the
   branch `content/YYYY-MM-DD`, commit everything in one commit, push that
   branch and open a pull request into `claude/toeic-vocabulary-web-gf8mya`
   titled `Content check YYYY-MM-DD · Day N · <area>`. The description lists,
   in Thai, every fix (id, what was wrong, what it is now), the improvement,
   and anything marked "needs human review". Never merge it yourself: the
   site owner reviews and merges, and Vercel posts a preview link on the PR.
9. If nothing needed fixing, still log the check (in a PR as above). Never
   push a change that is uncertain; note it in the log as "needs human
   review" instead.
10. If an earlier content PR is still open, base today's branch on the live
   branch anyway (PRs stay independent); if both touch the log, the later one
   is merged after resolving the log lines.

## Rotation (14 days)

| Day | Area | Files |
|---|---|---|
| 0 | English vocabulary, chapters 1–7 | `src/data/vocabulary.ts` |
| 1 | English vocabulary, chapters 8–13 | `src/data/vocabulary.ts` |
| 2 | English grammar lessons and questions | `src/data/grammar.ts` |
| 3 | English listening lessons + Mock set 1 listening | `src/data/listeningLessons.ts`, `src/data/fullMockExam.ts` |
| 4 | English reading passages + Mock set 1 reading | `src/data/reading.ts`, `src/data/fullMockExam.ts` |
| 5 | Mock sets 2 and 3 (answer keys, explanations) | `src/data/fullMockExamSet2.ts`, `src/data/fullMockExamSet3.ts` |
| 6 | Mock set 4 | `src/data/fullMockExamSet4.ts` |
| 7 | Chinese pinyin foundations | `src/data/langs/zh-foundations.ts` |
| 8 | HSK 1 (vocab, grammar, mock) | `src/data/langs/zh-hsk1.ts` |
| 9 | HSK 2 | `src/data/langs/zh-hsk2.ts` |
| 10 | HSK 3 | `src/data/langs/zh-hsk3.ts`, `zh-hsk3-vocab.ts` |
| 11 | Japanese kana + N5 kanji | `src/data/langs/ja-kana.ts`, `ja-n5-kanji.ts` |
| 12 | N5 vocabulary | `src/data/langs/ja-n5-vocab-a.ts`, `ja-n5-vocab-b.ts` |
| 13 | N5 grammar + mock | `src/data/langs/ja-n5.ts` |

## Backlog (Sundays, top first)

- [ ] HSK 4 vocabulary part 1 (300 of 600 new words) as `src/data/langs/zh-hsk4-vocab.ts`
- [ ] HSK 4 vocabulary part 2 (remaining 300 words)
- [ ] HSK 4 grammar topics + mock exam, then enable `load` for HSK 4 in `src/data/langs/index.ts`
- [ ] Explanations (`explanationTh`) for Mock set 2 listening questions
- [ ] Explanations for Mock sets 3 and 4 listening questions
- [ ] New TOEIC vocabulary chapter (B2): Legal & Contracts, 40 words, on the learning path
- [ ] HSK 5 (1,300 words) — split into several Sundays
- [ ] HSK 6 (2,500 words) — split into several Sundays

## Log

<!-- newest first: ### YYYY-MM-DD · Day N · Area -->

### 2026-12-05 · Day 5 · Mock sets 2 and 3

- Checked (third pass, focused on unclear pronouns, question wording vs passage, distractors that describe the key, internal contradictions, unnatural English): `src/data/fullMockExamSet2.ts` and `src/data/fullMockExamSet3.ts`. Items in the open 2026-10-24 and 2026-11-21 PRs were not repeated.
- Fix `S2-L4-10-q3`: distractor "At the front desk" also describes the keyed "In the lobby" (a library's front desk is in the lobby); → "At a nearby bookstore".
- Fix `S2-L4-7-q2`: "What must visitors wear?" — the talk says "everyone must wear…" and never mentions visitors; → "What must everyone entering the site wear?".
- Fix `S2-R7-D1-q1`: the key was the only choice not phrased "To …", giving it away; → "To report a missing confirmation email".
- Fix `S3-R7-D1`: "Since … since …" in one sentence; second → "because".
- Fix `S3-R7-T1`: the complaint says the desk came "black instead of the white one I ordered" but no passage named a colour; confirmation now reads "WorkSmart Adjustable Desk (White)".
- Fix `S3-L4-3-q2`: "What feature is mentioned?" while the key names two; → "What features are mentioned?".
- Fix `S3-R7-T3`: "includes access to both days, including…"; → "covers both days, including…".
- Fix `S3-R7-T1-q4`: choice "until it's resolved" had no clear referent; → "until the issue is resolved".
- Fix `S3-R7-S5-q1`: distractor "The price" is arguable ("a decent chair for the price"); → choices The color / The lumbar support / The armrests / The delivery speed (key unchanged).
- Fix `S3-R7-S2-q1`: "a main duty" though the ad does not rank duties; → "one of the duties".
- Improvement `S2-R7-S5`: "completely solved my back pain" → "completely relieved my back pain".
- Needs human review: sign-offs with title + surname only (`S2-R7-T1` Ms. Delgado, `S3-R7-D1` Mr. Alvarez, `S3-R7-T1` Ms. Field); `S2-L2-10` "We received it last week." may read as an answer; `S2-R5-23` "pay __ cash or credit card"; `S2-R7-S8-q3` registration vs session; `S2-R6-1` "the building will implement"; `S2-L4-5` "Sunday as a backup" when Sunday has storms; weekdays in `S2-R7-S9` (2024) and `S2-R7-T2` (2023) imply different years; comma splices in `S2-L3-1`, `S2-L3-12` scripts; `S3-L3-2` q1 "an office space" and q3 "ask about"; `S3-L4-7-q1` briefing location; `S3-R6-4` letter has no closing; `S3-R6-3` "An annual fire drill"; `S3-L4-5` "3rd and 5th Avenue". Left as is.
