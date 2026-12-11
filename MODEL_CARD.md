# Model Card: Flower Identifier AI

## Model details

-   **Model name:** Flower Identifier AI --- MobileNetV2
-   **Task:** Five-class flower image classification
-   **Architecture:** MobileNetV2 pretrained on ImageNet, with a custom
    classification head
-   **Framework:** TensorFlow / Keras
-   **Saved format:** `.keras`
-   **Input shape:** 224 × 224 × 3
-   **Output:** Softmax scores for five flower classes

## Intended use

This model is intended for educational demonstration and basic
classification of flower photographs into the five classes listed below.

## Classes

1.  Dandelion
2.  Daisy
3.  Tulips
4.  Sunflowers
5.  Roses

## Training data

The model was trained using the TensorFlow Flowers dataset (3,670
labelled images). The notebook used a stratified split: - Training:
2,569 images - Validation: 550 images - Testing: 551 images

Images were resized to 224 × 224 pixels. Input values were normalized to
\[0, 1\] and then processed for MobileNetV2.

## Training procedure

The MobileNetV2 ImageNet-pretrained base was frozen. A classification
head consisting of global average pooling, a 128-unit ReLU dense layer,
dropout (0.3), and a five-class softmax layer was added. The model was
trained for 3 epochs using Adam and sparse categorical cross-entropy.

## Evaluation

**Test accuracy: 90.74%** on 551 held-out test images.

  Class          Precision   Recall   F1-score
  ------------ ----------- -------- ----------
  Dandelion           0.95     0.90       0.92
  Daisy               0.90     0.96       0.93
  Tulips              0.89     0.93       0.91
  Sunflowers          0.90     0.90       0.90
  Roses               0.90     0.86       0.88

## Confidence handling

The Gradio application uses a 0.60 threshold on the highest softmax
score. If the maximum score is below 0.60, it returns "Not sure". This
rule is not a calibrated uncertainty estimate and is not a dependable
out-of-distribution detector.

## Limitations

-   The model supports only the five classes in the training dataset.
-   Results may vary with lighting, background, image quality, flower
    variety, and real-world conditions.
-   It may confidently misclassify images outside the supported classes.
-   Evaluation results are specific to the held-out dataset split and do
    not guarantee the same accuracy in every real-world setting.

## Ethical and safety considerations

Do not use this model to identify edible or medicinal plants or to make
decisions about whether a plant is safe to eat, touch, or handle. It is
not a substitute for expert botanical identification.

## Dataset attribution

TensorFlow Team (2019), TensorFlow Flowers, licensed under CC BY 2.0.
Original archive:
`http://download.tensorflow.org/example_images/flower_photos.tgz`.
Photographer credits are provided in the dataset's `LICENSE.txt`.
