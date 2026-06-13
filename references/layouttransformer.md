# LayoutTransformer

Reference: https://arxiv.org/abs/2006.14615

LayoutTransformer frames layout generation and completion as a self-attention problem over layout primitives. It mattered here because Layout AI Engine also treated layout as a set of structured visual elements rather than a single flat image.

Connection to this project:

- supports the idea that layout can be generated from primitives;
- motivates element-level representations;
- shows an existing attention-based treatment of layout components;
- contrasts with this project's local hierarchy idea, where attention would be biased toward parent/child relationships.
