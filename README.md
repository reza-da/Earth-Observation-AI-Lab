# Earth Observation AI Lab

Experiments in machine learning for satellite imagery: land-cover classification from Sentinel-2 and flood mapping from Sentinel-1 radar. This project builds on the [ESSE 4360 AI notebooks](https://github.com/VithurshanSuthakar/esse4360-ai-notebooks) and records reproducible experiments, model comparisons, and limitations.

## Projects

| Notebook | Question | Data | Methods |
| --- | --- | --- | --- |
| [EuroSAT RGB classifiers](notebooks/01_EuroSAT_RGB_Classifiers.ipynb) | How well can RGB imagery identify land cover? | EuroSAT Sentinel-2 RGB tiles | Logistic regression, random forest, k-means, small CNN, transfer learning with ResNet-18 |
| [EuroSAT multispectral bands](notebooks/02_EuroSAT_Multispectral_Bands.ipynb) | What do additional spectral bands contribute? | EuroSAT 13-band imagery | Spectral indices, band importance, random forest, CNN |
| [Sentinel-1 flood mapping](notebooks/03_Sentinel1_Flood_Mapping_SAR.ipynb) | Can radar and optical data delineate water? | Sen1Floods11 | Thresholding, random forest, U-Net |

The notebooks fetch their own public datasets. Large datasets are not stored in this repository.

## Run the notebooks

Open a notebook in Google Colab with **File → Open notebook → GitHub**, paste this repository's URL after it is published, and select the notebook. Choose **Runtime → Run all**. For the optional ResNet-18 experiment, select a GPU in **Runtime → Change runtime type** if available. Download the generated figures from the final cell.

For local use, install Python and the packages imported by the notebooks: PyTorch, torchvision, scikit-learn, SciPy, NumPy, Pillow, Matplotlib, scikit-image, rasterio, and tifffile. Open the notebooks in Jupyter. Some notebooks download large datasets; the multispectral archive is about 2 GB.

## Notebook 1 baseline

The [baseline record](results/notebook1_baseline/README.md) documents one run of the published notebook. Its test accuracies were 71.2% for logistic regression, 77.9% for random forest, 32.0% for k-means, 62.1% for the small CNN, and 96.4% for pre-trained ResNet-18. These are observations from one run, not guaranteed performance. The baseline figures are included for comparison.

## Experiment protocol

1. Record the notebook version, random seed, dataset size, model settings, runtime, and date.
2. Change one factor at a time, such as `N_PER_CLASS`, CNN learning rate, or CNN width.
3. Keep a fixed test set when comparing experiments. Select settings with validation data; use the test set for final reporting.
4. Report overall and per-class accuracy, the confusion matrix, training curves, and runtime.
5. Note that random tile splits may place similar neighboring tiles in both training and test sets. A region-held-out split is a stronger test of geographic generalization.

## Source and data credits

The notebooks originate from [VithurshanSuthakar/esse4360-ai-notebooks](https://github.com/VithurshanSuthakar/esse4360-ai-notebooks) and retain its MIT license. EuroSAT: Helber et al., *IEEE JSTARS* 12(7), 2019. Sen1Floods11: Bonafilia et al., *CVPR Workshops*, 2020. See the source repository for dataset links and licensing details.

## Status

The notebook files in this prepared project are the published source versions. The user's edited Colab notebook has not yet been supplied, so its changes and any new-run results are not represented here.
