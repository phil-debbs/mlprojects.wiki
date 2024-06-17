## Data split into train and test sets

The dataset will usually consist of features (attributes) which we want to use to determine their influence on the outcomes we are studying.
The features are the independent data while the outcome we want to predict is the dependent data (labels).
When we have features and labels, this type of ML is called Supervised Learning.
(We know the inputs [features] and the outcomes [labels]. We want to determine whether the features influence or can predict the outcomes.

There are 2 types of Supervised Learning:
-Regession 
-Classification

In Regression, the labels are numeric OR we train the models to predict some numeric values.

On the other hand, Classification categorises given data into classes: true/false, type of vehicle, type of objects, etc

The dataset for the model is split into Train set and Test set.
Usually, 80% of the data is used for the Train and the remaining 20% for the Test.

The Train dataset is used to train the model. This provides information for the model to identify patterns, relationships or categories in the dataset.
After the model is trained, the Test dataset (without the labels) is given to the trained model to see if it can correctly predict the labels/outcomes of the Test data. 