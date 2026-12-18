![Floor and ceiling corners: average floor deviation against ceiling deviation](docs/banner.png)

# Floor and ceiling corner deviation

![Python](docs/badges/python-0b6672.svg) ![pandas](docs/badges/pandas-0b6672.svg) ![scikit-learn](docs/badges/scikit-learn-0b6672.svg) ![Jupyter](docs/badges/jupyter-0b6672.svg)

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
