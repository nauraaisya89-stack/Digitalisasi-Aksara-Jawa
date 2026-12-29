# Javanese Script Digitization from Real-World Images into Unicode and Latin Text

## 1. Project Overview

This project aims to develop a Javanese script digitization system that converts real-world images containing Javanese characters into digital Unicode representations and Latin text. The system combines deep learning-based object detection and sequence recognition methods to detect and recognize Javanese script characters from images.

The proposed system integrates **YOLOv5s** as the character detection model and **Convolutional Recurrent Neural Network (CRNN)** with **Connectionist Temporal Classification (CTC)** as the character recognition model.

After the detection and recognition stages, the predicted characters are represented using Unicode encoding for Javanese script. The Unicode output is then processed through a rule-based transliteration method to produce Latin text.

Furthermore, this project compares two CRNN configurations: CRNN with Bilateral Filter preprocessing and CRNN Baseline without Bilateral Filter preprocessing.

## 2. Research Objectives

The main objectives of this research are:

- To detect Javanese script characters in real-world images using the YOLOv5s object detection model.
- To recognize detected Javanese script characters using a CRNN-CTC model.
- To convert the recognition results into Unicode representations of Javanese script.
- To perform rule-based transliteration from Javanese Unicode characters into Latin text.
- To compare the prediction output generation of CRNN with Bilateral Filter and CRNN Baseline.
- To develop an integrated pipeline for processing Javanese script images into machine-readable text.

## 3. Methodology

The proposed system consists of several processing stages, as described below.

### 3.1 Image Input

The process begins by providing an input image containing Javanese script. The input may consist of real-world photographs containing handwritten, printed, or displayed Javanese characters.

### 3.2 Character Detection Using YOLOv5s

YOLOv5s is employed to detect and localize Javanese script characters in the input image.

The detection model produces bounding boxes that indicate the locations of detected characters, along with their predicted class labels and confidence scores.

These detection results are subsequently used to identify the image regions that will be processed by the recognition model.

### 3.3 Image Preprocessing

Before character recognition, the detected image regions undergo preprocessing to prepare them for the CRNN model.

Two preprocessing configurations are considered:

- **Bilateral Filter:** Applies bilateral filtering to reduce image noise while preserving important edge information.
- **Baseline:** Uses the corresponding preprocessing pipeline without Bilateral Filter.

The purpose of this comparison is to examine differences in the ability of both configurations to generate recognition outputs on the tested images.

### 3.4 Character Recognition Using CRNN-CTC

The preprocessed image regions are passed to the CRNN-CTC recognition model.

The CRNN architecture combines two main components:

- **Convolutional Neural Network (CNN):** Extracts visual features from the input image.
- **Bidirectional Long Short-Term Memory (BiLSTM):** Processes sequential visual features in both forward and backward directions to capture contextual information.

The Connectionist Temporal Classification (CTC) approach is used to train and decode character sequences without requiring character-level alignment between the input image and its transcription.

Two recognition configurations are evaluated:

1. CRNN with Bilateral Filter.
2. CRNN Baseline.

### 3.5 Unicode Conversion and Latin Transliteration

The recognition model produces character predictions that are mapped into Unicode representations of Javanese script.

The resulting Unicode sequences are then processed using a rule-based transliteration function to convert Javanese characters into Latin text.

This stage produces two forms of output:

- Javanese script in Unicode representation.
- Latin transliteration of the recognized Javanese text.

## 4. System Architecture

The overall system follows the processing pipeline below:

**Input Image → YOLOv5s Character Detection → Character/Line Cropping → Image Preprocessing → CRNN-CTC Recognition → Javanese Unicode Conversion → Latin Transliteration**

Each component has a specific role in the digitization process. YOLOv5s identifies character locations, CRNN-CTC recognizes character sequences, and the final conversion stage generates Unicode and Latin text representations.

## 5. Datasets

This research uses datasets from several sources to support model development and system testing.

### 5.1 YOLOv5 Dataset

The YOLOv5 detection model uses the **Aksara Jawa Augmentation** dataset obtained from Roboflow Universe.

The dataset contains annotated Javanese script character images used to train and evaluate the object detection model.

Dataset source:

[Roboflow Universe – Aksara Jawa Augmentation](https://universe.roboflow.com/stikom-cki-nxvnf/aksara-jawa-augmentation)

### 5.2 CRNN Dataset

The CRNN recognition model uses the **NusaAksara** dataset available on Hugging Face.

The dataset is filtered to select samples labeled with the `jawa` script category. These samples are used to support the training and evaluation of the Javanese script recognition model.

Dataset source:

[Hugging Face – NusaAksara](https://huggingface.co/datasets/NusaAksara/NusaAksara)

### 5.3 Real-World Testing Images

Real-world Javanese script images are used to examine the system's performance when processing images outside the synthetic training data.

These images are processed through the integrated detection and recognition pipeline to observe the resulting character predictions, Unicode representations, and Latin transliterations.

## 6. Results and Evaluation

This section presents the detection evaluation results and the comparison between the two CRNN recognition configurations.

### 6.1 YOLOv5s Evaluation

The YOLOv5s model is evaluated using validation data. The evaluation considers four standard object detection metrics: Precision, Recall, mean Average Precision at an IoU threshold of 0.5 (mAP@0.5), and mean Average Precision across IoU thresholds from 0.5 to 0.95 (mAP@0.5:0.95).

The evaluation results are presented below.

| Evaluation Metric | Result |
|:------------------|-------:|
| Precision | 0.908 |
| Recall | 0.950 |
| mAP@0.5 | 0.959 |
| mAP@0.5:0.95 | 0.734 |

The results indicate that the YOLOv5s model achieves a precision of 0.908 and a recall of 0.950. The mAP@0.5 value reaches 0.959, while the mAP@0.5:0.95 value is 0.734.

These metrics describe the detection performance of the model on the validation dataset.

### 6.2 CRNN Model Comparison

The comparison between the two CRNN configurations is conducted using 37 data samples obtained from the integrated system at the character recognition stage.

The evaluation focuses on the number of predictions that successfully produce non-empty outputs and the number of predictions that produce empty outputs.

The comparison results are shown below.

| Model | Total Samples | Non-Empty Predictions | Empty Predictions | Non-Empty Output Rate |
|:--|--:|--:|--:|--:|
| CRNN with Bilateral Filter | 37 | 36 | 1 | 97.30% |
| CRNN Baseline | 37 | 25 | 12 | 67.57% |

The non-empty output rate is calculated by dividing the number of samples that produce non-empty predictions by the total number of tested samples, then multiplying the result by 100%.

Based on the evaluation, CRNN with Bilateral Filter produces non-empty predictions for 36 out of 37 samples, corresponding to 97.30%. Meanwhile, CRNN Baseline produces non-empty predictions for 25 out of 37 samples, corresponding to 67.57%.

The difference between the two output rates is 29.73 percentage points.

These results indicate that the CRNN configuration with Bilateral Filter achieves a higher rate of generating non-empty prediction outputs on the tested samples compared with the baseline configuration.

However, these findings do not establish that the Bilateral Filter model has higher character recognition accuracy. The evaluation is based on the availability of prediction outputs and does not include a comparison against ground-truth transcriptions. Therefore, the reported percentages should be interpreted as non-empty output rates rather than recognition accuracy.

## 7. Research Outputs

The outputs generated during the development and testing of the Javanese script digitization system are stored in Google Drive.

External storage is used because some experimental files, particularly model weights and image processing outputs, have relatively large file sizes.

The available research outputs include:

- Character detection results generated by YOLOv5s.
- Cropped character and line images obtained from the detection process.
- Recognition results generated by CRNN with Bilateral Filter.
- Recognition results generated by CRNN Baseline.
- Javanese Unicode conversion results.
- Latin transliteration results.
- A comparison table of the two CRNN configurations.
- A visualization of the CRNN prediction output comparison.

**Google Drive – Research Outputs:**

[Access Research Outputs](https://drive.google.com/drive/folders/17jfBk_ta-nTrEIgIpjscs2KPmVt7nQO9?usp=sharing)

## 8. Technologies and Tools

The project is developed using the following programming languages, frameworks, and libraries:

| Technology | Purpose |
|:--|:--|
| Python | Main programming language |
| PyTorch | Deep learning model development and training |
| YOLOv5 | Object detection of Javanese script characters |
| CRNN | Sequential character recognition |
| CTC | Sequence alignment-free recognition training and decoding |
| OpenCV | Image processing and preprocessing |
| NumPy | Numerical computation and array operations |
| Pandas | Data processing and result management |
| Matplotlib | Data visualization and evaluation charts |
| Google Colab | Cloud-based development and experimentation |
| Roboflow | YOLO dataset access and preparation |
| Hugging Face | CRNN dataset access |

## 9. Repository Structure and Notes

This repository contains the notebooks, supporting files, and documentation used in the development of the Javanese script digitization system.

The repository is organized to separate the detection, recognition, integration, and evaluation stages.

Some datasets, trained model checkpoints, and experimental output files may not be included directly in this repository due to their large file sizes. These files can be accessed through the external Google Drive link provided in the Research Outputs section.

The reported evaluation results should be interpreted according to their respective evaluation methods. In particular, the non-empty output rates reported for the CRNN comparison do not represent character recognition accuracy because ground-truth transcriptions were not used in that comparison.

## 10. Project Contributors

**Javanese Script Digitization Research Project**

Developed as an academic research project focusing on the application of deep learning methods for Javanese script detection, recognition, Unicode conversion, and Latin transliteration.
