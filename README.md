# A Lightweight Multilingual Handwriting Line Recognizer for Note-Taking Applications

**Model v1** (training name `brush3`) · Languages: French, English, Spanish, Dutch · License: Apache-2.0

## Abstract

We release a compact text-line recognizer for pen handwriting, intended for offline use inside the note-taking application [Rnote](https://github.com/anyhowfeel/rnote-egui). The model is the small PP-OCRv6 recognizer, fine-tuned in three stages: on synthetic lines rendered from fonts, on lines rendered from the pen strokes of the BRUSH dataset (Kotani et al., 2020), and on a final round with longer lines, a wider input and image augmentation. It has 21 MB of weights, takes a 48 px high line image, and is distributed in ONNX format so that it runs on CPU or NPU without a deep-learning framework. On 3,000 held-out BRUSH lines it reaches 71.9% exact line accuracy. This repository contains the weights and their documentation, not the training data.

## 1. Model

| Property | Value |
|---|---|
| Base model | PP-OCRv6 small recognizer (Apache-2.0) |
| Architecture | PPLCNetV4 backbone, light SVTR neck (depth 2, 120 dims), multi-head: CTC + NRTR |
| Input | one text line, image of 48 px height, up to 960 px width (aspect ratio preserved) |
| Output | the text of the line (CTC decoding; the NRTR head is used for training only) |
| Maximum label length | 60 characters |
| Character set | the PP-OCRv6 dictionary, embedded in `inference.yml` |
| Format | ONNX (`inference.onnx`, 21 MB) |
| Languages | French, English, Spanish, Dutch |

The model reads one line at a time. Page layout analysis, line splitting and any language-model rescoring are the responsibility of the host application.

## 2. Training data

All training images are lines of text. Neither stage uses handwriting from users of Rnote.

1. **Synthetic lines (300,000).** Sentences and words in the four languages (Tatoeba sentences and generated word sequences), rendered with open-licensed fonts, including handwriting-style families.
2. **BRUSH lines (450,000).** The online strokes of the BRUSH dataset (27,649 samples from 170 writers, Kotani et al., 2020) are rendered to images with variations in stroke width, slant and size, and with extra emphasis on words in capitals. The dataset itself is not redistributed here.

A held-out set of 3,000 BRUSH lines (`brush_val`) is used for evaluation and is excluded from training.

## 3. Training procedure

The model was obtained by successive fine-tuning: PP-OCRv6 small → synthetic lines → BRUSH lines (run 1) → BRUSH lines with style and capital variations (run 2, `brush2`) → the present model (run 3, `brush3`).

Run 3 starts from run 2 and trains on the 450,000 BRUSH lines plus the 300,000 synthetic lines, with the following settings: Adam optimizer, cosine learning-rate schedule with a peak of 2·10⁻⁴, batch size 40, six scheduled epochs, bfloat16 mixed precision, input width 960 px, maximum label length 60, and the `RecAug` augmentation of PaddleOCR. Training used the PaddleOCR framework; the trained weights were exported to ONNX.

## 4. Evaluation

Metrics are exact line accuracy (the whole predicted line equals the reference) and character error rate (CER, edit distance divided by reference length).

| Model | Exact line accuracy, 3,000 held-out BRUSH lines |
|---|---|
| `brush2` (previous run) | 69.4% |
| **`brush3` (this release)** | **71.9%** |

When integrated in Rnote's recognition pipeline (line splitting, multi-width decoding), `brush3` and `brush2` both reach about 4.3% CER on BRUSH writers unseen during training. The two models differ mostly on style: `brush3` is slightly better on long lines and slightly worse on words in capitals (21% against 14% CER on a small personal set).

### Limitations

- The evaluation data come from the same collection as the training data; handwriting from other populations, pens and devices is likely to give higher error rates.
- BRUSH is predominantly collected from adult writers with a stylus on a tablet. Children's writing, cursive scripts far from the training styles and mixed drawings are out of scope.
- Only Latin-script French, English, Spanish and Dutch were targeted. Other languages that share the alphabet may work but were not measured.
- The numbers above are single runs with no confidence intervals. The pipeline-level CER was measured with Rnote's decoding and is not reproducible from this repository alone.
- No fairness or demographic analysis was done.

## 5. Usage

Download `inference.onnx` and `inference.yml` from the [latest release](../../releases/latest) and verify them against `SHA256SUMS`. Rnote can download the model from its settings. The model follows the standard PaddleOCR recognition pre-processing (resize to height 48, width up to 960, normalisation as listed in `inference.yml`) and standard CTC greedy decoding with the embedded dictionary.

## 6. Acknowledgements and citation

This work builds on **BRUSH** and we are grateful to its authors, Atsunobu Kotani, Stefanie Tellex and James Tompkin, for creating it and for allowing a model trained on it to be released openly for note-taking applications. The dataset keeps its own terms (non-commercial research use) and is not part of this repository; only the trained weights are released, with the authors' permission. Further credits are listed in [CREDITS.md](CREDITS.md).

If you use this model, please cite BRUSH:

```bibtex
@inproceedings{kotani2020generating,
  title     = {Generating Handwriting via Decoupled Style Descriptors},
  author    = {Kotani, Atsunobu and Tellex, Stefanie and Tompkin, James},
  booktitle = {European Conference on Computer Vision (ECCV)},
  pages     = {764--780},
  year      = {2020},
  publisher = {Springer}
}
```

## References

1. A. Kotani, S. Tellex, J. Tompkin. *Generating Handwriting via Decoupled Style Descriptors.* ECCV 2020. [arXiv:2008.11354](https://arxiv.org/abs/2008.11354).
2. PaddleOCR, PP-OCRv6 recognizer. https://github.com/PaddlePaddle/PaddleOCR.
3. Tatoeba sentence collection. https://tatoeba.org.

## License

Weights and repository contents: [Apache License 2.0](LICENSE).
