# 🎵 SwarGesture – Gesture-Based Music Player

SwarGesture is a gesture-controlled musical application that allows users to play musical notes using hand movements in front of a webcam. It uses real-time hand tracking and gesture recognition to identify finger movements and trigger corresponding musical sounds.

The project combines computer vision and audio processing to create an interactive musical experience without requiring a physical musical instrument.

## ✨ Features

### Current Features
- **Real-Time Hand Tracking:** Detects and tracks hand movements using a webcam.
- **Gesture Recognition:** Recognizes thumb-to-fingertip gestures using MediaPipe hand landmarks.
- **Two-Hand Support:** Uses both left and right hands to trigger different musical notes.
- **Musical Sound Generation:** Plays corresponding audio tones when specific gestures are detected.
- **Live Visual Feedback:** Displays hand landmarks and connections on the webcam feed.

### Planned Features
- **Record and Replay Music:** Allows users to record a sequence of musical notes performed through gestures and replay the recorded sequence.
- **Sargam Learning Mode:** Helps beginners learn musical notes by displaying the corresponding Sargam note when a gesture is detected.

*The planned features are under development and are not yet available in the current version.*

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| OpenCV | Webcam access and image processing |
| MediaPipe | Real-time hand detection and tracking |
| Pygame | Playing musical audio files |
| NumPy | Numerical processing |
| Math | Calculating distances between finger landmarks |

## 🎹 Gesture and Musical Note Mapping

The application uses thumb-to-fingertip proximity to trigger musical notes.

### Right Hand

| Gesture | Musical Note | Audio File |
|---|---|---|
| Thumb + Pinky | Do | do.wav |
| Thumb + Ring Finger | Re | re.wav |
| Thumb + Middle Finger | Mi | mi.wav |
| Thumb + Index Finger | Fa | fa.wav |

### Left Hand

| Gesture | Musical Note | Audio File |
|---|---|---|
| Thumb + Pinky | So | so.wav |
| Thumb + Ring Finger | La | la.wav |
| Thumb + Middle Finger | Ti | ti.wav |
| Thumb + Index Finger | High Do | do_high.wav |

## ⚙️ How It Works

1. **Webcam Capture:** OpenCV captures live video from the webcam.
2. **Hand Detection:** MediaPipe identifies the hands and detects their landmarks.
3. **Gesture Recognition:** The application calculates the distance between the thumb tip and other fingertip positions.
4. **Note Identification:** When the distance falls below the defined threshold, the corresponding musical note is identified.
5. **Audio Playback:** Pygame plays the matching WAV audio file.
6. **Live Processing:** The process continuously runs to detect gestures and produce sounds in real time.

## 📁 Project Structure

```text
SwarGesture/
│
├── .venv/
│
├── gesturedetection.py
│
├── do.wav
├── re.wav
├── mi.wav
├── fa.wav
├── so.wav
├── la.wav
├── ti.wav
├── do_high.wav
│
├── .gitignore
└── README.md
```

## 💻 Installation and Setup

### Prerequisites

- Python 3.12
- VS Code
- A working webcam
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/ardraas/SwarGesture.git
cd SwarGesture
```

### Step 2: Create a Virtual Environment

```bash
py -3.12 -m venv .venv
```

### Step 3: Activate the Virtual Environment

For Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### Step 4: Install Required Libraries

```bash
python -m pip install numpy==1.26.4 opencv-contrib-python==4.11.0.86 mediapipe==0.10.21 pygame==2.6.1
```

### Step 5: Run the Application

```bash
python gesturedetection.py
```

The webcam window should open and begin detecting hand gestures.

Press **ESC** to close the application.

## 🔊 Audio Files

The application requires eight WAV audio files:

- do.wav
- re.wav
- mi.wav
- fa.wav
- so.wav
- la.wav
- ti.wav
- do_high.wav

These files contain generated sine-wave musical tones. They must be placed in the same directory as `gesturedetection.py` for the application to work correctly.

## 🚀 Future Development

SwarGesture aims to extend the existing gesture-based music player with additional interactive learning and music features.

1. **Record and Replay Music:** Recording and replaying sequences of notes performed through hand gestures.
2. **Sargam Learning Mode:** Displaying detected musical note names to help beginners understand and practise musical notes.

## 🙏 Acknowledgement

This project builds upon the original Gesture-Based Sargam Player implementation by Manupriya Vayalambron.

Original Repository:  
https://github.com/Manupriya-Vayalambron/Gesture-Based-Sargam-Player

We acknowledge the original implementation and its use of computer vision and gesture-based audio playback as the foundation for further development of SwarGesture.

---

**Repository:** https://github.com/ardraas/SwarGesture

**Project Name:** SwarGesture – Gesture-Based Music Player