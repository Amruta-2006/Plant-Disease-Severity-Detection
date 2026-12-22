# Plant Disease Detection and Severity Estimation

## Project Overview

Plant Disease Detection and Severity Estimation is a web-based application designed to help identify plant diseases from leaf images and estimate the severity of visible damage.

The project combines deep learning and computer vision techniques. A trained deep learning model is used for plant disease prediction, while computer vision techniques such as HSV, LAB, and Excess Green (ExG) based segmentation are used to estimate the percentage of visible affected leaf area.

The application aims to provide an accessible way to analyse plant leaf images and present disease-related information along with an estimated severity level.

## Features

- **Plant Disease Prediction:** Predicts plant diseases from uploaded leaf images using a trained deep learning model.
- **Severity Estimation:** Estimates the percentage of visible leaf damage using computer vision segmentation techniques.
- **Severity Classification:** Categorises visible damage into Minimal/Healthy, Mild, Moderate, and Severe levels.
- **Visual Damage Analysis:** Generates an overlay image to highlight detected affected regions.
- **Disease Information:** Provides disease-related information using a disease database.
- **Web-Based Interface:** Allows users to interact with the application through a frontend interface.
- **REST API:** Uses a Flask backend to handle image processing and prediction requests.

## Technologies Used

### Programming Languages
- Python
- JavaScript
- HTML
- CSS

### Machine Learning and Computer Vision
- TensorFlow
- NumPy
- Scikit-learn
- OpenCV
- Pillow
- Matplotlib

### Backend
- Flask
- Flask-CORS

### Frontend
- React
- Vite
- JavaScript
- HTML
- CSS

### Development Tools
- Visual Studio Code
- Git
- GitHub

## System Architecture and Workflow

The application follows a frontend-backend architecture in which the frontend communicates with a Flask backend through API requests.

### Workflow

1. **Image Upload:** The user uploads a plant leaf image through the web interface.
2. **Image Preprocessing:** The backend processes the uploaded image into a suitable format for model prediction.
3. **Disease Prediction:** The trained TensorFlow deep learning model analyses the image and predicts the plant disease.
4. **Severity Estimation:** Computer vision techniques using HSV, LAB, and ExG colour-space segmentation estimate the visible affected leaf area.
5. **Severity Classification:** The estimated affected area is classified into a severity category.
6. **Result Display:** The application returns the disease prediction, severity information, and visual damage analysis to the frontend.

### Architecture Overview

```text
          User
           |
           v
     React Frontend
           |
           v
       Flask API
           |
     +-----+------+
     |            |
     v            v
Deep Learning   Computer Vision
   Model        Segmentation
     |            |
     v            v
Disease        Visible Damage
Prediction      Estimation
     |            |
     +------+-----+
            |
            v
       Result Display
```