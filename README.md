Copy and paste this into your `README.md` file:

````markdown
# Tea Leaf Disease Classification using Transfer Learning

This project classifies tea leaf diseases using deep learning and transfer learning. Two pre-trained CNN models, VGG16 and ResNet50, are trained and compared using a tea leaf disease image dataset.

## Project Objective

The main objective of this project is to classify tea leaf images into three disease categories:

1. Algal Leaf
2. Brown Blight
3. White Spot

The project compares the performance of two transfer learning models:

- VGG16
- ResNet50

## Dataset

The dataset contains tea leaf disease images arranged into three folders:

```text
data/
├── algal leaf/
├── brown blight/
└── white spot/
````

The dataset was split into:

* Training set: 70%
* Validation set: 15%
* Test set: 15%

## Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* Jupyter Notebook

## Project Structure

```text
tea-leaf-disease-classification/
│
├── data/
│   ├── algal leaf/
│   ├── brown blight/
│   └── white spot/
│
├── notebooks/
│   └── tea_leaf_disease_classification.ipynb
│
├── models/
│   ├── vgg16_tea_leaf_model.h5
│   └── resnet50_tea_leaf_model.h5
│
├── screenshots/
│   ├── accuracy_comparison.png
|   ├── classification report.png
|   ├── comparisson table.png
│   ├── loss_comparison.png
│   ├── vgg16_confusion_matrix.png
│   └── resnet50_confusion_matrix.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/your-username/tea-leaf-disease-classification.git
cd tea-leaf-disease-classification
```

### 2. Create a virtual environment

For Windows:

```bash
py -3.10 -m venv venv
```

Activate the virtual environment:

```bash
venv\Scripts\activate
```

### 3. Upgrade pip

```bash
python -m pip install --upgrade pip
```

### 4. Install required packages

```bash
pip install -r requirements.txt
```

### 5. Open Jupyter Notebook

```bash
jupyter notebook
```

Then open:

```text
notebooks/tea_leaf_disease_classification.ipynb
```

## Model Training

Two transfer learning models were used:

### VGG16

VGG16 was loaded with pre-trained ImageNet weights. The original classification layer was removed, and new custom layers were added for the three tea leaf disease classes.

### ResNet50

ResNet50 was also loaded with pre-trained ImageNet weights. Its original classification layer was removed, and new custom layers were added for the tea leaf disease classification task.

Both models were trained for 20 epochs using the same training, validation, and test datasets.

## Results

| Model    |           Test Loss |       Test Accuracy |
| -------- | ------------------: | ------------------: |
| VGG16    | Add your value here | Add your value here |
| ResNet50 | Add your value here | Add your value here |

## Output Files

After running the notebook, the following outputs are generated:

### Saved Models

```text
models/vgg16_tea_leaf_model.h5
models/resnet50_tea_leaf_model.h5
```

### Result File

```text
results/model_comparison_results.csv
```

### Plots

```text
screenshots/accuracy_comparison.png
screenshots/loss_comparison.png
screenshots/test_accuracy_comparison.png
```

## Conclusion

This project successfully trained and compared VGG16 and ResNet50 models for tea leaf disease classification. The final model performance was evaluated using test accuracy and test loss.

The model with the highest test accuracy is considered the better performing model for this dataset.

Because the dataset is relatively small, future improvements can be made by:

* Adding more training images
* Using data augmentation
* Fine-tuning the pre-trained models
* Testing more CNN architectures

## Author

This project was completed as a deep learning assignment for tea leaf disease image classification.

```
```
