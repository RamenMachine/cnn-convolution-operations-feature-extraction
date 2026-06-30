# CNN Convolution Operations & Feature Extraction

Convolutional neural network feature extraction with manual convolution operation breakdowns, demonstrating how learned filters detect hierarchical visual patterns.

## What I Built
Implemented and visualised convolution operations from first principles, then trained a multi-layer CNN and extracted intermediate feature maps to show what each convolutional layer learns.

## What I Learned
- Convolution as a sliding dot product: output size formula (W − K + 2P) / S + 1
- Parameter efficiency: a 3×3 filter has 9 weights regardless of input image size
- How early layers detect edges/textures, deep layers detect shapes/objects
- MaxPooling: translation invariance via windowed maximum

## Skills & Tools Used
`Python` `TensorFlow` `Keras` `NumPy` `Matplotlib` `cnn` `deep-learning`

## Results
- Feature map visualisations confirm low-level edge detectors in layer 1
- Spatial information progressively compressed but semantically enriched through layers

## Real-World Applicability
CNN feature extraction is the backbone of image recognition, medical imaging AI (radiology, pathology), autonomous driving perception, and satellite imagery analysis.

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook ECE491_HW6_Convolutions_CNN.ipynb
```
