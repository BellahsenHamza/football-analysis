# Football Analysis

Football analysis project using YOLO object detection and OpenCV. It tracks players and the ball in a match video, identifies team colors, estimates ball possession, measures camera movement and speed, and generates an annotated output video.

## Features

- Player and ball detection with YOLO
- Object tracking and track interpolation
- Team assignment using jersey colors
- Ball possession assignment
- Camera movement estimation
- Pitch coordinate transformation
- Player speed and distance estimation
- Annotated video export

## Project Structure

```text
main.py                         Full analysis pipeline
yolo_inference.py               Basic YOLO inference example
models/                         YOLO model weights
input_videos/                   Source videos
output_videos/                  Generated output videos
trackers/                       Object tracking
team_assigner/                  Team color assignment
player_ball_assigner/           Ball possession assignment
camera_movement_estimator/      Camera movement estimation
view_transformer/               Pitch coordinate transformation
speed_and_distance_estimator/   Player speed and distance estimation
stubs/                          Cached tracking and camera data
training/                       Training notebook and dataset
```

## Requirements

- Windows
- Python 3.10
- A virtual environment is recommended

## Installation

Clone the repository and enter the project directory:

```powershell
git clone <repository-url>
cd football_analysis
```

Create and activate a virtual environment:

```powershell
py -3.10 -m venv fb_env
.\fb_env\Scripts\Activate.ps1
```

Install the required Python packages:

```powershell
python -m pip install --upgrade pip
python -m pip install ultralytics supervision opencv-python numpy pandas scikit-learn roboflow python-dotenv
```

## Environment Configuration

The Roboflow API key is required only when running or modifying the training notebook.

Copy the example file:

```powershell
Copy-Item .env.example .env
```

Then replace the placeholder in `.env`:

```env
ROBOFLOW_API_KEY=your_roboflow_api_key
```

The `.env` file is excluded from Git. Never commit API keys or other secrets.

## Run the Analysis

Place an input video in `input_videos/` and update the video path in `main.py` if needed. The default input is `input_videos/08fd33_4.mp4`.

Run:

```powershell
python main.py
```

The generated video is saved to:

```text
output_videos/08fd33_4_output.avi
```

The pipeline uses cached data from `stubs/` by default. Set `read_from_stub=False` in `main.py` to recalculate tracking and camera movement.

## Run Basic YOLO Inference

To run the standalone prediction script:

```powershell
python yolo_inference.py
```

It uses `models/best.pt` and saves the standard Ultralytics prediction output.

## Training

The `training/football_training_yolo_v5.ipynb` notebook downloads the Roboflow dataset and trains or exports the YOLO model.

Before running it:

1. Configure `ROBOFLOW_API_KEY` in `.env`.
2. Install Jupyter:

```powershell
python -m pip install notebook ipykernel
python -m ipykernel install --user --name football-analysis --display-name "Football Analysis"
```

3. Open the notebook and select the `Football Analysis` kernel.

After training, save the resulting weights as `models/best.pt` if it is intended to replace the current model.
