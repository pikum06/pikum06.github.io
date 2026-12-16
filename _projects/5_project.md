---
layout: page
title: Behavioral-Microstructure Matching Engine
description: A computational framework integrating high-frequency market microstructure data with household demographic characteristics to examine heterogeneous risk preferences, match investor profiles with market conditions, and develop behaviorally informed risk-adjustment mechanisms.
img: assets/img/mic.jpg
importance: 1
category: finance-econometrics
repository: https://github.com/pikum06/behavioral-microstructure-matching-engine
---

{% if page.repository %}
<p class="project-repository-link">
  <a href="{{ page.repository }}" target="_blank" rel="noopener noreferrer">
    <i class="fab fa-github"></i> View Source Code on GitHub
  </a>
</p>
{% endif %}
 
## 1. Project Overview

The **Behavioral–Microstructure Matching Engine** is a computational research project exploring how differences in demographic characteristics and potential behavioral heterogeneity can be represented alongside high-frequency financial market dynamics within a unified risk-adjustment framework.

The project brings together two distinct data-processing pipelines: approximately **1.49 million records from the American Community Survey (ACS)** and more than **130 million high-frequency market observations from the Optiver dataset**. The ACS pipeline examines demographic and income characteristics, while the Optiver pipeline processes order-book information to construct price, return, and volatility measures.

These components are connected through a rule-based matching architecture. A cohort-based behavioral score is constructed from age-related assumptions, while market volatility provides the market-state input. A deterministic adjustment mechanism then maps these inputs into a prototype hedge score.

The broader motivation is to investigate how demographic heterogeneity and short-horizon market conditions might be represented together in computational risk-management systems. The current implementation is a proof of concept: it demonstrates a data-processing and risk-adjustment architecture rather than an validated model of individual investment behavior.

---

## 2. Research Objectives

The project is organized around four objectives:

1. **Characterize demographic heterogeneity:** Examine age and income distributions in ACS records and construct a transparent, age-based behavioral proxy for computational experimentation.

2. **Measure high-frequency market dynamics:** Process order-book observations to derive weighted average prices, log returns, and rolling volatility measures.

3. **Develop a behavioral–market mapping mechanism:** Combine the behavioral proxy and market volatility through a rule-based adjustment function to generate prototype hedge scores under different input conditions.

4. **Build a scalable computational pipeline:** Use chunk-based processing and DuckDB-backed data operations to handle large datasets and generate descriptive visualizations and matching outputs.

---

## 3. Methodology

The methodology consists of three main stages: data preparation, quantitative analysis, and feature engineering.

### 3.1 Data Preparation

The project uses separate cleaning workflows for the ACS and Optiver datasets.

**ACS processing**

The ACS pipeline processes demographic and income records in chunks to manage memory requirements. The cleaning workflow includes numeric conversion, missing-value handling, duplicate removal, and reconstruction-error-based filtering using a trained autoencoder.

A global autoencoder is trained on a sample capped at 500,000 observations using age and personal income as input features. The trained model and its normalization parameters are then reused during the subsequent cleaning stage. Reconstruction error is used as a filtering criterion, followed by the construction of an age-based behavioral score in the feature-engineering stage.

**Optiver processing**

The Optiver pipeline uses DuckDB to process Parquet data. The cleaning stage handles missing values in selected first-level bid and ask price and size fields, removes exact duplicate rows, and excludes observations missing essential stock or time identifiers.

The resulting cleaned dataset is retained in Parquet format to support subsequent large-scale market-microstructure analysis.

### 3.2 Descriptive and Market-Microstructure Analysis

The cleaned ACS and Optiver datasets are analyzed independently before their outputs are used by the prototype matching architecture.

**Demographic and income analysis**

The ACS analysis examines the relationship between age and personal income through:

- Joint age–income density distributions.
- Median income across age groups.
- Income percentiles, including the 25th, 50th, and 75th percentiles.
- The Lorenz curve and an associated Gini coefficient calculated using non-negative income observations.

These outputs provide descriptive context for the demographic records. They are not direct measurements of financial risk preferences or observed investment behavior.

**Market-microstructure analysis**

The Optiver analysis constructs a weighted average price (WAP) from the first-level order book:

$$
WAP_t =
\frac{
BidPrice_{1,t}\times AskSize_{1,t}
+
AskPrice_{1,t}\times BidSize_{1,t}
}{
BidSize_{1,t}+AskSize_{1,t}
}
$$

Log returns are then calculated from consecutive WAP observations within each stock and time bucket:

$$
r_t = \ln\left(\frac{WAP_t}{WAP_{t-1}}\right)
$$

Short-horizon volatility is estimated using a rolling standard deviation over five observations:

$$
\sigma_t =
\text{StdDev}(r_{t-4},\ldots,r_t)
$$

The resulting measures are used to examine intraday price trajectories, return distributions, volatility distributions, and the relationship between current volatility and subsequent absolute returns.

The rolling window represents five observations rather than a fixed five-second interval.

### 3.3 Behavioral Feature Engineering

The behavioral encoding stage constructs a cohort-based score using age in the 2015 ACS reference data.

An implied birth year is calculated as:

$$
BirthYear_i = 2015 - AGEP_i
$$

The score uses an exponential-decay specification centered on two reference birth years. For individuals born in or after 1980, the score is defined as:

$$
B_i =
-0.8\exp\left(
-\frac{|BirthYear_i-1988|}{12}
\right)
$$

For individuals born before 1980, the alternative specification is:

$$
B_i =
0.5\exp\left(
-\frac{|BirthYear_i-1975|}{10}
\right)
$$

This produces a continuous `bias_score` used by the subsequent matching mechanism.

The score is a **research-defined behavioral proxy**, based on assumed cohort relationships and exponential decay parameters. It is not estimated from observed individual investment decisions, experimentally measured risk preferences, or direct evidence of individual exposure to a financial crisis.

### 3.4 Market Feature Engineering

The market encoding stage processes the cleaned Optiver observations and derives the market variables used by the matching architecture.

The principal features include:

- Weighted average price (WAP).
- Log returns derived from consecutive WAP observations.
- Rolling volatility calculated within stock and time-bucket groups.

These features provide a compact representation of short-horizon market conditions for the prototype risk-adjustment function.

### 3.5 Rule-Based Matching Architecture

The final stage combines a behavioral score \(B_i\) with a market volatility observation \(\sigma_t\).

The behavioral score determines an adjustment multiplier:

$$
m(B_i)=
\begin{cases}
1.5, & B_i > 0.4 \\
0.8, & B_i < -0.4 \\
1.0, & -0.4 \leq B_i \leq 0.4
\end{cases}
$$

The prototype hedge score is then calculated as:

$$
H_{i,t}=100\times \sigma_t \times m(B_i)
$$

The resulting score represents the output of a deterministic adjustment rule. It is not an estimated optimal hedge ratio, a calibrated portfolio allocation, or a demonstrated measure of realized risk reduction.

---

## 4. System Architecture

The computational architecture is organized into three sequential layers.

**Layer 1 — Data preparation**

- ACS records are processed through chunk-based cleaning and autoencoder-based reconstruction filtering.
- Optiver order-book records are processed through DuckDB and stored in Parquet format.
- The two datasets retain separate processing pipelines.

**Layer 2 — Feature construction and analysis**

- ACS records are used to generate demographic and income summaries and the cohort-based behavioral score.
- Optiver observations are transformed into WAP, log returns, and rolling volatility.
- Descriptive plots are generated to examine the distributions and characteristics of both datasets.

**Layer 3 — Matching and visualization**

- The behavioral score and market volatility are passed to the contract-architecture function.
- A threshold-based rule selects the adjustment multiplier.
- The resulting prototype hedge score is visualized across behavioral-score and market-volatility conditions.

The implementation therefore connects two independently processed datasets at the feature and function level. It does not construct an empirically joined individual-level ACS–Optiver panel or establish that a particular demographic record corresponds to a particular market participant.

![Behavioral–Microstructure Matching Engine System Architecture]({{ '/assets/img/mermaid-diagram-micro.png' | relative_url }})

---

## 5. Results and Analysis

The project generates descriptive visualizations for the demographic and market datasets, together with outputs from the prototype matching architecture.

The following figures highlight the main analytical components.

### 5.1 Demographic Distribution: Age and Income

The joint age–income density plot illustrates the distribution of personal income across age observations in the ACS dataset. It provides descriptive context for the demographic component of the framework.

![Joint Distribution of Age and Income](https://raw.githubusercontent.com/pikum06/behavioral-microstructure-matching-engine/main/outcomes/graphs/income_age_density.png)

### 5.2 Income Inequality: Lorenz Curve

The Lorenz curve summarizes the distribution of non-negative personal income observations relative to the line of equality. The associated Gini coefficient is computed from the plotted cumulative income distribution.

![Lorenz Curve and Income Inequality](https://raw.githubusercontent.com/pikum06/behavioral-microstructure-matching-engine/main/outcomes/graphs/lorenz_curve.png)

### 5.3 Intraday Price Dynamics: Weighted Average Price

The WAP time-series visualization illustrates price variation across the observed seconds within a representative stock and time bucket.

![Optiver WAP Time Series](https://raw.githubusercontent.com/pikum06/behavioral-microstructure-matching-engine/main/outcomes/graphs/wap_time_series.png)

### 5.4 Short-Horizon Market Volatility

The rolling-volatility analysis examines variation in short-horizon return dispersion across market observations. The five-observation rolling window provides the volatility input used in the prototype matching mechanism.

![Optiver Rolling Volatility](https://raw.githubusercontent.com/pikum06/behavioral-microstructure-matching-engine/main/outcomes/graphs/volatility_clustering_time_series.png)

### 5.5 Behavioral–Market Matching Matrix

The matching matrix is the central output of the proposed architecture. It maps behavioral-score values against selected market-volatility conditions and displays the corresponding prototype hedge scores under the specified adjustment rules.

The matrix illustrates how the deterministic rule changes its output across combinations of behavioral and market inputs. It is a visualization of the proposed mechanism, rather than evidence of empirically optimized or realized hedge performance.

![Behavioral–Microstructure Matching Matrix](https://raw.githubusercontent.com/pikum06/behavioral-microstructure-matching-engine/main/outcomes/graphs/matching_matrix.png)

---

## 6. Research Observations

The computational experiments lead to four principal observations about the framework and its current scope.

**1. Demographic heterogeneity can be represented computationally.**

The ACS analysis provides a large-scale descriptive view of age and income characteristics. The behavioral encoding stage translates age-related cohort assumptions into a continuous score that can be used as an input to a computational risk-adjustment mechanism. However, the score should be interpreted as a constructed proxy rather than an observed measure of individual risk tolerance.

**2. High-frequency order-book data provides a basis for measuring short-horizon market conditions.**

The Optiver pipeline derives WAP, log returns, and rolling volatility from order-book observations. These measures characterize price and volatility variation at the observation level and provide the market-state input for the prototype architecture.

**3. The matching mechanism demonstrates a transparent rule-based interaction between behavioral and market inputs.**

The matching function illustrates how a behavioral score can modify a market-volatility-based risk measure through a predefined adjustment schedule. The resulting matrix makes the mechanism's behavior interpretable across different combinations of inputs.

**4. Empirical validation remains an important next step.**

The current framework establishes a computational proof of concept. Further work would require empirically estimating the behavioral parameters, validating the cohort-based proxy against observed financial decisions, developing a defensible individual-to-market matching strategy, and evaluating the resulting risk-adjustment mechanism through out-of-sample testing and portfolio-level performance measures.

Overall, the project provides a computational foundation for exploring the interaction between demographic heterogeneity and high-frequency market conditions in adaptive risk-management architectures.
