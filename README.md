Mushroom Classification using Naive Bayes
This project uses a Gaussian Naive Bayes model to classify mushrooms as either edible or poisonous based on physical characteristics like cap shape, stem height, and color.

Project Structure
MushroomClassification.ipynb: The main Jupyter notebook containing data analysis, preprocessing, and model training.

app.py: (Optional) Script to deploy or run the model.

mushroom_classification.csv: The dataset used for training and testing.

mushroom_nb.pkl: The saved Naive Bayes model.

scaler.pkl: The saved StandardScaler object for consistent data scaling.

requirements.txt: List of Python dependencies.

Dataset
The dataset contains 54,035 entries with 9 features:

Physical traits: cap_diameter, cap_shape, gill_attachment, gill_color, stem_height, stem_width, stem_color.

Environmental: season.

Target: class (Edible vs. Poisonous).

Requirements
To run this project, you need the following libraries:

Bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
Workflow
1. Data Preprocessing
Checked for missing values (found none).

Used LabelEncoder to convert categorical text data into numerical format so the model can process it.

Visualized the class distribution and feature correlations using Seaborn heatmaps.

2. Model Training
Split the data into 80% training and 20% testing sets.

Applied StandardScaler to normalize the feature ranges.

Trained a GaussianNB (Gaussian Naive Bayes) classifier on the scaled training data.

3. Performance
The model achieved an Accuracy of ~64.7%.

Precision: Class 0 (0.61), Class 1 (0.68)

Recall: Class 0 (0.63), Class 1 (0.67)

4. Model Export
The trained model and the scaler are exported using joblib so they can be reused in a production environment (like a web app) without retraining.

How to Run
Clone the repository.

Ensure mushroom_classification.csv is in the same directory.

Run the cells in MushroomClassification.ipynb.

The script will generate mushroom_nb.pkl and scaler.pkl.
