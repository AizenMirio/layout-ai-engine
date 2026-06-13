# Project Understanding

## The Core Idea

Layout AI Engine started from a practical frustration: language models were becoming good at code, but weak at placing things precisely. HTML and CSS are code, but visual layout is also geometry, hierarchy, and constraints. A model that treats a webpage as one long text sequence may learn tags and class names while still missing the spatial relationships that make a layout look correct.

The project took a more structured path: represent a visual layout as objects, bounding boxes, local relations, and CSS effects. Then use that structure to support tasks such as screenshot-to-code generation, layout transformation, document reconstruction, and interface editing.

## Why Structure Matters

HTML/CSS is naturally hierarchical:

- a parent container constrains its children;
- many CSS properties only affect local relationships;
- visual grouping often maps to DOM grouping;
- layout changes are usually local before they are global.

One idea in the project was that, for layouts dominated by container-driven rules such as flexbox, grid, and framework patterns built on top of them, a model might benefit from sparse attention biased toward an element, its parent, children, and nearby siblings instead of relying only on global attention over a full flattened HTML/CSS sequence. This was a layout-specific bias for some regimes, not a statement about all CSS behavior.

## Architecture

The main architecture sketch was:

```text
image/document
  -> object detector or layout parser
  -> labeled bounding boxes
  -> DOM-like graph generator
  -> graph and layout model
  -> CSS and wrapper prediction
  -> layout simulator or renderer
  -> coordinate, DOM, and CSS plausibility losses
  -> HTML/CSS decoder
```

The notebooks cover several parts of this larger structure, but the project did not reach a final decoder or a full training setup.

## Component Meaning

**Object/layout detection:** recover regions such as text blocks, headers, tables, figures, resume sections, buttons, or image blocks from a screenshot or document.

**Bounding boxes:** provide the geometric signal needed to compare predicted and rendered layouts.

**Graph generator:** infer parent-child, sibling, containment, and stacking relations from detected boxes. This turned out to be one of the hardest parts, because multiple DOM/CSS structures can render to visually similar layouts.

**CSS/layout intuition:** predict whether a group should be represented by flex, grid, padding, absolute positioning, wrapper divs, or another structure.

**Layout simulator:** render candidate HTML/CSS and compare the resulting coordinates against the target layout. The notes considered both a neural approximate simulator and a real browser renderer such as Puppeteer or Chrome, but neither path was developed into a full training setup.

**Numeric reasoning branch:** investigate whether CSS coordinates and values need representations better than normal text tokenization. This motivated the FoNE-inspired notebooks.

## Why Plain Screenshot-to-Code Felt Insufficient

The notes repeatedly separate an image into:

```text
image = layout structure + content inside layout elements
```

This separation matters because two documents can share the same layout but contain different text, and a layout can be transformed while preserving content. It also matters because many different DOM/CSS programs can produce visually similar outputs, so the project needed an intermediate structural representation rather than assuming a screenshot has a single obvious code target.

The project aimed to recover the structure first, then use that structure for generation or manipulation.

## Where The Work Reached

The work in the repo reached this stage:

- Colab notebooks tested existing layout/document models.
- Detectron2 was tried for resume region detection.
- LayoutParser was explored for document blocks and OCR.
- LayoutLMv3 was probed for document classification.
- GroundingDINO and SAM were tried as a rough feasibility probe for generic bounding-box extraction.
- PyTorch sketches explored graph relation heads and GNN-style processing.
- FoNE-style number embeddings were explored through arithmetic-style proxy tasks rather than a direct CSS regression setup.

The repo does not include:

- a final trained layout-to-code model;
- a complete dataset pipeline;
- a reliable interface;
- a benchmarked evaluation.
