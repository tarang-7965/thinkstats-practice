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
