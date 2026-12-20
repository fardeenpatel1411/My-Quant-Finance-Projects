# Stock Price Simulation using Geometric Brownian Motion (GBM)

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c)

A Python project that simulates **thousands of possible future stock prices** with a **Monte Carlo simulation** based on **Geometric Brownian Motion (GBM)**, the model behind the Black-Scholes option pricing formula.

<p align="center">
  <img src="images/paths_with_histogram.png" alt="Simulated price paths with a horizontal histogram of final prices" width="90%">
</p>

## What does this project do? (in simple words)

No one knows what a share price will be in the future, so instead of guessing one answer, we simulate **many possible futures** and study the range of outcomes.

1. Start with a price (e.g. 100).
2. Each month the price **grows a little on average** (*drift*, `mu`).
3. Each month it is also **pushed up or down by random luck** (*volatility*, `sigma`).
4. Repeat for 10 years and 100 different scenarios. Each scenario is one line on the chart.
5. Look at where all the lines end up (the histogram on the right).

## What is inside the notebook?

| Section | Description |
| :--- | :--- |
| Theory | The GBM equation, Itô's Lemma and how to convert it for a computer |
| Step 1 & 2 | First drafts: simulate returns, then prices |
| Step 3 | Finding and fixing a bug (wrong growth factor) and adding the starting price |
| Step 4 | The final, working `gbm()` function |
| Interactive plotting | Sliders to change the settings + a horizontal histogram of final prices |

## How the simulation works

Each month the price is multiplied by a random growth factor:

```
new price = old price × ( (1 + mu)^dt  +  sigma × sqrt(dt) × random_number )
```

| Symbol | Meaning |
| :--- | :--- |
| `mu` | Average growth per year (default 7%) |
| `sigma` | Volatility, how much the price jumps around (default 15%) |
| `dt` | Size of one step (1/12 of a year for monthly steps) |
| `random_number` | A random value from a normal distribution (the "luck") |

### Final function (settings you can change)

| Input | Default | Meaning |
| :--- | :--- | :--- |
| `n_years` | 10 | Years to simulate |
| `n_scenarios` | 100 | Number of random futures |
| `mu` | 0.07 | Expected yearly growth |
| `sigma` | 0.15 | Yearly volatility |
| `steps_per_year` | 12 | 12 = monthly steps |
| `S_0` | 100 | Starting price |

## Libraries used

| Library | Purpose |
| :--- | :--- |
| [NumPy](https://numpy.org/) | Fast maths and random number generation |
| [pandas](https://pandas.pydata.org/) | Tables (DataFrames) to store the simulated price paths |
| [Matplotlib](https://matplotlib.org/) | Drawing the charts and histogram |
| [ipywidgets](https://ipywidgets.readthedocs.io/) | Interactive sliders |
| [Jupyter Notebook](https://jupyter.org/) | Running the notebook |

All of them are listed in [`requirements.txt`](requirements.txt).

## Folder structure

```
GBM-Monte-Carlo-Simulation/
├── GBM_model.ipynb          # Main notebook (theory, code and explanations)
├── README.md                # This file
├── requirements.txt         # Libraries needed to run the project
├── .gitignore               # Files Git should ignore
└── images/
    ├── paths_with_histogram.png   # Paths + horizontal histogram of final prices
    └── gbm_paths.png              # Final simulated price paths
```

## How to run it

You need **Python 3.9 or newer**.

```bash
# 1. Download the project
git clone https://github.com/<your-username>/GBM-Monte-Carlo-Simulation.git
cd GBM-Monte-Carlo-Simulation

# 2. (Optional but recommended) create a virtual environment
python -m venv .venv
source .venv/bin/activate        # on Windows: .venv\Scripts\activate

# 3. Install the libraries
pip install -r requirements.txt

# 4. Open the notebook
jupyter notebook GBM_model.ipynb
```

## Example result

The final simulation: 100 scenarios, 10 years, 7% yearly growth, 15% volatility, starting price 100.

<p align="center">
  <img src="images/gbm_paths.png" alt="Simulated GBM price paths" width="80%">
</p>

## Good to know

* The numbers are **random**, so every run gives slightly different charts.
* The **sliders** (interactive part) only work in a live Jupyter session. GitHub shows only the saved pictures.
* Steps 1 and 2 are first drafts kept to show how the function evolved. The final code starts at Step 3.
* This is the *discrete* version of GBM. It converges to the exact model when the time steps are small.

## Ideas for future work

* Use the exact `exp(...)` formula so prices can never become negative.
* Use real stock data (e.g. Yahoo Finance) to estimate `mu` and `sigma`.
* Price options with the simulation and compare with Black-Scholes.

## Author

**Your Name** · [LinkedIn](https://linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username)
