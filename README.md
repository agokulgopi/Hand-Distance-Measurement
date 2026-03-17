# Hand Distance Tracker

A Python-based hand gesture recognition and distance measurement application using computer vision.

## Project Overview

This project uses OpenCV and hand detection to:
- **main.py**: Track hand distance and display real-time measurements in centimeters
- **Game.py**: Interactive hand gesture game where you click on moving targets with your hand within 20 seconds

## Features

- Real-time hand detection using webcam
- Distance measurement from hand gestures
- Interactive hand-based clicking game with scoring system
- Uses polynomial fitting for accurate distance calibration

## Requirements

- Python 3.7+
- OpenCV (`cv2`)
- cvzone
- MediaPipe 0.10.9
- NumPy

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Hand_Distance
```

2. Create a virtual environment:
```bash
python -m venv .venv
```

3. Activate the virtual environment:
   - **Windows**: `.venv\Scripts\activate`
   - **Linux/Mac**: `source .venv/bin/activate`

4. Install dependencies:
```bash
pip install opencv-python cvzone mediapipe==0.10.9 numpy
```

   Or install them individually:
   ```bash
   pip install opencv-python
   pip install cvzone
   pip install mediapipe==0.10.9
   pip install numpy
   ```

## Usage

### Distance Measurement (main.py)
Run the distance tracking application:
```bash
python main.py
```
- Opens your webcam
- Displays hand bounding box and distance measurement in cm
- Press `Q` to exit

### Hand Gesture Game (Game.py)
Run the interactive game:
```bash
python Game.py
```
- 20-second gameplay timer
- Click on moving targets using your hand gesture
- Press `R` to restart after game over
- Score increases with each successful target click

## How It Works

The application uses:
- **Hand Detection**: CVZone's HandDetector module
- **Distance Calculation**: Euclidean distance between landmarks (knuckles)
- **Calibration**: Polynomial regression for cm conversion

## Project Structure

```
Hand_Distance/
├── main.py          # Distance measurement application
├── Game.py          # Interactive hand gesture game
├── README.md        # This file
└── .gitignore       # Git ignore rules
```

## License

This project is open source and available under the MIT License.
