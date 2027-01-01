# thinkstats-practice

# Think Stats Practice

My practice notes and exercises from
[Think Stats (3rd edition)](https://allendowney.github.io/ThinkStats/)
by Allen B. Downey. The dataset and examples come from the book.

## Chapter 1: Exploratory Data Analysis (`chapter01.ipynb`)

- Loading the National Survey of Family Growth (NSFG) pregnancy data
- Exploring DataFrames and Series with pandas
- Filtering records with `query`
- Converting birth weight to kilograms and summarising it
- Looking up pregnancy histories for individual respondents


# Think Stats, Chapter 2: Distributions
 
Practice notebook: `chapter02_practice.ipynb`
 
## What's covered
- Frequency tables with `FreqTab`, and bar plots of distributions
- Comparing two groups (first babies vs others) using NSFG data
- Ways to report an effect:
  - **Absolute difference:** 0.078 weeks
  - **Relative difference:** about 0.2%
  - **Cohen's d:** difference in means / pooled standard deviation, about 0.029
 
## Key takeaway
First pregnancies are slightly longer on average in this data, but the difference is tiny compared with the spread of pregnancy lengths.

# Think Stats — Chapter 3: Probability Mass Functions (PMFs)

Practice notebook covering Chapter 3 of *Think Stats* (3rd edition) using `pandas`, `numpy`, and `empiricaldist`.

## File
- `chap03_practice.ipynb` — Worked examples and exercises from Chapter 3.

## What's Covered
- **Frequency Tables & PMFs:** Building `FreqTab` and `Pmf` objects from sequences and interval ranges (`pd.interval_range`).
- **The Observer Bias Paradox:** Implementing a `bias(pmf, name)` function that weights probabilities by their quantities ($p_i \cdot q_i$) and normalizes the result to compare actual vs. observed distributions.
- **Skewness:** Computing sample skewness using cubed deviations divided by standard deviation cubed (and via a `skewness()` helper on `Pmf` objects, e.g., `pmf_nb` ≈ `1.70`).
- **Exercise 3.3:** Comparing the actual (`num_kids`) and observer-biased (`biased`) PMFs for the NSFG `numkdhh` variable (number of children under 18 in the household, ranging from 0 to 5).

## Quick Example (`bias` helper)
```python
def bias(pmf, name):
    ps = pmf.ps * pmf.qs
    new_pmf = Pmf(ps, pmf.qs, name=name)
    new_pmf.normalize()
    return new_pmf
```

## Key Takeaway
In Exercise 3.3, larger households are oversampled from a child's perspective—dropping the probability of `0` kids to `0` and shifting the peak from `0` to `2` kids.

# Think Stats — Chapter 4: Cumulative Distribution Functions (CDFs)

Practice notebook covering Chapter 4 of *Think Stats* (3rd edition) using `pandas`, `numpy`, and `empiricaldist`.

## File
- `chap04_practice.ipynb` — Worked examples and exercises from Chapter 4.

## What's Covered
- **Percentile Ranks & Percentiles:** Moving from raw data (e.g., extracting `results["MPH"].values` as a NumPy array) to computing the percentage of values at or below a given score.
- **Building CDFs:** Creating `Cdf` objects to visualize distributions smoothly without the binning artifacts of histograms or the noise of PMFs.
- **Evaluating CDFs & Inverse CDFs:**
  - `cdf_speeds(x) * 100` — finds the percentile rank for a given value `x`.
  - `cdf_speeds.inverse(p)` — finds the smallest value in the dataset where the cumulative probability is $\ge p$ (e.g., `cdf_speeds.inverse(0.5)` for the median).
- **Comparing Distributions:** Using CDFs to compare groups cleanly on the same axes.

## Quick Example
```python
speeds = results["MPH"].values
cdf_speeds = Cdf.from_seq(speeds)

# Percentile rank for a given speed
cdf_speeds(my_speed) * 100

# Median speed (50th percentile)
cdf_speeds.inverse(0.5)
```

## Key Takeaway
An empirical CDF is a step function, so calling `cdf.inverse(p)` doesn't interpolate a brand-new number—it returns the first actual data point whose cumulative probability reaches or exceeds `p`.
