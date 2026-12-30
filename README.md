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
