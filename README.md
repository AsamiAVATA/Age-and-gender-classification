# 🎭 Deep Learning Age & Gender Classification

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/TensorFlow-2.x-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" />
  <img src="https://img.shields.io/badge/Keras-Multi--Output-D00000?style=for-the-badge&logo=keras&logoColor=white" />
</p>

A multi-output deep learning model that predicts a person's age (regression) and gender (classification) from one face image.

## Data
[UTKFace](https://www.kaggle.com/datasets/jangedoo/utkface-new): 23,708 aligned and cropped face images; age and gender are read from the file names. 20,000 images for training, 3,708 for testing, resized to 200×200 and augmented (rotation, shifts, shear, zoom, flips).

## Model
- **Backbone:** ResNet50 (ImageNet weights, frozen)
- **Two heads:** `Flatten → Dense 512 → Dense 512 → age (linear)` and `Flatten → Dense 512 → Dense 512 → gender (sigmoid)`
- Losses: MAE for age, binary cross-entropy for gender (weighted 1 : 99), Adam, 10 epochs

## Results (baseline)
| Output | Test metric |
|---|---|
| Age | MAE 13.8 years |
| Gender | 52.5% accuracy |

This is a first baseline: the frozen backbone with raw 0–1 pixel inputs has not learned gender yet. Next steps are ResNet50's own `preprocess_input`, fine-tuning the top ResNet blocks and balancing the two losses.

## How to run
```bash
pip install tensorflow pandas kaggle
jupyter notebook age_gender_revised.ipynb
```
Place your `kaggle.json` API key next to the notebook to download UTKFace.

## 📁 Repository Layout
```text
Age-and-gender-classification/
├── ⚙️ age_gender_revised.ipynb   # Data preprocessing, multi-output model & evaluation
└── 📄 README.md                 # Project documentation
```
