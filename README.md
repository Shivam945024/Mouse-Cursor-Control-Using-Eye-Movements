# Mouse-Cursor-Control-Using-Eye-Movements
A computer vision project that controls the mouse cursor using eye movements through a webcam
# Mouse Cursor Control Using Eye Movements 👁️🖱️

## 📌 Project Overview

**Mouse Cursor Control Using Eye Movements** is a computer vision-based project that allows users to control the computer mouse cursor using their **eye movements**.

The system uses a webcam to detect the user's face and eyes, processes eye movements, and converts the detected gaze direction into mouse cursor movement.

This project can be useful as an **assistive technology** for people who have difficulty using a traditional mouse.

## 🎯 Objectives

* Control the mouse cursor using eye movements.
* Detect eyes using a webcam.
* Track the user's eye position in real time.
* Move the cursor according to the detected eye movement.
* Provide an alternative method of computer interaction.

## 🛠️ Technologies Used

* **Python**
* **OpenCV**
* **MediaPipe**
* **NumPy**
* **PyAutoGUI**
* **Webcam**

## ⚙️ How It Works

```text
User
  ↓
Webcam
  ↓
Face Detection
  ↓
Eye / Iris Detection
  ↓
Eye Movement Tracking
  ↓
Gaze Position Calculation
  ↓
Screen Coordinate Mapping
  ↓
Mouse Cursor Movement
```

## ✨ Features

* 👁️ Real-time eye tracking
* 🖱️ Eye-controlled mouse movement
* 📷 Webcam-based operation
* ⚡ Real-time computer vision processing
* 🎯 Cursor position mapping
* ♿ Useful for accessibility and assistive applications

## 📂 Project Structure

```text
PythonProject13/
│
├── eye_mouse.py
├── requirements.txt
├── README.md
└── .gitignore
```

## 💻 Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/Mouse-Cursor-Control-Using-Eye-Movements.git
```

### 2. Open the project

```bash
cd Mouse-Cursor-Control-Using-Eye-Movements
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the environment

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

## ▶️ Run the Project

```bash
python eye_mouse.py
```

Allow the application to access your webcam when requested.

## 🖱️ Mouse Control

The system detects the user's eye position and maps it to the computer screen.

Possible controls include:

| Eye Action | Mouse Action      |
| ---------- | ----------------- |
| Look Left  | Move cursor left  |
| Look Right | Move cursor right |
| Look Up    | Move cursor up    |
| Look Down  | Move cursor down  |
| Hold gaze  | Dwell/click       |

## 📋 Requirements

* Windows 10/11
* Python 3.x
* Working webcam
* Good lighting
* Internet connection for installing Python packages

## 🚀 Future Improvements

* Add blink-based left click.
* Add double-blink for double click.
* Add right-click using eye gestures.
* Improve gaze calibration.
* Add head movement compensation.
* Improve performance in different lighting conditions.
* Develop a graphical user interface.
* Support multiple operating systems.

## 👨‍💻 Author

**Shivam Singh**

B.Tech – Computer Science & Engineering

## 📜 License

This project is created for **educational and research purposes**.

<img width="1920" height="1200" alt="Screenshot 2025-11-13 123437" src="https://github.com/user-attachments/assets/e7e1a213-7b97-49c6-b920-667d59819520" />

