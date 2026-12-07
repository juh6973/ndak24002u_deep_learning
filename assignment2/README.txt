Deep Learning 2026 - Assignment 2

Setup

  pip install -r requirements.txt

Libraries: torch, torchvision, numpy, matplotlib, scikit-learn, jupyterlab, ipykernel (Python 3.12).

Running

Run each notebook top to bottom (or jupyter nbconvert --to notebook --execute --inplace <notebook>). MNIST is downloaded to data/ and figures are written to figures/. The device is picked automatically (cuda -> mps -> cpu); set DEVICE=cpu to override.

- feedForwardMNIST.ipynb: Part 1, questions 1-2
- CNNMNIST.ipynb: Part 1, question 3
- autoencoders.ipynb: Part 2, tasks 1-4
- vae.ipynb: Part 2, tasks 5-6
