# Python for Data Analytics — NumPy Foundations

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PranshuAryan/python-data-analytics/blob/main/01_NumPy_Foundations.ipynb)

Hands-on numerical computing drills and quick-commerce operational simulations built in Google Colab as Phase 1 of my **Python Data Analytics** roadmap.

---

## Repository Contents

* **`01_NumPy_Foundations.ipynb`** — Complete interactive notebook covering array creation, indexing, vectorized operations, axis-based aggregations, reshaping, and a delivery operations capstone.

---

## Modules & Core Concepts Covered

### 1. Array Creation & Schema Inspection
* Constructed 1D vectors and 2D matrices from Python lists (`np.array`).
* Audited array structure and memory layout using `.ndim`, `.shape`, `.size`, and `.dtype`, including automatic type upcasting behavior.
* Generated sequences, percentile grids, placeholder matrices, and reproducible simulations using `np.zeros()`, `np.ones()`, `np.arange()`, `np.linspace()`, and `np.random.default_rng()`.

### 2. 2D Indexing, Slicing & Boolean Filtering
* Extracted targeted rows, columns, and sub-matrices using zero-based and negative 2D slicing (`matrix[rows, cols]`).
* Built compound boolean masks (`&`, `|`) to isolate delayed deliveries (greater than 15 mins) and low-rated orders without loops.
* Implemented vectorized conditional tagging with `np.where()` to classify order value tiers and SLA status.

### 3. Vectorized Math, Broadcasting & Axis Aggregations
* Replaced row-by-row loops with vectorized arithmetic for tax (18% GST), discount pricing, and revenue-per-minute KPIs.
* Applied array broadcasting to simulate promotional sales boosts across multi-week store matrices.
* Computed column-wise (`axis=0`) and row-wise (`axis=1`) summary metrics (`.sum()`, `.mean()`) across store performance tables.

### 4. Reshaping, Transposing & Stacking
* Prepared 1D feature arrays for machine learning workflows using `.reshape(-1, 1)`.
* Transformed table orientations with `.T` (transpose) and `.flatten()`.
* Combined order records and feature columns using `np.vstack()` and `np.column_stack()`.

---

## NumPy Graduation Capstone: Quick-Commerce SLA Analysis

Simulated a 6-order delivery operations dataset (`[Order_Value, Delivery_Minutes]`) to compute core operational metrics:
* Bound order values and delivery times side-by-side via `np.column_stack()`.
* Filtered delayed orders (greater than 15 minutes) using boolean indexing to calculate average late-order basket value (`₹946.67`).
* Flagged SLA breaches with `np.where()` to compute overall Late Delivery Rate (`50.0%`).
* Reshaped order amounts into a `(6, 1)` 2D feature vector ready for downstream modeling.

---

## Tools Used
* **Python 3** & **NumPy**
* **Google Colab** (interactive execution)
* **GitHub** (version control)

---
