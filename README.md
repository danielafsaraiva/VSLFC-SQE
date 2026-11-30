# Repository for "View Synthesis in Light Field Coding: A Subjective Quality Evaluation"

This repository contains the supplementary data for the research article submitted to IEEE Access. It includes the coded light fields, the original source views, the encoding configurations, the raw subjective answers, the subjective quality scales, and the objective metric results.

---

## 1. Directory Structure

- **Datasets (Coded & Original)**: Due to file size constraints, all ZIP archives are hosted in the **[Releases section](https://github.com/danielafsaraiva/VSLFC-SQE/releases/tag/v1.0)**.
- `/configs`: Encoding parameters (`jpeg_pleno_cfg.csv`, `vvc_cfg.csv`).
- `/subjective_raw`: Raw answers of the subjective test (`raw_answers.csv`).
- `/thurstone results`: Subjective quality scales obtained with Thurstone Case V.
- `/objective_metrics`: Objective metric values for all evaluated views (`objective_metrics.csv`).
- `/plots/metric_vs_bpp`: Objective metric vs. bitrate plots for each light field.

---

## 2. File Nomenclature (Coded Light Fields)

The PNG files contained within the ZIP archives (available in the [Releases section](https://github.com/danielafsaraiva/VSLFC-SQE/releases/tag/v1.0)) follow this naming convention:
**`[LF_Name]_[CodingMethod]_[Row]_[Col]_[Lambda_or_QP].png`**

**Example:** `Bicycle_Pleno3x3_002_004_2840.png`
* **LF_Name**: Source light field (e.g., *Bicycle*).
* **CodingMethod**: The codec and method used (e.g., *Pleno3x3*).
* **Row/Col**: Vertical and horizontal index of the view within the 5x5 grid.
* **Lambda/QP**: The specific control parameter value used for that encoding:
    * For **JPEG Pleno**, this represents the **Lambda ($\lambda$)** value.
    * For **VVC**, this represents the **Quantization Parameter (QP)**.

The coding methods are:
* **Pleno5x5 / VVC5x5**: The complete 5x5 light field is encoded.
* **Pleno3x3 / VVC3x3**: A sparsely sampled 3x3 light field is encoded, and the missing views are reconstructed by view synthesis.

---

## 3. Configuration Parameters (`/configs`)

The configuration tables provide the exact settings used to obtain the coded light fields. Note the specific control parameters used for each standard:

* **For VVC**: The **QP** (Quantization Parameter) is used for the **VTM reference software** under the Random Access configuration.
* **For JPEG Pleno**: The **Lambda ($\lambda$)** variable is used to control the **Rate-Distortion tradeoff in JPEG Pleno 4D-TM**.

### Column Descriptions
| Column | Description |
| :--- | :--- |
| **Scene** | The name of the source light field content. |
| **Coding Method** | The specific codec configuration (Pleno 3x3/5x5 or VVC 3x3/5x5). |
| **Lambda / QP** | The primary rate control parameter ($\lambda$ for JPEG Pleno; QP for VVC). |
| **Target Bitrate** | The intended bitrate in bits per pixel (bpp). |
| **BPP** | The actual resulting bitrate (bits per pixel) of the encoded light field. |
| **Rate** | The rate identifier ($R_1, R_2, R_3, R_4$) used in all other files. |

### Rate Mapping
| Identifier | Target Bitrate (bpp) | Description |
| :--- | :--- | :--- |
| **R1** | 0.118 | Lowest bitrate point |
| **R2** | 0.236 | Low-medium bitrate point |
| **R3** | 0.472 | Medium-high bitrate point |
| **R4** | 1.003 | Highest bitrate point |

---

## 4. Selected Views

For each light field, three views were selected from the inner $5 \times 5$ grid, one of each view type:
* **View Type 0**: Original compressed views.
* **View Type 1**: First-generation synthesized views.
* **View Type 2**: Second-generation synthesized views.

For each view type, the selected view was the one with the lowest **MS-SSIM** at the highest bitrate ($R_4$) in the VVC $3\times3$ pipeline (sparsely sampled and synthesized).

| Scene | View Type | View Index (Row_Col) |
| :--- | :---: | :--- |
| **Bicycle** | 0 | 004_002 |
| **Bicycle** | 1 | 004_001 |
| **Bicycle** | 2 | 003_001 |
| **Bikes** | 0 | 002_000 |
| **Bikes** | 1 | 000_001 |
| **Bikes** | 2 | 001_001 |
| **Fountain** | 0 | 002_000 |
| **Fountain** | 1 | 004_003 |
| **Fountain** | 2 | 003_003 |
| **Sideboard** | 0 | 000_002 |
| **Sideboard** | 1 | 003_004 |
| **Sideboard** | 2 | 003_003 |

---

## 5. Raw Subjective Answers (`/subjective_raw`)

The subjective test used a flicker-based pairwise comparison, in which subjects identified the stimulus with the most noticeable flicker. Each row of `raw_answers.csv` is one triplet (the original view and two coded versions of it), evaluated 16 times.

| Column | Description |
| :--- | :--- |
| **Scene** | Source light field. |
| **View_Type** | View type (0, 1 or 2). |
| **View_Index** | Selected view (Row_Col). |
| **Triplet_Type** | `same_configuration` (same codec and coding method, different rates), `cross_codec` (JPEG Pleno vs. VVC, same coding method), or `cross_method` (5x5 vs. 3x3, same codec). |
| **Condition_A / Condition_B** | The two compared conditions, as `[CodingMethod]_[Rate]` (e.g., `Pleno3x3_R1`). |
| **Eval_01 ... Eval_16** | The 16 evaluations of the triplet: `A` or `B` (the condition chosen as having the most flicker), or `not_sure`. |

Notes:
* A total of 32 subjects took part, and each subject evaluated half of the triplets. The evaluation columns therefore do not correspond to individual subjects.
* The control triplets used to verify observer attentiveness are not included.
* Pairs excluded after the expert viewing session are not included in this file. They were treated as implicit wins in the Thurstone analysis, as described in the paper.

---

## 6. Thurstone Subjective Results (`/thurstone results`)

Subjective quality scales are provided for the two **Cross-Codec** (JPEG Pleno vs. VVC) and the two **Cross-Method** ($5\times5$ vs. $3\times3$) comparisons. The scales were obtained with the **Thurstone Case V** model.

| Column | Description |
| :--- | :--- |
| **scene** | Light field and view type (e.g., `Bicycle_0` is view type 0 of *Bicycle*). |
| **condition** | Coding method and rate (e.g., `Pleno3x3_R1`). |
| **jod** | Estimated quality scale value, in JOD units as given by the software used to compute the scale. |
| **jod_low / jod_high** | Lower and upper bounds of the confidence interval. |
| **CIHigh / CILow** | Confidence interval bounds relative to the scale value. |

In these files, **higher values indicate greater perceived flicker (lower quality)**. In the paper's figures, the scale is inverted, so that higher values indicate higher quality, and normalized to the [0,1] interval for each comparison.

---

## 7. Objective Metrics (`/objective_metrics`)

`objective_metrics.csv` contains the values of the eleven objective metrics used in the paper, for all 192 evaluated views (4 light fields, 4 coding methods, 4 rates, and 3 view types).

| Column | Description |
| :--- | :--- |
| **Scene** | Source light field. |
| **Coding_Method** | Pleno5x5, Pleno3x3, VVC5x5 or VVC3x3. |
| **Rate** | Rate identifier (R1 to R4). |
| **BPP** | Actual bitrate of the encoded light field. |
| **View_Type / View_Index** | Evaluated view (see Section 4). |
| **PSNR_Y, VIFp, MS_SSIM, IW_SSIM, FSIMc, VMAF, MP_PSNR, MW_PSNR, LPIPS, ST_LPIPS, CVVDP** | Metric values. For LPIPS and ST-LPIPS, lower values indicate higher quality. For all other metrics, higher values indicate higher quality. |

The implementations used for each metric are listed in the paper.

---

## 8. Plots (`/plots/metric_vs_bpp`)

Objective metric vs. bitrate plots for each light field and metric, named `[LF_Name]_[Metric].png` (e.g., `Bikes_LPIPS.png`). The metric names follow the column names of `objective_metrics.csv`. The legend shared by all plots is provided in `article_legend.png`. The correlation plots between the objective and subjective results are included in the paper.
