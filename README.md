# Real-Time Handwritten Digit Recognition using Webcam (MNIST + OpenCV)

This project is a real-time handwritten digit recognition system built using Python, OpenCV, and a trained TensorFlow/Keras neural network model. It captures digits from a webcam feed, processes them using image preprocessing techniques, and predicts the digit using a trained MNIST model.


## Features
- Real-time webcam digit detection
- Trained neural network (MNIST dataset)
- Region of Interest (ROI)-based digit scanning
- Confidence-based prediction filtering (≥ 95%)
- Image preprocessing (grayscale, blur, thresholding, dilation)
- Manual control for re-prediction (Press R)
- Exit system anytime (Press Q)
- Live prediction display with confidence score

## How It Works
### Webcam Capture
- Frames are captured in real time using OpenCV
### Region of Interest (ROI)
- A fixed box is used where the user writes a digit
### Preprocessing Pipeline
- Convert to grayscale
- Apply Gaussian blur
- Apply binary threshold (Otsu method)
- Resize to 28×28 (MNIST format)
- Normalize pixel values (0–1)
### Prediction
- Image is passed to trained neural network
- Model outputs probability for digits 0–9
- Prediction is accepted only if confidence ≥ 95%
### Output Display
- Predicted digit is shown on screen
- Confidence score is displayed in real time

## Tech Stack
- Python 
- OpenCV 
- TensorFlow / Keras 
- NumPy