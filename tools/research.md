# Desk research

**When:** Stage 0 (landscape), Stage 1 (benchmarks, standards), Stage 2 (prior art), Stage 7 (market response). Research is the AI's job, not homework for the human.

## Types of research
| Type | Questions | Where to look |
|---|---|---|
| Competitive analysis | Who solves this now? How well? At what price? What do users complain about? | Product sites, documentation, pricing pages, reviews (app stores, Amazon, forums, Reddit), teardown articles, analyst summaries |
| Workarounds | What do people do without a product? | Forums, how-to videos, community Q&A, support threads |
| Benchmarks | What values do existing solutions achieve on our measures? | Datasheets, spec sheets, published tests, benchmarks |
| Prior art / patents | Has this been done? Is it protected? Why did earlier attempts fail? | Google Patents, Espacenet, academic papers, failed-product post-mortems |
| Standards and regulations | What must we comply with? | Standards bodies' summaries (ISO, IEC, ASTM, UL), government regulators, accessibility (WCAG), privacy law summaries |
| Technology scan | What enabling technologies or components exist? Maturity? Cost? | Supplier catalogs, open-source repositories, technical papers |
| Market sizing (light) | Is there enough demand? | Public statistics, industry reports' public summaries |
| Social impact (where relevant) | Who else is affected, positively or negatively? | NGO and academic reports |

## Procedure
1. Write the research questions first (3-8), tied to the stage's decisions.
2. Search broadly, then read the best sources. Prefer primary sources (datasheets, standards bodies, regulators, original papers) over blogs.
3. If the research is broad, the session has a subagent tool, and the host allows spawning agents without the user asking, run parallel subagents per question, each returning a condensed summary (under ~1,500 words) with sources. Otherwise research directly.
4. Record findings in tables with a source ID per row. Tag confidence: `[read]` if you opened the primary source, `[summary]` if you only saw a search snippet or secondary write-up (e.g. the page blocked fetching), `ASSUMPTION` if unsourced. Try another source before settling for `[summary]` on anything a decision rests on.
5. Write a short "so what" for the decider: what this means for the product, in 3-6 bullets.
6. Ask the decider what they know that the research missed (they often hold tacit market knowledge).

## Competitive analysis table (template)
| Solution | Type (product / workaround / DIY) | Target user | Key measures (values) | Price | Strengths | Weaknesses / complaints | Source |
|---|---|---|---|---|---|---|---|

## Pitfalls
- Treating marketing claims as performance data.
- Missing non-obvious competitors (workarounds, doing nothing, adjacent products).
- Not citing sources, so later stages cannot check.
- Respect copyright: summarize, quote sparingly.
