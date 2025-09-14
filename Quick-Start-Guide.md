# Quick Start Guide

This guide will help you get the Quantum Lottery System running on your local machine for development and testing purposes.

## Prerequisites
Before you begin, ensure you have the following installed:
*   **Node.js** (v18 or higher) & **npm**
*   **Git**
*   A code editor like VS Code.

## Steps to Run

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/BlockchainLotteryAI/Quantum-Lottery-System.git
    cd Quantum-Lottery-System
    ```

2.  **Install Dependencies**
    ```bash
    npm install
    ```

3.  **Set Up Environment Variables**
    ```bash
    # Copy the example environment file
    cp .env.example .env
    ```
    Open the new `.env` file and add your configuration (e.g., a testnet RPC URL).

4.  **Compile Smart Contracts**
    ```bash
    npx hardhat compile
    ```

5.  **Run a Local Blockchain**
    ```bash
    npx hardhat node
    ```
    This will start a local Ethereum network. Keep this terminal running.

6.  **Deploy Contracts (in a new terminal)**
    ```bash
    npx hardhat run scripts/deploy.js --network localhost
    ```

7.  **Run Tests**
    ```bash
    npx hardhat test
    ```

Congratulations! You now have a local development environment running.