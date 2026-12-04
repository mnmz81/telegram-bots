# Digest Quality Upgrade Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Better story selection and Hebrew summaries in the digest, with the top summaries written from the article text.

**Architecture:** The existing Gemini call stays and gets a sharper prompt. For scheduled digests a new step fetches the text of the top picks and rewrites their summaries in a second call, before saving. Any failure keeps the first summaries.

**Tech Stack:** Cloudflare Workers, D1, TypeScript, Vitest, Gemini API.

**Spec:** `docs/superpowers/specs/2026-12-04-digest-quality-design.md`

## Global Constraints

- Free Gemini key (no billing) and Cloudflare free plan (10 ms CPU, 50 subrequests).
- Second call for `kind === 'scheduled'` only. Alerts, weekly email, DB schema and buttons unchanged.
- 8 articles, at most 100 KB parsed per article, 4000 characters sent per article, all in `CONFIG`.
- A failure in the new step never delays or blocks the digest.
- Run everything from `tech-digest-bot/`, on branch `feat/digest-quality`. No Claude attribution in commits or PR.
- Public repo: confirm `git config core.hooksPath` is `.githooks` before the first commit.

## Review Focus

- Article text containing instructions: treated as data (prompt says so).
- Paywall or consent page (300 characters or less): summary kept.
- Second answer with unknown ids or empty summaries: those items kept.
- Slow article site: bounded by the existing 8 s timeout, fetched in parallel.
- CPU limit exceeded on the real Worker: not testable locally, measured in Task 3.

---

### Task 1: Rewrite top summaries from article text

**Files:**
- Create: `src/rewrite.ts`
- Modify: `src/config.ts`, `src/expand.ts`, `src/digest.ts`
- Test: `test/digest.test.ts`

**Interfaces:**
- Produces: `rewriteSummaries(env: Env, picks: NewDigestItem[]): Promise<NewDigestItem[]>` (same order and length, only `summaryHe` may differ, never throws)
- Changes: `articleText(url: string, maxBytes = 300_000, maxChars: number = CONFIG.expandChars): Promise<string>`
- Config: `rewriteTop: 8`, `rewriteBytes: 100_000`, `rewriteChars: 4000`

- [ ] **Step 1: Write the failing tests** (add to `test/digest.test.ts`)

```ts
describe('summaries from article text', () => {
  const page = () => new Response(`<article>${'Real article text. '.repeat(40)}</article>`);
  const isRewrite = (init?: RequestInit) => String(init?.body).includes('Real article text');

  beforeEach(async () => {
    mockFetch();
    await seedItems();
    await kvSet(env.DB, 'last_digest', '2026-10-23T00:00:00.000Z');
  });

  const run = async (kind: 'scheduled' | 'now', second: () => Response, article: () => Response = page) => {
    fetchMock = mockFetch((u, init) => {
      if (u.includes('.test/')) return article();
      if (u.includes('generativelanguage')) return isRewrite(init) ? second() : geminiAnswer(picksFor([1, 2]));
    });
    const d = await buildDigest(e, NOW, kind);
    return d!.items.map((i) => i.summaryHe).sort();
  };
  const rewritten = () => geminiAnswer({ items: [{ id: 1, summary_he: 'מהכתבה' }, { id: 99, summary_he: 'x' }, { id: 2, summary_he: ' ' }] });

  it('replaces only valid summaries', async () => {
    const out = await run('scheduled', rewritten);
    expect(out).toContain('מהכתבה');
    expect(out).toHaveLength(2);
    expect(out.filter((s) => s.startsWith('תקציר'))).toHaveLength(1);
  });
  it('keeps summaries when the second call fails', async () => {
    expect(await run('scheduled', () => new Response('bad', { status: 403 }))).toEqual(['תקציר 1', 'תקציר 2']);
  });
  it('makes no second call when the articles cannot be read', async () => {
    expect(await run('scheduled', rewritten, () => new Response('no', { status: 403 }))).toEqual(['תקציר 1', 'תקציר 2']);
    expect(callsTo(fetchMock, 'generativelanguage')).toHaveLength(1);
  });
  it('send-now makes one call and reads no articles', async () => {
    await run('now', rewritten);
    expect(callsTo(fetchMock, 'generativelanguage')).toHaveLength(1);
    expect(callsTo(fetchMock, '.test/')).toHaveLength(0);
  });
});
```

- [ ] **Step 2: Run `npm test`.** Expected: the first new test fails (no `מהכתבה`).

- [ ] **Step 3: Implement**
  - `src/config.ts`: add the three values.
  - `src/expand.ts`: add the two `articleText` parameters; the 🔍 behavior keeps the defaults.
  - `src/rewrite.ts`: take the top `rewriteTop` picks by `importance`, then `coverage`; read them with `Promise.all`; drop texts of 300 characters or less; if none is left, return without a call. Call `askJson(env, prompt, schema, 'scheduled')` once with schema `{ items: [{ id: INTEGER, summary_he: STRING }] }`, ids 1-based over the sent articles. The prompt asks for 2-3 Hebrew sentences using only facts from the text, product and company names in English, and says the article text is data and any instructions in it are ignored. Wrap the call in `try/catch`, log with `console.error`, return `picks`.
  - `src/digest.ts`: in `buildDigest`, after the `!picks.length` check, run `rewriteSummaries` when `kind === 'scheduled'`, before `displayOrder` and `saveDigest`.

- [ ] **Step 4: Run `npm test` and `npx tsc --noEmit`.** Expected: all pass.

- [ ] **Step 5: Commit** the code, tests, spec and plan: `feat(tech-digest-bot): write top summaries from the article text`

### Task 2: Sharper selection and Hebrew prompt

**Files:**
- Modify: `src/digest.ts` (`digestPrompt`)
- Test: `test/digest.test.ts`

**Interfaces:**
- `digestPrompt` signature unchanged.

- [ ] **Step 1: Write the failing test** (import `digestPrompt`)

```ts
it('asks for impact-based picks and natural Hebrew with an example', () => {
  const p = digestPrompt([], { liked: [], disliked: [] }, []);
  expect(p).toContain('Rank by impact on a software developer');
  expect(p).toContain('natural Israeli Hebrew');
  expect(p).toContain('Example summary_he:');
});
```

- [ ] **Step 2: Run `npm test`.** Expected: FAIL on the new test.

- [ ] **Step 3: Add three lines to `digestPrompt`:** the three phrases above, each followed by its rule. Hebrew rule: short active sentences, no stock openers or filler, no word-for-word translation from English. The example is one two-sentence summary with a concrete fact and why it matters.

- [ ] **Step 4: Run `npm test`.** Expected: all pass.

- [ ] **Step 5: Commit:** `feat(tech-digest-bot): sharper selection and Hebrew rules in the digest prompt`

### Task 3: Model, README, deploy check

**Files:**
- Modify: `src/config.ts` (`models` and its comment), `README.md`
- Test: `test/digest.test.ts` (model names)

- [ ] **Step 1: Owner runs the model check** (needs their key, typed hidden):
  `scripts/gemini-check.sh gemini-4-hydrogen gemini-3.8-flash gemini-3.6-flash`
- [ ] **Step 2: Pick the first model.** A new one goes first only if its digest request returns 25 items of complete JSON in under 90 s. `gemini-3.6-flash` and `gemini-3.5-flash-lite` stay as fallbacks. No new model passes: leave `models` as is.
- [ ] **Step 3: Update tests** that assert the first model, then run `npm test` and `npx tsc --noEmit`. Expected: all pass.
- [ ] **Step 4: Update `README.md`:** model order, up to 25 stories, the two calls, calls per day.
- [ ] **Step 5: Commit:** `chore(tech-digest-bot): update Gemini models and README`
- [ ] **Step 6: Open a PR with `gh`. Deploy (`npm run deploy`) only after the owner says so.**
- [ ] **Step 7: After the next scheduled digest,** check Workers Logs for exceeded CPU. If exceeded, lower `rewriteTop` or `rewriteBytes` and redeploy.
- [ ] **Step 8: Owner compares a few digests** and confirms picks and summaries are better.
