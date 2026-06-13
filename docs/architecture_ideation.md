# Architecture Ideation

This note describes the layout pipeline sketch and update rules discussed in the project notes.

## Original Pipeline Sketch

1. Image -> object detector -> initial blocks and bounding boxes.
2. Graph generator -> partial DOM graph.
3. Graph plus intuition -> predict:
   - where new divs are needed;
   - which nodes they wrap;
   - what CSS to apply.

Proposed output shape:

```text
[[css properties], target node, [require_invisible(Boolean) ? relation_corresponding : False]]
```

The graph module outputs a graph.

This sketch came from early project notes. In particular, the graph-generation step remained unresolved because visual boxes do not uniquely determine wrappers, grouping intent, or a canonical DOM/CSS program.

## Loss Idea

The note proposed either:

- a reward system; or
- a coordinate-loss-style objective over parent-child relationships.

The key working simplification was that some layout regimes, especially those dominated by flexbox, grid, and similar container-driven framework patterns, could be modeled mainly through parent-child and nearby structural relationships. Real CSS behavior is broader than that and also depends on siblings, ancestors, cascade rules, and viewport conditions.

## Graph Update Ideas

Two update paths were considered.

### Option A: Differentiable Approximate Layout

Train a small neural network that learns how CSS properties such as flex, grid, and padding change bounding boxes.

This would likely require a heavily simplified layout language before it became realistic.

Input:

```text
CSS + child coordinates
```

Output:

```text
new parent coordinates + updated child coordinates
```

### Option B: Browser Rendering Engine

Use Puppeteer or headless Chrome to simulate layout accurately, then compare predicted coordinates with actual rendered coordinates.

This option is less differentiable but closer to real CSS behavior, and it was the more realistic direction if exact CSS semantics mattered.

## Later Stages

4. Layout simulator -> render updated coordinates.
5. Loss:
   - coordinate error;
   - DOM mismatch;
   - CSS plausibility.
6. Transformer decoder -> HTML/CSS generation.

## Interface Note

The layout simulator idea included a JSON-to-graph converter where the graph could be plotted and edited visually.

## Reward Learning Note

The original note mentioned RLHF or reward-based training where the reward could be based on minimizing the coordinate, DOM, and CSS plausibility losses. This was not developed into a concrete training plan.
