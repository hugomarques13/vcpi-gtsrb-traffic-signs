# GTSRB — Traffic Sign Recognition (VCPI)

Group project for **VCPI** (*Visão por Computador e Processamento de Imagem*) on the
**German Traffic Sign Recognition Benchmark (GTSRB)** — 43 classes.

The goal was to train a robust CNN classifier and push accuracy as high as possible
through a systematic study of data-augmentation strategies followed by model
ensembling.

## Results

| Model | Test accuracy |
|---|---|
| Best single model (S13 — Geometric + Colour + Perspective) | 99.71% |
| **Best ensemble (Soft Voting, Top-3: S13 + S12 + S15)** | **99.8575%** |
| Published SOTA (Stallkamp et al.) | 99.82% |

The final ensemble reached **99.8575%**, **beating the published state of the art
(99.82%) by +0.0375%** and improving on our best single model by +0.1475%.

> 🏆 This work was awarded a final grade of **20/20**.

## Approach

**Phase 1 — Augmentation study** ([`VCPI_Fase1.ipynb`](VCPI_Fase1.ipynb))
- 18 augmentation strategies trained and evaluated (geometric, colour, CLAHE,
  Laplacian, perspective, and combinations).
- All 18 trained checkpoints saved in [`checkpoints/`](checkpoints/)
  (`strategy_0.pt` … `strategy_17.pt`).

**Phase 2 — Ensembling** ([`VCPI_Fase2.ipynb`](VCPI_Fase2.ipynb))
- Combines the top-6 models via soft voting, hard voting, and weighted soft voting.
- Ablation over Top-2 … Top-6 compositions; best result from Soft Voting Top-3.

## Key settings

`IMG_SIZE = 48` · `BATCH_SIZE = 64` · `EPOCHS = 50` · `VAL_RATIO = 0.2` · `SEED = 42`
Normalisation — mean `[0.3403, 0.3121, 0.3214]`, std `[0.2724, 0.2608, 0.2669]`.

## Repository layout

```
VCPI_Fase1.ipynb   # Phase 1 — augmentation study & training
VCPI_Fase2.ipynb   # Phase 2 — ensemble
checkpoints/       # 18 trained model checkpoints (strategy_0..17.pt)
report/            # LaTeX report (relatorio.tex, .bib, figures)
```

## Dataset

The GTSRB dataset is **not** included in this repository. Place it under
`dataset/train_images` and `dataset/test_images` in `ImageFolder` layout
(one subfolder per class) to reproduce training.
