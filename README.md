
👁️ Eye-Control Mouse

Control your computer mouse using just your eyes and blinks — powered by Computer Vision 🤖

🚀 Overview

This project uses your webcam to track eye movement and control the mouse cursor in real-time. By detecting eye landmarks, the system translates your gaze into cursor movement and blinks into clicks.

Built using:

OpenCV
MediaPipe
PyAutoGUI
✨ Features
👀 Real-time eye tracking for cursor movement
👁️ Blink detection for mouse clicks
🎯 Smooth cursor control with motion scaling
📹 Live camera feed with eye landmark visualization
⚡ Lightweight and fast
🛠️ Tech Stack
Python 3.x
OpenCV
MediaPipe
PyAutoGUI
📦 Installation
Clone the repository:
git clone https://github.com/your-username/eye-control-mouse.git
cd eye-control-mouse
Install dependencies:
pip install -r requirements.txt

(Your dependencies are defined here 👉 )

▶️ Usage

Run the main script:

python main.py

(Main logic is implemented here 👉 )

🎮 How It Works
Webcam captures your face
MediaPipe detects facial landmarks
Eye movement controls cursor position
Blink detection triggers mouse click
⚙️ Controls
Action	Behavior
Move eyes	Move cursor
Blink	Left click
🔧 Customization

You can tweak behavior inside the code:

Adjust cursor smoothing:
screen_x += (new_screen_x - screen_x) * 1.5
Change click sensitivity:
if (left[0].y - left[1].y) < 0.004:
Modify screen boundaries for better control
⚠️ Known Issues
Performance depends on lighting conditions
Blink sensitivity may vary per user
Requires a stable webcam
🤝 Contributing

Contributions are welcome!

Fork the repo
Create a feature branch
Commit your changes
Open a Pull Request
📜 License

This project is licensed under the MIT License.

🙌 Acknowledgements
MediaPipe for face tracking
OpenCV for computer vision
PyAutoGUI for mouse automation
💡 Future Improvements
Right-click support
Gesture-based controls
Calibration system
GUI interface
