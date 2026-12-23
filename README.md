# SAM 2 prompt evaluation on CAMELYON16

Qilong Han and Jingwen Zhao, Shanghai University of Engineering Science

This repository accompanies *A reproducible protocol for evaluating prompt information budgets in lymph node metastasis segmentation*.

**[Download the analysis code and numerical data, version 1.0](https://github.com/2490731681-svg/SAM2-CAMELYON16-Prompt-Evaluation/raw/refs/heads/main/CAMELYON16_Code_and_Figure_Data_v1.0.zip)** (1.51 MiB)

The archive contains the analysis and inference scripts, level-0 coordinates for 400 patches from 10 slides, per-slide metrics, numerical figure data and checksums. The pilot records are separate from the ten-slide analysis.

## Verify the results

Extract the ZIP, open the `CAMELYON16-analysis` directory and run the following command with Python 3.10 or later.

```sh
python -B analysis/check_results.py
```

The check uses the Python standard library and requires no GPU, image downloads or model weights. It verifies the files and recomputes the numerical results for 3,200 predictions and 2,000 matched rectangles. The README inside the archive includes the plotting instructions and an index of data files.

## Data access

The source slides and annotations are available from the [CAMELYON collection](https://registry.opendata.aws/camelyon/). The archive includes patch locations and numerical measurements. For pixel-level replay, the input tiles, reference masks and prediction masks are available from the corresponding author upon reasonable request.

## Archive integrity

The SHA-256 digest of `CAMELYON16_Code_and_Figure_Data_v1.0.zip` is

```text
68f7dcc13e6d50a0b0c25384311f39b9ee8c06fae19f35d87bd6c4ac5cdcc03f
```
