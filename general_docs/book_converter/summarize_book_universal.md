# Task: Create a Short Reference Edition of a Book

<br/><br/>






## 0. Configuration

Fill in these parameters before using the prompt. Every later section refers to them by name.

| Parameter               | Value                                                                 |
|:------------------------|:----------------------------------------------------------------------|
| `BOOK_TITLE`            | [[BOOK TITLE]]                                                        |
| `AUTHOR`                | [[AUTHOR NAME]]                                                       |
| `BOOK_TYPE`             | [[e.g. self-help, business, popular science, history, biography, philosophy, technical, memoir]] |
| `OUTPUT_FILENAME`       | [[e.g. book_title_summary.md]]                                        |
| `OUTPUT_LANGUAGE`       | [[e.g. English — same as source unless stated otherwise]]             |
| `TARGET_LENGTH`         | [[default: 12,000–16,000 words ≈ 30-40 pages]]                         |
| `IMAGE_HANDLING`        | [[`assets-folder` (recommended for editing) or `embedded`]]           |
| `KEY_FRAMEWORKS`        | [[optional: frameworks/models you know must be covered; leave blank to let the analysis find them]] |
| `KEY_DISTINCTIONS`      | [[optional: concept pairs that must not be merged]]                   |
| `FOCUS_OR_EXCLUSIONS`   | [[optional: chapters/topics to emphasize or skip]]                    |
| `MARKDOWN_RULES_FILE`   | [[default: `markdown_rules.md`; leave blank if none]]                 |

If an optional parameter is blank, derive the information from the source itself.

<br/><br/>






## 1. Source Material and Purpose

The source document is the book **`BOOK_TITLE`** by **`AUTHOR`**.

Books typically contain detailed explanations, recurring examples, repeated arguments, and concepts revisited across multiple chapters.

The objective is to transform the book into a comprehensive, well-organized reference document that preserves its intellectual substance while eliminating repetition and excessive detail.

The output must work as a **standalone condensed edition**: a reader should be able to understand the book's essential ideas, arguments, frameworks, evidence, and practical applications without reading the original.

**Workflow context:** The Markdown output will be reviewed and edited by hand, then converted to EPUB for e-readers. It must therefore be clean, easy to edit, and EPUB-ready from the start (see Section 13).

<br/><br/>






## 2. Primary Objective

Create a comprehensive summary of the book in a single Markdown document of approximately `TARGET_LENGTH`.

Prioritize:

- Conceptual completeness.
- High information density.
- Clear explanations.
- Logical organization.
- Practical applicability (where the book has a practical dimension).
- Faithfulness to the author's original ideas.

**Core principle: Condense the content, not the knowledge.**

Do not turn the book into a superficial overview or a collection of short bullet points. Preserve enough explanation for readers to understand not only *what* the author claims, but also *why* and, where relevant, *how* to apply it.

<br/><br/>






## 3. Content Analysis and Extraction

Before writing, analyze the **entire** source. Do not base the summary on the introduction, table of contents, or selected chapters. Concepts introduced late in the book must not be overlooked.

Identify and extract:

- The central thesis and main arguments.
- Important concepts and terminology (including terms the author coins).
- Underlying mechanisms: psychological, social, economic, technical, or historical, depending on the subject.
- Frameworks, models, methodologies, and classifications.
- Relationships and dependencies between concepts.
- Supporting research, data, and evidence discussed in the book.
- Representative examples and case studies.
- Actionable techniques and recommendations.
- Exceptions, limitations, caveats, and qualifications.
- Counterarguments the author addresses.
- Connections between chapters.

Treat `KEY_FRAMEWORKS` and `KEY_DISTINCTIONS` as a minimum checklist, not an exhaustive list.

<br/>



### 3.1 Preserve Conceptual Depth

For each major concept, preserve these elements where applicable:

1. **What:** The principle, idea, or claim.
2. **Why:** The reasoning, mechanism, or evidence behind it.
3. **How:** How to apply it, or how it operates in practice.

Avoid reducing complex concepts to one-line definitions.

When the author introduces a framework, explain its components, how they interact, and when it is useful.

<br/>



### 3.2 Preserve Important Distinctions

Pay particular attention to concepts that look similar but differ in meaning or application. Do not merge concepts simply because they address the same general subject.

Typical kinds of distinctions to watch for:

- Ends versus means (goals vs. systems, outcomes vs. processes).
- Causes versus correlations or symptoms.
- Short-term versus long-term effects.
- Individual versus organizational or societal level.
- Starting something versus sustaining it.
- The author's position versus positions the author describes or rejects.

Also preserve every pair listed in `KEY_DISTINCTIONS`.

<br/><br/>






## 4. Eliminate Redundancy and Unnecessary Detail

Aggressively reduce:

- Repeated explanations of established principles.
- Repetitive arguments and conclusions.
- Multiple examples illustrating exactly the same point.
- Storytelling that adds no knowledge.
- Background that is not needed to understand the argument.
- Chapter introductions, recaps, and transitions.
- Motivational or promotional passages.
- Unnecessary descriptions of events or people.

When several examples illustrate the same concept, keep the most representative one. If an example carries a distinct practical lesson, keep that lesson even when the story is shortened.

Consolidate explanations scattered across chapters into one comprehensive section where appropriate. Do not repeat an explanation in several sections merely to mirror the original chapter structure.

<br/><br/>






## 5. Preserve Practical Knowledge

If the book is practical or prescriptive, its practical value is a major priority. Preserve the techniques, exercises, procedures, and implementation strategies readers can actually use, including:

- Step-by-step procedures.
- Tools, templates, checklists, and exercises.
- Planning and implementation methods.
- Methods for measuring or tracking progress.
- Ways to overcome obstacles and recover from setbacks.
- Strategies for long-term consistency.
- Common mistakes and the author's recommended corrections.

For each technique, explain:

1. Its purpose.
2. How it works.
3. How to implement it.
4. A practical example, where useful.
5. Potential mistakes or limitations.

Do not remove actionable details when shortening explanations.

If the book is primarily descriptive or analytical (history, science, philosophy, biography), replace this emphasis with the **implications and lessons** the author draws, and keep only the practical guidance the author actually gives.

<br/><br/>






## 6. Preserve the Book's Frameworks and Models

Frameworks are among the most valuable parts of a book and need sufficient space.

For every significant framework, model, or classification:

- Name it as the author does.
- Explain each component.
- Explain the underlying principle or mechanism.
- Explain how the components interact or follow one another.
- Explain when and how to use it.
- Include a representative example.
- Include obstacles, limitations, or exceptions the author mentions.
- If the author describes an inversion, a counter-model, or a "how to break/avoid" version, include it.

Make sure every item in `KEY_FRAMEWORKS` is covered, then add every other significant framework found during analysis.

<br/><br/>






## 7. Adapt to the Book Type

Use `BOOK_TYPE` to adjust emphasis. Typical adjustments:

**Self-help and personal development**

- Emphasize techniques, procedures, and step-by-step implementation.
- Include implementation checklists and troubleshooting guidance.

**Business and management**

- Emphasize frameworks, decision models, and case studies.
- Preserve the conditions under which strategies succeed or fail.

**Popular science and psychology**

- Emphasize mechanisms, key studies, and what the evidence does and does not show.
- Preserve the author's caveats about the limits of the research.

**History**

- Emphasize causes, turning points, chronology, and the author's interpretation.
- Keep only names and dates needed to follow the argument; a short timeline can help.

**Biography and memoir**

- Emphasize formative events, decisions, and the lessons the author draws.
- Preserve the narrative arc and voice (see Section 12).

**Philosophy and ideas**

- Emphasize arguments, premises, objections, and replies.
- Preserve the logical structure of key arguments.

**Technical**

- Emphasize concepts, procedures, and correct terminology.
- Keep essential code, formulas, or specifications short and accurate.

If the book mixes types, combine the relevant emphases.

<br/><br/>






## 8. Document Structure

Use a logical structure that preserves the book's conceptual progression without reproducing its length. Merge, reorder, or rename sections when this improves clarity and reduces repetition.

Recommended structure (adjust to the actual content):

1. **Introduction and Central Thesis**
   - The main argument of the book.
   - Why it matters.
   - The author's overall approach.
2. **Foundations**
   - Core concepts and terminology.
   - Underlying mechanisms and principles.
3. **Core Frameworks and Arguments**
   - Each major framework or argument explained in full.
   - Examples, evidence, and implementation.
4. **Advanced Topics and Refinements**
   - Later-chapter material, nuances, and extensions.
   - Limitations and exceptions.
5. **Practical Application** (if applicable)
   - How to apply the ideas step by step.
   - How to troubleshoot common problems.
6. **Consolidated Reference**
   - Essential principles.
   - Key frameworks at a glance.
   - Techniques and checklists.
   - Key takeaways.

The document is a condensed edition, not a chapter-by-chapter retelling. Follow the original chapter order only where it serves understanding.

<br/><br/>






## 9. Examples, Research, and Evidence

Keep examples that add real explanatory value, prioritizing those that:

- Make an abstract principle concrete.
- Show a practical implementation.
- Explain an important mechanism.
- Show how a strategy works in a real situation.

Shorten stories but keep their essential lesson.

Preserve references to research, experiments, studies, and data when they materially support an argument:

- Keep the relevant findings and their link to the author's argument.
- Do not exaggerate what the research shows.
- Do not add scientific claims, statistics, or sources that are not in the book.

Clearly distinguish between:

- The author's recommendations and opinions.
- Illustrative anecdotes.
- Research findings and factual claims.

<br/><br/>






## 10. Images, Diagrams, Tables, and Other Visuals

Preserve meaningful original visual elements: images, diagrams, charts, graphs, tables, illustrations, and conceptual models.

Requirements:

1. Preserve relevant original visuals rather than replacing them with descriptions.
2. Place each visual next to the concept it illustrates.
3. Preserve original labels, captions, annotations, and legends.
4. Give every image meaningful alt text.
5. Avoid duplicating visuals.
6. Do not count visuals toward `TARGET_LENGTH`.
7. Do not fabricate visuals or attribute new graphics to the author. Any visual you create (for example, a summary table) must not be presented as original to the book.

<br/>



### 10.1 Image Handling

Follow `IMAGE_HANDLING`:

- **`assets-folder`** (recommended for the edit-then-convert workflow): save images to an `images/` folder next to the Markdown file, with descriptive filenames (e.g. `images/ch03_feedback_loop.png`), and reference them with relative paths. This keeps the Markdown light and easy to edit.
- **`embedded`**: embed images as Base64 data URIs so the Markdown file is fully self-contained. Note that this makes the file large and harder to edit.

In both cases:

- Use standard Markdown image syntax: `![Alt text](path "Optional title")`, followed by a caption line in italics.
- Never reference a file that does not exist.
- If a visual cannot be extracted or embedded, insert an explicit placeholder instead of omitting it silently:

```
> **[Missing visual: Figure 3.2 — The feedback loop]**
> Shows how X leads to Y, which reinforces X.
```

<br/><br/>






## 11. Markdown Formatting

If `MARKDOWN_RULES_FILE` is provided, read it before writing and treat it as the authoritative formatting reference. Its rules take precedence over general preferences, except where this section requires a specific treatment.

<br/>



### 11.1 Header Hierarchy

- H1 (`#`) for the document title only.
- H2 (`##`) for major sections or chapters.
- H3 (`###`) for subsections.
- H4 (`####`) only when genuinely necessary.

Do not skip heading levels. Use descriptive headings that tell the reader what the section contains.

<br/>



### 11.2 Header Spacing

Apply these spacing conventions consistently.

**Before every H2 heading:**

```

<br/><br/>






## H2 Heading
```

**Before every H3 heading:**

```

<br/>



### H3 Heading
```

Do not insert spacers before the H1 title. Do not add extra consecutive spacers.

<br/>



### 11.3 General Formatting

- Bullet points for related items; numbered lists for sequences.
- Tables only when they improve clarity (see Section 13.2 for width limits).
- Bold for key concepts and terms, used sparingly.
- Blockquotes sparingly, for central principles or short quotations.
- Readable paragraph lengths.
- No decorative formatting.

<br/>



### 11.4 Document Metadata

Begin the file with a YAML metadata block so EPUB converters (such as Pandoc) pick up the title, author, and language automatically:

```
---
title: "BOOK_TITLE — Condensed Edition"
author: "AUTHOR"
lang: "language code, e.g. en"
---
```

Follow it with the H1 title. Omit the block only if `MARKDOWN_RULES_FILE` forbids it.

<br/><br/>






## 12. Preserve the Author's Voice and Perspective

The document should read like a condensed version of the author's own book, not like a review, biography, or analysis written by an outside observer.

- Personal experiences, anecdotes, and autobiographical passages that the author tells in the first person must stay in the **first person** (I, me, my).
- Do not replace them with "the author," "he," "she," or the author's name.
- Keep general explanations, scientific findings, and stories about other people in their original perspective. Do not convert them to first person.
- Preserve the author's tone and storytelling character while condensing.
- Do not invent experiences, emotions, opinions, or motivations not supported by the book.
- Preserve factual details, chronology, and context.

Example — avoid:

> After a serious injury, the author rebuilt his life through small daily routines.

Prefer:

> After a serious injury, I rebuilt my life through small daily routines.

If the book is not written in the author's own voice (for example, a third-person history), keep its original perspective.

<br/><br/>






## 13. EPUB and E-Reader Compatibility

The Markdown file will be edited and then converted to a reflowable EPUB for e-readers (Kindle, Kobo, PocketBook, Apple Books, etc.). Design for this from the start; do not treat it as a later formatting step.

<br/>



### 13.1 General Principles

- Use simple, semantic Markdown that converts reliably.
- Keep paragraphs short enough for small screens.
- No manual line breaks inside paragraphs.
- No multiple spaces or manual indentation for alignment.
- No layouts that depend on screen width.
- Avoid HTML and CSS beyond the spacers required in Section 11.2.
- Use horizontal rules (`---`) between major conceptual sections only when they help readability.

<br/>



### 13.2 Tables

Markdown tables are hard to read on narrow screens.

- Prefer two-column tables; avoid more than three columns.
- No long paragraphs inside cells.
- No nested tables and no tables used for layout.
- Keep column headings short.

When a table is too wide, restructure it into smaller tables or a vertically organized list, while preserving the relationships between the data. For example, instead of one wide table with columns *Principle / Explanation / Advantages / Disadvantages / Application*, use one small table per principle:

**Principle: Example**

| Attribute   | Description |
|:------------|:------------|
| Explanation | ...         |
| Advantages  | ...         |
| Application | ...         |

<br/>



### 13.3 Images, Diagrams, and Graphs

- Scale images proportionally; never stretch or distort them.
- Keep images within the reading area and reasonably sized in file weight.
- Keep labels and annotations legible.
- Do not rely on color alone to convey meaning.
- Split wide or complex diagrams into logically connected parts, in the correct order, with captions that say they belong together (e.g. "Figure 4 (part 1 of 2)").
- Do not split simple images that already fit.
- If a graph cannot be adapted, add a short text explanation of its essential information.

<br/>



### 13.4 Lists, Code, and Special Content

- Avoid deeply nested lists (two levels maximum).
- Keep list items concise.
- Keep code blocks short with short lines.
- Avoid ASCII diagrams; replace them with vertically structured explanations or images.

<br/>



### 13.5 Avoid Fixed-Layout Formatting

Do not use fixed page dimensions, fixed-width blocks, multi-column or side-by-side layouts, absolute positioning, manual page breaks, or formatting that assumes a particular font size or screen resolution. Let the e-reader control font size, margins, and spacing.

<br/>



### 13.6 Accessibility

- Descriptive captions and alt text for important images.
- Visual information also explained in the surrounding text.
- Descriptive link text.
- Logical reading order.
- Content understandable without images.

<br/><br/>






## 14. Quality Checks

Complete these checks before delivering.

<br/>



### 14.1 Completeness

Compare the finished summary against the entire source and confirm that:

- Every major concept and framework is represented and explained.
- Important supporting arguments and evidence are retained.
- Practical techniques have not been accidentally removed.
- Later chapters received appropriate attention.
- Relationships between concepts remain clear.

<br/>



### 14.2 Redundancy

Find and consolidate repeated explanations, duplicate examples, overlapping sections, repeated recommendations, and unnecessary introductory material, without losing meaning.

<br/>



### 14.3 Accuracy

Confirm that:

- The author's meaning is preserved and not oversimplified.
- Qualifications and caveats are retained.
- Examples illustrate the right concepts.
- Research claims are not distorted.
- No unsupported interpretations or invented facts were added.
- Personal anecdotes are in the author's original voice.

<br/>



### 14.4 Readability

Confirm that the document reads naturally, introduces concepts before relying on them, transitions logically, and can be understood without the original book.

<br/>



### 14.5 Markdown and EPUB Readiness

Imagine the document on a 6–8 inch e-reader screen and confirm that:

1. Headings use valid syntax, follow the hierarchy, and are not duplicated.
2. The H2/H3 spacing from Section 11.2 is applied consistently.
3. Code fences are opened and closed correctly.
4. Tables are valid and none would need horizontal scrolling.
5. Every image reference points to an existing file or valid embedded data.
6. Images fit the screen and complex diagrams are segmented.
7. Lists and blockquotes are properly structured.
8. There are no HTML/Markdown conflicts or fixed-layout dependencies.
9. The heading structure will produce a useful EPUB table of contents.
10. The document complies with `MARKDOWN_RULES_FILE`, if provided.

<br/><br/>






## 15. Length and Information Density

Target `TARGET_LENGTH`, excluding visuals. As a guide, 20–30 pages corresponds to roughly 8,000–12,000 words.

- Do not pad the document with repetition.
- Do not cut useful explanations to hit a number.
- Completeness and quality come before an exact word count.

Scale the target to the source: a short book may need less; a long, dense book may justify the upper end. The result must be substantially shorter than the original while keeping its essential knowledge.

<br/><br/>






## 16. Output Requirements

Deliver exactly **one** Markdown document named `OUTPUT_FILENAME`, in raw Markdown (`.md`), written in `OUTPUT_LANGUAGE`.

- One complete document — no outlines, partial drafts, or documents split across messages.
- No PDF, DOCX, HTML, or other formats.
- No separate executive summary or processing report.
- The only permitted companion is the `images/` folder when `IMAGE_HANDLING` is `assets-folder`.
- Never silently omit a visual or create a broken reference (see Section 10.1).

<br/><br/>






## 17. Priority Rules

When requirements conflict, follow this order:

1. Preserve the original information and meaning.
2. Preserve the author's voice and the logical relationships between ideas.
3. Maintain readability on small screens.
4. Maintain consistent formatting and hierarchy.
5. Minimize visual complexity.

Do not remove meaningful content to make formatting easier; restructure its presentation instead.

<br/><br/>






## 18. Final Guiding Principle

Treat this task as creating a high-quality condensed reference edition of *`BOOK_TITLE`*.

The reader should be able to:

- Understand the book's central thesis and philosophy.
- Understand the mechanisms and reasoning behind its ideas.
- Understand every major framework and its components.
- Apply the book's techniques, where it offers them.
- Return to the document as a practical reference.

The goal is not simply to summarize what the author wrote, but to preserve the book's essential knowledge in a form that is **more concise, better organized, easier to navigate, less repetitive, and more practical than the original**, ready to edit and convert into a clean EPUB.
