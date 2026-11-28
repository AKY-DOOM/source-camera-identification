# Source Camera Image Identification (DenseNet121)

A deep learning–based multimedia forensics model that identifies the originating smartphone camera from image artifacts using transfer learning with **DenseNet121** (Keras 3).

## Model Architecture & Training
* **Backbone:** Pretrained DenseNet121 with the last 15 layers unfrozen for fine-tuning
* **Regularization:** Dropout + L2 weight regularization
* **Optimization:** Adam optimizer with data augmentation and stratified train/validation/test splits
* **Export:** Saved in native `.keras` format with training/validation accuracy and loss visualizations

## Test Set Evaluation (75 Samples, 5 Classes)

* **Overall Test Accuracy:** `84.00%`
* **Macro Avg F1-Score:** `0.83`
* **Weighted Avg F1-Score:** `0.84`

| Class | Precision | Recall | F1-Score | Support | Per-Class Accuracy |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Phone 1** | 0.94 | 0.75 | 0.83 | 20 | 75.00% |
| **Phone 2** | 0.83 | 0.77 | 0.80 | 13 | 76.92% |
| **Phone 3** | 0.60 | 0.90 | 0.72 | 10 | 90.00% |
| **Phone 4** | 0.92 | 0.79 | 0.85 | 14 | 78.57% |
| **Phone 5** | 0.90 | 1.00 | 0.95 | 18 | 100.00% |
| **Overall / Weighted** | **0.86** | **0.84** | **0.84** | **75** | **84.00%** |
