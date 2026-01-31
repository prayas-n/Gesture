Gesture – Hand Gesture Recognition System 
This project is a real-time hand gesture recognition system that detects hand gestures using a webcam and translates them into readable text.
The system supports multiple languages:
- English
- Hindi
- Kannada
It is designed to help with basic sign language communication using computer vision and machine learning.

Features
- Real-time hand detection using webcam
- Gesture recognition using a trained machine learning model
- Supports 7 gestures:
  - Hello
  - Yes
  - No
  - Thank You
  - Sorry
  - Good Morning
  - OK
- Multi-language output (English / Hindi / Kannada)

 Technologies Used
- Python
- OpenCV
- MediaPipe
- Scikit-learn
- HTML + Tailwind CSS (UI)
- Machine Learning (Random Forest)

Project Files
- `collect_data.py` – Collects hand gesture data using webcam
- `gesture_data.csv` – Dataset generated from gesture collection
- `train_model.py` – Trains the machine learning model
- `model.pkl` – Saved trained model
- `app.py` – Main application for real-time gesture recognition
- `gesture.html` – Frontend UI design
- `NotoSansDevanagari.ttf` – Hindi font support
- `NotoSansKannada.ttf` – Kannada font support
