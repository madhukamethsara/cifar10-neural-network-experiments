# PUSL3123: AI and Machine Learning - Assessment 1
## CIFAR-10 Image Classification Source Code Deliverable

This directory contains the self-contained, reproducible Jupyter Notebooks for Assessment 1 (Set Exercises):

1. **Exercise_01_MLP_ipynb.ipynb**: Exercise 1 - Multi-Layer Perceptron (3 trainable layers, Adam optimizer, Cross-Entropy loss).
2. **Exercise_02_CNN.ipynb**: Exercise 2 - Convolutional Neural Network (3 trainable layers) and side-by-side comparison with the MLP, feature map hooks, and filter visualisations.
3. **Exercise_03_Regularisation.ipynb**: Exercise 3 - Regularisation investigation (Baseline vs. Dropout $p=0.5$ vs. GPU Affine Data Augmentation vs. Combined).
4. **Exercise_04_Width_Depth.ipynb**: Exercise 4 - Structural complexity scaling (Width sweep W1-W3 and Depth sweep D1-D3, parameter counting, and MAC computation).

### Prerequisites and Dependencies
- Python 3.10+
- PyTorch 2.0+ (`torch`, `torchvision`)
- A CUDA-capable NVIDIA GPU and a CUDA-enabled PyTorch installation, or a Google Colab GPU runtime. All four notebooks require CUDA and stop if `torch.cuda.is_available()` is `False`.
- Data science stack: `numpy`, `pandas`, `matplotlib`, `Pillow` (imported as `PIL`)

### How to Reproduce
1. Open any notebook in Google Colab, Jupyter Lab, Jupyter Notebook, or VS Code.
2. Enable a GPU runtime in Colab, or select a local Python kernel with CUDA-enabled PyTorch. Run the following in that kernel to verify GPU access:

   ```python
   import torch
   print("CUDA available:", torch.cuda.is_available())
   if torch.cuda.is_available():
       print("GPU:", torch.cuda.get_device_name(0))
   ```

3. Execute all cells from top to bottom (`Kernel -> Restart and Run All`, or the equivalent in your notebook editor). In Colab, authorise the Google Drive mount when prompted: CIFAR-10 is stored in `/content/drive/MyDrive/cifar10_data`. Local runs use `./data`. The notebooks download the dataset automatically if `cifar-10-batches-py` is missing and move the dataset and models onto the GPU.
4. Result tables (`.csv`), raw metrics (`.json`), and publication-quality figures (`.png`) are automatically generated and saved into the respective `report_outputs/ex*` folders.
