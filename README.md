# ✋ Hand Gesture Volume Controller

## 📌 Project Overview
The **Hand Gesture Volume Controller** is a Python-based project that allows users to control their computer's system volume using simple hand gestures. It uses computer vision and hand tracking technology to detect hand movements and adjust the volume without using a physical keyboard or mouse.

The project provides a touch-free and user-friendly way to control system volume in real time.

## 🚀 Features
- Real-time hand detection using a webcam.
- Hand tracking using MediaPipe.
- Controls system volume using finger movements.
- Adjusts volume based on the distance between the thumb and index finger.
- Provides a touch-free volume control experience.
- Easy to use and beginner-friendly.

## 🛠️ Technologies Used
- **Python** – Main programming language.
- **OpenCV** – Image processing and webcam access.
- **MediaPipe** – Hand detection and tracking.
- **PyAutoGUI** – System volume control.
- **NumPy** – Numerical operations.

## 📂 Project Structure
```text
hand-gesture-volume-controller/
│
├── main.py
├── requirements.txt
├── README.md
│
└── src/
    └── images/
```

## ⚙️ Installation and Setup

### 1. Clone the Repository
```bash
git clone https://github.com/SrihithaMandaji/hand-gesture-volume-controller.git
```

### 2. Navigate to the Project Directory
```bash
cd hand-gesture-volume-controller
```

### 3. Install Required Dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the Project
```bash
python main.py
```

## 🖐️ How It Works
1. Open the application and allow webcam access.
2. Show your hand in front of the webcam.
3. The system detects your thumb and index finger.
4. The distance between these fingers is calculated.
5. Based on the distance, the system adjusts the computer's volume.
6. Move your fingers closer or farther apart to decrease or increase the volume.

## 🎯 Applications
- Touch-free computer interaction.
- Smart and gesture-based systems.
- Human-computer interaction.
- Accessibility and hands-free control.

## 🔮 Future Enhancements
- Add support for multiple hand gestures.
- Implement brightness control using hand gestures.
- Improve gesture recognition accuracy.
- Add a graphical user interface (GUI).

## 👩‍💻 Author
**Srihitha Mandaji**

GitHub: [SrihithaMandaji](https://github.com/SrihithaMandaji)

## ⭐ Acknowledgement
This project is based on hand gesture recognition concepts using Python, OpenCV, and MediaPipe.

If you find this project useful, consider giving it a ⭐ on GitHub!
