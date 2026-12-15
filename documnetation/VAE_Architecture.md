# Variational Autoencoder (VAE) — Architecture and Implementation

## 1. Introduction

A Variational Autoencoder (VAE) is a probabilistic generative deep learning architecture that learns a structured latent representation of input data.

Unlike a traditional Autoencoder, which learns a deterministic encoding, a VAE learns a probability distribution in the latent space.

In this project, a Fully Connected VAE is implemented to generate synthetic BloodMNIST images.

The architecture consists of an Encoder, Latent Distribution and Decoder.

## 2. VAE Architecture Overview

The implemented VAE follows this process:

```text
           Input Image
          (3 × 28 × 28)
                 |
                 v
              Encoder
                 |
                 v
          Hidden Representation
                 |
          -----------------
          |               |
          v               v
      Mean (μ)        Log Variance
          |               |
          -----------------
                 |
                 v
         Reparameterisation
                 |
                 v
           Latent Vector
              (16D)
                 |
                 v
              Decoder
                 |
                 v
          Reconstructed Image
          (3 × 28 × 28)
```

## 3. Encoder Architecture

The encoder transforms the input image into a lower-dimensional representation.

The input image contains:

28 × 28 × 3 = 2352 features.

The implemented encoder architecture is:

```text
Input Image
    |
Flatten
    |
Linear(2352, 256)
    |
ReLU
    |
Linear(256, 128)
    |
ReLU
    |
Hidden Representation
    |
----------------------
|                    |
Mean (μ)        Log Variance
|                    |
Linear(128, 16)  Linear(128, 16)
```

The encoder generates two outputs:

- Mean (μ)
- Log Variance (log σ²)

Both outputs have a dimensionality of 16.

## 4. Latent Space Representation

The latent space represents the learned probabilistic distribution of the input images.

Instead of directly generating a single encoded vector, the VAE learns the mean and log variance of a distribution.

These parameters help define the latent distribution.

The model uses a 16-dimensional latent space.

## 5. Reparameterisation Trick

Sampling directly from a probability distribution can prevent ordinary backpropagation through the sampling operation.

The reparameterisation trick solves this problem by expressing sampling as a differentiable transformation.

The equation is:

z = μ + σ × ε

Where:

- z = sampled latent vector
- μ = mean
- σ = standard deviation
- ε = random noise sampled from a standard normal distribution

This allows gradients to flow through the mean and variance parameters during training.

## 6. Decoder Architecture

The decoder transforms the sampled latent vector back into an image representation.

The implemented architecture is:

```text
Latent Vector (16)
       |
Linear(16, 128)
       |
ReLU
       |
Linear(128, 256)
       |
ReLU
       |
Linear(256, 2352)
       |
Reshape
       |
Sigmoid during generation
       |
Generated Image
(3 × 28 × 28)
```

The decoder produces 2352 output values, corresponding to the original RGB image dimensions.

The forward training path returns logits, while the generation function applies sigmoid to produce values between 0 and 1.

## 7. Loss Function

The VAE uses two main loss components:

1. Reconstruction Loss
2. KL Divergence

### 7.1 Reconstruction Loss

Reconstruction loss measures the difference between the original image and its reconstructed output.

The implementation uses Binary Cross Entropy with logits.

The reconstruction loss is summed across image features.

### 7.2 KL Divergence

KL Divergence measures how different the learned latent distribution is from a standard normal distribution.

It encourages the learned latent space to remain regularised.

The implemented equation is:

KL = -0.5 × Σ(1 + logvar - μ² - exp(logvar))

### 7.3 Combined VAE Objective

The overall objective is:

VAE Loss = Reconstruction Loss + β × KL Divergence

Where β controls the contribution of KL divergence.

The final implementation uses:

β = 0.1

## 8. Training Configuration

| Parameter | Configuration |
|---|---|
| Architecture | Fully Connected VAE |
| Input Dimensions | 2352 |
| Latent Dimension | 16 |
| Hidden Dimensions | 256, 128 |
| Epochs | 50 |
| Batch Size | 128 |
| Optimizer | Adam |
| Initial Learning Rate | 0.003 |
| Minimum Learning Rate | 0.0001 |
| Scheduler | CosineAnnealingLR |
| KL Weight (β) | 0.1 |
| Reconstruction Loss | Binary Cross Entropy with logits |

## 9. Hyperparameter Optimisation

The notebook explores different learning rates and KL weights.

Learning rate candidates:

- 0.0005
- 0.001
- 0.003

KL weight candidates:

- 0.1
- 0.5
- 1.0

The selected configuration was:

- Learning Rate: 0.003
- β: 0.1

The notebook reports a validation loss of 1217.449 for this optimisation experiment.

The final training workflow additionally uses cosine annealing to reduce the learning rate during training.

## 10. Evaluation

The VAE is evaluated using:

- Validation Loss
- Feature MMD²
- Feature Diversity

The generation evaluation uses 256 unconditional samples.

A fixed sampling seed of 2026 is used.

### Separate VAE Experiment Results

| Metric | Result |
|---|---:|
| Validation Loss | 1203.1541 |
| Feature MMD² | 0.2426 |
| Feature Diversity | 1.0265 |

Feature MMD² is lower-is-better, while higher feature diversity generally indicates greater spread in feature space.

## 11. Observations

- The encoder learns a probabilistic latent representation.
- KL divergence regularises the latent distribution.
- The reparameterisation trick enables gradient-based optimisation.
- The decoder generates images from sampled latent vectors.
- The generated samples in the paired comparison appeared relatively blurred.

## 12. Limitations

- Fully connected layers do not explicitly capture spatial relationships.
- Reconstruction objectives can encourage smoother outputs.
- The quality of generated images depends on latent representation learning.
- Latent regularisation involves a trade-off with reconstruction quality.

## 13. Conclusion

The implemented VAE demonstrates probabilistic latent representation learning and unconditional image generation.

The experiment highlights the importance of reconstruction quality, latent regularisation and hyperparameter selection in generative modelling.

Future improvements could investigate convolutional architectures and different KL regularisation strategies.

**Implementation:** [BloodMNIST_VAE.ipynb](../notebooks/BloodMNIST_VAE.ipynb)
