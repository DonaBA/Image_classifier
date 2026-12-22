# Flower Image Classifier

A compact image-classification project built with PyTorch. The notebook trains a convolutional neural network on the flower photos dataset and evaluates its predictions on a held-out test split.

## Project highlights

- Downloads the flower photos dataset and organizes it into five categories: daisy, dandelion, roses, sunflowers, and tulips.
- Resizes and normalizes images, then uses an 80/20 train/test split.
- Trains for 20 epochs with mini-batches of 32 and saves the learned weights to `model.pth`.
- Reports test-set accuracy and shows example predictions.

## Run it

Use Python with Jupyter, PyTorch, torchvision, Matplotlib, NumPy, Pillow, and tqdm installed:

```bash
pip install jupyter torch torchvision matplotlib numpy pillow tqdm
```

Open `Image_classifier.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab and run the cells from top to bottom. The dataset is downloaded by the notebook, so an internet connection is needed for the first run.
