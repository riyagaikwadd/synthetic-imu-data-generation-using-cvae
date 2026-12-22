# Synthetic IMU Motion Data Generation Using Conditional Variational Autoencoder (CVAE)

## Project Overview

This project focuses on generating synthetic Inertial Measurement Unit (IMU) motion data using a **Conditional Variational Autoencoder (CVAE)** for robotics applications.

The project uses motion data collected from the **Xsens MTi-7 IMU sensor** and applies deep learning techniques to learn the temporal and statistical characteristics of real-world motion sequences.

A Conditional LSTM Variational Autoencoder is developed to generate synthetic IMU time-series data belonging to four motion categories:

- Forward
- Idle
- Left Turn
- Right Turn

The main objective is to explore generative AI techniques for producing synthetic motion sequences that can support robotics research and IMU-based applications.

## Problem Statement

Collecting large amounts of real-world IMU sensor data for robotics applications can be challenging and time-consuming.

This project explores the use of a Conditional Variational Autoencoder to generate additional synthetic IMU motion sequences while preserving important statistical and temporal characteristics of the original sensor data.

## Dataset Description

The dataset is collected using the **Xsens MTi-7 IMU sensor**.

The selected input features consist of 13 sensor parameters:

| Sensor Type | Features |
|---|---|
| Accelerometer | Acc_X, Acc_Y, Acc_Z |
| Gyroscope | Gyr_X, Gyr_Y, Gyr_Z |
| Orientation | Roll, Pitch, Yaw |
| Quaternion | Quat_q0, Quat_q1, Quat_q2, Quat_q3 |

**Total input features: 13**

### Motion Classes

The dataset contains four motion categories:

1. Forward
2. Idle
3. Left Turn
4. Right Turn

## Project Workflow

### 1. Data Collection and Labeling

- Processing raw IMU sensor measurements.
- Identifying different motion activities.
- Assigning motion labels to sensor data.
- Organizing the dataset into four motion categories.

### 2. Data Preprocessing

- Selecting 13 relevant IMU features.
- Encoding categorical motion labels.
- Applying StandardScaler for feature normalization.
- Preparing the dataset for sequential deep learning.

### 3. Windowing and Sequence Generation

The continuous IMU time-series data is divided into fixed-length sequences.

| Parameter | Value |
|---|---|
| Window Size | 200 samples |
| Stride | 100 samples |
| Overlap | 50% |
| Input Features | 13 |

Each sequence contains 200 time steps and 13 features.

### 4. Conditional LSTM-VAE Model Development

A Conditional LSTM Variational Autoencoder is implemented using PyTorch.

The architecture consists of:

- Motion-class embedding
- LSTM-based encoder
- Latent space representation
- Reparameterization layer
- LSTM-based decoder
- Output reconstruction layer

The model uses a 32-dimensional latent space and conditions the generation process on the selected motion category.

### 5. Model Training

The training objective combines multiple loss components:

- Weighted reconstruction loss
- KL divergence loss
- Statistical standard deviation loss
- Motion direction loss based on yaw variation

These components help the model learn sensor characteristics and motion-related behaviour.

### 6. Synthetic Data Generation

After loading the trained model, latent vectors are sampled and provided to the decoder along with the selected motion category.

Synthetic sequences are generated for:

- Forward
- Idle
- Left Turn
- Right Turn

The generated data is converted back to the original feature scale using the saved scaler.

### 7. Evaluation and Visualization

Real and synthetic IMU data are compared using:

- Statistical mean and standard deviation.
- Minimum and maximum feature values.
- Accelerometer energy distribution.
- Gyroscope energy distribution.
- Yaw-rate distribution.
- Real versus generated time-series plots.
- Motion-class distribution comparisons.
- Yaw variation across motion categories.

## Model Architecture

The project implements a **Conditional LSTM Variational Autoencoder (CVAE)**.

### Encoder

The encoder receives the input IMU sequence along with its motion-class information. An LSTM network processes the sequential data and learns a compact latent representation.

### Latent Space

The latent representation captures important motion characteristics in a 32-dimensional space.

### Reparameterization

The reparameterization technique enables latent vector sampling while maintaining differentiability during model training.

### Decoder

The decoder receives the sampled latent representation along with motion-class information and generates the reconstructed or synthetic IMU sequence.

The output layer produces 13 sensor features for each of the 200 time steps.

## Technologies and Tools Used

- Python
- PyTorch
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Joblib
- Google Colab
- Xsens MTi-7 IMU Sensor

## Repository Structure

```text
synthetic-imu-data-generation-using-cvae/
│
├── Gen_AI_course_project_Data_labeling.ipynb
│
├── Gen_AI_course_project_Windoing_and_preprocessing.ipynb
│
├── final_code_corrected.ipynb
│
└── README.md
```

## Applications

- Robotics motion simulation
- Synthetic time-series data generation
- IMU-based motion analysis
- Data augmentation research
- Motion recognition research
- Robotics and autonomous system development

## Future Scope

- Improving temporal consistency of generated IMU sequences.
- Exploring additional motion categories.
- Evaluating synthetic data using downstream motion-classification models.
- Improving the generative model architecture.
- Integrating synthetic IMU data into robotics applications.

## Author
Riya Gaikwad

B.E. Electronics and Communication Engineering

KLE Technological University, Hubballi

---
