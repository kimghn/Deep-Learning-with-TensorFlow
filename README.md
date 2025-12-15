# Deep Learning with TensorFlow
Creating a neural network using TensorFlow on 3 different datasets

First, I built a neural network on the Online Payments Fraud Detection (OPFD) dataset, which contains 1 million samples. Because the dataset is quite large, I used four hidden layers with 128 nodes and three dropout layers to prevent overfitting. The results showed 99.7% training accuracy, 99.8% validation accuracy, and approximately 0.1% loss on both the training and validation sets. The dataset can be downloaded from Kaggle at: https://www.kaggle.com/datasets/ealaxi/paysim1

Second, I built a neural network on the BMW sales dataset with 50k samples, using the same number of hidden layers and dropout layers as the OPFD model. The accuracy and loss results indicated 99.2% validation accuracy with very low loss.

Third, I built a neural network on the breast cancer dataset with 370 samples. Therefore, I used two hidden layers with 16 nodes and one dropout layer to prevent overfitting. The results showed 79% training accuracy and 82% validation accuracy, although both the training and validation loss were 48%.