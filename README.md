\# Rice Leaf Disease Detection



\## Project Overview



An end-to-end machine learning and deep learning project designed to classify rice leaf diseases using image processing, feature engineering, data augmentation, and transfer learning.



## Dataset

The dataset consists of 119 rice leaf images across three disease categories:

| Disease | Images |
| --- | ---: |
| Bacterial Leaf Blight | 40 |
| Brown Spot | 40 |
| Leaf Smut | 39 |
| **Total** | **119** |


\## Project Workflow



\- Dataset Inspection

\- Exploratory Data Analysis

\- Data Quality Assessment

\- Image Preprocessing

\- Train, Validation and Test Splitting

\- Data Augmentation

\- Feature Engineering

\- Machine Learning Model Development

\- Deep Learning Model Development

\- Transfer Learning

\- Hyperparameter Optimization

\- Model Evaluation and Comparison

\- Final Model Selection



\## Models Explored



\- Dummy Classifier

\- Logistic Regression

\- Support Vector Machine

\- Random Forest

\- Baseline CNN

\- Augmented CNN

\- MobileNetV2

\- EfficientNetB0

\- Optimized Random Forest



\## Final Model Performance



\*\*Selected Model: Optimized Random Forest\*\*



| Evaluation Metric | Performance |

|---|---:|

| Training Accuracy | 98.68% |

| Validation Accuracy | 100.00% |

| Validation Macro F1 | 1.0000 |

| Test Accuracy | 87.50% |

| Test Macro F1 | 0.8745 |



\## Technologies Used



Python, NumPy, Pandas, OpenCV, Pillow, Matplotlib, Seaborn, Scikit-learn, Scikit-image, TensorFlow, Keras, and Jupyter Notebook.



\## Installation



Install the required dependencies:



```bash

pip install -r requirements.txt

```



\## Usage



Launch Jupyter Notebook:



```bash

jupyter notebook

```



Open Rice\_leaf\_Disease\_Detection.ipynb and execute the cells sequentially.



The dataset must be available in the dataset directory with a separate folder for each disease.



\## Limitations



The limited dataset size may affect model generalization and contribute to variations between validation and test performance. Further evaluation using larger and more diverse field datasets is recommended before production deployment.



The current dataset contains Leaf Smut rather than Leaf Blast.



\## Author



Mummidisetti Vinay



