# W2RFormer

Reproducibility repository for the paper:

**W2RFormer: Wavelet-Guided Dual-Branch Transformer with Cross-Attention Fusion for Source Camera Identification**

by Rahul Rawat and Vishwas Rathi, Department of Computer Engineering, National Institute of Technology Kurukshetra.

## Overview

W2RFormer is a source camera identification framework that combines spatial and frequency-domain features. Parallel Swin Transformer branches process RGB image patches and their Haar wavelet representations. A unidirectional cross-attention module uses wavelet features to attend to RGB features, and patch predictions are aggregated with simple majority voting for image-level classification.

## What this repository contains

- `w2rformer_notebook.ipynb` — evaluation-only notebook for the Imagine test patches.
- `custom_layers.so` — compiled Linux model architecture required by the notebook.
- `imagine_split/` and `forchheim_split/` — JSON files listing the train/test image splits for the two datasets.
- `w2rformer_best_model.pth` — trained model checkpoint required by the notebook; download it separately because large model files are not tracked in Git.
- `imagine_test_patches/` — Imagine test patches downloaded from the shared Google Drive folder.
- `requirements.txt` — Python package dependencies.

The notebook loads the model and checkpoint, runs patch-level inference, applies majority voting across patches from each source image, and reports patch- and image-level metrics and an image-level confusion matrix. It does not train or fine-tune the model.

## Requirements

- Linux
- Python 3.12
- `pip`
- A compatible PyTorch installation (CPU or CUDA)

The compiled `custom_layers.so` is platform-, Python-, and PyTorch-version-specific. Use a matching Linux environment. The released checkpoint is about 239 MB and is not included in Git; download it from the shared Google Drive folder and place it in the repository root.

## Setup

Clone the repository and enter its directory:

```bash
git clone https://github.com/rahulrawatgujjar/w2rformer.git
cd w2rformer
```

Create and activate a Python 3.12 virtual environment:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

Install the PyTorch and TorchVision builds appropriate for your machine using the [official PyTorch installation selector](https://pytorch.org/get-started/locally/). Then install the remaining notebook dependencies:

```bash
pip install -r requirements.txt
```

## Dataset splits

The repository includes image split metadata for both datasets:

- `imagine_split/train_images.json`
- `imagine_split/test_images.json`
- `forchheim_split/train_images.json`
- `forchheim_split/test_images.json`

These JSON files record the training and test image splits; the original full Imagine and Forchheim image datasets are not included here.

## Download the model and Imagine test patches

Download the trained checkpoint and Imagine test-patch ZIP archive from the shared [Google Drive folder](https://drive.google.com/drive/folders/13FDkGwZxglWKaIuj4gMI6Pu7u9u7AaJC).

Place the checkpoint in the repository root with this filename:

```text
w2rformer_best_model.pth
```

Extract the Imagine test-patch archive so `imagine_test_patches/` is in the repository root and contains one subdirectory per camera class:

```text
imagine_test_patches/
├── camera_class_1/
│   ├── image_001_patch000.jpg
│   └── ...
└── camera_class_2/
    └── ...
```

The notebook uses `torchvision.datasets.ImageFolder`, so the class-folder names define the class labels.

## Model files

Before running the notebook, ensure these files and directories are present in the repository root:

```text
custom_layers.so
w2rformer_best_model.pth
imagine_test_patches/
```

The compiled extension hides the Python model source from the notebook but is not encryption and cannot guarantee protection from reverse engineering. The extension must be built for Linux and compatible with the Python/PyTorch versions used to run the notebook.

## Run the evaluation

1. Open `w2rformer_notebook.ipynb` in VS Code or Jupyter.
2. Select the Python 3.12 environment where the dependencies are installed.
3. Run all cells from top to bottom.

The notebook evaluates all test patches and may take some time on CPU. A CUDA-enabled PyTorch environment is recommended for faster inference.

## Results

The paper reports the following results on the Imagine dataset:

| Metric | Result |
| --- | ---: |
| Patch-level accuracy | 71.75% |
| Image-level majority-vote accuracy | 81.59% |
| Image-level precision | 80.27% |
| Image-level recall | 75.93% |
| Image-level F1-score | 75.87% |

The notebook prints the measured patch-level and image-level results for the supplied checkpoint and test set.

## Scope

The paper also evaluates the Forchheim dataset and robustness under image distortions. Those experiments are not included in the current evaluation notebook.

## Citation

If you use this work, please cite:

> Rahul Rawat and Vishwas Rathi. “W2RFormer: Wavelet-Guided Dual-Branch Transformer with Cross-Attention Fusion for Source Camera Identification.”

## License

This repository is licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE) for the full license text. Third-party dependencies and datasets remain subject to their own licenses and terms.

## Authors

- Rahul Rawat, National Institute of Technology Kurukshetra, India
- Vishwas Rathi, National Institute of Technology Kurukshetra, India
