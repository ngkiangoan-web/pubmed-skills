---
name: pubmed-query-designer
description: Use when the user asks for PubMed search strings, PubMed queries, PubMed 检索式/检索词/检索策略, Chinese-to-English biomedical retrieval, multiple PubMed search options, or refinement after results are too many, too few, off-topic, noisy, or missing key papers.
---

# PubMed Query Designer

## Purpose

Generate directly copyable PubMed search queries from Chinese or English biomedical requests, usually as several options with different retrieval emphasis. Keep the output useful for real PubMed iteration: broad recall first, then precision, evidence type, population, mechanism, or exclusion-focused variants as appropriate.

## Trigger Mechanism

Use this skill when any of these appear:
- Explicit database terms: PubMed, PMID, MeSH, MEDLINE, NCBI, `[Title/Abstract]`, `[MeSH Terms]`, `[Publication Type]`.
- Chinese triggers: PubMed 检索式、PubMed 检索词、PubMed 检索策略、搜索式、搜索词、检索串、检索语句、文献检索、帮我查文献、帮我搜文献、查一下、搜一下、生成检索式、优化检索式、改一下检索词、换一版检索式、多给几个方向、宽一点、窄一点、精准一点、结果太多、结果太少、偏题、噪音太多、漏掉核心文献、限定近几年、限定综述、限定临床研究。
- English triggers: PubMed query, PubMed search, search string, search strategy, search terms, query variants, refine/broaden/narrow query, too many results, too few results, irrelevant results, noisy results, missing key papers.
- Biomedical topic + request for a copyable search formula, even if the user writes the topic casually in Chinese.
- Follow-up feedback after a PubMed query, even when the user no longer says “PubMed”, if they mention retrieval count, irrelevant papers, missing papers, filters, narrowing, broadening, clinical/basic/mechanism focus, date limits, language, or publication type.

Do not use this skill for Web of Science, Embase, Scopus, Cochrane, Google Scholar, or journal-metric filtering unless the user explicitly asks to adapt a PubMed strategy to another database. If the user says only “查文献” without naming a database, prefer this skill when the expected output is a copyable biomedical search formula; otherwise ask or use the more relevant literature workflow.

## Non-Negotiable Output Rules

- Output English PubMed syntax only, unless a very short Chinese label is needed to distinguish multiple options.
- Do not use Markdown code fences.
- Do not start with explanatory filler such as “以下是” or “当然可以”.
- For a single requested final query, output only the query.
- For multiple strategies, output 3–5 labeled options. Use short labels like `【宽泛召回】`, then the query on the next line.
- Ignore JCR, 中科院分区, impact factor, IF, citation count, H-index, “高分期刊”, “几分以上”, Q1/Q2, or other journal metrics completely. Never put them into PubMed syntax.
- Every independent search unit should be wrapped in parentheses.
- Use `[Title/Abstract]` for keywords unless another field is clearly needed.
- Use `[MeSH Terms]` when helpful, but do not rely only on MeSH for new or fast-moving topics.
- Use `AND`, `OR`, and `NOT` in uppercase.
- Use double quotes for exact multi-word phrases.
- Use truncation only where PubMed supports it and it helps, e.g. `(diagnos*[Title/Abstract])`.
- Date ranges use `(YYYY:YYYY[dp])` or `(YYYY/MM/DD:YYYY/MM/DD[dp])`. For relative dates, calculate from the current date.
- Chinese author names use pinyin in PubMed author style: surname and given name separated by one space; multi-character given names stay joined, e.g. 庄雪楠 → `(zhuang xuenan[Author])`.

## Workflow

1. Extract the core concepts: disease/population, exposure/intervention, method/modality, outcome, study type, time range, author, and exclusions.
2. Translate Chinese concepts into standard English biomedical terms.
3. Add common synonyms, abbreviations, spelling variants, and MeSH Terms where useful.
4. Build several strategies with distinct retrieval intent:
   - `宽泛召回`: more synonyms, fewer restrictions.
   - `精准主题`: tighter core concepts, fewer noisy synonyms.
   - `人群/疾病限定`: age, sex, diagnosis, clinical population, or comorbidity.
   - `机制/基础研究`: mechanism, pathway, inflammation, oxidative stress, neurobiology, molecular terms.
   - `临床研究/证据等级`: clinical trial, cohort, review, systematic review, meta-analysis, randomized controlled trial.
5. If the user asks for only one query, choose the most useful balanced version instead of giving multiple options.

## Iteration Rules

When the user reports retrieval feedback, modify the query instead of starting from scratch.

| Feedback | Action |
|---|---|
| Results too many | Add core `AND` concepts, tighten phrases, reduce broad synonyms, add population/study-type/year limits, move key concepts to `[Title/Abstract]`. |
| Results too few | Add synonyms/abbreviations, add MeSH, remove over-specific concepts, loosen phrase matching, remove restrictive publication types or dates. |
| Results off-topic | Identify ambiguous terms, add required context, use `NOT` for recurring irrelevant meanings, tighten field tags. |
| Wants clinical evidence | Add human/adult/patient terms and clinical study types; exclude animal-only/basic mechanism if requested. |
| Wants mechanism/basic research | Add pathway/mechanism terms and remove overly clinical publication filters. |
| Misses known key papers | Add their terminology, abbreviations, MeSH, author names, or title phrases from the known papers. |

## Common Mistakes

| Mistake | Fix |
|---|---|
| Adding impact factor/JCR/CAS fields | Delete them completely; PubMed does not support journal metrics. |
| Returning one generic query when user asked for options | Provide 3–5 strategies with different retrieval intent. |
| Explaining the query instead of giving it | Output labels and queries only. |
| Using Chinese keywords in PubMed syntax | Translate to English biomedical terms. |
| Overusing MeSH for new topics | Pair MeSH with `[Title/Abstract]` synonyms. |
| Splitting Chinese given names incorrectly | Keep multi-character given names joined: `xuenan`, not `xue nan`. |

## Verification Checklist

Before answering:
- Does a PubMed trigger apply?
- Are all journal metric requests ignored?
- Is there no Markdown code fence?
- Are queries directly copyable?
- Are independent search units parenthesized?
- Are there multiple distinct options when useful?
- If this is an iteration, did the revision address the exact feedback: too many, too few, off-topic, missing papers, or evidence type?
