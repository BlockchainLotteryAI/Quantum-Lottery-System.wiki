# API Reference

## Smart Contract Methods

### buyTicket(uint256 lotteryId)
Allows a user to purchase a ticket for a specified lottery.

*   **Parameters:** `lotteryId` - The ID of the active lottery.
*   **Payable:** Must send the correct ticket price in ETH.
*   **Emits:** `TicketPurchased(user, lotteryId, ticketNumber)`

### drawWinner(uint256 lotteryId, uint256 quantumRandomNumber)
Called by the owner/oracle to execute the draw using a verified quantum random number.

*   **Parameters:**
    *   `lotteryId` - The ID of the lottery to draw.
    *   `quantumRandomNumber` - The random number provided by the quantum oracle.
*   **Restricted:** Typically callable only by a designated oracle address.
*   **Emits:** `WinnerDrawn(lotteryId, winningTicket, winningAmount)`

### claimPrize(uint256 lotteryId)
Allows the winner of a lottery to claim their prize.

*   **Parameters:** `lotteryId` - The ID of the lottery won.
*   **Emits:** `PrizeClaimed(winner, lotteryId, amount)`

## Events

### TicketPurchased
Emitted when a user buys a ticket.
```solidity
event TicketPurchased(address indexed user, uint256 indexed lotteryId, uint256 ticketNumber);