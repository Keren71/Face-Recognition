# Face Recognition using MediaPipe and LBPH

Face recognition system using MediaPipe and OpenCV's LBPH recognizer.

## Requirements

- Python 3.11+
- Webcam access

## Installation

```bash
pip install -r requirements.txt
```

Or install manually:
```bash
pip install opencv-python opencv-contrib-python mediapipe numpy
```

## Usage

### Step 1: Capture Face Data

Capture face images for each person you want to recognize:

```bash
python capture_faces.py
```

- Enter the person's name when prompted
- The script will capture 30 face images automatically
- Look at the camera and wait for the capture to complete
- Press 'q' to quit early if needed
- Repeat this process for each person (at least 2 people recommended)

Images are saved in `dataset/[person_name]/` directory.

### Step 2: Train the Model

Train the LBPH face recognition model on the captured data:

```bash
python train_model.py
```

This will:
- Load all face images from the `dataset/` directory
- Train the LBPH recognizer
- Save the model to `models/lbph_model.yml`
- Create a label mapping in `models/label_map.json`

### Step 3: Live Face Recognition

Run real-time face recognition:

```bash
python recognize.py
```

- The webcam will open and detect faces
- Recognized faces will be labeled with their name and confidence score
- Unknown faces will be marked as "Unknown"
- Press 'q' to quit

## Troubleshooting

### Camera Not Working
- Ensure your webcam is connected and not being used by another application
- On Linux, check camera permissions
- Try changing the camera index in `cv2.VideoCapture(0)` to `cv2.VideoCapture(1)`

### Poor Recognition Accuracy
- Capture more training images (increase `num_samples`)
- Ensure good lighting conditions
- Capture images from different angles
- Make sure faces are clearly visible and not occluded

### Import Errors
- Make sure you have `opencv-contrib-python` installed (not just `opencv-python`)
- The LBPH recognizer requires the contrib package
