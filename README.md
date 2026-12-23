# CosmiCode Deep Learning Internship (2025)

Weekly tasks from my Deep Learning internship at CosmiCode in 2025. The notebooks cover the basics of building and training neural networks in TensorFlow/Keras: feed-forward networks on MNIST, deeper networks on CIFAR-10 with different optimizers, regularization and learning rate schedules, and convolutional networks with pooling comparisons, filter and feature map visualization, data augmentation and Keras Tuner hyperparameter search. Each task has short notes explaining the concept and the results.

## What is inside

All notebooks are in `Code Files/`. The task sheet for each week is embedded at the top of its notebook (images in `Code Files/Images/`).

| Notebook | Tasks |
| --- | --- |
| `Week  (1).ipynb` | Install and verify TensorFlow/Keras and PyTorch, a feed-forward network on random data, MNIST digit classification, accuracy and loss plots, comparing activation functions. |
| `Week  (2).ipynb` | A deep network with 3 hidden layers on CIFAR-10, comparing Adam, SGD and RMSprop, a confusion matrix helper, dropout and L2 regularization, a custom learning rate scheduler, and notes on why a dense network struggles on CIFAR-10. |
| `Week  (3).ipynb` and `Week_(3)-Complete.ipynb` | A CNN on CIFAR-10, max pooling vs average pooling, visualizing filters and feature maps, data augmentation and retraining, Keras Tuner (Hyperband) tuning. The complete version is the final submission. |
| `Week  (4).ipynb` to `Week  (8).ipynb` | Task sheets only; these weeks were not completed in this repo. |

## Key results (from the saved notebook outputs)

- **MNIST (Week 1):** the dense network reached about 98% validation accuracy within 5 epochs.
- **CIFAR-10 dense network (Week 2):** roughly 30% to 53% validation accuracy depending on the setup (best: a longer 20-epoch run), which motivated moving to CNNs.
- **CIFAR-10 CNN (Week 3):** about 71% test accuracy (0.7085 in the complete notebook).

## Tech

Python, TensorFlow / Keras, Keras Tuner, PyTorch (install check only), NumPy, Matplotlib, Seaborn, scikit-learn, Jupyter.

## How to run

```bash
pip install tensorflow keras-tuner torch numpy matplotlib seaborn scikit-learn notebook
jupyter notebook "Code Files"
```

MNIST and CIFAR-10 download automatically through `keras.datasets`. A GPU helps for the Week 3 tuning cells but is not required.
