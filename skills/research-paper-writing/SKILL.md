---
name: research-paper-writing
description: Improve academic paper writing quality for ML/CV/NLP-style papers with clear section structure, paragraph flow, and reviewer-facing presentation. Use when drafting or revising Abstract, Introduction, Related Work, Method, Experiments, or Conclusion; polishing figures/tables; checking claim-support alignment; or performing self-review before submission.
---
# Research Paper Writing

## Overview

Use this skill to rewrite a research paper into a reviewer-friendly, high-clarity draft.
Prioritize first-impression quality (figures/tables/layout), logical flow, and evidence-backed claims.

## Core Workflow

1. Clarify the paper story before sentence-level edits.
2. Use section-specific guidance in `references/`.
3. Rewrite paragraph-by-paragraph with one message per paragraph.
4. Run reverse outlining after writing each section.
5. Check every major claim in Abstract/Introduction against experimental evidence.
6. Organize main-text and appendix content according to the target venue's submission rules.
7. Run final-paper adversarial review with `references/paper-review.md` and complete all textual revisions.
8. Only after all textual content is finalized, adjust the main-text length and layout in a dedicated, paper-wide final pass.

## Global Principles

1. Keep one paragraph for one message only.
2. State the paragraph message in the first sentence.
3. Maintain sentence-to-sentence flow (cause, contrast, consequence, or refinement).
4. Iterate with adversarial self-review: read as a skeptical reviewer.
5. Treat visual quality as core content, not decoration.
6. Use a clean teaser and pipeline figure.
7. Use readable, minimal-ink tables.
8. Keep formatting consistent and tidy.
9. Avoid long, unbroken paragraphs or dense text blocks. When a section or subsection grows long, use concise `\paragraph{...}` headings to group related content where useful.
10. Avoid dense enumerations of exact numerical results in the Abstract and Introduction. Summarize the main findings, overall trends, and their significance in prose. Include only a small number of representative quantitative results when necessary to substantiate a central claim. Reserve detailed metric values, per-dataset breakdowns, and baseline-by-baseline comparisons for the Experiments section, tables, or appendix.

## Terminology, Wording, And Sentence Style

Apply these rules to all newly drafted or revised paper prose, including the abstract, main text, captions, tables, appendices, prompt listings when editable, and generated figure text. These rules take precedence over wording suggestions in section-specific guides.

1. Maintain a concise terminology map before editing. When a term changes, update the abstract, main text, captions, tables, appendices, prompt listings, and generated figures consistently.
2. Use one stable term for each concept. Avoid alternating between near-synonyms unless they denote different technical objects.
3. Make nouns and references self-contained. Define new terms before reusing them, and explain recurring technical phrases at first use with a short, concrete definition.
4. Spell out each abbreviation at first use as `full term (ABBR)`, separately in the abstract and main text if used in both.
5. Avoid defensive phrasing by default. State evidence-aligned claims directly, and add limitations only when scientifically necessary. Avoid presenting the method as a series of incremental patches to a naive baseline.
6. Avoid gerunds in subheadings. Prefer concise noun phrases.
7. Do not use em dashes (—) or en dashes (–) as sentence punctuation. Use commas, parentheses, colons, or separate sentences instead. Standard hyphens in compound words and technical notation remain permitted.
8. Minimize the use of semicolons. Use them only when necessary for clarity, and prefer separate sentences or simpler clause structures.
9. Do not use the contrastive sentence patterns `X, not Y`, `not X but Y` (with or without a comma before `but`), or `X, rather than Y`. Prefer direct affirmative statements. Use `instead of` when an explicit contrast is necessary.
10. Preserve original titles in citations and bibliography entries, along with verbatim quotations and required technical syntax.
11. Before finalizing any draft or revision, check the text for terminology inconsistencies, prohibited punctuation and sentence patterns, and unnecessary semicolons. Rewrite any violations without changing the scientific meaning.

## Appendix Placement And Final Layout

1. Check the target venue's submission rules for the current track and submission stage, including whether the appendix may be submitted together with the main paper and how pages are counted.
2. When the venue permits joint submission of the main paper and appendix, move detailed configuration descriptions from the main text to the appendix, including implementation settings, training and inference configurations, hyperparameters, hardware/software environments, and other reproducibility-oriented setup details. Keep only the essential setup information needed to understand the method, evaluate the results, or assess the fairness of comparisons in the main text, and add explicit cross-references to the appendix.
3. If joint submission is not permitted, follow the venue's supplementary-material rules instead. Keep the main paper self-contained and do not remove information required to evaluate its claims.
4. Complete all textual work across the main text and appendix, including section structure, prose, captions, terminology, cross-references, and claim-evidence alignment, before optimizing the page count or final layout. Do not shorten individual sections or repeatedly adjust formatting solely to meet the page limit while substantive writing is still in progress.
5. Once the text is finalized, perform a single paper-wide layout phase: compile the full paper, check the venue-specific main-text page limit and counting rules, then coordinate text compression, figure/table placement and sizing, page breaks, and whitespace. Iterate within this final phase until the paper satisfies the official limits and remains readable, without violating the venue's formatting rules or sacrificing essential scientific content.

## Tables And Generated Figures

1. Keep figures and tables close to the relevant discussion and preserve reading order. Defer page-density balancing and final placement adjustments to the paper-wide layout phase after all textual revisions are complete.
2. In main result tables, use `#FFC7CE` for best values and `#D9E7F4` for second-best values when highlighting is requested.
3. For generated plots, match the established paper style: main titles, if present, use 25pt bold; subtitles, if present, use 22pt bold; axis labels use 20pt; tick labels use `tick_params` at 15pt; legends use 15pt; axes use `set_facecolor('#f5f5f5')`; borders/spines use linewidth 2; y-axis grids use `ax1.yaxis.grid(True, linestyle='--', linewidth=0.5, zorder=0)` when applicable; layouts use `plt.tight_layout(rect=[0,0,0.99,1])`.
4. For bar charts, draw bar borders. For polar plots, keep `ax1.spines['polar'].set_visible(True)` and `ax1.spines['polar'].set_linewidth(2)`. For multi-axis figures, apply spine and tick styling consistently, e.g. `for spine in axs[0].spines.values(): spine.set_linewidth(2)` and `axs[0].tick_params(axis='both', labelsize=11)` when matching an existing figure family.

## Paragraph Clarity Check (Important)

Use this quick test whenever the user asks whether a paragraph "flows" or is clear.

1. Read as an external reader:
   - Does this paragraph have one explicit message?
   - Does the first sentence state what this paragraph will do?
   - Are all key nouns/terms readable without hidden context?
   - Does each sentence connect to the previous one with a clear relation (cause, contrast, consequence, refinement, example)?
2. Run reverse outlining for the current section:
   - Write down thesis/main claim.
   - Write down each paragraph topic sentence.
   - Write down the evidence/explanation points under each paragraph.
   - Check mapping: topic sentence -> thesis, and evidence -> topic sentence.
   - Revise or remove any paragraph that cannot be mapped cleanly.
3. If flow is still weak, add temporary section headers and explicit transition phrases during revision, then remove unnecessary headers before finalizing.

Source reference for this check:

- `references/does-my-writing-flow-source.md`

## Section Guides

Load only the needed section file:

- Introduction: `references/introduction.md`
- Abstract: `references/abstract.md`
- Related Work: `references/related-work.md`
- Method: `references/method.md`
- Experiments: `references/experiments.md`
- Conclusion: `references/conclusion.md`
- Paper review (Paper Rview): `references/paper-review.md`
- Paragraph clarity source: `references/does-my-writing-flow-source.md`
- Example bank index: `references/examples/index.md`

## Paper Review Core Points

Use `references/paper-review.md` for the full checklist and workflow.

1. Add an end-of-draft self-review question list in five dimensions:
   - contribution,
   - writing clarity,
   - experimental strength,
   - evaluation completeness,
   - method design soundness.
2. Treat claim-evidence alignment as a hard constraint, especially for Abstract and Introduction.
3. Perform adversarial writing: review as a skeptical reviewer and resolve every high-risk question.
4. Revise until major rejection risks are explicitly addressed.

## Execution Rules

1. Build a mini-outline before drafting prose.
2. For each subsection, explicitly include motivation, design, and technical advantage when applicable.
3. If a claim cannot be supported by results, weaken or remove the claim.
4. Before finalizing, append and answer a five-dimension self-review question list, then revise the paper based on unresolved items.
5. Do not load all section references (Introduction/Abstract/Related Work/Method/Experiments/Conclusion) at once; load only the specific section guide needed for the current edit target.
6. Apply `Appendix Placement And Final Layout` when revising the full paper: relocate detailed configuration descriptions when joint appendix submission is permitted, and defer page-limit optimization and final typesetting until all textual revisions are complete.

## Output Contract

When asked to rewrite or draft sections, return:

1. A compact section outline (3-7 bullets).
2. Revised paragraphs with explicit paragraph roles (opening/challenge/method/advantage/evidence/limitation).
3. A short self-review checklist covering clarity, flow, terminology consistency, unsupported claims, and missing evidence.
4. A claim-evidence map for each major claim in the revised text using `Claim: ... | Evidence: ... | Status: supported/needs evidence`.
