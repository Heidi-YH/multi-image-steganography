
# Multi-Image Steganography

A multi-image steganography system that embeds a secret grayscale image into four cover images and reconstructs the original secret image through an extraction process.

## Project Overview

This project implements a multi-image steganography system with two main processes: image embedding and image extraction.

- **Image Embedding:** Embeds one secret grayscale image into four cover images, generating four stego images.
- **Image Extraction:** Uses the four stego images in the correct order to reconstruct the original secret image. The reconstructed image can then be compared with the original secret image to verify whether the recovery is lossless.

The system also evaluates the visual quality of the generated stego images using Peak Signal-to-Noise Ratio (PSNR).

## System Concept

<p align="center">
  <img src="docs/system-concept.png" width="650" alt="System Concept">
</p>

## Research & Experimental Results

- Embeds one secret grayscale image into four distinct cover images of the same dimensions.
- Generates four stego images that can be stored separately.
- Requires all four stego images in the correct order to reconstruct the original secret image losslessly.
- Achieves an average embedding capacity of 2 secret bits per pixel.
- Experimental PSNR values exceed 44.8 dB across two test cases.
- Experiments were conducted using 200 × 200 grayscale images.
### Performance Analysis

The system was evaluated in terms of embedding capacity and the visual quality of generated stego images.

- **Embedding Capacity:** Achieves an average embedding capacity of 2 secret bits per pixel.
- **Theoretical PSNR:** The theoretical PSNR is above 42.11 dB without overflow and above 36.08 dB with overflow.
- **Experimental Results:** All reported experiments achieved PSNR values higher than 44.8 dB, indicating low visual distortion.
- **Image Recovery:** All four stego images must be provided in the correct order to successfully reconstruct the original secret image.

<p align="center">
  <img src="docs/performance-analysis.png" alt="Performance Analysis" width="650">
</p>

## System Workflow

### 1. Image Embedding Workflow

The embedding process hides the secret image within four cover images and evaluates the visual quality of the resulting stego images.

<p align="center">
  <img src="docs/embedding_workflow.png" width="700" alt="Image Embedding Workflow">
</p>

### 2. Image Extraction and Comparison Workflow

The extraction process reconstructs the secret image from the four stego images. The reconstructed image is then compared with the separately uploaded original secret image.

<p align="center">
  <img src="docs/extraction_workflow.png" width="700" alt="Image Extraction and Comparison Workflow">
</p>

## System Demonstration

### System Homepage

<p align="center">
  <img src="screenshots/01-homepage.png" width="750" alt="System Homepage">
</p>

### Image Embedding

**Upload the secret image and four cover images:**

<p align="center">
  <img src="screenshots/02-hide-upload.png" width="750" alt="Image Embedding Upload">
</p>

**Embedding results and PSNR values:**

<p align="center">
  <img src="screenshots/03-hide-result.png" width="750" alt="Image Embedding Results">
</p>

### Image Extraction

**Upload the four stego images in the correct order:**

<p align="center">
  <img src="screenshots/04-extract-upload.png" width="750" alt="Image Extraction Upload">
</p>

**Reconstructed secret image:**

<p align="center">
  <img src="screenshots/05-extract-result.png" width="750" alt="Image Extraction Result">
</p>

**Comparison with the original secret image:**

<p align="center">
  <img src="screenshots/06-image-comparison.png" width="750" alt="Image Comparison">
</p>

### Experimental Results

<p align="center">
  <img src="screenshots/07-experiment-1.png" width="650" alt="Experiment 1">
</p>

<p align="center">
  <img src="screenshots/08-experiment-2.png" width="650" alt="Experiment 2">
</p>

<p align="center">
  <img src="screenshots/09-experiment-3-order-test.png" width="650" alt="Experiment 3 - Order Test">
</p>

## Technologies Used

| Technology | Purpose |
|---|---|
| **Python** | Main programming language. |
| **Flask** | Web framework for backend development. |
| **OpenCV** | Image processing and manipulation. |
| **NumPy** | Numerical computation and image array operations. |
| **HTML** | Structuring the web interface. |
| **CSS** | Styling and layout of the web interface. |
| **JavaScript** | Implementing client-side interactions. |

## My Contributions

- **Programming:** Independently developed the entire system, including the image embedding and extraction algorithms, Flask web application, and image processing implementation.
- **Research Development:** Contributed significantly to the research design, methodology, and experimental development.
- **Experimental Evaluation:** Conducted experiments and evaluated the quality of generated stego images using PSNR.
- **Manuscript Writing:** Contributed to the preparation and writing of the research manuscript.

## Academic Publication

### Conference Paper

**多圖像機密隱寫術 (Multi-Image Secret Steganography)**

- **Authors:** Hsuan-Wen Chang, Yu-Han Hong
- **Conference:** Cyberspace 2024 Joint Conference
- **Presentation Date:** November 23, 2024
- **Status:** Accepted and presented

### Presentation & Acceptance Certificate

<p align="center">
  <img src="docs/conference-certificate.png" width="420" alt="Cyberspace 2024 Certificate">
</p>