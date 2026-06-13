# Dataset Notes

No dataset is included in the current files. The project depended on Colab uploads, external model downloads, and early dataset-building ideas.

## Resume Layout COCO Data

The resume-layout notebook expected a user-uploaded COCO-style zip with train/test images and `_annotations.coco.json`.

This path was useful because resumes have clear visual sections:

- headers;
- names and contact blocks;
- education sections;
- experience sections;
- skills sections;
- text groups and columns.

The data itself is not included in the current files.

## Website HTML/CSS Data

One direction in the project was to use websites as a natural layout dataset:

- HTML gives structure.
- CSS gives layout rules.
- browser rendering gives coordinates.
- screenshots give visual targets.

The intended preprocessing direction was:

1. fetch or collect webpage HTML/CSS;
2. render pages in a browser;
3. extract element bounding boxes;
4. normalize units to pixels and viewport-relative coordinates;
5. simplify or filter layout-unrelated CSS;
6. turn DOM trees into input/output sequences or graphs.

A full scraping and data-building pipeline is not present in the available files.

This also splits the project into two different settings that should not be confused:

1. webpage-supervised training, where HTML/CSS and rendered coordinates are available from the browser;
2. screenshot-only inference, where structure must be inferred from pixels.

The first setting is much easier to supervise than the second.

## Pix2Struct Connection

Pix2Struct is relevant because it pretrains on screenshot parsing: masked webpage screenshots are mapped into simplified HTML. That matches the idea that rendered web pages can provide paired visual and structural supervision.

Reference: https://huggingface.co/docs/transformers/en/model_doc/pix2struct

## WebCode2M Connection

WebCode2M is a modern dataset aligned with the same problem space. It contains webpage screenshots, bounding-box/layout information, webpage code text, scales, language labels, token counts, and quality scores.

WebCode2M is relevant because it matches the kind of screenshot/code/layout supervision the project was missing.

Reference: https://huggingface.co/datasets/xcodemind/webcode2m

## A More Grounded Dataset Path

If this project were resumed, a more grounded staged path would be:

1. start with small synthetic or curated HTML layouts;
2. define a canonical intermediate representation for structure and layout;
3. extract clean DOM trees and boxes;
4. train relation and hierarchy prediction separately from visual generation;
5. only then scale to real-world webpage datasets such as WebCode2M.
