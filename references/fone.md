# FoNE

Reference: https://arxiv.org/abs/2502.09741

FoNE, or Fourier Number Embedding, maps numbers into Fourier-feature representations. It was relevant because CSS generation is not only text generation: it requires precise numeric values such as coordinates, widths, margins, padding, and font sizes.

Connection to this project:

- motivated the numeric-reasoning notebooks;
- suggested that normal tokenizer representations may be weak for CSS values;
- connected arithmetic prediction failures to coordinate and layout prediction;
- suggested one possible route for number-aware CSS decoding.
