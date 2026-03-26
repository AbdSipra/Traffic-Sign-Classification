# Traffic Sign Classification Using Classical Digital Image Processing

This project explores traffic sign classification using classical image processing techniques instead of deep learning.

The notebook builds a handcrafted pipeline using filtering, enhancement, segmentation, and feature-based processing to study how far traditional computer vision methods can go on a multi-class traffic sign task.

## Dataset

This project uses the **German Traffic Sign Recognition Benchmark (GTSRB)** dataset.

GTSRB is a large real-world traffic sign classification benchmark designed for **single-image, multi-class classification**.

### Official Source

- Dataset page: https://benchmark.ini.rub.de/gtsrb_dataset.html
- Download access: available from the official GTSRB dataset page

## Techniques Used

- Mean filtering
- Gaussian filtering
- Median filtering
- Adaptive median filtering
- Unsharp masking
- High-boost filtering
- Color-based processing and segmentation
- Confusion matrix and class-wise metric analysis

## Files

- `traffic_sign_classification.ipynb` - main notebook
- `metrics.txt` - saved evaluation results
- `results.csv` - prediction results
- `confusion_matrix.png` - output visualization

## Important Note

This repository should be presented as an exploratory classical CV baseline, not as a high-performing final classifier.

The current saved results in `metrics.txt` show very low overall accuracy, which makes this project more valuable as an experiment in traditional computer vision than as a production-ready recognition system.

## Why This Project Still Matters

- It demonstrates manual implementation of core image processing techniques
- It provides a useful baseline for comparison with CNN-based approaches
- It shows the limitations of handcrafted pipelines on complex multi-class classification problems

## How to Run

1. Open `traffic_sign_classification.ipynb`
2. Update dataset paths if needed
3. Run the notebook cells in order

## Summary

This project is best framed as a methodology and learning project focused on classical image processing, with included artifacts showing the recorded output of the approach.

## Team

This project was completed as a group project.

- Abdullah Sipra
- Ibrahim Ansari (https://github.com/M-ibby04)
- Saad Ahmad Khan (https://github.com/saadK3)
