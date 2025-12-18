🍄 Mushroom Edibility Prediction using Decision Tree
📌 Project Overview

This project predicts whether a mushroom is edible (e) or poisonous (p) based on its physical characteristics using a Decision Tree Classifier.
The model is trained on a categorical dataset where each feature represents a mushroom property such as cap shape, odor, gill color, habitat, etc.

📂 Dataset Description

Rows: Mushroom samples

Columns: 23 categorical features + class label

Target column: class

e → Edible

p → Poisonous

Example Features

cap-shape

cap-color

odor

gill-size

stalk-shape

ring-type

habitat

population

All features are categorical, so one-hot encoding is used before training.

⚙️ Model Used

Algorithm: Decision Tree Classifier

Reason:

Works very well with categorical data

Easy to interpret

Can be visualized using plot_tree

🧪 Data Preprocessing

Dropped the target column (class) from features

Applied one-hot encoding using get_dummies()

Split data into training and testing sets

Ensured test and prediction samples match training columns using reindex()

📊 Model Performance
✅ Accuracy
Accuracy: 0.9544

📈 Classification Report
              precision    recall  f1-score   support

           e       0.98      0.93      0.95       842
           p       0.93      0.98      0.95       783

    accuracy                           0.95      1625
   macro avg       0.96      0.96      0.95      1625
weighted avg       0.96      0.95      0.95      1625

🔢 Confusion Matrix
[[780  62]
 [ 12 771]]


Very low false positives and false negatives

Balanced performance for both edible and poisonous classes

🌳 Decision Tree Visualization

The trained model is visualized using plot_tree, which shows:

Feature-based splits

Decision rules

Leaf node predictions

This makes the model interpretable and easy to explain.

🧠 Conclusion

Decision Tree performs exceptionally well for mushroom classification

High accuracy (~95%) makes it reliable

One-hot encoding ensures correct handling of categorical data

Model is interpretable and suitable for real-world decision support

🚀 Future Improvements

Try Random Forest 

Perform hyperparameter tuning

Add feature importance analysis

Deploy as a web app (FastAPI / Flask)