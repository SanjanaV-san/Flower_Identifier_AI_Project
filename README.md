# Flower Identifier AI

An image-classification project that predicts one of five flower
categories from an uploaded image.

## Supported classes

-   Daisy
-   Dandelion
-   Rose
-   Sunflower
-   Tulip

## Project files

``` text
Flower_Identifier_AI_Project/
├── Flower_Identifier_Model.keras
├── Flower_Identifier_AI_Project.ipynb
├── Project_Report.pdf
├── README.md
└── MODEL_CARD.md
```

## Technologies

-   Python
-   Google Colab
-   TensorFlow / Keras
-   TensorFlow Flowers dataset
-   scikit-learn
-   Gradio

## Dataset

The project uses the TensorFlow Flowers dataset, containing 3,670
labelled images across five classes. Images were resized to 224 × 224
pixels and normalized. The data was split into training (2,569 images),
validation (550 images), and testing (551 images), using a stratified
split.

Dataset attribution: TensorFlow Team (2019), TensorFlow Flowers, CC BY
2.0. Original archive:
http://download.tensorflow.org/example_images/flower_photos.tgz. See the
dataset's `LICENSE.txt` for photographer credits.

## Models and results

  Model                              Training   Test accuracy
  ------------------------------- ----------- ---------------
  CNN trained from scratch          10 epochs          64.07%
  MobileNetV2 transfer learning      3 epochs          90.74%

MobileNetV2 was selected for the Gradio demonstration because it
achieved the higher test accuracy.

## Running the notebook

1.  Open `Flower_Identifier_AI_Project.ipynb` in Google Colab.
2.  Run the notebook cells in order.
3.  Ensure the required Python packages and dataset are available.
4.  Run the Gradio application cell to launch the interface.

The saved model is `Flower_Identifier_Model.keras`. The notebook
contains the model-building, training, evaluation, and Gradio
application code.

## Confidence rule

The application returns "Not sure" when the highest softmax score is
below 0.60. This is a simple threshold and does not guarantee reliable
detection of images outside the five supported classes.

## Limitations and safety

The model is limited to the five classes in its training dataset and may
make mistakes on unfamiliar images or different conditions. It is an
educational image-classification demonstration only. Do not use its
predictions to decide whether a wild plant is safe to eat, touch, or use
medicinally.

## Report

See `Project_Report.pdf` for the project summary, dataset preparation,
model descriptions, evaluation, recommendation, and limitations.
