# ProjectGrazingCow
Repository for the main Deep learning in Python homework
Team Members:

Faludi Zsófia - B4ZPWB

Danyi Kristóf - GQOKMW

Szemán Barnabás - ZKR2O5

Project Overview: Is there enough grass in the pasture for the herd? Estimating how much forage is available helps farmers decide when to let their animals graze and when to give the pasture time to recover. The CSIRO – Image2Biomass Prediction Kaggle competition challenges participants to estimate pasture biomass from photographs. The dataset contains images of Australian pastures from different regions and seasons, with varying mixes of plant species. The images are accompanied by field measurements of biomass and NDVI values that describe vegetation condition. The task is to predict five biomass values, each measured in grams.


Uploaded files: 


test: Contains the uploaded test image.

test.csv: Lists the test image and the target variables to predict in a CSV format the code can read.

train_small_images: Contains a subset of 30 images from the Kaggle training dataset in PNG format.

train_small.csv: Contains the training records for the 30 images in train_small_images.

data_preparation.ipynb: This notebook loads, analyzes, and visualizes the data.

pasture_biomass_tensorflow.ipynb: In this notebook, we train a TensorFlow model to estimate five biomass values in grams from a pasture photograph. At the end, we use the model to generate predictions for the test images.

The pasture_biomass_tensorflow.ipynb Notebook:

1. Setup: Imports the libraries, enables GPU memory growth, fixes the random seed (42), and sets the image size (320 px) and batch size (16). It then loads train.csv and test.csv.

2. Data preparation: Pivots the training table to one row per image with the targets Dry_Green_g, Dry_Dead_g, Dry_Clover_g, GDM_g and Dry_Total_g. It checks that every image file exists and splits the images 80/20 into fixed training and validation sets.

3. Input pipeline: A tf.data pipeline reads the JPG images and resizes them to 320x320 with padding, which keeps the aspect ratio. The training set is shuffled.

4. Model: An ImageNet-pretrained EfficientNetB0 backbone, followed by global average pooling, dropout, a 256-unit dense layer and a 5-unit linear output layer. The training data is augmented with random horizontal flips, small rotations and zoom. The loss is a weighted MSE using the competition target weights [0.1, 0.1, 0.1, 0.2, 0.5].

5. Training: First, only the regression head is trained with the backbone frozen. Then the top layers of the backbone are gradually unfrozen and fine-tuned at decreasing learning rates (BatchNormalization layers stay frozen). A custom callback evaluates the competition metric after each epoch and keeps the best weights. A stage is kept only if it improves the validation score.

6. Evaluation: The metric is a single global weighted R-squared computed over all (image, target) rows, not an average of per-target scores. Because GDM_g = Dry_Green_g + Dry_Clover_g in the data, GDM_g is derived from the predicted components and negative predictions are clipped to zero. The notebook also tests a non-negative least squares reconciliation of the five outputs and test-time augmentation with horizontal flips. Each option is used only if it improves the validation score.
