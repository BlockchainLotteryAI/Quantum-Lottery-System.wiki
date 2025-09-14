# Theory & Concept

## The Problem with Traditional Randomness
Most digital systems, including traditional blockchain lotteries, use Pseudo-Random Number Generators (PRNGs). These algorithms generate sequences that only *appear* random but are actually deterministic. If someone knows the seed value and the algorithm, they can predict the outcome, compromising fairness.

## The Quantum Solution: True Randomness
Our system leverages **Quantum Random Number Generation (QRNG)**. Quantum mechanics is fundamentally probabilistic. We use measurements of quantum phenomena (e.g., photon behavior) to generate entropy that is **truly random, unpredictable, and verifiable**.

### Key Principles:
*   **Inherent Uncertainty:** The outcome of a quantum measurement is not determined until it is observed, making it impossible to predict.
*   **Verifiability:** Users can cryptographically verify that the random number was generated from the claimed quantum source and was not tampered with.

## Provably Fair on the Blockchain
"Provably Fair" is a concept where users can independently verify the fairness of each lottery draw.

### How It Works:
1.  **Commitment:** The smart contract commits to a secret seed (or receives a quantum value) *before* tickets are sold.
2.  **Revelation:** After the ticket sale closes, the contract reveals the seed or uses the quantum value to perform the draw.
3.  **Verification:** Anyone can use the revealed seed, the quantum proof, and the public ticket data to re-run the draw algorithm and confirm the result matches the on-chain outcome.

This transparency eliminates fraud and builds trust, as the operator cannot manipulate the result after seeing the tickets purchased.