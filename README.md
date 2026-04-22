# 🖱️ Virtual Mouse Using a Trained ML Model

A computer vision-based virtual mouse system that enables users to control cursor movement and mouse actions using hand gestures captured through a webcam. Built using Python, OpenCV, and MediaPipe.

---

## 📌 Features

* 👆 Cursor Movement using index finger tracking
* 🤏 Left Click using pinch gesture
* ✊ Right Click using fist gesture
* 🧠 Custom gesture recognition using trained ML model

---

## 🧰 Tech Stack

* Python
* OpenCV
* MediaPipe
* Scikit-learn
* PyAutoGUI

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/codex1085/virtual-mouse-ml.git
cd virtual-mouse-ml
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Application

```bash
python main.py
```

---

## 📁 Project Structure

```
.
├── dataset/
│   ├── fist/
│   ├── index_finger/
│   ├── pinch/
├── detector.py
├── train_gesture_model.py
├── gesture_mouse_control.py
├── gesture_model.h5
├── requirements.txt
└── README.md
```

---

## 🛠️ Future Improvements

* Add GUI for gesture training
* Improve model accuracy
* Support multi-hand gestures
* Add calibration system

---

## 🙌 Credits

Original project inspired by Paarth01.

---

## 📌 Author

Parinita Teli
