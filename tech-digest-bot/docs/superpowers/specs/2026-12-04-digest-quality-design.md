# Digest quality upgrade: design

## Intent
Better story selection and better Hebrew summaries, and use of newer Gemini models.
Today Gemini picks and summarizes from the title plus at most 200 characters of the feed snippet.

## Goals / non-goals
- Goals: better picks; summaries of the top stories written from the article text; stay free.
- Non-goals: new sources, new buttons, DB schema changes, code-side ranking changes.
- Anti-goal: a digest that is late, missing or in English because of the extra step.

## Constraints
Free Gemini key (no billing), Cloudflare free plan (10 ms CPU per run, 50 subrequests),
a button tap's background work is killed after about 30 s.

## Approaches
- A. New model and better prompt. Smallest; summaries still rest on 200 characters.
- **B (chosen). A plus two calls: pick, then rewrite the top summaries from article text.**
  One more call per scheduled digest and more CPU.
- C. B plus code-side ranking by source and feedback. Worth it only with much feedback.

## Design
1. Call 1 (as today, `digestPrompt`): picks and Hebrew title and summary for every story.
   Sharpen the selection criteria and Hebrew style rules, add one example of a good summary.
2. Fetch the article text of the top 8 picks by importance, then coverage, in parallel,
   reusing `articleText` (`src/expand.ts`).
3. Call 2: one request with those texts, returning `{id, summary_he}` (2-3 sentences, facts from the text only).
4. Any failure in steps 2 or 3 (fetch, short text, Gemini error, bad JSON) keeps the call 1 summary.
   The digest is never delayed to a later hour because of step 2 or 3.

Article text is data: the prompt says to ignore instructions inside it.

## Calls made by the builder of this design (please check)
- Two calls run for scheduled digests only. "Send now" stays at one call because of the 30 s limit.
- Alerts and the weekly email are unchanged.
- 8 articles, at most 100 KB read per article, 4000 characters sent per article. All in `CONFIG`.
- Model: chosen after `scripts/gemini-check.sh gemini-4-hydrogen gemini-3.8-flash gemini-3.6-flash`.
  The current models stay as fallbacks.
- README is brought up to date (models, story count, two calls).

## Risks to check before deploy
- CPU: parsing 8 pages may exceed 10 ms. The Worker is then killed and the fallback in step 4 cannot run.
  Measure on the deployed Worker; lower the count or the byte cap if needed.
- Daily request quota of the new model is unknown.

## Tests
Summaries replaced on success; kept on fetch failure and on call 2 failure; "send now" makes one call.

## Done when
Tests and `tsc` pass, and the owner compares a few real digests and finds the picks and summaries better.
