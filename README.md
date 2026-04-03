# Introduction to Machine Learning with Python

<a style="width: 400px" href="https://www.amazon.com/Introduction-Machine-Learning-Python-Scientists/dp/1449369413"><img alt="Introduction to Machine Learning with Python Cover" src="./cover.png" style="width: 400px; height: auto; padding: 10px;"></a>


**Original Authors:** Andreas C. Mueller & Sarah Guido

This repository contains reproduced code, exercises, and notes based on the O'Reilly book *"Introduction to Machine Learning with Python"*. The goal is to provide a working, up-to-date environment for running the book's examples, with compatibility fixes for modern Python libraries.

## 📋 Table of Contents

- [Prerequisites](#-prerequisites)
- [Installation Guide](#-installation-guide)
  - [Option A: Conda (Recommended)](#option-a-conda-recommended)
  - [Option B: Python Virtual Environment](#option-b-python-virtual-environment)
- [Project Structure](#-project-structure)
- [Usage](#-usage)
- [Troubleshooting & Common Issues](#-troubleshooting--common-issues)
- [Dependencies](#-dependencies)
- [Acknowledgments](#-acknowledgments)

## 📋 Prerequisites

Make sure the following are installed on your system:

* **Python 3.9+**: Tested on Python 3.9+, though the book was written for earlier versions.
* **Anaconda or Miniconda**: Recommended for managing data science environments.
* **Git**: For version control.
* **Graphviz**: Required for decision tree visualization (see Troubleshooting).

## 🛠 Installation Guide

The book uses a custom helper library called `mglearn`, written by the authors for simplified plotting and data loading.

### Option A: Conda (Recommended)
Conda handles binary dependencies (e.g., for `numpy` and `scipy`) more reliably.

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/farrelrassya/IntroductionMachineLearningwithpython.git](https://github.com/farrelrassya/IntroductionMachineLearningwithpython.git)
    cd IntroductionMachineLearningwithpython
    ```

2.  **Create a dedicated environment:**
    ```bash
    conda create -n ml-book python=3.9
    ```

3.  **Activate the environment:**
    ```bash
    conda activate ml-book
    ```

4.  **Install core libraries:**
    ```bash
    conda install numpy pandas scikit-learn matplotlib jupyter seaborn
    ```

5.  **Install the helper library and utilities:**
    ```bash
    pip install mglearn imageio graphviz
    ```

### Option B: Python Virtual Environment
If you prefer `pip`:

1.  **Create a virtual environment:**
    ```bash
    # Windows
    python -m venv venv
    # macOS/Linux
    python3 -m venv venv
    ```

2.  **Activate the environment:**
    ```bash
    # Windows
    .\venv\Scripts\activate
    # macOS/Linux
    source venv/bin/activate
    ```

3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

## 📂 Project Structure

Organized by chapter to mirror the book's progression:

```text
.
├── Chapter 01 - Introduction
│   └── 01_introduction.ipynb
├── Chapter 02 - Supervised Learning
│   └── 02_supervised_learning.ipynb
├── Chapter 03 - Unsupervised Learning
│   └── 03_unsupervised_learning.ipynb
├── Chapter 04 - Data Representation
│   └── 04_data_representation.ipynb
├── Chapter 05 - Model Evaluation
│   └── 05_model_evaluation.ipynb
├── Chapter 06 - Algorithm Chains and Pipelines
│   └── 06_pipelines.ipynb
├── Chapter 07 - Working with Text Data
│   └── 07_text_data.ipynb
├── data/                  # Local datasets (if not loaded from sklearn)
├── images/                # Generated plots and figures
├── README.md
└── requirements.txt

```

## 🚀 Usage

1. Activate your environment:
```bash
conda activate ml-book

```

2. Launch Jupyter Notebook:
```bash
jupyter notebook

```

3. Navigate to the desired chapter folder and open the `.ipynb` file.

## ⚠️ Troubleshooting & Common Issues

Since the book's publication, `scikit-learn` has undergone significant updates. Below are common issues and their fixes:

### 1. `ModuleNotFoundError: No module named 'mglearn'`

**Cause:** The helper library is not installed.
**Fix:** Run `pip install mglearn` in your active environment.

### 2. Graphviz Executable Not Found

**Issue:** Plotting Decision Trees raises `GraphViz's executables not found`.
**Fix:** The Python `graphviz` package alone is not enough -- you must also install the system binary.

* **Windows:** Download from the [Graphviz website](https://graphviz.org/download/) and check **"Add Graphviz to PATH"** during installation.
* **macOS:** `brew install graphviz`
* **Linux (Ubuntu/Debian):** `sudo apt-get install graphviz`

### 3. FutureWarnings and DeprecationWarnings

**Issue:** Warnings about changing default values or deprecated functions.
**Context:** scikit-learn's API evolves -- for example, `n_estimators` in Random Forest changed from 10 to 100 in newer versions.
**Fix:** Safe to ignore for learning purposes. To silence them, explicitly set the parameters mentioned in the warnings.

### 4. Missing minor libraries

Some sections use `memory_profiler`. Install it with:

```bash
pip install memory_profiler

```

## 📦 Dependencies

Core requirements for this project:

```text
numpy
pandas
scikit-learn>=1.0
matplotlib
mglearn
jupyter
imageio
graphviz

```

## 👏 Acknowledgments

* **Andreas C. Mueller & Sarah Guido**: For writing the excellent book that forms the foundation of this repository.
* **scikit-learn community**: For maintaining the library used throughout.

For more information, visit the [O'Reilly website](https://www.oreilly.com/library/view/introduction-to-machine/9781449369880/).
