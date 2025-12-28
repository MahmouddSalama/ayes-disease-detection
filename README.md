# Eyes Detection & Classification

This project implements a Deep Learning system for classifying eye diseases from retinal images. It utilizes a pre-trained EfficientNetB3 model to identify four categories of eye conditions.

## Project Overview

The system is designed to provide quick and accurate classification of eye diseases:
- **Cataract**
- **Diabetic Retinopathy**
- **Glaucoma**
- **Normal**

It offers two interfaces for interaction: a local Desktop application (GUI) and a web-based API.

## Project Structure

```text
.
├── classification-of-eye-diseases.ipynb  # Model training and evaluation notebook
├── data/                                 # Dataset links and archives
├── deploy/
│   ├── api.py                            # Flask Web API for remote predictions
│   ├── gui.py                            # Tkinter Desktop GUI with User Authentication
│   ├── help.py                           # Model loading and prediction utility functions
│   ├── users.py                          # Mock user database for GUI login
│   ├── labels                            # Label encoder for class names
│   ├── EfficientNetB3.h5                 # Trained model weights
│   └── EfficientNetB3.json               # Model architecture definition
└── README.md                             # Project documentation
```

## Features

- **Deep Learning Model**: Based on EfficientNetB3 architecture for high-accuracy image classification.
- **Desktop GUI**: A user-friendly Tkinter application featuring:
  - User Login and Registration.
  - Image selection and preview.
  - Real-time prediction display.
- **Flask API**: A RESTful endpoint allowing programmatic access to the classification model.
- **Preprocessing**: Automatic image resizing and normalization before prediction.

## Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd "ayes detection"
   ```

2. **Install dependencies**:
   Ensure you have Python installed. Install the required libraries:
   ```bash
   pip install tensorflow flask opencv-python pillow matplotlib joblib tensorflow-hub
   ```

## Usage

### Running the GUI Application
To start the desktop interface:
```bash
python deploy/gui.py
```
- **Login**: Use one of the default emails in `deploy/users.py` (e.g., `ahmad@gmail.com` with password `123456`) or register a new account.
- **Predict**: Click the "Predict" button to select an image and see the results.

### Running the API
To start the Flask server:
```bash
python deploy/api.py
```
The server will run on `http://127.0.0.1:5000`. You can send POST requests to `/uploader` with an image file under the key `file`.

## Model Details
The model was trained using a dataset containing retinal images for the four classes. It uses the `adamax` optimizer and `categorical_crossentropy` loss function. The training process is documented in `classification-of-eye-diseases.ipynb`.
