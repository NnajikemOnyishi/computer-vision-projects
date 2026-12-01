Computer Vision Practice & Mini-Projects
A collection of hands-on Jupyter notebooks documenting my progress learning classical Computer Vision with OpenCV and real-time neural inference with MediaPipe.

Repository Contents
projectcv1.ipynb

Core OpenCV fundamentals practiced while following a YouTube computer vision tutorial series. Covers image I/O, color space conversions (BGR, Grayscale, HSV), binary thresholding, contour detection (findContours), bounding boxes, and live webcam capture.

object_detction.ipynb

Real-time color-based object tracking built to detect and isolate a physical royal-blue item on webcam. Uses HSV range thresholding, morphological operations (MORPH_OPEN and MORPH_CLOSE) to clean background noise, and contour filtering to lock onto the target object.

face anonymizer.ipynb

A real-time webcam face anonymizer developed using a mix of my own intuition and AI assistance. Detects any face in the frame, expands the bounding region with configurable padding, and applies an OpenCV blur filter to anonymize faces live.

blaze_face_short_range.tflite

Google MediaPipe's pre-trained short-range BlazeFace model (~230 KB TensorFlow Lite binary). Used locally by face anonymizer.ipynb to detect faces within roughly 2 meters of the camera and return pixel bounding box coordinates in real time without sending video to any external server.

images/

Sample and test images used throughout development—primarily for testing thresholding, edge/contour operations, and preprocessing steps in projectcv1.ipynb.

Tech Stack
Python 3

OpenCV (opencv-python / opencv-contrib-python) — image processing, color masking, morphological filtering, blurring, and webcam I/O

MediaPipe (mediapipe.tasks) — on-device face detection via FaceDetector

NumPy & Pillow — array operations and image utilities
