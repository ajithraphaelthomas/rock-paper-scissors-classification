## Rock Paper Scissors Image Classification
Project Overview

This project implements machine learning models to classify hand gesture images into three categories: Rock, Paper and Scissors.

The project explores image preprocessing, Random Forest classification, hyperparameter optimization, feature importance analysis and performance comparison with Support Vector Machine (SVM).

- Dataset Source: Kaggle – Rock Paper Scissor
- Total images: 2,892
- Training images: 2,520
- Testing images: 372
- Classes: Paper, Rock, Scissors
- Image dimensions after preprocessing: 64 × 64 × 3

# Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Scikit-image
- KaggleHub
- Google Colab

# Methodology

- Dataset loading and exploration
- Image resizing, normalization, and flattening
- Random Forest classification
- Hyperparameter optimization using GridSearchCV
- Model evaluation and confusion matrix analysis
- Feature importance visualization
- Prediction of new images
- SVM classification and performance comparison

# Best Random Forest Hyperparameters
| **Hyperparameter** | **Value** |
|---|---:|
| n_estimators | 100 |
| max_depth | 10 |
| min_samples_split | 2 |
| min_samples_leaf | 2 |
| Cross-validation folds | 3 |

# Model Performance

| **Metric** | **Random Forest** | **SVM** |
|---|---:|---:|
| Accuracy | 41.13% | 65.59% |
| Weighted Precision | 47.50% | 66.40% |
| Weighted Recall | 41.13% | 65.59% |
| Weighted F1 score | 35.23% | 65.82% |

SVM outperformed Random Forest across all four evaluation metrics, achieving a 24.46 percentage-point improvement in testing accuracy.

# New Image Prediction

A reusable prediction function was developed to preprocess and classify externally supplied images. The Random Forest classifier successfully classified an uploaded rock hand gesture image.

# How to Run

- Download or clone this repository.
- Open the Jupyter notebook in Google Colab.
- Install the required Python libraries if necessary.
- Run the notebook cells sequentially.
- Upload a new hand gesture image and update the image path to test the prediction function.

# Limitations

- Random Forest demonstrated a strong tendency to predict the paper category.
- Flattened pixel features do not explicitly capture spatial relationships.
- SVM hyperparameters were not optimized.
- Further improvements are necessary before real-world deployment.

# Future Improvements

- Explore Convolutional Neural Networks (CNNs).
- Optimize SVM hyperparameters.
- Implement image augmentation.
- Explore advanced image feature extraction techniques.
- Develop an interactive image classification application.

# Conclusion

This project demonstrates the application of traditional machine learning algorithms to image classification. Under the experimental configurations used, SVM achieved better classification performance than Random Forest.
