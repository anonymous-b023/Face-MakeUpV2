# Face-MakeUpV2

## Extended Quantitative Evaluations & Reproducibility

### 1. Direct Region-Level Attribute-Leakage Evaluation

To directly quantify unintended attribute bleeding outside the target region, we align all reference and generated portraits into a canonical 5-point-aligned 256×256 frame (InsightFace `buffalo_l`) and evaluate across all 400-ID test sets on local attribute prompts using:
- **Out-of-Mask LPIPS (↓)**: Spatial AlexNet LPIPS computed strictly outside the BiSeNet 19-class semantic target mask.
- **Non-Target Parsing mIoU (↑)**: Mean IoU between reference and generated BiSeNet facial parsing masks across all non-target facial parts.
- **Non-Target Attribute Preservation (↑) & Unwanted-Addition Rate (↓)**: Measured via the CelebA 40-attribute classifier (`FAC_resnet50_AW_V1`), excluding the requested target attribute and semantically coupled attributes.

#### FaceCaptionMask-1M Test Set (400 Reference IDs)

| Model | Out-of-Mask LPIPS ↓ | Out-Face LPIPS ↓ | Out-of-Mask L1 ↓ | Non-Target Parsing mIoU ↑ | Non-Target Attr Preservation ↑ | Unwanted-Addition Rate ↓ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Face-MakeUpV2 (Ours)** | **0.4659** | **0.3277** | **0.2096** | **0.5509** | **90.3%** | 5.9% |
| Face-MakeUp (V1) | 0.5108 | 0.3445 | 0.2534 | 0.5290 | 89.7% | **5.7%** |
| w/o L_align | 0.5189 | 0.3334 | 0.2589 | 0.5009 | 89.4% | 6.4% |
| w/o ShadingNet | 0.5846 | 0.4517 | 0.2886 | 0.4295 | 86.1% | 8.4% |
| IP-Adapter-FaceID | 0.6152 | 0.4306 | 0.2798 | 0.4585 | 88.4% | 6.7% |
| InstantID | 0.6197 | 0.4835 | 0.3120 | 0.4267 | 84.6% | 8.8% |
| MasterWeaver | 0.6427 | 0.4570 | 0.2735 | 0.4202 | 88.3% | 6.6% |
| PhotoMaker | 0.6580 | 0.5312 | 0.2943 | 0.3130 | 84.0% | 9.0% |

#### External Unsplash-Face Test Set (400 Reference IDs, 100% Out-of-Domain)

| Model | Out-of-Mask LPIPS ↓ | Non-Target Parsing mIoU ↑ | Non-Target Attr Preservation ↑ | Unwanted-Addition Rate ↓ |
| :--- | :---: | :---: | :---: | :---: |
| **Face-MakeUpV2 (Ours)** | **0.5113** | **0.5492** | **89.6%** | **6.0%** |
| w/o L_align | 0.5659 | 0.5289 | 87.9% | 7.3% |
| Face-MakeUp (V1) | 0.5685 | 0.5031 | 87.4% | 7.2% |
| w/o ShadingNet | 0.6277 | 0.4188 | 85.6% | 8.8% |
| IP-Adapter-FaceID | 0.6348 | 0.4630 | 88.4% | 6.5% |
| InstantID | 0.6715 | 0.4217 | 83.7% | 9.0% |
| PhotoMaker | 0.6822 | 0.3087 | 84.2% | 8.4% |

---

### 2. Comparison with Official PuLID (Matched 50-ID FaceCaption Subset)

| Model | FaceSim (R50) ↑ | Independent Glint360K-R100 ↑ | CLIP-I ↑ | DINO ↑ | Independent 3D-68pt Pose MAE (°) ↓ | Light-RMSE ↓ | Attr ↑ | Out-of-Mask LPIPS ↓ | Non-Target mIoU ↑ | CLIP-T |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Face-MakeUpV2 (Ours)** | **0.7480** | **0.7328** | **0.8606** | **0.7896** | **1.03** | **0.0557** | **6.90** | **0.3842** | **0.6246** | 23.23 |
| **PuLID (Official v1.0)** | 0.5854 | 0.6260 | 0.7098 | 0.5191 | 6.73 | 0.1264 | 4.68 | 0.6355 | 0.5033 | 25.62 |
| Face-MakeUp (V1) | 0.7023 | 0.6946 | 0.7995 | 0.6702 | 1.83 | 0.0875 | 4.88 | 0.5322 | 0.5733 | 23.70 |
| IP-Adapter-FaceID | 0.6685 | 0.6576 | 0.7501 | 0.5919 | 7.35 | 0.1038 | 4.46 | 0.6396 | 0.5175 | 25.18 |
| InstantID | 0.6928 | 0.7394 | 0.7108 | 0.5582 | 2.02 | 0.1744 | 6.64 | 0.5779 | 0.5293 | 25.80 |
| MasterWeaver | 0.3990 | 0.4161 | 0.7660 | 0.6089 | 7.56 | 0.1205 | 4.85 | 0.6229 | 0.4628 | 26.87 |
| PhotoMaker | 0.2554 | 0.2834 | 0.7117 | 0.5126 | 10.63 | 0.1686 | 4.44 | 0.6508 | 0.3644 | 25.57 |

---

### 3. Independent Evaluator Verification on External Unsplash-Face

To verify that gains do not rely on training-coupled evaluators (ArcFace-W600K-R50 / DECA), we re-evaluate on Unsplash using fully independent pretrained evaluators: **Glint360K-R100** (`antelopev2`) for facial identity and **InsightFace 3D-68pt** (`1k3d68`) for 3D head-pose Euler angle error (MAE in degrees).

| Model | Independent Identity (`Glint360K-R100`) ↑ | Independent Head Pose (`3D-68pt MAE`, °) ↓ |
| :--- | :---: | :---: |
| **Face-MakeUpV2 (Ours)** | **0.6597** | **1.96** |
| Face-MakeUp (V1) | 0.5829 | 3.71 |
| IP-Adapter-FaceID | 0.6594 | 9.75 |
| InstantID | 0.4891 | 4.27 |
| PhotoMaker | 0.2322 | 15.06 |

---

### 4. Controllability Boundaries, Failure Cases & Table 2 Ablation CLIP-T

#### Local vs. Silhouette-Occluding Edits under Strong 3D Locking (`ID=0.5, Shading=0.6`)
- Under default strong 3D physical constraints, localized facial edits succeed reliably (**Eyeglasses target accuracy: `95.4%`** on FaceCaptionMask-1M), whereas silhouette-occluding attributes that conflict with the locked 3D head contour (e.g., **Hats: `13.1%`**) are suppressed. Relaxing the shading weight (e.g., `Shading=0.2` or `ID=0.3, Shading=0.5`) cleanly restores controllability:

![Failure Cases and Weight Adjustment](assets/fig-rebuttal-failure-cases.png)

#### Progressive Multi-Attribute Editing Recall (Unsplash-50, Relaxed Weights: `ID=0.3, Shading=0.5`)

| Model | 1-Attribute Recall ↑ | 2-Attribute Recall ↑ | 3-Attribute Recall ↑ |
| :--- | :---: | :---: | :---: |
| **Face-MakeUpV2 (Ours)** | **98.6%** | **97.9%** | **84.9%** |
| Face-MakeUp (V1) | 83.0% | 85.0% | 66.9% |
| IP-Adapter-FaceID | 97.3% | 86.1% | 76.2% |
| MasterWeaver | 95.1% | 88.9% | 76.4% |
| InstantID | 88.4% | 90.1% | 84.6% |

#### Table 2 Ablation CLIP-T (FaceCaptionMask-1M)

| Configuration | CLIP-T |
| :--- | :---: |
| w/o ShadingNet | 25.58 |
| w/o L_ID | 24.03 |
| w/o L_align | 24.02 |
| **Full Model (Ours)** | **23.36** |

---

### 5. Human Evaluation Statistical Summary (30 Raters, 6-Way Blind Preference, 600 Votes / Metric)

| Evaluation Dimension | Ours Preference (95% Wilson CI) | Runner-Up (`Face-MakeUp V1`) | Binomial p-value (Ours > V1) | Chi-Square Overall p-value |
| :--- | :---: | :---: | :---: | :---: |
| **Prompt Following** | **28.5%** (171/600, `[25.0%, 32.2%]`) | 21.5% (129/600) | p = 0.0089 | p = 2.1 × 10^-24 |
| **Identity Similarity** | **68.3%** (410/600, `[64.5%, 71.9%]`) | 30.2% (181/600) | p = 1.1 × 10^-21 | p = 1.5 × 10^-302 |
| **Image Quality** | **53.8%** (323/600, `[49.8%, 57.8%]`) | 41.2% (247/600) | p = 8.3 × 10^-4 | p = 3.0 × 10^-226 |

---

### 6. Reproducibility: Training/Inference Specs, Efficiency & VLMScore Protocol

- **Training Configuration**: Base model `SD v1.5`, image encoder `CLIP-ViT-H-14`, resolution `512×512`, total batch size `64` (`8 × 8 H800 GPUs`), `BF16`, `AdamW` (`lr=1e-4`, `wd=1e-2`), `LoRA rank=128`, `IP tokens=4`, loss weights `lambda_align = lambda_ID = 1e-3`, total steps `680,000` (`checkpoint-680000`).
- **Inference & Efficiency (Single NVIDIA H800, 512×512, FP32)**:
  - Model parameters: `UNet (LoRA r=128) = 904.2M`, `ShadingNet = 361.3M`, `ID-Proj = 33.6M`.
  - One-time reference preprocessing (reused across prompts): `ArcFace = 0.26s`, `DECA Shading = 1.33s` (total `1.59s`).
  - Diffusion sampling (`seed=42`, `DDIM`): **50 steps = `3.92s ± 0.01s / image`** (Peak VRAM: `11.20 GB`); **25 steps = `2.03s / image`**.
- **VLMScore Evaluation Protocol**: Model `Qwen2.5-VL`, fixed prompt:
  ```text
  Score the authenticity of this face (0-100) and return it in JSON format:{"score":int}
  ```

---

### 7. Dataset Filtering & Quality Control (`FaceCaptionMask-1M`)

Due to the 5-page paper limit, full data-cleaning and statistical quality-control details were omitted from the submission and are summarized below:
- **5-Stage Image Filtering** (applied on candidate portraits from `FaceCaptionHQ-4M`):
  1. **Resolution filter**: discard images below `512×512`.
  2. **Color & exposure filter**: remove grayscale, over-/under-exposed, and severely color-cast samples via channel std and gradient histograms.
  3. **OCR watermark filter**: scan with OCR and discard images containing watermarks or overlaid text boxes.
  4. **Single-face filter**: run face detection and discard multi-person / background-face portraits to prevent cross-identity entanglement.
  5. **Photorealism filter**: remove cartoons, paintings, 3D renders, and sketches via LBP texture & style filtering.
- **Mask Pipeline Quality Control**: `Qwen-VL` short captions (<=10 words) -> `spaCy` noun-phrase extraction -> `YOLO-World` zero-shot detection (filtering boxes with confidence `< 0.1`) -> `SAM` instance masks + `BiSeNet` 19-class facial-part / face-only masks.
- **Quantitative Quality Verification**: Evaluated against `CelebV-Text`, `CelebA-Dialog`, `MM-CelebA`, `LAION-Face`, `FaceCaption-15M`, and `FaceCaptionHQ-3M/4M` on **BRISQUE** (image distortion, lower is better), **CLIP-IQA** (perceptual quality, higher is better), **Unique 4-grams** (text diversity), and **CLIP-T** (image-text alignment on 10,000 sampled pairs). Furthermore, the **Unsplash-Face** 400-ID benchmark is a 100% external out-of-domain evaluation set.

![Dataset Quality Control](assets/fig-dataset-qc.png)

---

## Anonymous Dataset Release

[FaceCaptionMask-1M](https://huggingface.co/datasets/anonymous-user-2025/FaceCaptionMask-1M)

## Demo

https://github.com/user-attachments/assets/3bd4f20d-9ff6-4b39-9f56-23130dbde547

## Model&Dataset

<img width="1127" height="913" alt="model" src="https://github.com/user-attachments/assets/ae8c5d34-349d-47a5-9a3b-dd2c12317255" />

We constructed our FaceCaptionMask-1M dataset based on the FaceCaptionHQ-4M. The construction process consists of four stages: "text generation—semantic extraction—target mask genera-tion—text-region alignment" Our method generates two types of short text (attribute/emotion) for each facial image, along with corresponding target-level masks, providing regionalized guidance signals for subsequent learning.

Our model incorporates three conditional pathways that converge into the embedding space of the pre-trained Stable Diffusion (SD) model. (1) Text Channel: We randomly select one prompt from two categories—attribute and emotion descriptors—while ensuring that cross-attention maps corresponding to specific identifiers are aligned with semantic masks in the dataset. (2) Face Identity (ID) Channel: We employ a pre-trained visual encoder in conjunction with a specialized facial image encoder to extract identity embedding representations, which are subsequently injected into cross-attention layers. During training, an image branch decoder is estimated from the U-Net output to provide supervision for identity consistency. (3) Shading Channel: We first estimate 3D coefficients using DECA, then render them into shading maps that serve as physical attribute input to a learnable module "ShadingNet".

## Results
### FaceCaption
| Model | CLIP-T ↑ | VLMScore↑ | Attr↑ | CLIP-I↑ | DINO↑ | FaceSim↑ | FID↓ | LPIPS↓ | Pose-RMSE↓ | Light-RMSE↓ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Ipadapter-Faceid (2023) [37] | 25.1882 | 86.4300 | 3.9100 | 0.6440 | 0.5651 | 0.6042 | 122.9359 | 0.6788 | 0.1966 | 0.2181 |
| InstantID (2024) [33] | 25.6051 | 47.0000 | 3.5400 | 0.5107 | 0.4186 | 0.4495 | 126.3945 | 0.6647 | 0.1210 | 0.2945 |
| PhotoMaker (2024) [23] | **25.9190** | 72.3500 | 3.6900 | 0.5696 | 0.4578 | 0.1811 | 114.6484 | 0.6886 | 0.2308 | 0.2882 |
| MasterWeaver (2024) [34] | 25.7518 | 58.1000 | 3.7000 | 0.6052 | 0.5567 | 0.3564 | 106.7198 | 0.6828 | 0.2156 | 0.2253 |
| FaceMakeup (2025) [7] | 24.0256 | **88.3700** | 4.4000 | 0.7513 | 0.7219 | 0.7361 | 99.9833 | 0.6164 | 0.0947 | 0.1441 |
| Ours | 23.3556 | 84.2100 | **5.9000** | **0.7709** | **0.7857** | **0.7568** | **90.0322** | **0.5627** | **0.0907** | **0.1176** |
### Unsplash
| Model | CLIP-T ↑ | VLMScore↑ | Attr↑ | CLIP-I↑ | DINO↑ | FaceSim↑ | FID↓ | LPIPS↓ | Pose-RMSE↓ | Light-RMSE↓ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Ipadapter-Faceid (2023) [37] | 25.2155 | 89.0600 | 4.4500 | 0.7649 | 0.6581 | 0.6534 | 102.9820 | 0.6554 | 0.2319 | 0.2363 |
| InstantID (2024) [33] | 25.9059 | 47.2200 | 3.2900 | 0.5279 | 0.4270 | 0.4360 | 143.1719 | 0.6852 | 0.1357 | 0.3237 |
| PhotoMaker (2024) [23] | 26.2755 | 75.0400 | 3.6600 | 0.6550 | 0.5170 | 0.2051 | 113.6866 | 0.6905 | 0.2641 | 0.3119 |
| MasterWeaver (2024) [34] | **26.7802** | 67.3900 | 4.2900 | 0.6363 | 0.5925 | 0.2980 | 113.0527 | 0.6919 | 0.2465 | 0.2662 |
| FaceMakeup (2025) [7] | 24.7941 | **91.0000** | 4.7100 | 0.7334 | 0.7192 | 0.6408 | 116.8287 | 0.6369 | 0.1003 | 0.1661 |
| Ours | 24.1836 | 88.6800 | **5.5100** | **0.7819** | **0.7893** | **0.7220** | **113.3948** | **0.5957** | **0.0448** | **0.1176** |

## Installation

1. Clone the repository:
```bash
git clone https://github.com/anonymous-b023/Face-MakeUpV2.git
cd Face-MakeUpV2
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Download pretrained models (see Model Setup section)

## Usage

### Web Demo
```bash
python demo/demo_v5/web_demo.py
```

### Training
```bash
bash train/mask/lora/train_v5.sh
```

## Project Structure

```
Face-MakeUpV2/
├── train/              # Training scripts
├── models/             # Model architectures
├── dataset/            # Dataset processing
├── utils/              # Utility functions
├── demo/               # Demo applications
└── examples/           # Usage examples
```
