# Notebook 1: second run

This run is preserved in [`01_EuroSAT_RGB_Classifiers.ipynb`](../../notebooks/01_EuroSAT_RGB_Classifiers.ipynb), including its executed outputs. The notebook was run on CUDA with 2,000 images per class: 14,000 training, 3,000 validation, and 3,000 test images.

## Changes from the published notebook

| Setting | Published version | This run |
| --- | ---: | ---: |
| Images per class, `N_PER_CLASS` | 1,000 | 2,000 |
| Small CNN width | 16 | 32 |
| Small CNN dropout | 0.3 | 0.5 |
| Small CNN epochs on GPU | 15 | 15 |
| Small CNN learning rate | 0.001 | 0.001 |
| ResNet-18 learning rate | 0.0003 | 0.00003 |

The setup cell says `CNN_EPOCHS = 25 if device.type == 'cpu' else 15`; because this run used CUDA, it trained for 15 epochs. The notebook's downloaded ZIP was renamed to `figures_notebook2.zip`.

## Test accuracy

| Model | First run | Second run |
| --- | ---: | ---: |
| Logistic regression | 71.2% | 72.6% |
| Random forest | 77.9% | 78.1% |
| K-means, matched clusters | 32.0% | 31.8% |
| Small CNN | 62.1% | 80.6% |
| Pre-trained ResNet-18 | 96.4% | 97.7% |

The small CNN's validation accuracy finished at 80.0% after 15 epochs; its test accuracy was 80.6%. Validation performance still fluctuated substantially, including a drop to 47.9% at epoch 13. This run changed multiple factors and sampled a larger test set, so the table shows an observed comparison, not proof that any one change caused the improvement.

- `02_cnn_training.png`: training and validation curves.
- `04_comparison.png`: test accuracy by model.
- `05_confusion.png`: small CNN class-by-class test results.

For a controlled follow-up, hold the test images fixed and change one training setting at a time.
