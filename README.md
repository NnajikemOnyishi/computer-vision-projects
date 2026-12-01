# Computer Vision Practice & Mini-Projects

A collection of hands-on Jupyter notebooks documenting my progression from classical image processing with **OpenCV** to real-time, on-device neural inference with **MediaPipe**. Every script runs locally on CPU with live webcam support.

## Repository Overview

| File / Folder | Purpose | Key Techniques |
| --- | --- | --- |
| `projectcv1.ipynb` | OpenCV fundamentals & practice exercises | Color spaces (BGR/Gray/HSV), thresholding, contours, webcam I/O |
| `object_detction.ipynb` | Real-time color-based object tracker | HSV masking, `MORPH_OPEN`/`MORPH_CLOSE`, contour filtering |
| `face anonymizer.ipynb` | Live webcam face anonymizer | MediaPipe `FaceDetector`, padded bounding boxes, live ROI blur |
| `blaze_face_short_range.tflite` | Pre-trained face detection model (~230 KB) | Local TensorFlow Lite inference for faces within ~2 meters |
| `images/` | Sample & test image assets | Reference images used for preprocessing and contour experiments |

## Project Breakdown

### 1. OpenCV Fundamentals (`projectcv1.ipynb`)

Foundational exercises completed while following a YouTube computer vision series. Covers image and video I/O, color space conversions (BGR, Grayscale, HSV), binary thresholding, contour extraction (`cv2.findContours`), bounding box overlays, and live webcam capture.

### 2. Real-Time Blue Object Tracker (`object_detction.ipynb`)

A live webcam tracker tuned to detect and isolate a physical royal-blue object. Frames are converted to HSV to threshold the target color range, cleaned with morphological opening and closing (`MORPH_OPEN` and `MORPH_CLOSE`) to remove background noise and bridge glare gaps, and filtered by contour area to maintain a stable lock on the object.

### 3. Live Face Anonymizer (`face anonymizer.ipynb`)

Built through independent experimentation and AI-assisted iteration to anonymize any face on a live webcam feed. Uses the `mediapipe.tasks` vision API with the bundled **`blaze_face_short_range.tflite`** model to run inference completely offline—no frames leave the device. Detected bounding boxes are expanded with configurable padding, clamped to frame boundaries, and anonymized in place using an OpenCV blur filter.

## Tech Stack

* **Language & Environment:** Python 3, Jupyter Notebook
* **Computer Vision:** OpenCV (`opencv-python` / `opencv-contrib-python`), MediaPipe (`mediapipe.tasks`)
* **Supporting Libraries:** NumPy, Pillow

## Running Locally

1. **Install dependencies:**
```bash
pip install opencv-python mediapipe numpy pillow

```


2. **Launch the notebooks:**
Open any `.ipynb` file in VS Code or Jupyter Notebook. Keep `blaze_face_short_range.tflite` and `images/` in the repository root so all file paths resolve automatically.
3. **Exit webcam windows cleanly:**
When running `object_detction.ipynb` or `face anonymizer.ipynb`, press **`q`** while the OpenCV window is focused to release the camera and close the stream.
