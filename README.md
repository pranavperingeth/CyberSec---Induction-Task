# Adversarial robustness on MNIST

How much accuracy does a digit classifier retain when each pixel can change by at most ε? This experiment compares two untargeted white-box attacks against the same CNN on the 10,000 MNIST test images.

[Open the notebook in Colab](https://colab.research.google.com/github/pranavperingeth/CyberSec---Induction-Task/blob/main/MNIST.ipynb) · [Notebook source](MNIST.ipynb) · [Results CSV](results/mnist.csv)

## Recorded results

| ε | FGSM accuracy | PGD accuracy |
|---:|---:|---:|
| 0 | 97.20% | 97.20% |
| 0.05 | 64.99% | 15.72% |
| 0.10 | 16.39% | 0.02% |
| 0.15 | 5.34% | 0.00% |
| 0.20 | 3.04% | 0.00% |
| 0.25 | 2.96% | 0.00% |
| 0.30 | 4.16% | 0.00% |

![Test accuracy under FGSM and PGD](results/accuracy.png)

PGD reduced accuracy more than FGSM at every positive budget. At ε = 0.05 the gap was 49.27 percentage points. At ε = 0.10 only two images were correctly classified under PGD. FGSM accuracy rose slightly between 0.25 and 0.30. A single step can cross multiple decision boundaries, so this observation alone does not establish increased robustness.

![Clean digit and adversarial examples at epsilon 0.30](results/examples.png)

## Method

- A two-convolution CNN learns from 45,000 training images. The remaining 15,000 training examples select the best checkpoint. The original augmentation includes random horizontal flips, which can create unnatural digits.
- The model receives standardized inputs. Both attacks modify raw pixels in [0,1] and maximize cross-entropy against the true labels. FGSM takes one signed gradient step. PGD starts randomly, recalculates gradients for 40 steps of size 2.5ε/40 and projects after every update.
- Each accuracy uses all test images, including initial mistakes. The CSV reports percentages. These attacks estimate vulnerability under specific settings and do not certify robustness.

## Run locally

Use Python 3.12 in a fresh environment with a compatible PyTorch and torchvision installation. A GPU is recommended for the full sweep. Run from the repository root.

```bash
python -m pip install -r requirements.txt
jupyter nbconvert --execute --to notebook --ExecutePreprocessor.timeout=-1 --output run.ipynb MNIST.ipynb
```

Alternatively open the Colab link and run all cells. The notebook downloads MNIST, trains, reloads the best local weights and writes a CSV and figures under results/. A rerun replaces those files in your working copy.

The committed CSV and figures come from the original Colab session. Its training log shows 18 completed epochs followed by an interruption during a planned 25-epoch run. No trained weights are included. The cleaned notebook seeds training and runs the full schedule, so fresh results can differ. It also corrects stale variables in the standalone FGSM demo, uses probabilities for confidence and initializes the standalone PGD example independently. The original comparison table came from a separate evaluation loop.

## Scope and credits

This repository covers MNIST. The CIFAR-10 architecture comparison and final project report remain pending. The notebook is adapted from my Colab work with ChatGPT assistance for implementation, review and packaging.

- [Goodfellow et al., Explaining and Harnessing Adversarial Examples](https://arxiv.org/abs/1412.6572)
- [Madry et al., Towards Deep Learning Models Resistant to Adversarial Attacks](https://arxiv.org/abs/1706.06083)
- [Adversarial ML tutorial, chapter 3](https://adversarial-ml-tutorial.org/adversarial_examples/)
