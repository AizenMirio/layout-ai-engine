# Limitations

## No Final Trained Model

The project did not produce a final end-to-end layout-to-code or layout-editing model. The notebooks are component experiments and architecture sketches.

## No Reproducible Benchmark

No benchmark results, accuracy numbers, or model comparisons are reported here.

## No Complete Dataset Pipeline

The dataset pipeline for scraping/rendering webpages and extracting DOM/layout supervision was not completed in the available files. No scraped dataset is included.

## No Canonical Structural Target

The project did not settle on a canonical intermediate representation for layout structure. Multiple DOM/CSS programs can render to visually similar outputs, so structure recovery from an image stays ambiguous without a stronger target definition.

## No Product UI

The idea included a possible editable interface similar in spirit to design-to-code tools, but no working web editor is included here.

## Colab And Dependency Drift

Several notebooks were written for Google Colab and depend on heavyweight or fast-changing packages such as Detectron2, LayoutParser, GroundingDINO, Segment Anything, Transformers, PyTorch Geometric, and OCR tooling. Some original cells had setup or path errors.

## Notebook Quality

The notebooks are working notebooks and are not packaged, tested, or maintained as a stable API.

## Missing Full Data Pipeline

The available files do not include a full webpage scraping and dataset-building pipeline.
