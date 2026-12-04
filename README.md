# Multitemporal Multi-Sensor Deep Learning for Alluvial Gold Mining Mapping in Madre de Dios (2018–2023)

Official code repository for the manuscript evaluating a four-architecture deep semantic segmentation ensemble (DeepLabv3+ ResNet-50, U-Net++ ResNet-34, MAnet EfficientNet-B3, and FPN MiT-B2) trained on a 15-channel multi-sensor stack (Sentinel-2, Sentinel-1 SAR, 2018–2023 spectral differences, and SRTM terrain slope) across three spatially independent sub-basins in Madre de Dios, Peru.

## Repository Contents

1. **`01_GEE_Extraccion_Subcuencas_IJRS.ipynb`**  
   Google Earth Engine extraction pipeline for generating the 15-channel dry-season predictor tensors and the refined satellite-derived reference mask at 10 m resolution across Zone A (La Pampa, training), Zone B (Huepetuhe, validation), and Zone C (Inambari, independent test).

2. **`02_Entrenamiento_Ablacion_IJRS.ipynb`**  
   PyTorch training, validation calibration, individual and ensemble wall-to-wall inference (TTA-8), Random Forest baseline comparison, paired Wilcoxon signed-rank tests, Precision–Recall threshold sweep (0.10–0.90), inference-time zero-mean channel ablation, and figure export (300 DPI).

## Requirements

- Google Earth Engine account (for notebook `01`)
- Python 3.10+, PyTorch, `segmentation-models-pytorch`, `timm`, `rasterio`, `albumentations`, `scikit-learn`, `scipy`, `matplotlib` (tested on Google Colab with NVIDIA Tesla T4 16 GB GPU)

## Authors

- Gabriel Eduardo Jara Mamani (Faculty of Electrical and Electronic Engineering, National University of Engineering, Lima, Peru)
- Ángel Miguel Sevillano Céspedes (Faculty of Electrical and Electronic Engineering, National University of Engineering, Lima, Peru)
