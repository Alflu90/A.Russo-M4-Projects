# Rock Paper Scissors Classification with CNN

CNN sviluppata in TensorFlow/Keras per classificare immagini di mani nelle classi:

- Rock
- Paper
- Scissors

## Dataset

TensorFlow Rock-Paper-Scissors Dataset

## Architecture

- Conv2D(32)
- Conv2D(64)
- Conv2D(128)
- Conv2D(128)
- Dense(512)
- Softmax(3)

## Results

Test Accuracy: 96.2%

Confusion Matrix:

[[124   0   0]
 [  0 124   0]
 [ 14   0 110]]

## Training Curves

![Training Curves](results/training_curves.png)

## Confusion Matrix

![Confusion Matrix](results/confusion_matrix.png)
