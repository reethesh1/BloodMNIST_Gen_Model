# -BloodMNIST_Gen_Model
Comparative Study of VAE and GAN for Synthetic Blood Cell Image Generation
Comparative Analysis of Fully Connected VAE and GAN for Medical Image Generation using BloodMNIST

An experimental comparison of two generative deep learning architectures for synthetic medical image generation.

1. Introduction

Medical imaging datasets are essential for developing and evaluating deep learning models. However, collecting and sharing medical images can be challenging due to data availability, privacy concerns and annotation requirements.

Generative Deep Learning provides an approach to producing synthetic images that can be used to investigate data generation techniques.

This project implements and compares two generative architectures:

Variational Autoencoder (VAE)

Generative Adversarial Network (GAN)

Both models are trained using the BloodMNIST dataset to investigate their ability to generate synthetic blood cell images.

The primary objective is to experimentally compare their architectures, training behaviour, generation quality and feature diversity.

Note: Synthetic image generation does not automatically establish clinical validity or suitability for medical applications.

2. Project Objectives

Implement a Fully Connected Variational Autoencoder.

Implement a Fully Connected Generative Adversarial Network.

Generate synthetic BloodMNIST images.

Understand the differences between reconstruction-based and adversarial generation.

Evaluate both models using common feature-based metrics.

Investigate training behaviour and generation quality.

Identify the limitations of both architectures.

3. Dataset Description

Dataset: BloodMNIST
Source: MedMNIST v2
Image Resolution: 28 × 28 pixels
Channels: RGB (3 channels)
Classes: 8 blood cell categories.

Dataset Distribution

Dataset Split

Number of Images

Training

11,959

Validation

1,712

Test

3,421

Both models use unconditional generation. The models are not provided with class labels during generation.

4. Model Architectures

4.1 Variational Autoencoder (VAE)

The VAE learns a probabilistic latent representation of the input images.

Its architecture consists of:

Encoder

Latent Mean (μ)

Latent Log Variance (log σ²)

Reparameterisation

Decoder

The model uses reconstruction loss and KL divergence to optimise its learning process.

Architecture:

Input Image → Encoder → Latent Distribution → Sampling → Decoder → Reconstructed Image

Detailed documentation

Implementation Notebook

4.2 Generative Adversarial Network (GAN)

The GAN learns through adversarial competition between two neural networks.

Generator: Produces synthetic blood cell images from random latent vectors.

Discriminator: Attempts to distinguish real images from generated images.

The two networks are trained using Binary Cross Entropy loss.

Architecture:

Random Noise → Generator → Synthetic Images → Discriminator → Real/Fake Prediction

Detailed documentation

Implementation Notebook

5. Experimental Configuration

Parameter

VAE

GAN

Architecture

Fully Connected

Fully Connected

Input Resolution

28 × 28 × 3

28 × 28 × 3

Latent Dimension

16

100

Epochs

50

50

Batch Size

128

128

Optimizer

Adam

Adam

Learning Rate

Cosine schedule: 0.003 to 0.0001

0.0001 for both networks

Loss Function

Reconstruction + KL Divergence

Binary Cross Entropy

Output Activation

Sigmoid during generation

Tanh

6. Evaluation Metrics

The models are evaluated using:

Validation Loss

Generator Loss

Discriminator Loss

Feature MMD²

Feature Diversity

Feature MMD² evaluates the difference between generated and reference feature distributions.

Lower Feature MMD² indicates closer feature distributions.

Higher Feature Diversity generally indicates greater spread in feature space.

These metrics do not independently establish clinical realism.

Detailed evaluation methodology

7. Experimental Results

7.1 Paired Comparative Experiment

The following results are taken from the paired comparison experiment presented in the project presentation.

Evaluation Metric

VAE

GAN

Feature MMD²

0.4486

0.3987

Feature Diversity

0.909

1.070

7.2 Separate VAE Experiment

A separate VAE experiment was conducted using an optimised learning-rate schedule and KL weight.

Metric

Result

Validation Loss

1203.1541

Feature MMD²

0.2426

Feature Diversity

1.0265

These results belong to a separate VAE run and are not directly combined with the paired comparison.

8. Comparative Observations

VAE

Learns a regularised latent representation.

Supports reconstruction and unconditional generation.

Uses reconstruction loss and KL divergence.

Generated samples showed comparatively blurred appearances in the paired experiment.

GAN

Learns through adversarial competition.

Uses separate Generator and Discriminator networks.

Requires balancing both networks during training.

Achieved better Feature MMD² and Feature Diversity in the paired experiment.

Some generated samples showed pixel noise.

Overall Observation

The paired experiment favoured GAN on both reported feature-based metrics.

However, neither metric establishes clinical realism, and additional experiments are required to evaluate image quality and class coverage.

9. Limitations

Fully connected architectures do not explicitly preserve spatial relationships.

GAN training can experience instability and mode collapse.

VAE generation may produce blurred samples.

Feature-based metrics cannot fully capture visual or clinical realism.

The experiments are limited to 28 × 28 BloodMNIST images.

10. Future Improvements

Potential improvements include:

Implementing Convolutional VAE.

Exploring Deep Convolutional GAN (DCGAN).

Investigating β-VAE.

Exploring WGAN-GP.

Improving image quality and feature diversity.

Evaluating class coverage and downstream utility.

11. Repository Structure

BloodMNIST_Gen_Model/
│
├── README.md
├── LICENSE
├── requirements.txt
│
├── notebooks/
│   ├── BloodMNIST_VAE.ipynb
│   └── BloodMNIST_GAN.ipynb
│
├── documentation/
│   ├── VAE_Architecture.md
│   ├── GAN_Architecture.md
│   └── Evaluation_Metrics.md
│
└── results/
    ├── VAE/
    ├── GAN/
    └── Comparison/

12. Installation and Usage

Clone the repository:

git clone https://github.com/reethesh1/BloodMNIST_Gen_Model.git

Navigate into the project:

cd BloodMNIST_Gen_Model

Install the dependencies:

pip install -r requirements.txt

Open the notebooks using Google Colab or Jupyter Notebook.

The notebooks download the BloodMNIST dataset through the MedMNIST library.

13. Conclusion

This project explores two fundamental generative deep learning approaches through an experimental comparison using BloodMNIST.

The VAE demonstrates probabilistic latent representation learning, while the GAN demonstrates adversarial image generation.

The comparative experiment highlights differences in their training mechanisms, generated outputs and feature-based evaluation results.

The project provides a foundation for exploring more advanced generative architectures for medical image generation.

Project Category: Generative Deep Learning | Medical Image Generation | Deep Learning

Technologies: Python, PyTorch, NumPy, Matplotlib, MedMNIST
