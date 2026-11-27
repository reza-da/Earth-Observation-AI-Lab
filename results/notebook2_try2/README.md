# Notebook 2: second run

This run is preserved in the executed [`02_EuroSAT_Multispectral_Bands.ipynb`](../../notebooks/02_EuroSAT_Multispectral_Bands.ipynb). It used CUDA and loaded 6,000 tiles: 600 from each of 10 classes. The notebook split them into training, validation, and test sets with the same 70/15/15 proportions as the published version.

## Changes from the published notebook

| Setting | Published version | This run |
| --- | ---: | ---: |
| Tiles per class, `N_PER_CLASS` | 300 | 600 |
| CNN epochs on GPU | 20 | 30 |
| CNN width | 16 | 32 |
| CNN learning rate | 0.001 | 0.0003 |
| CNN dropout | 0.3 | 0.3 |

Both the RGB CNN and 13-band CNN used the same changed model settings. The random forest implementation was unchanged.

## Test accuracy

| Model | First run | Second run | Difference |
| --- | ---: | ---: | ---: |
| Random forest, RGB | 69.1% | 70.1% | +1.0 points |
| Random forest, 13 bands | 85.6% | 85.7% | +0.1 points |
| Small CNN, RGB | 81.1% | 86.3% | +5.2 points |
| Small CNN, 13 bands | 90.0% | 93.4% | +3.4 points |

The final validation accuracy was 87.1% for the RGB CNN and 95.0% for the 13-band CNN. The new run changes several settings and samples a larger test set. These observed accuracy differences cannot be attributed to one change alone. A controlled follow-up would hold the test tiles fixed and vary one setting per run.

## Spectral signatures

![Second-run spectral signatures](01_spectra.png)

## Vegetation and water indices

![Second-run NDVI and NDWI box plots](02_indices.png)

## Random forest band importance

![Second-run band importance](03_band_importance.png)

## Model comparison

![Second-run RGB versus 13-band test accuracy](04_rgb_vs_13.png)
