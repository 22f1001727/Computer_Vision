# Industrial Surface Anomaly Detection & Segmentation

An AI-powered visual inspection system for detecting, classifying, and localizing surface defects in industrial images using pixel-level semantic segmentation.

## Overview

Modern manufacturing requires reliable automated inspection systems to identify surface defects before products reach customers.

This project focuses on building a deep learning-based inspection system that detects industrial surface anomalies, identifies their defect categories, and predicts the exact pixels belonging to each defect.

The task is a **multi-class image segmentation problem** involving four anomaly categories. The model must identify both the presence and location of each defect while avoiding false detections on defect-free regions.

## Competition Information

| Attribute | Details |
|---|---|
| Task | Industrial Anomaly Detection and Segmentation |
| Problem Type | Multi-class Pixel-level Segmentation |
| Number of Defect Categories | 4 |
| Training Data | Industrial images with pixel-level annotations |
| Test Data | Industrial images without public annotations |
| Competition Start | October 3, 2026 |
| Competition End | December 1, 2026 |
| Submission Format | CSV with Run Length Encoded masks |

## Objectives

The primary objectives are:

- Detect surface anomalies in industrial inspection images.
- Classify anomalies into one of four defect categories.
- Segment each anomaly at the pixel level.
- Handle multiple disconnected defect regions within an image.
- Correctly predict empty masks when a defect category is absent.
- Minimize false-positive predictions.

## Evaluation Metric

The competition uses a weighted segmentation metric with three components:

| Metric Component | Weight | Description |
|---|---:|---|
| Foreground Dice Score | 70% | Measures pixel-level overlap between predicted and ground-truth anomaly masks. |
| False Positive Score | 20% | Penalizes unnecessary anomaly predictions when the ground truth contains no anomaly. |
| Empty Prediction Accuracy | 10% | Rewards correctly predicting empty masks for absent defect categories. |

The final score combines all three components:

**Final Score = (0.70 × Foreground Dice Score) + (0.20 × False Positive Score) + (0.10 × Empty Prediction Accuracy)**

The score ranges from **0 to 1**, where a higher score indicates better performance.

### Dice Score

The Dice coefficient measures the overlap between the predicted mask and the ground-truth mask:

\[
Dice = \frac{2|X \cap Y|}{|X| + |Y|}
\]

Where:

- `X` represents the predicted foreground pixels.
- `Y` represents the ground-truth foreground pixels.
- A higher Dice score indicates better segmentation accuracy.

## Dataset Structure

The competition provides industrial inspection images and corresponding pixel-level annotations.

Each training annotation contains the following fields:

| Column | Description |
|---|---|
| `image_id` | Unique identifier of the image |
| `defect_type` | One of the four anomaly categories |
| `mask_rle` | Run Length Encoded segmentation mask |

Each image may contain:

- No anomaly for a particular defect category.
- One defect category.
- Multiple defect categories.
- Multiple disconnected regions belonging to the same category.

The test dataset contains images without publicly available ground-truth annotations.

## Defect Categories

The task involves four anomaly categories:

- `defect_a`
- `defect_b`
- `defect_c`
- `defect_d`

Each image must have a separate prediction for every defect category.

## Project Workflow

The proposed solution follows this general pipeline:

1. **Data Loading:** Load training images, annotations, and test images.
2. **Preprocessing:** Decode RLE annotations and prepare segmentation masks.
3. **Data Augmentation:** Apply suitable image transformations to improve generalization.
4. **Model Training:** Train a deep learning segmentation model on the annotated images.
5. **Validation:** Evaluate predictions using the competition metrics.
6. **Inference:** Generate segmentation predictions for unseen test images.
7. **Post-processing:** Refine predicted masks and handle empty predictions.
8. **RLE Encoding:** Convert predicted binary masks into the required submission format.
9. **Submission Generation:** Generate the final CSV file.

## Run Length Encoding (RLE)

The competition requires segmentation masks to be submitted in Run Length Encoding format.

RLE represents consecutive foreground pixels using pairs of values:

`start length`

For example:

```text
10 5
```

This represents five consecutive foreground pixels starting at position 10.

Multiple disconnected regions are represented using multiple pairs:

```text
10 5 30 4 100 8
```

### Important RLE Requirements

- Masks must use **column-major ordering**.
- Each run is represented by a start position and its length.
- Multiple regions must be represented using multiple pairs.
- An empty mask must be submitted as an empty `mask_rle` value.
- The encoding and decoding implementations must follow the competition's indexing convention.

## Submission Format

The final submission must contain the following columns in the exact order:

```csv
ID,image_id,defect_type,mask_rle
1,WAFNKCRR7Q,defect_a," "
2,WAFNKCRR7Q,defect_b,3201 12 3329 12 3457 12
3,WAFNKCRR7Q,defect_c," "
4,WAFNKCRR7Q,defect_d," "
```

There must be exactly one prediction for every combination of:

`image_id × defect_type`

The provided `sample_submission.csv` must be treated as the definitive reference for the submission structure and column order.

## Technologies

The project may use the following technologies, depending on the final implementation:

- Python
- PyTorch
- NumPy
- OpenCV
- Pandas
- Albumentations
- Matplotlib
- Scikit-learn

## Repository Structure

A suggested repository structure:

```text
industrial-anomaly-segmentation/
│
├── data/
│   ├── train/
│   └── test/
│
├── notebooks/
│   └── exploratory_data_analysis.ipynb
│
├── src/
│   ├── dataset.py
│   ├── model.py
│   ├── train.py
│   ├── inference.py
│   ├── metrics.py
│   └── rle.py
│
├── outputs/
│   ├── checkpoints/
│   └── predictions/
│
├── submissions/
│   └── submission.csv
│
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation

Clone the repository:

```bash
git clone <YOUR_REPOSITORY_URL>
cd industrial-anomaly-segmentation
```

Create and activate a virtual environment:

```bash
python -m venv venv
```

For Windows:

```bash
venv\Scripts\activate
```

For Linux/macOS:

```bash
source venv/bin/activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Training

Update the dataset paths and configuration parameters before starting training.

```bash
python src/train.py
```

## Inference

Generate predictions on the test dataset:

```bash
python src/inference.py
```

## Submission

The inference pipeline should generate a CSV file containing:

```text
ID
image_id
defect_type
mask_rle
```

Before submitting, verify that:

- Every test image has exactly four predictions.
- All four defect categories are represented for every image.
- Empty predictions are encoded correctly.
- RLE masks use column-major ordering.
- The column names and order match `sample_submission.csv`.
- The submission contains no missing or duplicate image/category combinations.

## Challenges

Some of the major challenges in industrial anomaly segmentation include:

- Detecting very small defects.
- Segmenting irregular defect boundaries.
- Handling variations in texture, shape, orientation, and contrast.
- Identifying multiple defects within the same image.
- Managing class imbalance.
- Reducing false-positive predictions.
- Correctly identifying defect-free regions.

## Future Improvements

Potential improvements include:

- Experimenting with different segmentation architectures.
- Using encoder backbones pretrained on large image datasets.
- Improving data augmentation strategies.
- Applying test-time augmentation.
- Optimizing prediction thresholds for each defect category.
- Using ensemble learning.
- Refining post-processing techniques to reduce false positives.



---

*This project is developed as part of an industrial surface anomaly detection and segmentation competition.*
