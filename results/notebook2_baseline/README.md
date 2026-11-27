# Notebook 2: first run

These four plots came from the first downloaded `figures_notebook2` archive. The executed notebook was not saved with that archive, so the run's exact environment and settings are not independently documented here. The published notebook defaults to 300 tiles per class and 20 CNN epochs on GPU.

| Model | Test accuracy |
| --- | ---: |
| Random forest, RGB | 69.1% |
| Random forest, 13 bands | 85.6% |
| Small CNN, RGB | 81.1% |
| Small CNN, 13 bands | 90.0% |

## Spectral signatures

![First-run spectral signatures](01_spectra.png)

## Vegetation and water indices

![First-run NDVI and NDWI box plots](02_indices.png)

## Random forest band importance

![First-run band importance](03_band_importance.png)

## Model comparison

![First-run RGB versus 13-band test accuracy](04_rgb_vs_13.png)
