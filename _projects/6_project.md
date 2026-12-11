---
layout: page
title: Hormone-Responsive Smart Portfolios (Biological Circuit Breaker)
description: A physiology-informed portfolio risk-management framework that uses HRV-derived stress indicators to adjust portfolio leverage dynamically, translating changes in physiological states into adaptive capital allocation and defensive risk controls.
img: assets/img/bio.jpg
importance: 2
category: finance-econometrics
---

## 1. Project Overview

Financial decision-making is influenced not only by market conditions but also by the physiological state of the individual making investment decisions. Changes in physiological stress and autonomic activity may affect risk perception, confidence, and responses to financial uncertainty. However, conventional trading and portfolio-management systems primarily rely on market-based indicators, such as price movements, volatility, and liquidity, while generally excluding the investor's physiological condition from risk-control decisions.

This project explores a physiology-aware portfolio-management framework that introduces biometric stress indicators as an additional input to automated risk controls. The central idea is to develop a **Biological Circuit Breaker** capable of translating physiological stress conditions into predefined leverage restrictions, thereby reducing permissible portfolio exposure under elevated stress conditions.

The broader research motivation concerns the potential relationship between hormonal fluctuations, including testosterone and cortisol, and financial risk-taking behavior. While these hormonal mechanisms motivate the proposed framework, the implemented prototype uses historical Heart Rate Variability (HRV) observations rather than direct hormone measurements.

The system processes physiological telemetry from the SWELL HRV dataset, extracts indicators such as Root Mean Square of Successive Differences (RMSSD) and Mean RR Interval (MEAN_RR), and maps experimental stress conditions to leverage multipliers. These multipliers are subsequently evaluated alongside external market-stress indicators through a portfolio simulation and an interactive Streamlit dashboard.

The resulting framework provides a computational proof of concept for incorporating physiological information into portfolio risk management, with the longer-term objective of exploring wearable-integrated risk controls.

---

## 2. Research Objectives

The project investigates how physiological stress information can complement conventional market-risk indicators in automated portfolio-management systems.

The principal research objectives are:

1. **Physiological Stress Representation:** Process HRV-derived measurements, including RMSSD and MEAN_RR, to represent physiological conditions observed under different experimental stress regimes.

2. **Adaptive Leverage Control:** Develop a rule-based mapping mechanism that translates predefined physiological stress conditions into portfolio leverage multipliers.

3. **Market-Stress Classification:** Incorporate external market-volatility indicators to identify elevated market-stress conditions and evaluate their interaction with physiological risk controls.

4. **Portfolio Risk Simulation:** Construct a backtesting framework to examine how adaptive leverage restrictions affect portfolio exposure under different physiological and market conditions.

5. **Interactive Risk Monitoring:** Develop a Streamlit dashboard that displays physiological risk states, market conditions, leverage restrictions, and transaction-like execution records.

6. **Physiology-Aware Risk Management:** Explore the potential of biometric information as a complementary input to conventional financial risk-management systems.

---

## 3. Methodology

The computational framework consists of four principal stages: physiological signal processing, market-stress classification, adaptive leverage control, and portfolio simulation.

### 3.1 Physiological Signal Processing

The physiological processing module uses the SWELL Heart Rate Variability (HRV) dataset, which contains ECG-derived physiological measurements collected under different knowledge-work conditions.

The implementation retains two principal HRV-related variables:

- **RMSSD:** Root Mean Square of Successive Differences, used as a measure of short-term heart-rate variability.
- **MEAN_RR:** Mean interval between successive R-peaks.

The dataset contains three experimental conditions:

- No stress
- Interruption
- Time pressure

Rather than estimating a continuous stress score directly from RMSSD, the current implementation maps the categorical experimental condition to a predefined leverage multiplier.

The mapping is defined as:

| Physiological condition | Leverage multiplier |
|---|---:|
| No stress | 1.0 |
| Interruption | 0.5 |
| Time pressure | 0.1 |

This creates three predefined risk states:

- **Nominal State:** Full permitted leverage multiplier.
- **Risk Dampening State:** Leverage multiplier reduced to 0.5.
- **Panic State:** Defensive leverage multiplier reduced to 0.1.

The processed physiological observations are stored with their corresponding leverage multipliers for subsequent portfolio simulation.

### 3.2 Market-Stress Classification

The market-analysis module incorporates historical macroeconomic and financial-market observations from the Algorithmic Trading: Macro Stress & Asset Regimes dataset.

The implemented market-stress classification uses Bitcoin's 30-day rolling volatility as its primary indicator.

A market-panic indicator is constructed by comparing the rolling volatility observation with its sample mean:

$P_t = \begin{cases}
1, & \text{if } \sigma_{BTC,30d,t} > \overline{\sigma}_{BTC,30d} \\
0, & \text{otherwise}
\end{cases}$

where:

- $P_t$ denotes the market-panic indicator.
- $\sigma_{BTC,30d,t}$ denotes the 30-day rolling Bitcoin volatility.
- $\overline{\sigma}_{BTC,30d}$ denotes its sample mean.

This classification provides a simple market-regime indicator for examining how external volatility conditions can interact with the proposed biological circuit-breaker mechanism.

### 3.3 Adaptive Leverage-Control Mechanism

The central component of the framework is a rule-based leverage-control mechanism that converts physiological conditions into portfolio exposure restrictions.

The leverage multiplier is defined as:

$m(B_t) = \begin{cases}
1.0, & \text{No stress} \\
0.5, & \text{Interruption} \\
0.1, & \text{Time pressure}
\end{cases}$

The implemented backtest uses a baseline intended leverage of 10x. Executed leverage is therefore calculated as:

$L_t = L_{\max} \times m(B_t)$

where:

- $L_t$ denotes executed leverage.
- $L_{\max}$ denotes the baseline leverage of 10x.
- $m(B_t)$ denotes the physiological-condition multiplier.

Under this specification, the three experimental conditions correspond to:

| Risk state | Multiplier | Executed leverage |
|---|---:|---:|
| Nominal | 1.0 | 10x |
| Risk Dampening | 0.5 | 5x |
| Panic | 0.1 | 1x |

The dashboard also includes an interactive market-panic override. When the panic state is manually or automatically activated in the interface, the displayed leverage multiplier is restricted to 0.1, independently of the underlying physiological multiplier.

The mechanism therefore provides a configurable prototype for evaluating how predefined physiological and market-risk states can restrict portfolio exposure.

### 3.4 Portfolio Simulation and Quantitative Evaluation

A local backtesting module combines processed market observations with sampled physiological leverage multipliers.

The simulation uses up to 4,150 market observations and samples an equivalent number of physiological observations. Executed leverage is calculated using the baseline leverage and the assigned physiological multiplier.

Additional analytical modules explore:

- Physiological stress and leverage relationships.
- Rolling relationships between stress indicators and market conditions.
- Simulated loss-mitigation scenarios.
- Experience and sensitivity decay specifications.
- Slippage-adjusted portfolio-yield comparisons.

These modules provide exploratory visualizations and scenario-based evaluations of the proposed framework. They are intended to illustrate the behavior of the risk-control mechanism rather than establish validated investment performance or causal relationships between physiological stress and market outcomes.

---

## 4. System Architecture

The architecture is organized into four interconnected layers: telemetry processing, quantitative stress analysis, biological circuit-breaker logic, and interactive visualization.

### 4.1 Telemetry Ingestion and Processing

The first layer processes two distinct information streams:

- Physiological telemetry from the SWELL HRV dataset.
- Financial-market and macroeconomic indicators from the market-stress dataset.

The physiological processor extracts HRV-related variables and assigns leverage multipliers to experimental stress conditions. The market analyzer calculates the market-panic indicator using 30-day rolling Bitcoin volatility.

### 4.2 Quantitative Stress Analytics

The processed signals are used by the analytical modules to explore physiological and market-stress relationships, calculate rolling statistics, and construct alternative risk-control specifications.

### 4.3 Biological Circuit Breaker

The core leverage-control mechanism applies predefined physiological multipliers to a baseline leverage allocation. The backtesting engine evaluates the resulting leverage restrictions, while the transaction-logging module maintains local execution records.

### 4.4 Visualization and Interactive Dashboard

The final layer consists of visualization modules and a Streamlit-based interface. The dashboard provides controls for selecting circuit-breaker states and adjusting the baseline leverage multiplier. It also displays market volatility, market-panic status, executed leverage, backtest observations, and transaction-like logs.

### System Architecture Diagram

```mermaid
flowchart TD

    subgraph INPUT["1. Telemetry Ingestion"]
        A["SWELL HRV Dataset<br/>RMSSD · MEAN_RR · Condition"]
        B["Market Stress Dataset<br/>BTC · SPY · VIX · Macro Indicators"]
    end

    subgraph PROCESS["2. Signal Processing"]
        C["bio_processor.py<br/>Physiological Condition Mapping"]
        D["market_analyzer.py<br/>30-Day BTC Volatility"]
        E["Processed Biological Signals<br/>Leverage Multipliers"]
        F["Processed Market Signals<br/>Market-Panic Indicator"]
        A --> C --> E
        B --> D --> F
    end

    subgraph ANALYTICS["3. Quantitative Analytics"]
        G["correlation.py"]
        H["cortisol_beta.py"]
        I["analyzer.py"]
        J["rolling_prediction.py"]
        E --> G
        E --> H
        F --> G
        F --> H
        F --> I
        E --> J
    end

    subgraph CORE["4. Biological Circuit Breaker"]
        K["hormone.py<br/>Leverage-Control Logic"]
        L["loss_mitigation.py<br/>Scenario Analysis"]
        M["backtest_engine.py<br/>Portfolio Simulation"]
        E --> K
        F --> K
        G --> K
        H --> K
        I --> K
        J --> K
        K --> L
        K --> M
        M --> N[("Backtest Results")]
        K --> O[("Transaction Logs")]
    end

    subgraph OUTPUT["5. Visualization and Monitoring"]
        P["graph_1.py<br/>Avoided-Loss Scenarios"]
        Q["graph_2.py<br/>Experience-Decay Model"]
        R["graph_3.py<br/>Slippage-Adjusted Yield"]
        S["Streamlit Dashboard<br/>Interactive Risk Monitoring"]
        N --> P
        N --> Q
        N --> R
        N --> S
        O --> S
        K --> S
    end
```

*The diagram represents the intended analytical workflow. The current backtest pairs randomly sampled physiological records with the first available market observations by row position rather than matching them through a shared timestamp. The architecture is therefore a prototype workflow, not a synchronized live biometric trading system.*

---

## 5. Results and Analysis

The project generates a collection of analytical visualizations and interactive dashboard outputs to examine the behavior of the proposed biological circuit-breaker framework.

The selected figures focus on the relationship between physiological risk states, market volatility, and adaptive leverage restrictions.

### 5.1 Biological Circuit Breaker: Risk-State Transitions

The final analysis visualization illustrates the evolution of the market-panic indicator and leverage-control multiplier across the simulated observations.

The figure provides a visual representation of the system's predefined risk states and the associated leverage restrictions. It helps demonstrate how the proposed framework can translate changes in input conditions into different portfolio exposure limits.

![Biological Circuit Breaker Analysis]({{ '/assets/img/hrsp/final_analysis.png' | relative_url }})

### 5.2 Experience and Sensitivity Decay

The experience-decay visualization explores how alternative decay parameters can change the relative weighting assigned to historical stress exposure.

The figure is a conceptual extension of the broader framework, illustrating how a time-dependent risk-sensitivity specification could be incorporated into a more personalized portfolio-control mechanism.

![Experience and Sensitivity Decay]({{ '/assets/img/hrsp/graph_2_experience_decay.png' | relative_url }})

### 5.3 Interactive Portfolio Risk Monitoring

The Streamlit dashboard provides an interactive interface for monitoring the prototype's risk-control states.

It includes:

- Automatic and manually forced circuit-breaker modes.
- A configurable global maximum leverage setting.
- Market-panic and Bitcoin rolling-volatility indicators.
- System leverage multiplier and executed-leverage metrics.
- Historical backtest observations and local transaction-like logs.

The interface includes separate nominal and panic-state visualizations to demonstrate how the control settings change under different operating conditions.

![Nominal Portfolio State]({{ '/assets/img/hrsp/panic_nominal.png' | relative_url }})

![Active Biological Circuit Breaker State]({{ '/assets/img/hrsp/panic_active.png' | relative_url }})

---

## 6. Research Observations

The project provides a computational foundation for investigating the role of physiological information in automated portfolio risk management.

Four observations emerge from the implemented framework.

**1. Physiological Information as a Complementary Risk Input**

HRV-derived measurements and experimental stress-condition labels provide a potential source of information beyond conventional market indicators. The framework demonstrates how such information can be translated into predefined portfolio restrictions without requiring changes to the underlying market-data processing pipeline.

**2. Rule-Based Exposure Management**

The leverage-control mechanism demonstrates a transparent mapping between physiological conditions and permissible exposure. Its deterministic structure makes the resulting risk states interpretable and allows alternative leverage policies to be explored through simulation.

**3. Interaction Between Internal and External Risk Conditions**

The framework considers physiological stress and market volatility as distinct inputs to portfolio risk management. This motivates further investigation into whether biometric information can provide incremental information beyond market-based risk indicators. The current experiments do not establish that incremental predictive value because the physiological and market observations are not timestamp-aligned.

**4. Scope for Wearable-Integrated Portfolio Controls**

The prototype establishes a basis for future development involving continuous wearable telemetry, more granular HRV-derived stress estimation, synchronized physiological and financial observations, and empirically calibrated leverage policies.

Future research should prioritize timestamp-aligned data integration, out-of-sample evaluation, consistent leverage accounting, and realistic transaction-cost and portfolio-return modeling. Direct hormonal measurements would also be required to test the proposed testosterone- and cortisol-related mechanisms.

Overall, the project presents a **Biological Circuit Breaker for physiology-aware portfolio risk management**: a computational proof of concept exploring how physiological stress indicators could complement conventional financial risk controls and support adaptive exposure management.

---
