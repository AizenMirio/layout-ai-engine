# Pix2Struct

Reference: https://huggingface.co/docs/transformers/en/model_doc/pix2struct

Pix2Struct is relevant because it uses screenshot parsing as pretraining: webpage screenshots are mapped to simplified HTML. That connects directly to the idea that rendered webpages can provide paired visual and structural supervision.

Connection to this project:

- supports the screenshot-to-HTML framing;
- shows why web pages are useful pretraining data;
- motivates simplified HTML as an intermediate target;
- helps justify separating visual layout from page content.
