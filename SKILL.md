---
name: siye-book-review-skill
description: Three-pass Chinese editing workflow for book reviews, essays, articles, and social posts. Use when the user says 四爷书评skill, asks to revise a book review or article, requests 三遍审校, 降 AI 味, 去 AI 腔, 口语化改写, or wants fact-safe polishing with grep or rg validation.
---

# 四爷书评skill

## Core Workflow

Edit in three separate passes. Do not mix the passes.

1. Content pass: check facts, logic, structure, and source risk.
2. Style pass: reduce AI flavor and make the prose feel human, opinionated, and conversational.
3. Detail pass: tune punctuation, paragraphing, rhythm, headings, and validation checks.

For each pass, silently inspect sentence by sentence. In the final answer, usually provide the revised text plus a brief verification note. Only show detailed problem marking and reasons if the user asks for an audit trail.

## Pass 1: Content

Check facts before polishing.

- Verify book title, author, publisher, dates, people, companies, product names, technical terms, and links when they could be wrong or current.
- If the user provides a URL or mentions recent events, browse or otherwise verify from reliable sources.
- Keep only facts that are supported by the text, the source, or reliable public information.
- Delete, weaken, or clearly qualify unsupported claims.
- Avoid absolute claims such as 一定, 全部, 必然, 彻底, 早就定了 unless the evidence is strong.
- Treat news-like claims as volatile. If not verified, remove the specific detail or replace it with a durable, lower-risk formulation.

Improve logic and structure.

- Ensure the argument does not contradict itself.
- Make the main point clear early.
- Keep each section focused on one job.
- Make headings summarize the section instead of sounding decorative.
- Prefer book-review texture over generic current-affairs commentary: what the book says, what is useful, what feels limited, and what the reader takes away.

## Pass 2: Style

Remove AI-sounding language aggressively.

Delete or replace these patterns:

- 在当今时代, 随着科技的发展, 在...的背景下
- 值得注意的是, 需要指出的是, 综上所述, 总而言之
- 让我们来看看, 首先让我们, 接下来让我们
- 在实际应用中, 从某种意义上说
- 毋庸置疑, 不言而喻, 为什么？
- 很清楚, 非常清楚
- 赋能, 打造, 一站式, 无缝, 深度融合

Rewrite common AI sentence shapes.

- Replace 不是 A 而是 B with direct description of B. Use at most once in a whole article.
- Break 既...又...不仅...而且...同时...并且... into short sentences.
- Replace 从 A 到 B，从 C 到 D style with concrete listing or separate sentences.
- Reduce definition-heavy sentences such as A 是 B, 所谓 A 即 B, 这才是关键.
- Prefer behavior, feeling, and process: 用起来像, 读起来像, 往往, 容易, 我理解为.

Make the prose more like a person.

- Prefer active voice: 我们解决了, not 问题被解决了.
- Prefer verbs over noun phrases: 优化了, not 进行了优化.
- Replace stiff words: 显著提升 -> 涨了很多 or a real number; 深入了解 -> 搞清楚; 实施方案 -> 按方案做; 行之有效 -> 管用.
- Add attitude where appropriate: 我觉得, 我读下来, 这点让我不太舒服, 这部分我会更谨慎.
- Replace abstract praise with specific scenes, examples, or real numbers. Never invent numbers.
- Remove self-reaction suspense unless genuinely needed: 我愣了好一会儿, 反复读了几遍, 戳到我了, 停下来想了三秒, 久久不能平静.

## Pass 3: Details

Tighten the final read.

- Keep most sentences around 15 to 25 Chinese characters when natural.
- Split sentences over 30 characters unless the rhythm clearly benefits.
- Use paragraph breaks often. On mobile, aim for 3 to 5 lines per paragraph.
- Use Chinese punctuation: ，。：？！「」.
- Do not use English quotes or curly English quotes.
- Avoid the em dash character ——. Use commas or periods.
- Use headings no longer than 15 characters when possible.
- Keep hashtag lines intact if the user included them.

## Validation

If editing a local file, run the checks on that file. If editing pasted text, create a temporary workspace file, run the checks, then delete the temporary file before final response.

Use `rg` when `grep` is unavailable. These checks should have no output:

```bash
rg -n -P '[\x22\x27“”]' ARTICLE_PATH
rg -n '——' ARTICLE_PATH
rg -n '在当今|随着科技|背景下|值得注意的是|需要指出的是|综上所述|总而言之|让我们|首先让我们|接下来让我们|在实际应用中|从某种意义上说|毋庸置疑|不言而喻|不仅.*而且|显著提升|大幅增长|充分利用|有效降低|赋能|打造|一站式|无缝|深度融合' ARTICLE_PATH
rg -n -P '[\x{4e00}-\x{9fa5}][,:?!]' ARTICLE_PATH
rg -n '愣了好一会儿|反复读了几遍|戳到我了|停下来想|久久不能平静' ARTICLE_PATH
rg -n '�' ARTICLE_PATH
rg -n '不是.{1,15}而是' ARTICLE_PATH
```

If any check prints output, revise and run the checks again.

## Final Response

Return the revised article first. Then add a short note with:

- What changed most, in one or two sentences.
- Whether validation passed.
- Any facts that were removed, softened, or not verifiable.

Keep the final answer compact unless the user asks for detailed line-by-line review.
