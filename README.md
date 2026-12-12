# What Drives Gaming Laptop Prices?

**STAT5539 · Data Analysis · Project I** &nbsp; | &nbsp; Sultan Qaboos University · Fall 2026

**Project team** &nbsp; Nasser Al Badaai and Salim Al Mazroui

Twenty laptops had the same specification score of **62**, yet their prices ranged from **OMR 295 to OMR 742**. How much can a score tell a buyer about price?

We analyzed 346 gaming laptop listings in India. Higher scores generally went with higher prices. The evidence for a price gap between Intel and AMD laptops depended on a small group of expensive models.

![Price rises with specification score on a logarithmic price scale. Of the 35 listings above the OMR 1,372 cutoff, 32 used Intel processors and three used AMD.](figures/price-and-score.png)

## Research questions and findings

### 1. How closely did the specification score track price?

The score alone explained **65.9% of the variation in log price** in a simple linear regression. Pearson’s correlation between the score and log price was **0.812** (95% CI 0.772–0.845, *p* < 0.001).

Two checks supported the finding. Spearman’s rank correlation was 0.713, and Pearson’s correlation remained 0.697 after excluding the 35 highest-priced listings.

### 2. Did Intel and AMD laptops differ in price?

**32 of the 35 highest-priced listings used Intel processors.** Excluding all 35 narrowed the median price gap from OMR 64 to OMR 29.

| Listings compared | Intel median | AMD median | Median gap | Wilcoxon *p* |
| :--- | ---: | ---: | ---: | ---: |
| All 345 Intel and AMD listings | OMR 573 | OMR 509 | OMR 64 | 0.043 |
| 310 listings below the cutoff | OMR 525 | OMR 496 | OMR 29 | 0.610 |

The medians still differed after the exclusions, but the two-sided Wilcoxon rank-sum test no longer found a statistically significant difference between the price distributions at the 5% level.

### 3. Which hardware features were most closely associated with the score?

We fitted a standardized multiple regression to **341 listings** with complete hardware data. The six features together explained **64.0% of the variation in the specification score**.

![Standardized coefficients and Bonferroni confidence intervals for six features. The intervals for GPU memory, CPU threads and display resolution lie above zero. Those for RAM, screen size and storage include zero.](figures/hardware-and-score.png)

GPU memory (β = 0.391), CPU threads (β = 0.325) and display resolution (β = 0.192) remained statistically significant after Bonferroni correction. These estimates describe the **score**. They cannot tell a buyer how many extra rials each feature is worth.

## Dataset and preparation

We used [Gaming laptop dataset for data cleaning](https://www.kaggle.com/datasets/adityayelmar11/gaming-laptop-dataset-for-data-cleaning) by **adityayelmar11** on Kaggle. The CSV has 346 listings across 13 laptop brands and 11 original fields. Each row represents one listing.

- **Prices.** We converted INR to OMR using a fixed rate of INR 247.46 per rial. The median price was OMR 566.
- **Missing data.** We used model information and hardware references to fill 42 thread counts and 11 GPU memory values. Warranty was missing for 76 listings, so we dropped that field after a sensitivity check. We kept all 346 rows.
- **Analysis samples.** We excluded one Qualcomm listing from the Intel–AMD comparison. Five listings lacked hardware details required for regression.
- **Outliers.** The upper cutoff was approximately OMR 1,372, calculated as the third quartile plus 1.5 times the interquartile range. We retained the 35 flagged listings in the main analyses.

## Tools and methods

We used **R** with `tidyverse` for data preparation and visualization, `stats` for inference, and `knitr` with **Quarto** for the HTML report. We checked scatterplots, boxplots and residual Q–Q plots. For the six hardware coefficients, we used Bonferroni-adjusted *p*-values and 99.17% confidence intervals to control the family-wise error rate at 5%.

## How to run

1. Install R and Quarto. Run this once in the R console.

   ```r
   install.packages(c("tidyverse", "knitr", "rmarkdown"))
   ```

2. [Download the dataset from Kaggle](https://www.kaggle.com/datasets/adityayelmar11/gaming-laptop-dataset-for-data-cleaning). Extract the CSV and place it beside [Project1_GamingLaptops.qmd](Project1_GamingLaptops.qmd). The code expects the exact filename `Gaming_laptop_uncleaned.csv`. Remove any suffix such as `(1)`.
3. Open the Quarto file in RStudio and select **Render**, or run this command in a terminal from the project folder.

   ```sh
   quarto render Project1_GamingLaptops.qmd --to html
   ```

4. Open `Project1_GamingLaptops.html` to explore the analysis, plots and statistical output.

## Limitations

- Prices reflect Indian listings. Currency conversion cannot account for shipping, taxes or local retail margins in Oman.
- The scoring formula is unknown. Thread count and GPU memory capture only part of hardware performance.
- The Intel–AMD comparison did not adjust for hardware or laptop brand. These observational data cannot establish a causal price premium.
- Some hardware values relied on model lookups. Correlated features and departures from normality in the residuals warrant caution when interpreting individual coefficients.
