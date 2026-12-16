---
layout: page
title: GNN-Powered Real-Time Smart Contract Auditor
description: A prototype auditing framework for Solana smart contracts that converts compiled BPF bytecode into graph representations and explores Graph Neural Networks for automated assessment of potentially vulnerable contract structures.
img: assets/img/gnn.jpg
importance: 3
category: computational-research
repository: https://github.com/pikum06/gnn-smart-contract-auditor-demo
---

{% if page.repository %}
<p class="project-repository-link">
  <a href="{{ page.repository }}" target="_blank" rel="noopener noreferrer">
    <i class="fab fa-github"></i> View Source Code on GitHub
  </a>
</p>
{% endif %}


## 1. Project Overview

Smart contracts are fundamental to decentralized finance (DeFi), enabling automated financial transactions, lending, asset management, and other blockchain-based applications. However, vulnerabilities in contract logic, privileged access mechanisms, and external interactions can expose users to substantial financial risks.

This project develops a computational framework for assessing smart-contract security through structural analysis and automated risk evaluation. The proposed architecture combines static vulnerability screening with a more advanced binary-to-graph analysis pipeline designed to examine the internal structure and control-flow relationships of compiled smart-contract programs.

The framework also incorporates an on-chain safety registry intended to preserve audit outcomes and support transparent access to contract security information.

The central research motivation is to move beyond conventional developer-oriented auditing workflows toward a more accessible security-assessment layer that can eventually support wallet-integrated risk evaluation before users authorize transactions.

---

## 2. Research Objectives

The project investigates how computational methods and graph-based representations can improve the identification and assessment of potentially vulnerable smart-contract structures.

The principal objectives are:

- **Automated vulnerability screening:** Develop a programmatic mechanism to identify potentially dangerous code patterns, including contract destruction operations, privileged minting functions, centralized ownership controls, and low-level external calls.
- **Structural contract representation:** Investigate the transformation of compiled Berkeley Packet Filter (BPF) bytecode into directed graph representations to capture program structure and control-flow relationships.
- **Graph-based risk assessment:** Explore Graph Neural Network (GNN) architectures for evaluating structural characteristics associated with potentially vulnerable smart-contract implementations.
- **Transparent audit records:** Design an on-chain safety registry using the Solana Anchor framework to record and retrieve contract-audit outcomes.
- **Blockchain connectivity:** Establish the infrastructure required for communication with blockchain nodes and the integration of security-assessment workflows with decentralized applications.

---

## 3. Methodology

The framework is organized around four complementary methodological components.

### 3.1 Static Vulnerability Screening

The publicly available demonstration includes a Python-based static scanner that examines Solidity source code using regular-expression-based vulnerability patterns.

The scanner initializes each contract with a baseline score of 100 and applies predefined deductions when specified patterns are detected.

The implemented scoring mechanism is:

$$
S = \max\left(0,\;100-\sum_{i=1}^{n}w_i I_i\right)
$$

where:

- \(S\) denotes the resulting heuristic security score.
- \(w_i\) represents the predefined deduction associated with vulnerability pattern \(i\).
- \(I_i\) is an indicator equal to 1 when the corresponding pattern is detected and 0 otherwise.
- \(n\) denotes the number of vulnerability categories examined.

The publicly implemented detection categories are:

| Vulnerability category | Detection pattern | Score deduction |
|---|---|---:|
| Contract destruction | `selfdestruct()` | 40 |
| Potential hidden minting | Functions containing `mint` in their names | 25 |
| Ownership centralization | `onlyOwner` or owner-based authorization checks | 10 |
| External calls | `.call{}` or `delegatecall` | 20 |

The scanner also records descriptive findings and the number of matches identified for each category.

This component provides an interpretable baseline for preliminary code inspection. Its output is a heuristic score rather than a statistically calibrated probability of contract safety.

### 3.2 Binary-to-Graph Structural Analysis

The proposed advanced research pipeline investigates the analysis of compiled Solana smart-contract programs at the binary level.

Rather than relying exclusively on source-code patterns, the approach transforms compiled BPF bytecode into directed graph representations using NetworkX.

These representations are intended to capture structural relationships and program-flow characteristics that may not be apparent through simple textual inspection.

The resulting graph representation provides the input structure for the proposed graph-based risk-assessment component.

The underlying BPF-to-graph extraction engine is maintained in a private repository and is not included in the public demonstration.

### 3.3 Graph Neural Network-Based Risk Assessment

The advanced architecture explores TensorFlow-GNN for automated assessment of contract structures represented as directed graphs.

The research direction is to investigate whether graph-level structural information can help identify potentially vulnerable implementation patterns and produce contract-risk assessments.

This approach is intended to extend conventional static screening by considering relationships between program components rather than treating individual code patterns in isolation.

The TensorFlow-GNN training pipeline is maintained separately from the public demonstration repository.

### 3.4 Blockchain Connectivity and Safety Registry

The framework incorporates two blockchain-facing components.

First, a Web3 connectivity module provides an interface for testing communication with an Ethereum node through an RPC endpoint.

Second, the repository documents a Solana-based safety registry developed using the Anchor framework. The registry is designed to record and retrieve audit outcomes through on-chain state.

Together, these components establish the proposed connection between computational security assessment, blockchain infrastructure, and persistent audit records.

---

## 4. System Architecture

The framework is organized into three principal layers: contract analysis, structural risk assessment, and blockchain-based audit recording.

### 4.1 Architecture Workflow

**Layer 1 — Contract Input and Screening**

- Smart-contract source code is supplied to the public demonstration scanner.
- The scanner evaluates predefined vulnerability patterns.
- A heuristic score and corresponding findings are generated.

**Layer 2 — Advanced Structural Analysis**

- Compiled BPF bytecode is processed by the proposed binary-to-graph extraction engine.
- NetworkX directed graphs represent program structure and control-flow relationships.
- The graph representation is intended for subsequent TensorFlow-GNN-based risk assessment.

**Layer 3 — Blockchain Integration**

- Web3 infrastructure provides blockchain-node connectivity.
- The Solana Anchor safety registry provides the proposed mechanism for recording and retrieving audit outcomes.
- On-chain records are intended to support transparent access to previously generated security assessments.

The public repository contains the demonstration scanner, sample Solidity contract, connectivity test, and registry project structure. The advanced graph-extraction engine, GNN training pipeline, and registry implementation are maintained separately.

The following diagram illustrates the proposed architecture of the smart-contract auditing framework.

![GNN Smart Contract Auditor Architecture]({{ '/assets/img/mermaid-diagram-gnn.png' | relative_url }})

## 5. Implementation and Demonstration

The public demonstration repository provides an initial implementation of the security-assessment workflow.

### 5.1 AI Risk Engine

In this step, the module implements the static vulnerability-screening mechanism.

It reads a Solidity source file, evaluates the predefined detection patterns, calculates the resulting heuristic score, and produces descriptive audit findings.

The repository also includes `malicious_sample.sol`, which serves as a sample contract for security-testing purposes.

### 5.2 Blockchain Connectivity

In this module module uses Web3.py to establish an RPC connection with Ethereum Mainnet.

When connectivity is successful, the script retrieves and displays the latest block number, providing a basic test of blockchain-node communication.

### 5.3 Solana Safety Registry

The repository includes a Solana Anchor project structure for the proposed safety registry.

The registry is intended to provide an on-chain mechanism for storing and querying audit outcomes, extending the framework beyond local code inspection toward persistent security information.

### 5.4 Implementation Stack

| Component | Technology |
|---|---|
| Static vulnerability screening | Python, Regular Expressions |
| Contract structural representation | NetworkX |
| Graph-based risk assessment | TensorFlow-GNN |
| Compiled program analysis | Solana BPF |
| Blockchain connectivity | Web3.py |
| On-chain safety registry | Rust, Solana, Anchor |

---

## 6. Research Observations and Limitations

The project explores a transition from conventional pattern-based smart-contract inspection toward structural and graph-based security assessment.

Several observations emerge from the current architecture:

1. **Limitations of pattern-based screening:** Static pattern matching provides an interpretable first layer of inspection, but it cannot establish the absence of vulnerabilities or fully capture complex interactions between contract functions.

2. **Importance of structural information:** Representing compiled programs as directed graphs offers a potential way to examine control-flow relationships and structural characteristics beyond individual source-code patterns.

3. **Potential of graph-based learning:** GNN-based methods provide a research direction for evaluating relationships within contract structures. Their effectiveness, however, depends on appropriate training data, vulnerability labels, model evaluation, and out-of-sample validation.

4. **Audit transparency:** An on-chain safety registry could provide a persistent and accessible record of security-assessment outcomes, supporting downstream applications that need to retrieve contract-risk information.

**Scope and limitations:** The public repository currently demonstrates heuristic source-code screening and basic blockchain connectivity. The advanced BPF-to-graph extraction engine, TensorFlow-GNN training pipeline, and full registry implementation are maintained privately. The public scanner's heuristic score should not be interpreted as a comprehensive security audit or a calibrated measure of exploit probability. Further work is required to validate the graph-based approach against labeled vulnerability datasets, benchmark detection performance, and evaluate its integration into wallet-level transaction workflows.

---

The broader research objective is to investigate how graph-based computational analysis and blockchain-native audit records can contribute to more accessible and structurally informed smart-contract risk 
assessment.
