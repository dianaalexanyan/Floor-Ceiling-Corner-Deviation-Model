![Floor and ceiling corners: average floor deviation against ceiling deviation](docs/banner.png)

# Floor and ceiling corner deviation

![Python](https://img.shields.io/badge/Python-0b6672?style=flat-square&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-0b6672?style=flat-square&logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-0b6672?style=flat-square&logo=scikitlearn&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-0b6672?style=flat-square&logo=jupyter&logoColor=white)

A practice analysis from 2024. The data compares corners that a model found in rooms with the correct ones, and gives the deviation for floors and ceilings.

- [`plotter.py`](plotter.py) downloads the data and draws every pair of columns against each other
- [`Notebook.ipynb`](Notebook.ipynb) runs the plotter, with the results in [`plots`](plots)
- [`Тест.ipynb`](Тест.ipynb) checks correlations and fits a linear regression

| Floor against ceiling, average | Average against largest |
|---|---|
| ![Floor mean against ceiling mean](plots/floor_mean_vs_ceiling_mean.png) | ![Mean against max](plots/mean_vs_max.png) |

```bash
pip install -r requirements.txt requests notebook
jupyter notebook Notebook.ipynb
```

The notebooks download the data from an outside address that may stop working.
