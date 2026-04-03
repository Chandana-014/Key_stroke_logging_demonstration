⌨️ Keyboard Activity Monitoring System
📌 Overview

The Keyboard Activity Monitoring System is a Python-based application that records keyboard inputs in real time with user awareness. It captures key events such as Pressed, Held, and Released, and stores them in a structured JSON file for analysis.

This project is designed for educational and demonstration purposes, helping users understand event handling, file operations, and real-time input tracking in Python.

🎯 Objectives
To monitor keyboard activity in real time
To record key events in a structured format
To demonstrate Python event handling using external libraries
To store and analyze typing behavior data
🚀 Features
✅ Real-time key detection
✅ Logs Pressed, Held, and Released events
✅ Stores output in logs.json
✅ Supports special keys (Shift, Space, Enter, etc.)
✅ Simple and lightweight
✅ User-controlled stop (ESC key)
🛠️ Technologies Used
Python – Core programming language
pynput – For keyboard event listening
JSON – For storing logs
📂 Project Structure
Keyboard-Monitor/
│
├── keylo.py        # Main Python script
├── logs.json       # Output file (generated automatically)
└── README.md       # Project documentation
⚙️ Installation & Setup
Step 1: Install Python

Make sure Python is installed on your system.

Step 2: Install Required Library

Open Command Prompt and run:

pip install pynput
▶️ How to Run
Open terminal / command prompt
Navigate to project folder
Run the program:
python keylo.py
Start typing on your keyboard
Press ESC to stop the program
📊 Output Format

The program generates a file named logs.json with output like:

[
  {"Pressed": "h"},
  {"Held": "h"},
  {"Released": "h"},
  {"Pressed": "e"},
  {"Released": "e"},
  {"Pressed": "Key.space"},
  {"Released": "Key.space"}
]
🧪 Example Usage
Typing normal text → logs each character
Holding a key → logs "Held" event
Using special keys → logs key names like Key.space, Key.enter
⚠️ Important Notes
Do not open logs.json while the program is running
Always press ESC to safely stop the program
Ensure proper permissions for file writing
🔒 Ethical Use

This project is intended only for educational purposes.
Users should always run this program with full awareness and consent.
