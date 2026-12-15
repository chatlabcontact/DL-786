# M2 Practice Notebooks

**ALG Grant #786**  
**Focus:** Linear regression, binary logistic regression, and softmax classification

## Practice notebooks

- [M2_01_Linear_Regression_Softmax.ipynb](./practice_notebooks/M2_01_Linear_Regression_Softmax.ipynb)
  - [Open in Colab](https://colab.research.google.com/github/chatlabcontact/DL-786/blob/main/M2/practice_notebooks/M2_01_Linear_Regression_Softmax.ipynb)
- [M2_02_Binary_Logistic_Regression_Practice.ipynb](./practice_notebooks/M2_02_Binary_Logistic_Regression_Practice.ipynb)
  - [Open in Colab](https://colab.research.google.com/github/chatlabcontact/DL-786/blob/main/M2/practice_notebooks/M2_02_Binary_Logistic_Regression_Practice.ipynb)

## Data strategy

- Synthetic regression/classification data are generated locally.
- Fashion-MNIST is downloaded automatically by `torchvision` in the linear/softmax lab.

Large third-party datasets are intentionally not bundled. Notebooks download standard datasets at runtime or generate examples locally so the repository remains lightweight and third-party licensing remains clear.

## Core D2L references

- [D2L §2.1 Linear Regression](https://d2l.ai/chapter_linear-regression/linear-regression.html)
- [D2L §3.1 Softmax Regression](https://d2l.ai/chapter_linear-classification/softmax-regression.html)
- [D2L §3.3 Softmax Regression Implementation](https://d2l.ai/chapter_linear-classification/softmax-regression-scratch.html)

## Execution

- Google Colab CPU is the primary no-cost environment.
- Local Jupyter/JupyterLab is supported where dependencies are installed.
- Student notebooks retain TODOs and self-checks rather than embedding full solutions.
- See the repository-level `DATASETS.md`, `LICENSE.md`, and `ATTRIBUTIONS.md` for dataset and licensing guidance.
