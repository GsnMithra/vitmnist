<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-dark.svg">
  <img alt="ViT-MNIST: a Vision Transformer written from scratch in PyTorch, 97.4% test accuracy on MNIST." src=".github/readme/hero-light.svg">
</picture>

A Vision Transformer written from scratch in PyTorch and trained on MNIST.

## Model

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/model-dark.svg">
  <img alt="The model: 16 patches of 7 by 7 pixels per image, 8 encoder layers, 4 attention heads, width 64." src=".github/readme/model-light.svg">
</picture>

- 28×28 images cut into 7×7 patches with `nn.Unfold` (16 patches per image).
- Learnable positional encodings.
- 8 encoder layers, 4 attention heads, model width 64, with hand-written attention heads and multi-head attention.
- Trained for 20 epochs with batch size 64 on an 80/20 train/test split of the MNIST training set.

## Results

From the run saved in the notebook:

| Split | Accuracy |
|---|---|
| Train | 98.8% |
| Test | 97.4% |

`model.pth` holds the trained weights.

## Run

```bash
pip install torch torchvision jupyter
jupyter notebook notebook.ipynb     # downloads MNIST to ./data
```

The notebook was written on Kaggle with a GPU, and it also runs on the CPU, more slowly.
