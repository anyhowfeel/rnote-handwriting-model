# rnote-handwriting-model

A small handwriting recognition model for [Rnote](https://github.com/anyhowfeel/rnote-egui), the one that reads what you write with a pen and turns it into text. It reads French, English, Spanish and Dutch, runs offline, and is light enough to run on a CPU or an NPU.

This is **v1**. Internally it was called `brush3`, because it is the third round of training on the BRUSH dataset.

## What it is

- A [PP-OCRv6](https://github.com/PaddlePaddle/PaddleOCR) small text recognizer (PPLCNetV4 backbone, SVTR neck, CTC + NRTR heads), fine-tuned for handwriting.
- Input: a single line of text as an image, 48 px high, up to 960 px wide.
- Output: the text of that line.
- Format: ONNX (`inference.onnx`, about 21 MB) plus its config and character dictionary (`inference.yml`).

It reads one line at a time. Splitting a page into lines, and the language model that cleans up the result, live in Rnote, not here.

## Download

Grab `inference.onnx` and `inference.yml` from the [latest release](../../releases/latest). Rnote can also download them for you from its settings. Check them against `SHA256SUMS` if you like.

## How it was trained

1. Start from the official PP-OCRv6 small recognizer.
2. Fine-tune on synthetic lines: sentences in the four languages rendered with open-licensed fonts.
3. Fine-tune on lines rendered from real pen strokes of the BRUSH dataset (see below), with extra variations for style and capitals.
4. A last round with longer lines (up to 60 characters), a wider input and image augmentation.

No personal handwriting and no text from anyone's notes was used.

On lines written by BRUSH writers the model never saw, it makes about 4% character errors. Handwriting varies a lot, so expect more on yours.

## Thanks

This model exists because of **BRUSH**, a dataset of online handwriting collected at Brown University. Thank you to its authors, Atsunobu Kotani, Stefanie Tellex and James Tompkin, for building it and for kindly letting a model trained on it be released openly for note-taking apps like Rnote. If you use this model in research, please cite their paper:

> Atsunobu Kotani, Stefanie Tellex, James Tompkin. *Generating Handwriting via Decoupled Style Descriptors.* ECCV 2020. [arXiv:2008.11354](https://arxiv.org/abs/2008.11354) · [project page](https://dsd.cs.brown.edu/)

The BRUSH dataset itself is **not** included here and keeps its own terms (non-commercial research use). Only the trained weights are released, with the authors' permission.

More credits are in [CREDITS.md](CREDITS.md).

## License

The model weights and the files in this repository are released under the [Apache License 2.0](LICENSE), the same license as the PP-OCRv6 model they are built on.
