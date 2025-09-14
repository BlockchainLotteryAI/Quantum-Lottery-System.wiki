# System Architecture

The system is designed with a modular architecture for security, transparency, and scalability.

```mermaid
graph TB
    subgraph "External Inputs"
        QRNG[Quantum RNG API<br/>Source of Entropy]
    end

    subgraph "Blockchain Layer (EVM)"
        SC[Smart Contract<br/>Core Lottery Logic]
        SC -->|Records State| BC[(Blockchain Ledger)]
    end

    subgraph "Off-Chain Components"
        AI[AI Engine<br/>Analysis & Monitoring]
        FE[Frontend DApp<br/>User Interface]
        BE[Backend Service<br/>QRNG Fetching]
    end

    User[User] -->|Interacts via| FE
    FE -->|Buys Ticket| SC
    BE -->|Fetches Quantum Entropy| QRNG
    BE -->|Submits to Draw| SC
    SC -->|Emit Event| AI
    AI -->|Logs Analysis| BC
    SC -->|Payout| User