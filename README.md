# Fake News Detection using Naive Bayes and SVM

This project implements a fake news detection system using two machine learning algorithms: Naive Bayes and Support Vector Machine (SVM).

## Features

- **Dataset**: Uses the WELFake dataset containing over 72,000 news articles
- **Preprocessing**: Text cleaning, tokenization, stopword removal, and lemmatization
- **Algorithms**: Naive Bayes and SVM classifiers
- **Visualizations**:
  - Confusion matrices for both algorithms
  - SVM performance visualization showing correct vs incorrect classifications
  - Model comparison charts
- **Testing**: Includes sample fake and real news articles for testing

## Installation

1. Clone or download this repository
2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Usage

1. Open the Jupyter notebook:
```bash
jupyter notebook fake_news_detection.ipynb
```

2. Run all cells in order to:
   - Download and load the dataset
   - Preprocess the text data
   - Train both models
   - Generate visualizations and confusion matrices
   - Test with sample news articles

## Dataset

The notebook automatically downloads the WELFake dataset from Kaggle, which contains:
- News articles from various sources
- Labels: 0 (Fake) and 1 (Real)
- Features: Title and text content

## Algorithms Used

### Naive Bayes
- Uses Multinomial Naive Bayes classifier
- Suitable for text classification tasks
- Fast training and prediction
- Provides probability estimates

### Support Vector Machine (SVM)
- Uses linear kernel SVM
- Effective for high-dimensional data
- Robust against overfitting
- Visualizes classification performance in detail

## Output Visualizations

1. **Confusion Matrices**: Show true positives, false positives, true negatives, and false negatives for both models
2. **SVM Performance Plot**: Bar chart showing correctly and incorrectly classified samples by category
3. **SVM Performance Pie Chart**: Overall classification accuracy visualization
4. **Model Comparison**: Bar chart comparing training and testing accuracies of both models

## Results

The notebook will output:
- Training and testing accuracies for both models
- Detailed classification reports
- Confusion matrices
- Visual comparisons
- Predictions on sample news articles

## Improving Accuracy

The notebook includes **3 advanced techniques** to improve model accuracy:

1. **Hyperparameter Tuning**: Grid search optimization
2. **Advanced Preprocessing**: Enhanced text cleaning
3. **Feature Engineering**: Linguistic and statistical features


**Quick Start:** Run the hyperparameter tuning section first for guaranteed improvement!

## Requirements

- Python 3.7+
- Jupyter Notebook
- All dependencies listed in `requirements.txt`

## Notes

- The dataset download requires an internet connection
- Processing may take several minutes depending on your hardware
- SVM training can be computationally intensive with large datasets