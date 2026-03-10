# Image Super-Resolution: Fine-tuning RCAN

This repository contains the codebase and experiments for implementing and fine-tuning the **"Image Super-Resolution Using Very Deep Residual Channel Attention Networks" (RCAN)** architecture (Zhang et al., ECCV 2018).

The project focuses on adapting the RCAN model to a custom dataset (`article1-dataset`) to achieve high-quality image upscaling and super-resolution.

## Directory Structure

```text
├── README.md         # Documentation
├── requirements.txt  # Project dependencies
├── train.py          # Script for fine-tuning the RCAN model
├── inference.py      # Script for evaluating the model on test images
├── models/           # Directory for trained weights (.pth files)
├── data/             # Directory for training and validation datasets
├── results/          # Model outputs, upscaled images, and metrics
└── notebook/         # Jupyter Notebooks for dataset exploration (e.g., NeoSR experiments)
```

## Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>
   cd <repository-name>
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Usage

* **Training / Fine-Tuning**: 
   ```bash
   python train.py --data_dir data/ --epochs 100
   ```
* **Inference / Testing**: 
   ```bash
   python inference.py --input data/test_images/ --output results/ --model_path models/best_model.pth
   ```

## Experiments & References

* **Paper**: [Image Super-Resolution Using Very Deep Residual Channel Attention Networks (ECCV 2018)](https://arxiv.org/abs/1807.02758)
* Jupyter notebooks used during the preliminary dataset exploration and NeoSR implementation tests can be found in the `notebook/` directory.

## Results
Evaluation metrics (like PSNR and SSIM) are calculated and logged in `results/metrics.txt`. Visual comparisons between low-resolution and super-resolved images are saved in the `results/` folder.
