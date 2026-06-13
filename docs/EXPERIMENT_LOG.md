# Experiment Log

This log records the main notebook branches in the project.

## Main Notebooks

| Notebook | What it attempted | What it showed | Status |
| --- | --- | --- | --- |
| `notebooks/resume_layout_detectron2.ipynb` | Set up a Detectron2 resume-layout detection attempt around a user-uploaded COCO dataset. | The notebook contains dataset registration, Mask R-CNN/Faster R-CNN configuration, and prediction/visualization scaffolding. | Partial. Useful as evidence of a resume-region detection attempt, not a trained or finished detector. |
| `notebooks/layoutparser_document_regions.ipynb` | Use LayoutParser and Detectron2-backed document models for region detection and OCR. | Explored PubLayNet-style region extraction and text/OCR follow-up. | Partial. Useful for understanding document layout extraction. |
| `notebooks/layoutlmv3_document_classifier.ipynb` | Probe LayoutLMv3 with a public RVL-CDIP document classifier. | Demonstrated use of layout-aware document models and image/text preprocessing. | Probe only. No custom classifier was trained. |
| `notebooks/groundingdino_sam_bbox_extraction.ipynb` | Try GroundingDINO and Segment Anything for general box/segment extraction from images. | Shows one rough route for element discovery from images, but not a validated webpage-structure pipeline. | Incomplete. Setup and path issues remained. |
| `notebooks/layout_graph_rcnn_sketch.ipynb` | Sketch a detector plus graph relation model with z-index and relation heads. | Captures the intended graph-model direction, but it remains a conceptual sketch rather than a dataset-backed model. | Architecture sketch. Not a completed runnable model. |
| `notebooks/fone_numeric_reasoning_experiment.ipynb` | Test Fourier-style number embeddings for arithmetic-style prediction. | Connects numeric embedding ideas to the CSS-coordinate problem only indirectly, through a proxy arithmetic task. | Tangent. |
| `notebooks/fone_github_recreate_attempt.ipynb` | Clone or run a public FoNE-style path and test addition inference. | Documents an attempt to reuse external FoNE work. | Incomplete because the model identifier/path was not available in the original run. |
| `notebooks/fone_seq2seq_addition_attempt.ipynb` | Create a synthetic addition dataset and try a Seq2Seq training setup. | Records another route for testing numeric reasoning. | Tangent. Not part of the main layout pipeline. |

## Main Takeaways

- Existing document-layout tools can provide useful bounding boxes and region labels.
- A layout-aware system needs hierarchy, not only boxes.
- Predicting HTML/CSS from a screenshot appears to be partly a graph problem and partly a numeric layout problem.
- Normal token-level generation may be a weak fit for precise coordinates and CSS values, but that was not directly validated here.
- The project needed a clean dataset pipeline before any serious model training could happen.
