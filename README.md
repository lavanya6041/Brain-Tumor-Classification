# Brain Tumor Classification

CNN-based classification of brain MRI images into four categories: glioma tumor, meningioma tumor, no tumor, and pituitary tumor.

## Objective

Build and evaluate a convolutional neural network (CNN) for multi-class brain MRI image classification using TensorFlow/Keras.

## Workflow

1. Load the MRI dataset from separate training and testing directories.
2. Resize images to 150×150 and normalize pixel values.
3. Apply training-only image augmentation and create a validation split from the training set.
4. Train a CNN using convolution, pooling, dropout, and dense layers.
5. Evaluate predictions on the held-out test directory.
6. Report accuracy, precision, recall, weighted/macro F1-score, and a confusion matrix.
7. Run single-image predictions and save the trained model.

## Technologies

- Python
- TensorFlow / Keras
- NumPy
- OpenCV / Pillow
- scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## Dataset

The MRI dataset is not included in this repository. Download the dataset separately and set `DATA_ROOT` in the notebook to its location.

Expected structure:

```text
brain-tumor-classification-mri/
├── Training/
│   ├── glioma_tumor/
│   ├── meningioma_tumor/
│   ├── no_tumor/
│   └── pituitary_tumor/
└── Testing/
    ├── glioma_tumor/
    ├── meningioma_tumor/
    ├── no_tumor/
    └── pituitary_tumor/
```

## Results

Results are intentionally left blank until the notebook is executed. The final F1-score should be reported from the held-out test-set evaluation produced by the notebook.

## Repository Structure

```text
Brain-Tumor-Classification/
├── brain_tumor_classification.ipynb
├── requirements.txt
├── README.md
└── models/
    └── brain_tumor_cnn.keras   # generated after training
```

## Disclaimer

This is an academic machine-learning project and is not intended for medical diagnosis or clinical decision-making.
