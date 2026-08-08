# Malaria Cell CNN

A compact convolutional neural network that classifies segmented blood-cell images as parasitized or uninfected. This is a learning project and not a clinical diagnostic tool.

## Dataset

The notebook uses the public malaria cell-image collection from the U.S. National Library of Medicine's Lister Hill National Center for Biomedical Communications. The collection contains 27,558 balanced images from thin blood-smear slides and is described in Rajaraman et al. (2018).

No dataset files are stored in this repository. On first run, the notebook downloads `cell_images.zip` from the [official NLM source](https://data.lhncbc.nlm.nih.gov/public/Malaria/cell_images.zip) into the ignored `data/` directory. The dataset catalog and citation are also available through [TensorFlow Datasets](https://www.tensorflow.org/datasets/catalog/malaria). Please review the source terms and cite the original paper when reusing the data.

## Approach

- Reproducible, stratified train/validation/test splits
- A bounded 5,000-image subset for practical CPU training
- Resize and rescale preprocessing with training-only augmentation
- Three convolution blocks with global average pooling and dropout
- Majority-class baseline, accuracy, ROC AUC, per-class metrics, and a confusion matrix

## Run

Create a Python environment, install the requirements, and open the notebook:

```bash
python -m pip install -r requirements.txt
jupyter lab malaria-cell-cnn.ipynb
```

The first run downloads roughly 337 MiB and prepares it under `data/`. An internet connection and enough free disk space are required.

## Results

On the saved 1,000-image test split, the CNN reached **70.70% accuracy** and **0.7920 ROC AUC**, compared with a 50% majority-class baseline. Exact values can vary slightly across TensorFlow versions and hardware even with fixed seeds.

## Limitations

The model sees already-segmented cells from one benchmark collection. It does not detect cells in full microscope slides, has not been validated across clinics or devices, and is not suitable for diagnosis.

## Reference

Rajaraman, S. et al. (2018). *Pre-trained convolutional neural networks as feature extractors toward improved malaria parasite detection in thin blood smear images*. PeerJ 6:e4568.
