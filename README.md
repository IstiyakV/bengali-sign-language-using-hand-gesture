# Legacy Bengali Sign Language Detection

> A 2018 legacy computer-vision project for Bengali Sign Language detection using hand gestures, OpenCV, TensorFlow, and Keras.

![Gesture sample grid](full_img.jpg)

This repository preserves an early Bengali Sign Language hand-gesture recognition project built in 2018. It captures hand gestures from a webcam, segments the hand using an HSV histogram, trains a convolutional neural network, and runs real-time gesture recognition with Bengali text output.

The project is intentionally kept close to its original form as a legacy academic/learning experiment. Some dependencies and APIs are from the TensorFlow 1.x / early Keras era, so a modern Python environment may require compatibility fixes.

## Highlights

- Real-time webcam-based hand gesture detection.
- HSV histogram based hand segmentation with OpenCV.
- 44 gesture classes.
- 105,600 gesture images archived in `gestures.7z`, with 2,400 samples per class.
- CNN training scripts for both TensorFlow and Keras.
- Pretrained Keras model included as `cnn_model_keras2.h5`.
- Bengali font support for displaying recognized text.
- Evaluation assets including model diagram and confusion matrix.

## Project Preview

### Gesture Dataset Samples

![All gesture samples](full_img.jpg)

### Model Evaluation

![Confusion matrix](confusion_matrix.png)

## Repository Structure

```text
.
|-- gestures.7z               # Archived gesture image dataset
|-- gestures/                 # Extracted dataset folder, ignored by Git
|-- db/                       # Bengali and English gesture label databases
|-- font/                     # Fonts used for Bengali text rendering
|-- tmp/                      # Legacy TensorFlow checkpoint output
|-- cnn_keras.py              # Keras CNN training script
|-- cnn_tf.py                 # TensorFlow Estimator CNN training script
|-- recognize_gesture.py      # Real-time webcam gesture recognition
|-- create_gestures.py        # Webcam gesture image capture utility
|-- set_hand_hist.py          # Hand histogram calibration utility
|-- load_images.py            # Dataset loading and train/test split generation
|-- flip_images.py            # Dataset augmentation helper
|-- display_all_gestures.py   # Generate/preview gesture sample grid
|-- get_model_reports.py      # Classification report and confusion matrix generation
|-- cnn_model_keras2.h5       # Legacy pretrained Keras model
|-- full_img.jpg              # Gesture sample grid used in this README
|-- confusion_matrix.png      # Saved model evaluation image
`-- requirements_cpu.txt      # Original CPU dependency list
```

## Requirements

This project was developed around 2018-era Python ML tooling.

Recommended legacy environment:

- Python 3.6
- TensorFlow 1.x
- Keras 2.x
- OpenCV 3.x
- NumPy
- scikit-learn
- h5py
- Pillow
- pyttsx3

The included requirement files use legacy-compatible pins where possible:

- `requirements_cpu.txt`
- `requirements_gpu.txt`

For best results, use an old Python 3.6 virtual environment. If you want to run this on a modern Python/TensorFlow stack, expect to update the TensorFlow, Keras, and OpenCV API calls.

## Dataset

The full gesture image dataset is stored as:

```text
gestures.7z
```

Extract it before running dataset loading, training, or recognition scripts. After extraction, the project should contain:

```text
gestures/
|-- 0/
|-- 1/
|-- ...
`-- 43/
```

The extracted `gestures/` folder is ignored by Git because it contains 105,600 small image files. Keeping the archive in Git makes the repository easier to upload and clone while still preserving the original dataset.

## Setup

Clone the repository:

```bash
git clone <repository-url>
cd <repository-folder>
```

Extract the dataset archive:

```bash
7z x gestures.7z
```

If you do not have 7-Zip installed, install it first or extract `gestures.7z` with any archive tool that supports `.7z` files.

Create and activate a virtual environment:

```bash
python -m venv .venv
```

On Windows:

```bash
.venv\Scripts\activate
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

Install dependencies for CPU:

```bash
pip install -r requirements_cpu.txt
```

Or install GPU dependencies:

```bash
pip install -r requirements_gpu.txt
```

For GPU usage, install CUDA and cuDNN versions compatible with the TensorFlow version you use.

## Usage

### 1. Calibrate Hand Histogram

Run the histogram calibration script before capturing or recognizing gestures:

```bash
python set_hand_hist.py
```

Place your hand over the calibration squares shown in the webcam window.

- Press `c` to capture the hand color histogram.
- Press `s` to save the histogram to the `hist` file.
- Press `q` in OpenCV windows where supported to quit.

Lighting matters a lot for this legacy segmentation approach, so recalibrate when the environment changes.

### 2. Capture New Gesture Images

To add or replace a gesture class:

```bash
python create_gestures.py
```

The script asks for:

- Gesture id.
- Gesture label/text.

It then captures images from the webcam into the matching folder inside `gestures/`.

### 3. Prepare Training Data

Generate pickled train/test arrays from the extracted gesture folders:

```bash
python load_images.py
```

This creates local generated files such as:

- `train_images`
- `train_labels`
- `test_images`
- `test_labels`

These files are ignored by Git because they can be regenerated from `gestures/`.

### 4. Train the Model

Train using Keras:

```bash
python cnn_keras.py
```

The best Keras model is saved as:

```text
cnn_model_keras2.h5
```

The project also includes a legacy TensorFlow Estimator training path:

```bash
python cnn_tf.py
```

### 5. Run Real-Time Gesture Recognition

After calibration and with a trained model available:

```bash
python recognize_gesture.py
```

The recognition window shows:

- Live webcam input.
- Hand detection region.
- Segmented threshold image.
- Predicted Bengali label rendered using the included font.

### 6. Generate Reports

Run:

```bash
python get_model_reports.py
```

This can generate evaluation outputs such as:

- Classification report.
- Confusion matrix image.

## Legacy Notes

This project was done in 2018. It is preserved as a legacy Bengali Sign Language detection experiment, not as a production-ready accessibility system.

Important limitations:

- Recognition depends heavily on lighting, camera quality, and background.
- Hand segmentation uses color histogram thresholding rather than modern hand-landmark detection.
- The code uses old TensorFlow/Keras APIs.
- The bundled dataset was captured under specific conditions and may not generalize well.
- The project has no modern GUI or packaged application entry point.

## GitHub Upload Notes

The repository keeps the dataset as `gestures.7z` and ignores the extracted `gestures/` folder. This avoids staging 105,600 individual image files while still preserving the dataset for future users.

Recommended to keep:

- Source scripts.
- `gestures.7z` as the original dataset archive.
- `cnn_model_keras2.h5` if you want users to run recognition without retraining.
- `full_img.jpg`, `model.png`, and `confusion_matrix.png` for documentation.

Recommended to ignore:

- Python cache files.
- IDE settings.
- Extracted `gestures/` folder.
- Generated train/test pickle files.
- TensorFlow checkpoint outputs unless you specifically want to archive them.

## Acknowledgement

Created in 2018 as a Bengali Sign Language hand gesture detection project using classic computer vision and CNN-based classification.
