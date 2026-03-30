# smart-waste-classifer
This project implements a real-time waste classification system using YOLOv8 object detection to distinguish between biodegradable and non-biodegradable waste via a live webcam feed, aiding smart urban waste management. A real-time waste classification system that uses YOLOv8 object detection to identify items in a webcam frame and instantly categorize them as 🟢 BIODEGRADABLE or 🔴 NON-BIODEGRADABLE — helping users make faster, correct disposal decisions.

What It Does : 
Feature                        Description
1. Object Detection            YOLOv8 Nano detects up to 80 COCO-class objects in a single frame
2. Waste Classification        Each detected object is mapped to Biodegradable, Non-Biodeg rdable, or Unknown
3. Visual Annotation           Color-coded bounding boxes drawn on the captured frame
4. Results Panel               Confidence scores + category summary shown alongside the image
5. Webcam + Upload             Works via live webcam capture OR by uploading a local image file

Project Structure
smart-waste-classifier/
├── Smart_Waste_Classifier.ipynb    # Main Colab notebook (all code is here)
└── README.md                       # This file

How to Run — Google Colab (Recommended)
This project is designed to run entirely inside Google Colab — no local installation needed beyond a browser.

Step 1 — Open the notebook in Colab
Go to https://colab.research.google.com
Click File → Upload notebook and select Smart_Waste_Classifier.ipynb
OR 
Click the badge below if hosted on GitHub:
https://colab.research.google.com/github/YOUR_USERNAME/smart-waste-classifier/blob/main/Smart_Waste_Classifier.ipynb

Step 2 — Run cells in order
Run each cell top to bottom using Shift + Enter or click Runtime → Run all.
CellWhat it doesCell 1Installs ultralytics (YOLOv8 library) — ~30 seconds, once per sessionCell 2Imports all required librariesCell 3Defines the biodegradable / non-biodegradable class mappingsCell 4Downloads and loads YOLOv8 Nano model (~6 MB)Cell 5Defines helper functions for drawing bounding boxes and results panelCell 6Main classifier — opens webcam, capture button, runs detection

Step 3 — Classify waste
When Cell 6 runs, a live webcam preview appears in the output.

Hold the object in front of your camera
Click the Capture & Classify button
YOLOv8 processes the frame and displays:

Annotated image with colored bounding boxes
Results panel listing each detected object, its category, and confidence score

Step 4 — Run again
Re-run Cell 6 to classify another object, or run the shortcut cell at the bottom:
pythoncapture_and_classify(confidence_threshold=0.35)   # Lower = detects more objects

How to Run — Local Machine (Command Line)
If you want to run this locally instead of Colab:

Prerequisites

Python 3.8 or higher
pip

Step 1 — Clone the repository
bashgit clone https://github.com/YOUR_USERNAME/smart-waste-classifier.git
cd smart-waste-classifier
Step 2 — Create and activate a virtual environment
bashpython -m venv venv

# macOS / Linux
source venv/bin/activate

# Windows
venv\Scripts\activate
Step 3 — Install dependencies
bashpip install ultralytics pillow numpy matplotlib
Step 4 — Run using Jupyter
bashpip install jupyter
jupyter notebook Smart_Waste_Classifier.ipynb

Note: The webcam capture cell (Cell 6) uses Colab-specific JavaScript for the in-browser camera.
For local use, skip Cell 6 and use the "Test with a Local Image" cell at the bottom of the notebook instead — it works identically with any uploaded image file.


Testing Without a Webcam
The notebook includes a dedicated cell for image-file testing:
pythonclassify_uploaded_image()
This opens a file picker. Select any .jpg or .png image from your device — the classifier will detect and annotate all recognizable objects.

Customizing the Waste Mappings
The classifier maps COCO object names to categories in Cell 3. You can add or remove items freely:
pythonBIODEGRADABLE_CLASSES = {
    'banana', 'apple', 'orange', 'broccoli', 'carrot',
    'sandwich', 'hot dog', 'pizza', 'donut', 'cake',
    'book', 'potted plant',
    # Add more here, e.g.:  'egg', 'lettuce'
}

NON_BIODEGRADABLE_CLASSES = {
    'bottle', 'cup', 'bowl', 'fork', 'knife', 'spoon',
    'cell phone', 'laptop', 'keyboard', 'mouse', 'remote',
    # Add more here, e.g.:  'can', 'plastic bag'
}
Any COCO class not in either set will show as 🟡 UNKNOWN.

Tuning Detection Sensitivity
python# Default — balanced precision
capture_and_classify(confidence_threshold=0.40)

# More sensitive — detects more objects, may include false positives
capture_and_classify(confidence_threshold=0.25)

# Strict — only very confident detections
capture_and_classify(confidence_threshold=0.60)

Dependencies
PackageVersionPurposeultralytics≥ 8.0YOLOv8 model and inferencePillow≥ 9.0Image loading, drawing, annotationnumpy≥ 1.24Array operationsmatplotlib≥ 3.7Results display in Colab
All installed automatically via Cell 1 in Colab.

Troubleshooting
ProblemFixWebcam not openingAllow camera permissions in the browser pop-upNothing detectedLower confidence_threshold to 0.25Object shows as UNKNOWNAdd its COCO class name to the mapping in Cell 3Wrong category assignedMove the class name from one set to the other in Cell 3Slow on first runNormal — YOLOv8 downloads ~6 MB model on first use, cached after

Syllabus Coverage (Computer Vision — Topic 3)
This project directly demonstrates:

Object Detection — YOLOv8's convolutional architecture learns deep feature representations (analogous to HOG/SIFT) and outputs bounding boxes with class labels
Feature Extraction — the neural network extracts hierarchical image features at multiple scales through its backbone (CSPDarknet)
Image Classification — detected regions are classified into one of 80 COCO classes, then mapped to a waste category
Scale-Space Analysis — YOLOv8's neck (FPN/PAN) detects objects at multiple scales simultaneously


Future Improvements

Train a custom YOLOv8 model on the TrashNet dataset for real-world waste accuracy
Deploy on Raspberry Pi + Pi Camera module for standalone embedded use
Connect ESP32 via UART to trigger servo motors for automatic bin lid opening (EPICS hardware integration)
Add per-session logging of classified waste items for analytics
