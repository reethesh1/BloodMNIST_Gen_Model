# Generative Adversarial Network (GAN) — Architecture and Implementation

## 1. Introduction

A Generative Adversarial Network (GAN) is a generative deep learning architecture consisting of two neural networks:

1. Generator
2. Discriminator

These networks are trained in an adversarial manner.

The Generator attempts to produce realistic synthetic images, while the Discriminator attempts to distinguish real images from generated images.

In this project, a Fully Connected GAN is implemented to generate synthetic BloodMNIST images.

## 2. GAN Architecture Overview

The GAN consists of two competing networks.

```text
         Random Noise
        (Latent Vector)
               |
               v
          Generator
               |
               v
       Synthetic Images
               |
               v
          Discriminator
               ^
               |
          Real Images
               |
               v
       Real / Fake Prediction
```

The Generator and Discriminator continuously improve through adversarial training.

## 3. Generator Architecture

The Generator receives a random latent vector as input.

The latent dimension used in the implementation is 100.

Its architecture is:

```text
Random Noise (100)
        |
Linear(100, 256)
        |
LeakyReLU
        |
Linear(256, 512)
        |
BatchNorm1d
        |
LeakyReLU
        |
Linear(512, 1024)
        |
BatchNorm1d
        |
LeakyReLU
        |
Linear(1024, 2352)
        |
Tanh
        |
Reshape
        |
Generated Image
(3 × 28 × 28)
```

The Tanh activation produces output values between -1 and 1.

## 4. Discriminator Architecture

The Discriminator receives an image and predicts whether it is real or generated.

Its architecture is:

```text
Input Image
(3 × 28 × 28)
        |
Flatten
        |
Linear(2352, 512)
        |
LeakyReLU
        |
Linear(512, 256)
        |
LeakyReLU
        |
Linear(256, 1)
        |
Sigmoid
        |
Real / Fake Probability
```

The sigmoid activation produces a probability between 0 and 1.

## 5. Data Preprocessing

The GAN uses RGB images from BloodMNIST.

The original image values are between 0 and 1.

Before training the GAN, real images are transformed into the range:

[-1, 1]

This is achieved through:

Real Images = (Images × 2) - 1

This matches the output range of the Generator's Tanh activation.

## 6. Loss Functions

The GAN implementation uses Binary Cross Entropy (BCE) loss.

### 6.1 Generator Loss

The Generator attempts to generate images that the Discriminator classifies as real.

Its objective is to minimise the classification loss associated with generated images being labelled as real.

### 6.2 Discriminator Loss

The Discriminator learns to classify:

- Real images as real.
- Generated images as fake.

Its loss combines the real-image and generated-image classification losses.

The implementation calculates:

Discriminator Loss = (Real Loss + Fake Loss) / 2

### 6.3 Adversarial Training

The Generator and Discriminator have separate optimisation steps.

The Generator is updated to improve synthetic image generation.

The Discriminator is updated to improve real/fake classification.

## 7. Training Algorithm

### Generator Training

1. Generate random latent vectors.
2. Pass latent vectors through the Generator.
3. Produce synthetic images.
4. Pass generated images through the Discriminator.
5. Compare predictions against real labels.
6. Calculate Generator loss.
7. Backpropagate gradients.
8. Update Generator parameters.

### Discriminator Training

1. Load real images.
2. Generate synthetic images.
3. Pass real images through the Discriminator.
4. Pass detached synthetic images through the Discriminator.
5. Calculate real and fake losses.
6. Combine both losses.
7. Backpropagate gradients.
8. Update Discriminator parameters.

## 8. Training Configuration

| Parameter | Configuration |
|---|---|
| Architecture | Fully Connected GAN |
| Latent Dimension | 100 |
| Generator Hidden Dimensions | 256, 512, 1024 |
| Discriminator Hidden Dimensions | 512, 256 |
| Epochs | 50 |
| Batch Size | 128 |
| Optimizer | Adam |
| Generator Learning Rate | 0.0001 |
| Discriminator Learning Rate | 0.0001 |
| Adam Betas | (0.5, 0.999) |
| Loss Function | Binary Cross Entropy |
| Generator Output | Tanh |
| Discriminator Output | Sigmoid |

## 9. Training Behaviour

The experiment tracks Generator and Discriminator losses throughout training.

Reported values:

| Epoch | Generator Loss | Discriminator Loss |
|---|---:|---:|
| 1 | 0.7453 | 0.5031 |
| 5 | 1.0336 | 0.5362 |
| 10 | 1.0592 | 0.5301 |
| 15 | 1.0457 | 0.5766 |
| 20 | 1.0468 | 0.5696 |
| 25 | 1.0298 | 0.5723 |
| 30 | 1.0310 | 0.5854 |
| 35 | 1.0334 | 0.5620 |
| 40 | 0.9959 | 0.6021 |
| 45 | 0.9641 | 0.6069 |
| 50 | 0.9547 | 0.6057 |

These values describe the training behaviour and should not be interpreted as direct image-quality measurements.

## 10. Evaluation

The GAN is evaluated using:

- Generator Loss
- Discriminator Loss
- Feature MMD²
- Feature Diversity

The evaluation process generates 256 unconditional samples using a fixed seed of 2026.

### GAN Results

| Metric | Result |
|---|---:|
| Feature MMD² | 0.3987 |
| Feature Diversity | 1.070 |

Lower Feature MMD² indicates closer feature distributions.

Higher Feature Diversity generally indicates greater feature-space spread.

## 11. Observations

- The Generator learns through adversarial feedback.
- The Discriminator provides feedback about generated image realism.
- Both networks require balanced training.
- GAN training losses can fluctuate.
- Some generated images showed pixel noise in the paired experiment.

## 12. Limitations

### Mode Collapse

The Generator may produce limited varieties of images instead of learning the full data distribution.

### Training Instability

The Generator and Discriminator can become imbalanced during training.

### Weak Gradients

If the Discriminator becomes too effective, the Generator may receive weak or uninformative gradients.

### Spatial Information

Fully connected layers do not explicitly model spatial relationships between neighbouring pixels.

## 13. Conclusion

The implemented GAN demonstrates adversarial image generation through the interaction of Generator and Discriminator networks.

The paired experiment achieved better Feature MMD² and Feature Diversity than the VAE.

However, additional architectural improvements and evaluation are necessary to improve image quality and assess the coverage of generated samples.

**Implementation:** [BloodMNIST_GAN.ipynb](../notebooks/BloodMNIST_GAN.ipynb)
