# Evaluation Metrics and Comparative Analysis

## 1. Introduction

Generative models cannot be evaluated using only conventional classification accuracy.

Unlike classification models, generative architectures aim to learn the underlying data distribution and produce new samples.

This project uses training losses, validation loss and feature-based evaluation metrics to investigate the performance of VAE and GAN architectures.

## 2. Evaluation Strategy

The project uses the following evaluation components:

| Evaluation Category | VAE | GAN |
|---|---|---|
| Training Loss | Yes | Yes |
| Validation Loss | Yes | Not reported |
| Generator Loss | Not applicable | Yes |
| Discriminator Loss | Not applicable | Yes |
| Feature MMD² | Yes | Yes |
| Feature Diversity | Yes | Yes |
| Generated Image Inspection | Yes | Yes |

## 3. VAE-Specific Metrics

### 3.1 Reconstruction Loss

Measures the difference between original images and reconstructed images.

Lower reconstruction loss indicates better reconstruction under the chosen objective.

### 3.2 KL Divergence

Measures the difference between the learned latent distribution and the standard normal prior.

It encourages a regularised latent representation.

### 3.3 Validation Loss

The VAE validation objective combines reconstruction loss and weighted KL divergence.

The selected checkpoint is based on validation loss.

Lower validation loss indicates improvement within the same VAE objective and experimental configuration.

## 4. GAN-Specific Metrics

### 4.1 Generator Loss

Measures how effectively the Generator produces samples that the Discriminator classifies as real.

### 4.2 Discriminator Loss

Measures the Discriminator's ability to distinguish real images from generated images.

The Generator and Discriminator losses are monitored during adversarial training.

GAN losses should not be interpreted independently as direct measures of generated image quality.

## 5. Shared Evaluation Metrics

Both models use the same feature-based evaluation framework.

### 5.1 Feature Maximum Mean Discrepancy (Feature MMD²)

Feature MMD² measures the difference between two distributions using their representations in a feature space.

In this project, the generated image features are compared against a held-out reference distribution using an RBF kernel.

Interpretation:

- Lower Feature MMD² indicates closer feature distributions.
- Higher Feature MMD² indicates greater distributional difference.

This metric is distinct from Inception-based FID and KID.

### 5.2 Feature Diversity

Feature Diversity measures the spread of generated samples in the evaluation feature space.

Interpretation:

- Higher diversity generally indicates greater feature-space spread.
- Lower diversity may indicate more concentrated representations.

However, higher diversity does not automatically mean better image quality.

## 6. Common Evaluation Procedure

Both models follow the same general evaluation process.

### Step 1: Generate Samples

Generate 256 unconditional images using a fixed random seed of 2026.

### Step 2: Feature Extraction

Use the frozen BloodMNIST feature encoder to extract representations from generated and held-out reference images.

### Step 3: Distribution Comparison

Calculate Feature MMD² using the evaluation framework.

### Step 4: Diversity Evaluation

Calculate Feature Diversity to investigate the spread of generated representations.

### Step 5: Visual Inspection

Inspect generated samples to identify visual characteristics and potential generation issues.

## 7. Comparative Experimental Results

### 7.1 Paired Comparison

The following results come from the paired comparison experiment documented in the project presentation.

| Metric | VAE | GAN |
|---|---:|---:|
| Feature MMD² | 0.4486 | 0.3987 |
| Feature Diversity | 0.909 | 1.070 |

### 7.2 Comparative Interpretation

**Feature MMD²**

GAN achieved a lower Feature MMD² of 0.3987 compared with VAE's 0.4486.

This indicates that GAN generated feature distributions were closer to the reference distribution in this experiment.

**Feature Diversity**

GAN achieved a Feature Diversity of 1.070 compared with VAE's 0.909.

This indicates greater spread in the GAN-generated feature representations.

### 7.3 Separate VAE Experiment

A separate VAE experiment produced the following results:

| Metric | Result |
|---|---:|
| Validation Loss | 1203.1541 |
| Feature MMD² | 0.2426 |
| Feature Diversity | 1.0265 |

These values belong to a different VAE run and are excluded from the paired comparison.

They should not be directly substituted into the paired results table.

## 8. Training Behaviour Comparison

### VAE

The VAE training process minimises reconstruction loss combined with KL divergence.

The validation objective is used to select the best checkpoint.

### GAN

The GAN training process alternates between Generator and Discriminator updates.

Both networks are optimised independently.

The Generator and Discriminator losses provide information about adversarial training behaviour.

## 9. Visual Evaluation

The generated samples are inspected to understand their visual characteristics.

### VAE Observations

The paired experiment showed comparatively blurred generated samples.

### GAN Observations

Some GAN-generated samples displayed pixel noise.

These observations highlight that numerical feature metrics should be interpreted alongside visual inspection.

## 10. Limitations of Evaluation

- Feature MMD² does not establish clinical realism.
- Feature Diversity does not guarantee meaningful diversity across all blood cell classes.
- GAN losses cannot be directly compared with VAE validation loss.
- Validation loss measures the VAE's reconstruction-plus-regularisation objective.
- Visual inspection alone cannot establish medical validity.
- Generated images require additional evaluation before any medical application.

## 11. Overall Findings

The paired experiment favoured GAN on both reported feature-based metrics.

The GAN produced feature distributions closer to the reference distribution and showed greater feature-space spread.

The VAE provides a probabilistic latent representation and reconstruction-based learning mechanism.

The results demonstrate that the two architectures have different learning mechanisms and evaluation characteristics.

Neither model can be considered clinically ready based on these experiments.

## 12. Future Evaluation Improvements

Future work could include:

- Class-wise generation coverage.
- Improved feature-based distribution evaluation.
- Convolutional architecture comparisons.
- Human expert evaluation.
- Downstream classification utility.
- More extensive experiments across random seeds.

## 13. Final Conclusion

The evaluation demonstrates the importance of using multiple complementary metrics when assessing generative deep learning models.

Feature distribution matching, diversity, training behaviour and visual inspection provide different perspectives on generative performance.

A combined evaluation approach offers a more informative comparison than relying on a single loss value.
