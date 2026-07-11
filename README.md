# 🤟 Two-Way Sign Language Translator

A real-time AI-powered application that bridges the communication gap between deaf or hard-of-hearing individuals and people unfamiliar with sign language. The system translates **Sign Language to Text/Speech** and **Text/Speech to Sign Language** using Computer Vision, Deep Learning, and Natural Language Processing techniques.

---

# 🧰 Tech Stack

**Frontend:** Python Tkinter

**Backend:** Python

**Deep Learning:** TensorFlow, Keras

**Computer Vision:** OpenCV, MediaPipe

**Speech Recognition:** Google Speech Recognition API

**Text-to-Speech:** pyttsx3

**Image Processing:** NumPy, Pillow (PIL)

**Development Tools:** VS Code, Jupyter Notebook

---

# 👥 User Modules

### 🤟 Sign to Text / Speech

- Capture hand gestures using webcam
- Detect and recognize sign language gestures
- Convert recognized gestures into text
- Generate speech from detected text

### 🗣️ Text / Speech to Sign

- Accept text input
- Convert voice input into text
- Display corresponding Sign Language GIF animations
- Support alphabet-based fallback for unknown words

---

# ✨ Key Features

🔐 User-Friendly Interface

📷 Real-Time Hand Gesture Recognition

🎤 Speech-to-Text Conversion

🔊 Text-to-Speech Output

🤟 Text-to-Sign Language Translation

🎥 Live Webcam Gesture Detection

🧠 CNN-based Gesture Classification

🖼️ GIF-based Sign Language Animation

⚡ Real-Time Translation

🌐 Accessible Communication Platform

---

# 🧠 AI Technologies Used

The project combines multiple AI technologies for two-way communication.

✅ Computer Vision using OpenCV

✅ Hand Landmark Detection using MediaPipe

✅ Convolutional Neural Network (CNN)

✅ Speech Recognition API

✅ Text-to-Speech Engine

✅ Natural Language Processing (Basic Text Processing)

---

# 📂 Project Structure

```text
Two-Way-Sign-Language-Translator/

├── dataset/                    # Training Images

├── model/
│   └── model.h5                # Trained CNN Model

├── alphabet/                   # Alphabet GIFs

├── filtered_data/              # Word-level GIFs

├── images/

├── static/

├── app.py

├── predict.py

├── train.py

├── main.py

├── requirements.txt

├── README.md

└── screenshots/
```

---

# 🚀 Installation & Setup Guide

This guide helps you run the Two-Way Sign Language Translator locally.

## 🧰 Prerequisites

✅ Python 3.10+

✅ Webcam

✅ VS Code

---

## Required Libraries

- TensorFlow
- Keras
- OpenCV
- MediaPipe
- SpeechRecognition
- pyttsx3
- Pillow
- NumPy

---

## ⚙️ Installation Steps

```bash
# Step 1: Clone Repository
git clone https://github.com/your-username/Two-Way-Sign-Language-Translator.git

# Step 2: Navigate into Project
cd Two-Way-Sign-Language-Translator

# Step 3: Install Dependencies
pip install -r requirements.txt

# Step 4: Run the Application
python app.py
```

---

# 🔄 Application Workflow

## 🤟 Sign to Text

1️⃣ Open Webcam

2️⃣ Detect Hand Gesture

3️⃣ Hand Landmark Detection

4️⃣ CNN Model Prediction

5️⃣ Convert Gesture into Text

6️⃣ Generate Speech Output

---

## 🗣️ Text / Speech to Sign

1️⃣ Enter Text or Speak

2️⃣ Convert Speech into Text

3️⃣ Split Sentence into Words

4️⃣ Search Matching Sign GIFs

5️⃣ Display Animated Sign Language

---

# 📸 Output Screenshots

| Screen | Screenshot |
|---------|------------|
| Home Page | home.png |
| Sign to Text | sign_to_text.png |
| Text to Sign | text_to_sign.png |
| Voice to Sign | voice_to_sign.png |
| Webcam Detection | webcam.png |
| Prediction Output | output.png |

> Store all screenshots inside the **screenshots/** folder.

---

# 📊 Project Highlights

✔ Real-Time Gesture Recognition

✔ AI-Based Sign Language Translation

✔ Speech-to-Text Conversion

✔ Text-to-Speech Output

✔ Animated GIF-Based Sign Display

✔ Two-Way Communication

✔ Easy-to-Use GUI

---

# 🎯 Applications

🏥 Healthcare

🏫 Education

🏛️ Government Services

🏢 Public Communication

🤝 Inclusive Communication

---

# 💡 Future Enhancements

🌍 Support Multiple Sign Languages (ISL, ASL, BSL)

🧠 Transformer-Based Gesture Recognition

📱 Android & iOS Application

☁️ Cloud Deployment

🎥 Continuous Sentence Recognition

👤 Personalized Gesture Training

🌐 Multilingual Speech Translation

---

# ✅ Conclusion

The Two-Way Sign Language Translator enhances communication by enabling seamless interaction between sign language users and non-sign language users. By integrating Computer Vision, Deep Learning, Speech Recognition, and Text-to-Speech technologies, the system provides accurate real-time translation in both directions, promoting accessibility and inclusivity.

---

# 🙋‍♀️ Author

### 👩‍💻 Harika Bandla

📧 Email: **bandlaharika1999@gmail.com**

🔗 GitHub: https://github.com/Harika1234-git

🔗 LinkedIn: https://www.linkedin.com/in/bandla-harika-0794a5347/

---

# 📄 License

This project is licensed under the **MIT License**.
