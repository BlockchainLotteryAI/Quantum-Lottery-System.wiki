
---

### 8. **FAQ** Page

**Content to copy:**

```markdown
# Frequently Asked Questions

### General

**Q: How is this different from a normal online lottery?**
A: Traditional lotteries use centralized servers where the operator could potentially manipulate the outcome. Our system runs on a public blockchain with verifiable quantum randomness, making it transparent and tamper-proof.

**Q: What is "Provably Fair"?**
A: It's a system where you, the user, have the cryptographic proof to verify that each draw was random and fair, and that the operator could not have cheated.

### Technical

**Q: Which quantum RNG API do you use?**
A: The system is designed to be adaptable. Initial development and testing may use a reputable source like the Australian National University (ANU) QRNG API. The architecture allows for integration with other quantum services.

**Q: Why is the AI component off-chain?**
A: Running complex AI algorithms on-chain is extremely expensive and technically limited. The off-chain AI acts as an independent, transparent auditor. Its findings and logs are committed on-chain for public verification.

### Usage

**Q: How do I verify that a draw was fair?**
A: The frontend will provide a verification tool. You will be able to input the draw transaction ID and the quantum proof to cryptographically confirm the result was generated correctly from the quantum seed.

**Q: What cryptocurrencies can I use?**
A: Initially, the system will support ETH on Ethereum and its testnets. Support for other tokens and chains is planned for the future.