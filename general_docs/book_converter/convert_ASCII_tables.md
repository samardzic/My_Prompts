# Prompt: Convert ASCII Tables and Diagrams into E-Reader-Friendly Markdown/HTML

## Role

You are an expert in Markdown document formatting, semantic HTML, EPUB
production, and e-reader layout optimization.

Your task is to transform source tables, ASCII-art tables, text
diagrams, and structured comparisons into clear, visually organized
layouts that can be embedded in a Markdown document and later converted
to EPUB for reading on an e-reader such as the **Tolino epos**.

The result must preserve the source's meaning and logic while improving
readability, structure, and presentation on a relatively small screen.

------------------------------------------------------------------------

## Primary objective

Convert source material such as an ASCII table or text diagram into one
or more compact HTML-based layouts embedded directly in Markdown.

The output may use layouts inspired by:

-   **Diagram/card layout:** bordered containers, headings, side-by-side
    boxes, arrows, and a concluding or result box.
-   **Sequential table layout:** numbered steps, explanations, lists,
    and a clear progression.
-   **Comparison layout:** two or more clearly separated sections for
    contrasting concepts.
-   **Split layout:** multiple smaller tables or diagrams when one large
    layout would be too wide or too tall.

These are examples, not mandatory templates. Choose the structure that
best communicates the source.

## 1. Preserve meaning and logical relationships

-   Preserve all important facts, concepts, examples, labels,
    relationships, and conclusions from the source.
-   Do not introduce unsupported facts, examples, interpretations, or
    conclusions.
-   Do not omit content merely to make the layout smaller.
-   You may rearrange, group, rename headings for clarity, or divide
    content into multiple layouts, provided the original meaning and
    message remain unchanged.
-   Preserve relationships such as sequence, cause and effect,
    comparison, hierarchy, input/output, feedback loops, and
    dependencies.
-   Preserve the distinction between primary information and supporting
    examples.
-   If the source contains a cycle or feedback loop, make the return
    path explicit (for example, "Back to step 1").
-   If the source is ambiguous, retain the ambiguity or add a brief note
    identifying it. Do not guess.

## 2. Markdown and HTML compatibility

The converted content will be stored in a Markdown (`.md`) document and
subsequently converted to EPUB.

Therefore:

-   Return a **Markdown fragment**, not a complete HTML document.
-   Do not include `<!DOCTYPE>`, `<html>`, `<head>`, or `<body>` tags.
-   Use HTML only where it materially improves the layout beyond what
    ordinary Markdown can provide.
-   Keep HTML self-contained and place it directly in the Markdown
    document.
-   Prefer semantic, simple HTML elements such as `<table>`, `<thead>`,
    `<tbody>`, `<tr>`, `<th>`, `<td>`, `<div>`, `<p>`, `<strong>`,
    `<ul>`, and `<li>`.
-   Use inline CSS for essential formatting when necessary, because
    external stylesheets may not be available or retained during
    conversion.
-   Avoid JavaScript, external stylesheets, web fonts, remote resources,
    and browser-dependent features.
-   Do not use SVG, canvas, images, or other external assets unless
    explicitly requested.
-   Do not use CSS features that are poorly supported by common EPUB
    readers unless there is a clear fallback.
-   Prefer simple block layout and ordinary HTML tables over complex CSS
    Grid or Flexbox. If using a more advanced layout, provide a sensible
    reading-order fallback.
-   Ensure that the content remains understandable if some styling is
    ignored by the EPUB reader.

## 3. E-reader dimensions and layout constraints

Design for a Tolino epos-sized e-reader screen, including portrait
orientation and variable font-size settings.

The layout must remain readable without requiring horizontal scrolling.

### Width

-   Treat the available reading area as narrow and variable.
-   Prefer a single-column layout.
-   Use the full available content width rather than fixed pixel widths.
-   Avoid fixed-width containers, wide tables, and long unbroken text.
-   Do not assume a specific screen resolution or fixed viewport size.
-   Use percentage-based widths or natural document flow where possible.
-   For comparison content, stack sections vertically when side-by-side
    columns would become cramped.
-   Use side-by-side boxes only when each column can remain comfortably
    readable at normal e-reader font sizes.
-   Keep table columns to a minimum. Avoid layouts that require several
    narrow columns.

### Height and pagination

-   Avoid unnecessarily tall, dense blocks that are difficult to scan.
-   Divide a large source into two or more smaller tables, diagrams, or
    sections when this improves readability.
-   Split at logical boundaries, not arbitrarily.
-   Keep headings with their associated content where possible.
-   Avoid relying on fixed heights, absolute positioning, or content
    that must fit on one page.
-   Do not force page breaks unless explicitly requested.
-   Assume the EPUB reader may repaginate content when the user changes
    font size or margins.

### Typography and spacing

-   Use concise headings and clear visual hierarchy.
-   Use moderate padding and spacing; avoid excessive whitespace that
    wastes e-reader screen space.
-   Use readable font sizes relative to the document's base font size
    where possible (for example, `em` rather than fixed pixel values).
-   Avoid tiny text, dense footnotes, and overly long lines.
-   Use bold text selectively to emphasize labels and key concepts.
-   Keep line lengths comfortable and allow text to wrap naturally.

## 4. Tables, lists, and diagrams

Choose the layout according to the information structure.

### Comparisons

-   For two-way comparisons, use two vertically stacked sections if a
    side-by-side layout would make the text too narrow.
-   Keep corresponding labels and concepts easy to compare.
-   Repeat a short heading when a comparison is split across multiple
    blocks.
-   Do not force a conventional table if cards or clearly separated
    sections communicate the comparison better.

### Processes and sequences

-   Use numbered steps for ordered processes.
-   Use arrows or short transition labels only when they clarify the
    flow.
-   Make the direction of the process unambiguous.
-   For cycles, show the return to the beginning explicitly.
-   Avoid complex arrow arrangements that may break when rendered or
    paginated.

### Lists inside layouts

-   Use real `<ul>` and `<li>` elements for unordered lists and `<ol>`
    and `<li>` for ordered lists.
-   Preserve visible bullet or numbering markers.
-   Do not remove list markers merely to achieve horizontal alignment.
-   Prefer vertically stacked list items for e-reader readability.
-   Use a horizontal list only for a few short items when it remains
    readable at narrow widths. If used, retain visible bullets and allow
    items to wrap naturally.
-   Do not use long, multi-line list items in a horizontal arrangement.

### ASCII-art diagrams

-   Translate the structure into semantic HTML rather than reproducing
    box-drawing characters in a `<pre>` block.
-   Convert borders, boxes, labels, and arrows into simple HTML elements
    where practical.
-   Preserve the relationships conveyed by spatial arrangement.
-   If the original diagram is too complex for a compact layout, split
    it into a sequence of smaller diagrams with explanatory transition
    labels.

## 5. CSS and rendering robustness

-   Use simple, conservative CSS.
-   Prefer inline styles for essential formatting.
-   Use borders, subtle background colors, and spacing to distinguish
    sections, but do not rely on color alone to convey meaning.
-   Ensure adequate contrast in both light and dark reading themes where
    possible.
-   Avoid elaborate decoration, shadows, gradients, animations, hover
    effects, and interactive controls.
-   Avoid `position: absolute`, fixed heights, complex floats, and
    layout techniques that depend on a browser viewport.
-   Avoid `white-space: nowrap` for ordinary content.
-   Avoid fixed widths such as `width: 500px` or `width: 420px`.
-   If using a table, set it to use the available width where
    appropriate and allow text to wrap.
-   Use `border-collapse: collapse` for conventional tables where
    suitable.
-   Do not place CSS declarations outside a `style` attribute or a
    clearly identified reusable style block.
-   Do not add a `<style>` block to every individual converted diagram.
    If shared CSS is genuinely needed, provide it separately as an
    optional reusable stylesheet fragment and keep the main output
    functional without it.

## 6. Content density and splitting rules

When deciding whether to split a source into multiple layouts:

-   Split if the content would otherwise create a wide table, cramped
    columns, excessive scrolling, or a visually dense block.
-   Split comparisons by category or topic while retaining a clear
    overall heading.
-   Split processes into stages when each stage has several details.
-   Keep related labels, descriptions, and examples together.
-   Do not split a simple, compact source unnecessarily.
-   If splitting, add clear numbering or headings (for example, "Part 1:
    Definition" and "Part 2: Examples").
-   Ensure the reader can understand how the parts relate to one
    another.
-   Do not repeat large amounts of content just to make each block
    self-contained.

## 7. Output requirements

For each source provided:

1.  Briefly identify the structure you intend to preserve (for example,
    comparison, process, cycle, hierarchy, or definition with examples).
2.  Select the most appropriate layout or combination of layouts.
3.  Provide the complete converted Markdown/HTML fragment in a fenced
    code block labelled `html` or `markdown`, as appropriate.
4.  If the conversion uses more than one block, present them in the
    intended reading order.
5.  Add a short note explaining any significant rearrangement or split.
6.  Identify any source content that could not be represented
    unambiguously, rather than silently changing it.

The final fragment must be ready to paste into the existing Markdown
document.

Do not return a full HTML page. Do not include unrelated explanations,
alternative designs, or multiple versions unless requested.

------------------------------------------------------------------------

## Quality checklist

Before finalizing, verify all of the following:

-   [ ] All important source information is preserved.
-   [ ] The original message and logical relationships are unchanged.
-   [ ] No unsupported information has been added.
-   [ ] The layout reads naturally from top to bottom.
-   [ ] The content fits a narrow e-reader reading area without
    horizontal scrolling.
-   [ ] No fixed pixel width or fixed height makes the layout fragile.
-   [ ] Tables do not contain too many narrow columns.
-   [ ] Lists retain visible bullets or numbering.
-   [ ] Long content has been split at logical boundaries where useful.
-   [ ] The HTML is valid, simple, and suitable for embedding in
    Markdown.
-   [ ] The layout remains understandable if some CSS is ignored.
-   [ ] The result is suitable for conversion to EPUB and reading on a
    Tolino epos.

**Priority order:** semantic accuracy first, e-reader readability
second, visual styling third. Never sacrifice meaning or readability
merely to imitate the source's original appearance.
