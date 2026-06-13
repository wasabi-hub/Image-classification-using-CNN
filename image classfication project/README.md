# Fashion MNIST CNN Image Classification

This notebook demonstrates a simple convolutional neural network workflow using TensorFlow and the Fashion MNIST dataset.

## Contents

- `Image Classification using CNN.ipynb` - Jupyter notebook that:
  - loads the Fashion MNIST dataset
  - inspects and visualizes training images
  - normalizes image pixel values
  - builds a simple neural network using `tf.keras.Sequential`
  - compiles and trains the model
  - evaluates performance on the test set
  - predicts and visualizes a sample test image

## Requirements

- Python 3.8+ (or compatible environment)
- TensorFlow
- NumPy
- Matplotlib

## Installation

Install the required packages using pip:

```bash
pip install tensorflow numpy matplotlib
```

## Running the notebook

Open `Image Classification using CNN.ipynb` in Jupyter Notebook, JupyterLab, or VS Code and run the cells in order.

## Notes

- The notebook uses `tf.keras.datasets.fashion_mnist` for a built-in dataset.
- This is a simple educational example; the model can be improved with additional convolutional layers, dropout, and data augmentation.
- If you plan to publish this to Git, move the notebook and README into a proper project repository rather than a temporary folder.
