---
layout: page
title: Decentralized Biometric Identity (DID) Framework
description: A privacy-preserving decentralized identity framework integrating FaceNet-based biometric verification, cryptographic identity tokens, zero-knowledge proofs, and threshold-based key recovery, alongside neural-network-based fraud detection.
img: assets/img/did.jpg
importance: 1
category: computational-research
repository: https://github.com/pikum06/biometric-did-engine
---


{% if page.repository %}
<p class="project-repository-link">
  <a href="{{ page.repository }}" target="_blank" rel="noopener noreferrer">
    <i class="fab fa-github"></i> View Source Code on GitHub
  </a>
</p>
{% endif %}


## Project Overview

Decentralized blockchain networks enable individuals to participate in financial ecosystems through pseudonymous wallet addresses. However, the absence of reliable human-level identity verification creates a fundamental challenge: a single individual can control multiple wallets, making it difficult to distinguish unique market participants from entities operating through several pseudonymous identities.

This identity fragmentation can complicate the measurement of market concentration, participant activity, and large-holder behaviour. For example, an individual controlling multiple wallets may appear as several independent market participants, potentially distorting empirical assessments of trading activity and market structure.

This project proposes a privacy-preserving Decentralized Identity (DID) framework that combines biometric-based human verification with cryptographic identity mechanisms. The proposed architecture aims to associate multiple blockchain wallet addresses with a unique, verified human identity through an off-chain identity layer, without publicly disclosing the individual's name or raw biometric information.

The framework is designed to support identity association across decentralized ecosystems, including networks such as Bitcoin and Ethereum. Its underlying concept is to use a hardware-secured cryptographic representation of biometric information to establish human uniqueness while preserving the pseudonymous nature of blockchain participation.

A proof of concept supports selected components of the proposed framework, including biometric verification and cryptographic identity mechanisms. The broader architecture remains a proposed design intended to explore how privacy-preserving identity resolution could improve the empirical measurement of decentralized market concentration, wallet ownership patterns, and whale behaviour.

---

## Research Objectives

The project is guided by the following objectives:

1. **Establish Human-Level Identity Uniqueness:** Develop a framework for distinguishing unique human participants from multiple pseudonymous wallet addresses operating across decentralized networks.

2. **Preserve Biometric Privacy:** Explore biometric-based identity verification using hardware-secured cryptographic representations, avoiding the public disclosure of raw biometric information or personally identifiable data.

3. **Enable Cryptographic Identity Association:** Design cryptographic identity mechanisms that can associate multiple wallet addresses with a common verified human identity while preserving user pseudonymity.

4. **Explore Cross-Chain Identity Resolution:** Develop an architectural approach for associating identities across blockchain ecosystems, including Bitcoin and Ethereum, without requiring users to disclose their real-world identities publicly.

5. **Improve Decentralized Market Measurement:** Investigate how human-level identity resolution could support more accurate measurement of market concentration, participant distribution, and large-holder behavior in decentralized financial markets.

---

## 3. Methodology

The proof of concept follows a risk-adaptive biometric verification pipeline that combines transaction-level behavioural risk assessment, facial identity verification, cryptographic identity derivation, and an off-chain proof-generation workflow. The system is implemented as a modular Streamlit application, with separate components handling model initialization, transaction scoring, image processing, cryptographic operations, and network integration.

### 3.1 Behavioural Risk Assessment

The authentication workflow begins with a transaction-level risk assessment. A pre-trained TensorFlow/Keras neural network evaluates a selected transaction using a 30-dimensional feature vector extracted from the transaction dataset.

The resulting risk score determines whether additional identity verification is required. Transactions below the configured risk threshold of 0.30 follow a low-risk pathway and are provisionally pre-approved by the application. Transactions with a risk score equal to or above 0.30 trigger an additional biometric verification challenge.

This conditional authentication mechanism is intended to reduce unnecessary verification for routine transactions while introducing additional identity checks when elevated behavioural risk is detected.

### 3.2 Biometric Image Processing and Identity Verification

For transactions requiring additional verification, the application captures a live facial image and compares it against a stored reference identity profile.

The live image undergoes preprocessing using Contrast Limited Adaptive Histogram Equalization (CLAHE) in the LAB colour space. The procedure enhances local contrast in the luminance channel, using a clip limit of 3.0 and an 8 × 8 tile grid, to reduce the effect of variations in ambient lighting.

Both the live and reference images are resized to 160 × 160 pixels and processed using a FaceNet embedding model. The resulting 512-dimensional feature representations are compared using cosine distance to determine biometric similarity.

Identity verification is accepted when the computed cosine distance falls below the configured threshold of 0.60. A distance equal to or above this threshold results in an identity-mismatch outcome.

### 3.3 Cryptographic Identity Salting and Key Derivation

Following biometric processing, the proof of concept applies an HMAC-SHA256-based salting mechanism to the live biometric embedding.

The embedding is converted into a byte representation and combined with a device identifier to generate a master cryptographic salt. This operation is implemented in a local software-based TEE simulation.

Purpose-specific HMAC-SHA256 operations are then used to derive separate outputs for two cryptographic key domains:

- Solana Ed25519
- Ethereum-compatible EVM SECP256k1

The use of distinct purpose strings separates the derivation paths associated with the two blockchain ecosystems. This component demonstrates a proof-of-concept approach to deterministic, purpose-separated cryptographic identity derivation.

### 3.4 Off-Chain Zero-Knowledge Proof Workflow

The cryptographic pipeline also includes an interface for off-chain zero-knowledge proof generation using the Noir/Nargo command-line toolchain.

The implementation prepares witness inputs from the live and stored biometric embeddings, converts the feature vectors into scaled integer representations, and writes the inputs to a Prover.toml file. The Nargo CLI is then invoked to attempt proof generation.

The intended purpose of this component is to explore how biometric identity verification and cryptographic commitments can be represented through an off-chain attestation mechanism without publicly disclosing the underlying biometric information.

The application also includes a structured fallback response when the external proof-generation process is unavailable. Consequently, successful cryptographic proof generation is conditional on the availability and successful execution of the required Noir circuit and proving environment.

### 3.5 Blockchain Network Integration

The final stage of the proof-of-concept workflow includes an interface with Solana Devnet. The network module queries the Solana JSON-RPC endpoint for a finalized blockhash and constructs a corresponding Solana Explorer address.

This component demonstrates network connectivity and the integration point intended for subsequent on-chain identity verification and settlement operations.

---

## 4. System Architecture

The proposed framework is organized into interconnected components covering behavioural risk assessment, biometric verification, cryptographic identity processing, and decentralized network integration.

The proof-of-concept application implements the following execution sequence: 

![Decentralized Biometric Identity Framework Architecture]({{ '/assets/img/project_1/mermaid-diagram.png' | relative_url }})

---

## 5. Results & Analysis

The proof of concept demonstrates the proposed framework through a series of application-level scenarios. These outcomes illustrate how behavioural risk classification, adaptive biometric verification, and privacy-preserving identity mechanisms can operate within a unified decentralized identity workflow.

### 5.1 System Initialization

![System Initialization](https://raw.githubusercontent.com/pikum06/biometric-did-engine/main/dashboard_outcomes/Picture1.png)

The application begins with an initialization interface that prepares the system for transaction assessment and subsequent identity verification. This establishes the operational starting point for the proof-of-concept demonstration.

### 5.2 Low-Risk Transaction: Pre-Approval

![Low-Risk Approval](https://raw.githubusercontent.com/pikum06/biometric-did-engine/main/dashboard_outcomes/Picture2.png)

In the low-risk scenario, the application classifies the transaction as suitable for provisional approval without initiating an additional biometric challenge.

This demonstrates the framework's risk-adaptive approach: routine transactions can proceed through a lower-friction authentication pathway, avoiding unnecessary identity verification.

### 5.3 Elevated-Risk Transaction: Adaptive Verification

![High-Risk Verification](https://raw.githubusercontent.com/pikum06/biometric-did-engine/main/dashboard_outcomes/Picture3.png)

In the elevated-risk scenario, the application initiates an additional biometric verification challenge.

The demonstration illustrates how transaction-level risk assessment can determine when an additional identity check is required, introducing a human-level verification layer into the transaction workflow.

### 5.4 Successful Biometric Identity Matching

The successful verification scenario demonstrates the comparison of a live biometric input against an enrolled reference identity.

Following a successful match, the application displays an identity-confirmation outcome alongside the associated cryptographic identity and attestation interface.

This demonstrates the intended relationship between biometric identity verification and privacy-preserving identity association.

### 5.5 Identity Mismatch and Rejection

![Identity Mismatch](https://raw.githubusercontent.com/pikum06/biometric-did-engine/main/dashboard_outcomes/Picture4.png)

The mismatch scenario demonstrates the framework's ability to reject an unsuccessful biometric verification attempt.

When the submitted biometric input does not correspond to the enrolled identity, the application displays an identity-mismatch outcome and prevents the verification workflow from proceeding as a successful identity confirmation.

This scenario illustrates the potential of human-level identity verification to strengthen protection against impersonation and multiple-identity abuse in decentralized environments.

### 5.6 Overall Analysis

The demonstrated scenarios establish three central properties of the proposed framework:

1. **Risk Adaptivity:** Additional identity verification is conditional on the assessed transaction risk rather than being imposed uniformly on all transactions.
2. **Identity Assurance:** Biometric matching and mismatch scenarios demonstrate the ability to distinguish successful and unsuccessful identity verification attempts.
3. **Privacy-Preserving Identity Resolution:** The proof of concept explores the integration of biometric verification with cryptographic identity and decentralized attestation mechanisms.

Taken together, these demonstrations provide an initial proof of concept for connecting behavioural risk assessment with human-level identity verification in decentralized financial systems.

The results represent functional demonstrations of selected system capabilities rather than a comprehensive evaluation of security, accuracy, scalability, or production readiness.

---

## 6. Research Contributions

The project contributes a proposed framework and an integrated proof of concept exploring the intersection of biometric identity verification, privacy-preserving cryptographic mechanisms, and decentralized financial systems.

The principal contributions are:

6.1. **Risk-Adaptive Identity Verification:** A conditional authentication workflow that combines transaction-level behavioral risk scoring with biometric verification, introducing additional identity checks when the configured risk threshold is reached.

6.2. **Biometric Identity Processing:** Integration of CLAHE-based image normalization and FaceNet-derived facial embeddings for similarity-based identity verification.

6.3. **Purpose-Separated Cryptographic Identity Derivation:** A proof-of-concept HMAC-SHA256 mechanism that derives distinct outputs for Solana and EVM-compatible cryptographic domains from a common biometric-derived master salt.

6.4. **Privacy-Preserving Attestation Workflow:** An interface for preparing biometric witness inputs and invoking an off-chain Noir/Nargo proving process, exploring the use of zero-knowledge techniques in decentralized identity verification.

6.5. **Human-Level Identity Resolution for Decentralized Markets:** A broader architectural proposal for associating multiple pseudonymous wallet identities with unique human participants, with potential applications in measuring decentralized market concentration, participant distribution, and large-holder behaviour.

---

### Hackathon Participation

**Colosseum — Crypto World's Fair (Fall 2026)**  
Submitted *Biometric DID Engine*, an open-source hardware-enclosed biometric key derivation framework, in the Security Tools category.

The submission explored privacy-preserving biometric identity verification using Trusted Execution Environments, deterministic key derivation, and Solana/EVM integration.

- **Event:** Crypto World's Fair, Fall 2026
- **Platform:** Colosseum
- **Category:** Security Tools
- **Project:** [Biometric DID Engine](https://github.com/pikum06/biometric-did-engine)
- **Submission:** [View submission](https://colosseum.com/arena/projects/13661/submission)
