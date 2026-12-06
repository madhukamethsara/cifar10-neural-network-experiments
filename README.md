# PUSL3123: AI and Machine Learning - Assessment 1
## CIFAR-10 Image Classification Source Code Deliverable

This directory contains the self-contained, reproducible Jupyter Notebooks for Assessment 1 (Set Exercises):

1. **Ex1_MLP.ipynb**: Exercise 1 - Multi-Layer Perceptron (3 trainable layers, Adam optimizer, Cross-Entropy loss).
2. **Ex2_CNN_vs_MLP.ipynb**: Exercise 2 - Convolutional Neural Network (3 trainable layers) and side-by-side comparison with the MLP, feature map hooks, and filter visualisations.
3. **Ex3_Regularisation.ipynb**: Exercise 3 - Regularisation investigation (Baseline vs. Dropout $p=0.5$ vs. GPU Affine Data Augmentation vs. Combined).
4. **Ex4_Width_Depth.ipynb**: Exercise 4 - Structural complexity scaling (Width sweep W1-W3 and Depth sweep D1-D3, parameter counting, and MAC computation).

### Prerequisites and Dependencies
- Python 3.10+
- PyTorch 2.0+ (`torch`, `torchvision`)
- Data science stack: `numpy`, `pandas`, `matplotlib`, `PIL`

### How to Reproduce
1. Open any notebook in Jupyter Lab, Jupyter Notebook, or VS Code.
2. Ensure the CIFAR-10 dataset is available in `./data` (the notebooks will automatically verify and load the python batches).
3. Execute all cells from top to bottom (`Kernel -> Restart and Run All`).
4. Result tables (`.csv`), raw metrics (`.json`), and publication-quality figures (`.png`) are automatically generated and saved into the respective `report_outputs/ex*` folders.
