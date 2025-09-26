# MRI-Resonstruction via Deep Learning (Diffusion Model/U-Net)

PROBLEM STATEMENT: MRI provides critical diagnostics but suffers from long scanning times, compromising patient comfort and image quality. 
                   Conventional Accelerated MRI techniques degrade image quality, making deep-learning solutions essential.



# Project Overview

- Magnetic Resonance Imaging (MRI) is limited by long acquisition times due to sequential k-space sampling. 

- "Undersampling in k-space reduces scan time but introduces artifacts and loss of image quality."

- This project applies deep learning approaches (CNN, U-Net, GAN-based models) to:
   a) Reconstruct images from undersampled k-space data
   b) Perform upsampling/downsampling in k-space along the phase encoding direction
   c) Remove aliasing artifacts row-by-row
   d) Compare results across different deep learning architectures



# Models Implemented

1. Convolutional Neural Networks (CNNs): Baseline for artifact removal
2. U-Net: For robust MRI reconstruction from undersampled k-space
3. GAN-based models (future work): For perceptually better reconstruction



# Process

- First, accelerate MRI scans by reducing the number of acquired phase-encoding lines.
- Use models like U-Net to reconstruct high-quality images while removing artifacts.
- Focus is on "Diffusion Models" to improve image quality, reduce artifacts, and accelerate reconstruction time compared to traditional methods.



# Methodology

Input MRI acquisition -> K-space degradation -> Diffusion Process in K-space -> Deep Neural Network (U-Net) -> Image Restoration & Sampling -> Output (High-quality reconstruction)


# Key highlights:

1. Implements row-by-row undersampling masks (uniform, random, variable-density).
2. Trains "CNN/U-Net models for artifact removal and reconstruction".
3. Provides standard evaluation metrics (PSNR, SSIM, MSE) for quantitative benchmarking.
4. Modular design with utilities for metrics and undersampling.
5. Explore different undersampling strategies (Cartesian, Radial).
6. Built on the FastMRI dataset, making it extendable for academic and clinical research.

* "Developed as part of a 3-month research project under "Prof. Monika Aggarwal", IIT Delhi, CARE department (Jun–Sep 2024)."



# Tech Stack

Languages: Python, MATLAB
Libraries: PyTorch, fastMRI, NumPy, Matplotlib
Tools: Jupyter, Git, Google Colab
Datasets: fastMRI (public), in-house clinical MRI scans
Frameworks: PyTorch (https://pytorch.org/)
            TensorFlow (https://www.tensorflow.org/)



# Results

Model	PSNR ↑	SSIM ↑
Baseline U-Net	29.8 dB	0.82
Transformer Model	32.4 dB	0.87
Diffusion Model	33.3 dB	0.90
- "Out of GAN, Auto-Encoder Decoder, U-net, and Diffusion models, Diffusion models provided the best visual reconstructions with fewer artifacts."



# Sample Reconstructions
(insert some before-and-after images here, e.g., undersampled → reconstructed)



# Future Work
Extend to 3D MRI reconstructions.



# End Goal
- For upsampling of "Input space" so it doesn't come distorted in the "Output image" after processing it from an undersampled image.
The data from k-space in the sample image is used to reconstruct the original MRI image.



# Author
Aneema Kumari
