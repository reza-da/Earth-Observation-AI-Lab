# Earth Observation AI Lab

Experiments in machine learning for satellite imagery: land-cover classification from Sentinel-2 and flood mapping from Sentinel-1 radar. This project builds on the [ESSE 4360 AI notebooks](https://github.com/VithurshanSuthakar/esse4360-ai-notebooks) and records reproducible experiments, model comparisons, and limitations.

## Projects

| Notebook | Question | Data | Methods | Run |
| --- | --- | --- | --- | --- |
| [EuroSAT RGB classifiers](notebooks/01_EuroSAT_RGB_Classifiers.ipynb) | How well can RGB imagery identify land cover? | EuroSAT Sentinel-2 RGB tiles | Logistic regression, random forest, k-means, small CNN, transfer learning with ResNet-18 | [Open in Colab](https://colab.research.google.com/github/reza-da/Earth-Observation-AI-Lab/blob/main/notebooks/01_EuroSAT_RGB_Classifiers.ipynb) |
| [EuroSAT multispectral bands](notebooks/02_EuroSAT_Multispectral_Bands.ipynb) | What do additional spectral bands contribute? | EuroSAT 13-band imagery | Spectral indices, band importance, random forest, CNN | [Open in Colab](https://colab.research.google.com/github/reza-da/Earth-Observation-AI-Lab/blob/main/notebooks/02_EuroSAT_Multispectral_Bands.ipynb) |
| [Sentinel-1 flood mapping](notebooks/03_Sentinel1_Flood_Mapping_SAR.ipynb) | Can radar and optical data delineate water? | Sen1Floods11 | Thresholding, random forest, U-Net | [Open in Colab](https://colab.research.google.com/github/reza-da/Earth-Observation-AI-Lab/blob/main/notebooks/03_Sentinel1_Flood_Mapping_SAR.ipynb) |

The notebooks fetch their own public datasets. Large datasets are not stored in this repository.

## Run the notebooks

Use an **Open in Colab** link above, then choose **Runtime → Run all**. For the optional ResNet-18 experiment, select a GPU in **Runtime → Change runtime type** if available. Download the generated figures from the final cell.

For local use, install Python and the packages imported by the notebooks: PyTorch, torchvision, scikit-learn, SciPy, NumPy, Pillow, Matplotlib, scikit-image, rasterio, and tifffile. Open the notebooks in Jupyter. Some notebooks download large datasets; the multispectral archive is about 2 GB.

## Notebook 1 results

The [baseline record](results/notebook1_baseline/README.md) documents the first run of the published notebook. The [second run](results/notebook1_try2/README.md) records the user's edited notebook with 2,000 images per class, a wider CNN, stronger dropout, and a lower learning rate for ResNet-18. The small CNN scored 80.6% in the second run, compared with 62.1% in the first. These are observations from different sampled test sets, so the difference cannot be attributed to a single change. Figures for both runs are included.

## Notebook 2 results

The [first run](results/notebook2_baseline/README.md) compared RGB with all 13 Sentinel-2 bands. The [second run](results/notebook2_try2/README.md) used 600 tiles per class, a wider CNN, 30 GPU epochs, and a lower CNN learning rate. Its 13-band CNN reached **93.4%** test accuracy, compared with **90.0%** in the first run. Both result pages display the spectral signatures, indices, band importance, and model comparison plots.

![Notebook 2 second-run model comparison](results/notebook2_try2/04_rgb_vs_13.png)

## Experiment protocol

1. Record the notebook version, random seed, dataset size, model settings, runtime, and date.
2. Change one factor at a time, such as `N_PER_CLASS`, CNN learning rate, or CNN width.
3. Keep a fixed test set when comparing experiments. Select settings with validation data; use the test set for final reporting.
4. Report overall and per-class accuracy, the confusion matrix, training curves, and runtime.
5. Note that random tile splits may place similar neighboring tiles in both training and test sets. A region-held-out split is a stronger test of geographic generalization.

## Source and data credits

The notebooks originate from [VithurshanSuthakar/esse4360-ai-notebooks](https://github.com/VithurshanSuthakar/esse4360-ai-notebooks) and retain its MIT license. EuroSAT: Helber et al., *IEEE JSTARS* 12(7), 2019. Sen1Floods11: Bonafilia et al., *CVPR Workshops*, 2020. See the source repository for dataset links and licensing details.

## Status

Notebooks 1 and 2 are the user's executed Colab copies. Notebook 3 remains the published source version. The exported notebooks record their second-run outputs; the figures in `results/` make each comparison easy to inspect.
