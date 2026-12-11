---
layout: page
title: Risk Adaptive Stablecoin Protocol (BVI Driven)
description: A behavioral risk-adaptive stablecoin protocol using a Behavioral Volatility Index (BVI) to quantify market stress and dynamically adjust transaction fees, with back-testing against fixed-fee mechanisms under historical depegging scenarios.
img: assets/img/bvi.jpg
importance: 2
category: computational-research
---

## 1. Project Overview

Stablecoin stability depends not only on underlying asset valuations and market liquidity, but also on the collective behavior of market participants. During periods of extreme uncertainty, fear-driven selling, redemption pressure, and deteriorating confidence can accelerate liquidity outflows and destabilize the peg.

Conventional stabilization mechanisms primarily respond to observable market variables, such as price deviations, collateral values, and reserve conditions. However, these indicators may not fully capture the behavioral stress that accompanies a rapidly developing market crisis.

This project proposes a **Risk-Adaptive Stablecoin Protocol** built around a Behavioral Volatility Index (BVI). The framework combines stablecoin price deviations with market sentiment indicators to construct a behavioral stress signal. This signal is then used to adjust withdrawal fees dynamically, creating a mechanism intended to moderate liquidity outflows during periods of market trauma.

The framework is evaluated using historical TerraUSD (UST) market data from the May 2022 de-pegging episode. A simulated bank-run environment compares the liquidity trajectory of a conventional fixed-fee mechanism against a BVI-adjusted fee mechanism.

The broader architecture explores integration with a Solana-based Anchor smart contract program to support automated, on-chain risk controls.

---

## 2. Research Objectives

The project investigates how behavioral market sentiment can complement conventional price-based stablecoin stabilization mechanisms.

The principal objectives are:

1. **Behavioral Stress Measurement:** Develop a Behavioral Volatility Index that combines stablecoin peg deviations with market-wide fear indicators.

2. **Historical Market-Trauma Analysis:** Examine the evolution of behavioral stress during the TerraUSD de-pegging episode and investigate its relationship with stablecoin price instability.

3. **Adaptive Fee Design:** Construct a rule-based mechanism that adjusts withdrawal fees according to the computed BVI.

4. **Liquidity and Solvency Simulation:** Compare simulated vault-liquidity depletion under fixed-fee and behaviorally adjusted fee structures.

5. **On-Chain Risk-Control Architecture:** Explore the integration of BVI-driven risk parameters into a Solana Anchor smart contract framework.

---

## 3. Methodology

The research methodology consists of three principal stages: market and sentiment data synchronization, Behavioral Volatility Index construction, and bank-run liquidity simulation.

### 3.1 Data Synchronization and Feature Engineering

The analytical pipeline combines two datasets:

- **TerraUSD price telemetry:** Historical UST price and volume observations during the May 2022 de-pegging period, sampled at 15-minute intervals.
- **Crypto Fear & Greed Index:** Market sentiment observations representing aggregate cryptocurrency-market psychology.

The datasets are synchronized using a backward as-of timestamp merge. Each price observation is associated with the most recent available sentiment observation.

This produces a unified time series containing stablecoin prices and corresponding market sentiment measurements.

### 3.2 Behavioral Volatility Index Construction

The BVI captures behavioral stress by combining deviations from the nominal stablecoin peg with the prevailing market fear level.

The absolute deviation from the one-dollar peg is calculated as:

$$
D_t = |1-P_t|
$$

where:

- $P_t$ denotes the observed stablecoin price.
- $D_t$ represents the absolute deviation from the nominal peg.

The Fear & Greed Index is transformed into a normalized fear factor:

$$
F_t = \frac{100-G_t}{100}
$$

where $G_t$ is the observed Fear & Greed Index value, ranging from 0 to 100.

A trauma multiplier is then introduced to increase the weight assigned to extreme-fear conditions:

$$
T_t =
\begin{cases}
2.0, & G_t < 25 \\
1.0, & G_t \geq 25
\end{cases}
$$

The final Behavioral Volatility Index is defined as:

$$
BVI_t = D_t(1+F_t)T_t
$$

This specification increases the BVI when the stablecoin deviates from its peg and when market sentiment moves toward extreme fear.

The trauma multiplier introduces an additional nonlinear response under extreme-fear conditions.

### 3.3 Adaptive Withdrawal-Fee Mechanism

The computed BVI is translated into a dynamic withdrawal fee.

The standard withdrawal fee is configured at 0.5%. The behaviorally adjusted fee is calculated as:

$$
f_t^{BVI} = f_0 + \lambda BVI_t
$$

where:

| Symbol | Description |
|:---|:---|
| $f_t^{BVI}$ | BVI-adjusted withdrawal fee at time $t$. |
| $f_0$ | Baseline withdrawal fee of 0.005 (0.5%). |
| $\lambda$ | Fee sensitivity coefficient, configured as 0.1. |
| $BVI_t$ | Behavioral Volatility Index at time $t$. |

The mechanism is designed to increase withdrawal costs when the BVI indicates elevated behavioral stress, thereby reducing the net liquidity outflow assumed in the simulation.

### 3.4 Bank-Run and Vault-Solvency Simulation

A simulated bank-run environment evaluates the liquidity implications of fixed and behaviorally adjusted withdrawal fees.

The withdrawal-pressure function is defined as:

$$
W_t = W_0(1+10D_t)
$$

where $W_0$ represents the baseline withdrawal pressure, configured at \$5,000.

The standard-fee vault balance evolves according to:

$$
V_t^{standard}
=
V_{t-1}^{standard}
-
W_t(1-f_0)
$$

The BVI-adjusted vault balance evolves according to:

$$
V_t^{BVI}
=
V_{t-1}^{BVI}
-
W_t(1-f_t^{BVI})
$$

Both simulations begin with an initial liquidity reserve of \$1,000,000.

The resulting trajectories are compared to examine how the dynamic fee mechanism affects simulated liquidity depletion during the historical market-stress period.

---

## 4. System Architecture

The framework is organized into four principal layers:

1. **Data Ingestion:** Historical TerraUSD price telemetry and market sentiment observations.
2. **Behavioral Volatility Engine:** Timestamp synchronization, peg-deviation calculation, fear-factor transformation, and BVI computation.
3. **Risk and Solvency Analytics:** Dynamic fee calculation and comparative bank-run simulation.
4. **On-Chain Protocol Layer:** Proposed Solana Anchor integration for processing behavioral risk signals and supporting adaptive protocol controls.

### System Architecture Diagram

```mermaid
flowchart TD
    A["TerraUSD Price & Volume Data"] --> C["Data Synchronization"]
    B["Crypto Fear & Greed Index"] --> C

    C --> D["Behavioral Volatility Engine"]
    D --> E["Peg Deviation"]
    D --> F["Normalized Fear Factor"]
    E --> G["BVI Computation"]
    F --> G
    G --> H["Trauma Multiplier"]
    H --> I["Behavioral Volatility Index"]

    I --> J["Dynamic Withdrawal-Fee Model"]
    I --> K["Historical BVI Analysis"]

    J --> L["Bank-Run Simulation"]
    L --> M["Fixed-Fee Vault"]
    L --> N["BVI-Adjusted Vault"]

    I --> O["Solana Anchor Protocol Integration"]
    O --> P["Proposed On-Chain Risk Controls"]
```

The Python research pipeline implements the data synchronization, BVI computation, visualization, and simulated solvency comparison. The Solana Anchor component represents the intended protocol-integration layer described in the repository architecture.

## 5. Results and Analysis

The framework produces two principal analytical outputs: a historical BVI response visualization and a comparative vault-solvency simulation.

### 5.1 Behavioral Volatility During Market Trauma

The first visualization examines the relationship between TerraUSD's observed market price and the computed Behavioral Volatility Index during the May 2022 de-pegging episode.

The BVI responds to both price deviations and changes in the Fear & Greed Index. Its trauma multiplier increases the index when the sentiment score falls below the configured extreme-fear threshold.

The visualization provides a historical view of how the proposed behavioral stress measure evolves alongside the deterioration of the stablecoin peg.

![BVI Response During Market Trauma]({{ '/assets/img/stablecoin/bvi_trauma_analysis.png' | relative_url }})

### 5.2 Vault Solvency: Fixed-Fee vs. BVI-Adjusted Mechanism

The second visualization compares simulated vault-liquidity trajectories under two withdrawal-fee configurations.

The standard model applies a constant withdrawal fee of 0.5%, whereas the behavioral model adjusts the fee according to the computed BVI.

Under the specified simulation assumptions, the BVI-adjusted mechanism produces a slower liquidity-depletion trajectory than the fixed-fee baseline.

This comparison illustrates the potential role of sentiment-sensitive fee adjustments in moderating modeled withdrawal pressure during a systemic market-stress episode.

![Vault Solvency: Behavioral Resistance vs. Standard Bank Run]({{ '/assets/img/stablecoin/trauma_solvency_test.png' | relative_url }})

*The results are generated from a historical-data-driven simulation. They represent model-implied liquidity trajectories rather than observed protocol reserves or a demonstrated prevention of the TerraUSD collapse.*

## 6. Research Observations

The project develops a computational framework for incorporating behavioral market stress into stablecoin risk management.

Four observations emerge from the implemented analytical pipeline:

1. **Behavioral information complements price-based indicators.** The BVI combines peg deviations with a market-wide fear measure, allowing the model to represent stress conditions beyond nominal price movements alone.

2. **Extreme-fear conditions receive additional weight.** The trauma multiplier introduces a nonlinear increase in the BVI when the Fear & Greed Index falls below the specified threshold.

3. **Adaptive fees influence simulated liquidity trajectories.** Under the implemented withdrawal-pressure and fee assumptions, the BVI-adjusted model retains more simulated vault liquidity than the fixed-fee baseline.

4. **Behavioral risk signals offer a potential input for automated protocol controls.** The proposed Solana Anchor architecture provides a direction for translating the analytical framework into programmable risk-management parameters.

The current implementation is a research prototype. Further work would require calibration of the BVI parameters, validation across additional stablecoin stress episodes, sensitivity analysis, realistic redemption-demand modeling, and evaluation of incentive effects on arbitrage activity and market liquidity.

The broader research direction is to investigate whether behavioral stress indicators can complement conventional collateral, liquidity, and price-based mechanisms in the design of more adaptive stablecoin systems.
