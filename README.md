Kaggle Playground Competition – Binary Classification with Bank Dataset

📌 Overview
This repository contains my solution for the Kaggle Playground Series S5E8 competition.
The goal was to build a binary classification model using a bank marketing dataset to predict whether a client would subscribe to a term deposit.

📂 Dataset
The dataset provided by Kaggle includes:

  📄 train.csv – 750,000 rows with 17 features and the target variable y

  📄 test.csv – 250,000 rows with the same features (without y)

  📄 sample_submission.csv – template for submission format

Features include customer demographics, job type, education, and contact-related attributes.

🛠 Approach
📥 Data Loading
Read train, test, and sample submission files using pandas.

🧹 Data Preprocessing
🗑 Dropped the id column.

🔤 One-hot encoded categorical variables using pd.get_dummies().

📏 Ensured train and test features had the same columns using reindex().

🤖 Modeling
Used Logistic Regression from scikit-learn with max_iter=500.

📊 Split training data into 80% train and 20% validation sets.

📈 Evaluation
✅ Achieved 91.04% accuracy on the validation set.

Used accuracy score for evaluation.

📤 Prediction & Submission
Generated predictions for the test set.

💾 Saved results in the required submission.csv format.

🧰 Tools & Libraries
🐍 Python 3

🐼 pandas

🔢 numpy

📚 scikit-learn

🚀 How to Run
⬇️ Download the dataset from the Kaggle competition page.

📂 Place files in the /input directory (if using Kaggle Notebook) or local folder.

▶️ Run the notebook to reproduce results.

💾 Submission file will be saved as submission.csv.
