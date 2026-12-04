# First steps in machine learning: classic ML vs. a small CNN

Handwritten digit classification (scikit-learn digits, 8x8 images) comparing
logistic regression, random forest, LightGBM and a small convolutional neural
network in PyTorch, trained on the Apple GPU (MPS).

| Model | Test accuracy |
|---|---|
| Logistic regression | 96.9 % |
| Random forest | 98.4 % |
| LightGBM | 97.8 % |
| CNN (PyTorch, MPS) | 98.0 % |

**Run:** conda environment with numpy, pandas, matplotlib, scikit-learn,
lightgbm, pytorch, torchvision, jupyterlab. Open `ml_first_steps.ipynb`.
