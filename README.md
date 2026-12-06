# Python Primer for Data Science — Companion Repository

Companion notebooks, datasets, and exercise solutions for **_A Practical Python Primer for Data Science Learners_**, published in the IET In Focus series.

**Authors:** Dr. Shailendra Pratap Singh, Dr. Vivek Kumar, Dr. Balamurugan Balusamy

This repository supports the book chapter by chapter, so readers can run every example directly in Google Colab without a local Python installation.

## Repository structure

```
notebooks/   Colab notebooks matching the book's chapter-by-chapter code listings
datasets/    Example datasets used by the notebooks (currently: students.csv, sales_data.csv, used in Chapter 5)
solutions/   Worked solutions to the Online Appendix E Extended Exercise Bank, one notebook per chapter
```

Notebooks and solutions are added as chapters are finalized; this repository is updated alongside the book. Chapter 8 (Capstone) has no notebook yet, since that chapter is still a placeholder in the manuscript pending the author's chosen dataset.

## Chapter notebooks

| Chapter | Notebook | Open in Colab |
|---|---|---|
| 1 -- Python for Data Science: An Introduction | [`notebooks/ch1_intro.ipynb`](notebooks/ch1_intro.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/practical-python-primer/practical-python-primer/blob/main/notebooks/ch1_intro.ipynb) |
| 2 -- Python Essentials | [`notebooks/ch2_python_essentials.ipynb`](notebooks/ch2_python_essentials.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/practical-python-primer/practical-python-primer/blob/main/notebooks/ch2_python_essentials.ipynb) |
| 3 -- Data Structures for Data Science | [`notebooks/ch3_data_structures.ipynb`](notebooks/ch3_data_structures.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/practical-python-primer/practical-python-primer/blob/main/notebooks/ch3_data_structures.ipynb) |
| 4 -- NumPy for Numerical Data | [`notebooks/ch4_numpy.ipynb`](notebooks/ch4_numpy.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/practical-python-primer/practical-python-primer/blob/main/notebooks/ch4_numpy.ipynb) |
| 5 -- Pandas for Data Manipulation | [`notebooks/ch5_pandas.ipynb`](notebooks/ch5_pandas.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/practical-python-primer/practical-python-primer/blob/main/notebooks/ch5_pandas.ipynb) |
| 6 -- Data Visualization with Matplotlib and Seaborn | [`notebooks/ch6_visualization.ipynb`](notebooks/ch6_visualization.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/practical-python-primer/practical-python-primer/blob/main/notebooks/ch6_visualization.ipynb) |
| 7 -- Introduction to Data Science with Python | [`notebooks/ch7_data_science_workflow.ipynb`](notebooks/ch7_data_science_workflow.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/practical-python-primer/practical-python-primer/blob/main/notebooks/ch7_data_science_workflow.ipynb) |
| 8 -- Capstone Project | _pending -- awaiting the author's chosen capstone dataset_ | -- |

## Extended Exercise Bank solutions (Online Appendix E)

| Chapter | Solutions notebook | Open in Colab |
|---|---|---|
| 1 | [`solutions/ch1_exercises_solutions.ipynb`](solutions/ch1_exercises_solutions.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/practical-python-primer/practical-python-primer/blob/main/solutions/ch1_exercises_solutions.ipynb) |
| 2 | [`solutions/ch2_exercises_solutions.ipynb`](solutions/ch2_exercises_solutions.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/practical-python-primer/practical-python-primer/blob/main/solutions/ch2_exercises_solutions.ipynb) |
| 3 | [`solutions/ch3_exercises_solutions.ipynb`](solutions/ch3_exercises_solutions.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/practical-python-primer/practical-python-primer/blob/main/solutions/ch3_exercises_solutions.ipynb) |
| 4 | [`solutions/ch4_exercises_solutions.ipynb`](solutions/ch4_exercises_solutions.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/practical-python-primer/practical-python-primer/blob/main/solutions/ch4_exercises_solutions.ipynb) |
| 5 | [`solutions/ch5_exercises_solutions.ipynb`](solutions/ch5_exercises_solutions.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/practical-python-primer/practical-python-primer/blob/main/solutions/ch5_exercises_solutions.ipynb) |
| 6 | [`solutions/ch6_exercises_solutions.ipynb`](solutions/ch6_exercises_solutions.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/practical-python-primer/practical-python-primer/blob/main/solutions/ch6_exercises_solutions.ipynb) |
| 7 | [`solutions/ch7_exercises_solutions.ipynb`](solutions/ch7_exercises_solutions.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/practical-python-primer/practical-python-primer/blob/main/solutions/ch7_exercises_solutions.ipynb) |

## Using the notebooks

1. Open the notebook for the chapter you are working through, either directly on GitHub or via the "Open in Colab" badge above.
2. Run the cells in order. Each notebook is self-contained and does not require a local Python installation; a step-by-step local installation guide is also provided in the book's online Appendix A, for readers who prefer it.
3. A handful of Chapter 2 cells ask for keyboard input (`input()`) and are left unrun in the notebook -- Colab will prompt you for a value the first time you run one.
4. Datasets referenced by a notebook (currently only Chapter 5's) are included in `datasets/`, with the notebook's first cell downloading the file directly from this repository, so nothing needs to be uploaded by hand.

## A note on the datasets

The datasets in this repository are fabricated for teaching purposes, not drawn from real-world sources. They are deliberately constructed to illustrate specific data-quality issues (missing values, inconsistent formatting, and similar) in a controlled way, so that each chapter's cleaning and analysis techniques have something concrete to work on. Readers looking for real, publicly available datasets to practice on should see the book's online Appendix G (Further Reading), which points to Kaggle Datasets and the UCI Machine Learning Repository, among other sources.

## Companion volume

This primer is the introductory companion to a second volume, _Applied Data Science and Machine Learning with Python_, also published in the IET series, which extends into machine learning and is outside the scope of this primer.

## License

Code in this repository is released under the MIT License (see `LICENSE`). Book text and figures are not covered by this license and remain copyright of the authors and IET.

## Citing this repository

If you use this code or these datasets, please cite the book:

> Kumar V, Singh SP, Balusamy B. _A Practical Python Primer for Data Science Learners_. IET.
