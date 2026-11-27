# Notebook 1 baseline

These figures came from the first user-provided run of `01_EuroSAT_RGB_Classifiers.ipynb`. The second downloaded figure archive was byte-for-byte identical to the first, so it is not recorded as a separate experiment.

| Model | Test accuracy |
| --- | ---: |
| Logistic regression | 71.2% |
| Random forest | 77.9% |
| K-means, matched clusters | 32.0% |
| Small CNN | 62.1% |
| Pre-trained ResNet-18 | 96.4% |

The small CNN was trained for 15 epochs. Its validation accuracy varied substantially across epochs, peaking near 82% and ending near 66%. The test confusion matrix contains 931 correct predictions out of 1,500. Forest was often predicted as SeaLake, and Pasture as AnnualCrop.

- `02_cnn_training.png`: training and validation curves.
- `04_comparison.png`: test accuracy by model.
- `05_confusion.png`: small CNN class-by-class test results.

These are results of one run, with a random tile-level split. The exact runtime settings and any untracked edits to the Colab copy were not saved with the figure archive.
