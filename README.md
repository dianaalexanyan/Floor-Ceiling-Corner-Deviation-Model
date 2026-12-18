# Floor and ceiling corner deviation

A practice analysis from 2024. The data compares corners that a model found in rooms with the correct ones, and gives the deviation for floors and ceilings.

- [`plotter.py`](plotter.py) downloads the data and draws every pair of columns against each other
- [`Notebook.ipynb`](Notebook.ipynb) runs the plotter, with the results in [`plots`](plots)
- [`Тест.ipynb`](Тест.ipynb) checks correlations and fits a linear regression

```bash
pip install -r requirements.txt requests notebook
jupyter notebook Notebook.ipynb
```

The notebooks download the data from an outside address that may stop working.
