---
layout: page
title: Decentralized Biometric Identity (DID) Framework
description: A privacy-preserving decentralized identity framework integrating FaceNet-based biometric verification, cryptographic identity tokens, zero-knowledge proofs, and threshold-based key recovery, alongside neural-network-based fraud detection.
img: assets/img/did.jpg
importance: 1
category: computational-research
related_publications: true
---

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
