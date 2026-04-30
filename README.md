# Mushroom Classification Project

This project is a machine learning classification task using the mushroom dataset. The goal is to predict whether a mushroom is edible or poisonous based on its features.

## Project Structure

* `data/mushroom_cleaned.csv`: Cleaned dataset used for training and testing.
* `notebooks/mushroom_classification.ipynb`: Jupyter notebook containing data exploration, preprocessing, model training, and evaluation.
* `docs/classification_document.pdf`: Report summarizing the project methodology and results.

## Features

* Data exploration and visualization
* Feature encoding and preprocessing
* Machine learning models including Random Forest
* Performance evaluation with accuracy, confusion matrix, and other metrics

## Model Results

* **Accuracy:** 99.09%
* **Confusion Matrix:**

```
[[4856,   53],
 [  45, 5853]]
```

* **Additional Metrics:**

  * Precision, Recall, F1-Score are available in the notebook.

## Skills Highlighted

* **Programming:** Python
* **Data Analysis:** pandas, numpy
* **Data Visualization:** matplotlib, seaborn
* **Machine Learning:** scikit-learn, Random Forest
* **Notebook Workflow:** Jupyter Notebook

## Usage

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/mushroom-classification.git
   cd mushroom-classification
   ```
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```
3. Open and run the notebook:

   ```bash
   jupyter notebook notebooks/mushroom_classification.ipynb
   ```

## License

This project is intended for educational and portfolio purposes. You may use or modify it with proper attribution.
