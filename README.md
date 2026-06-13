# Layout AI Engine

Layout AI Engine was an early project about turning visual layouts into structured representations that could later be translated into code or edited more systematically. The work centered on hierarchy, bounding boxes, local structural relations in container-driven layouts, and numerical handling for CSS-like values.

The repository contains notebooks, notes, and architecture sketches from that work. The main artifacts are component experiments and design notes rather than a complete system.

## Main Themes

- separating layout structure from textual content;
- representing layout as a hierarchy or graph instead of only a flat output sequence;
- using sparse structural bias for layouts dominated by flexbox, grid, and similar container-driven patterns;
- recovering useful regions and bounding boxes from documents or screenshots;
- exploring number-aware representations for CSS-like coordinates and values.

## Pipeline Sketch

The main pipeline sketch in the project was:

```text
image/document
  -> object/layout detector
  -> initial blocks and bounding boxes
  -> graph generator for a DOM-like hierarchy
  -> graph and layout model for CSS and wrapper prediction
  -> layout simulator or renderer for coordinate feedback
  -> transformer decoder for HTML/CSS generation
```

One recurring idea in the notes was that container-driven layouts often propagate structure through a small neighborhood of related elements, even though full CSS behavior also depends on ancestors, siblings, the cascade, and viewport conditions. That led to trying boxes and relations first, then using a graph-aware representation for code generation or editing.

## Repository Map

| Path | Purpose |
| --- | --- |
| `notebooks/` | Colab notebooks for the main project branches. |
| `docs/PROJECT_UNDERSTANDING.md` | Main project narrative and explanation of the architecture. |
| `docs/EXPERIMENT_LOG.md` | Notebook-by-notebook summary of what was attempted. |
| `docs/DATASET_NOTES.md` | Notes on the data directions behind the project. |
| `docs/LIMITATIONS.md` | Main limitations of the project as it exists here. |
| `docs/architecture_ideation.md` | Architecture note describing the pipeline sketch. |
| `references/` | Short notes on papers, datasets, and model families that shaped the project. |

## Notebook Map

| Notebook | Role |
| --- | --- |
| `notebooks/resume_layout_detectron2.ipynb` | Detectron2 experiment for resume/document region detection from a COCO-style upload. |
| `notebooks/layoutparser_document_regions.ipynb` | LayoutParser/OCR exploration for document region extraction. |
| `notebooks/layoutlmv3_document_classifier.ipynb` | LayoutLMv3/RVL-CDIP document classification probe. |
| `notebooks/groundingdino_sam_bbox_extraction.ipynb` | GroundingDINO + SAM attempt for screenshot/image box extraction. |
| `notebooks/layout_graph_rcnn_sketch.ipynb` | PyTorch sketch of graph relation, z-index, and GNN ideas. |
| `notebooks/fone_numeric_reasoning_experiment.ipynb` | Fourier-style numeric embedding tangent for arithmetic/CSS value prediction. |
| `notebooks/fone_github_recreate_attempt.ipynb` | Attempt to recreate/run the public FoNE path. |
| `notebooks/fone_seq2seq_addition_attempt.ipynb` | Seq2Seq addition dataset experiment inspired by FoNE. |

## Suggested Reading Order

1. Start with `docs/PROJECT_UNDERSTANDING.md`.
2. Read `docs/EXPERIMENT_LOG.md` for what each notebook actually did.
3. Read `docs/DATASET_NOTES.md` to understand the dataset direction.
4. Read `docs/architecture_ideation.md` for the pipeline sketch.
5. Use `references/` for the external ideas behind the project.
