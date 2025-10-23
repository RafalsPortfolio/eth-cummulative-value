# eth-cummulative-value
Fetch cummulative value from specific addres

---

# Code Analysis – Ethereum Address Balance Chart

## Description

This Python script connects to the **Etherscan API** to retrieve the ETH transaction history of a given Ethereum address.  
It then calculates how the ETH balance changed over time and plots a graph showing these changes.

---

## How the Code Works (Step by Step)

1. **Connects to the Etherscan API**  
   The script fetches all ETH transactions for a specific address (incoming and outgoing transfers).

2. **Calculates the Balance**  
   For each transaction:
   - Adds the amount of ETH received by the address.  
   - Subtracts the amount of ETH sent, plus the gas cost.

3. **Builds a Balance History**  
   The script records how much ETH was held after each transaction and associates these values with timestamps.

4. **Plots the Graph**  
   Using `matplotlib`, the script plots a graph showing balance changes over time.  
   - X-axis: time  
   - Y-axis: ETH balance

---

## What the Chart Shows

- When the address **receives ETH** → the line goes up.  
- When the address **sends ETH** → the line goes down.  
- When **gas fees** are paid → small downward dips appear.  

In short, it visualizes how the ETH balance of the address changes over time.

---

## What the Code Does **Not** Do

- It does **not** analyze ERC-20 tokens (e.g., USDT, DAI, DAO).  
- It does **not** show the portfolio value in USD.  
- It does **not** calculate profits or losses.  
- It does **not** identify projects or contracts – it works only with raw ETH data.

---

## Possible Use Cases

### 1. Ethereum Address History Analysis  
See how an address’s ETH balance has changed, when deposits or withdrawals occurred, and how active the address is.

### 2. Tracking ETH Flow in Projects or Contracts  
Check whether a project (like a DAO, staking contract, or launchpad) receives or sends ETH at certain times.

### 3. Blockchain Data Visualization  
Useful for analytics dashboards or research presentations showing wallet activity visually.

### 4. Investigating Suspicious Addresses  
Helps identify unusual ETH movements — large inflows or outflows may indicate significant events or risks.

### 5. Basis for Further Analysis  
This code can be extended to include:
- Historical USD price conversion,  
- ERC-20 token tracking,  
- Full portfolio value over time.

---

## Summary

| Feature | Description |
|----------|-------------|
| ETH balance history | Shows how the address balance changed over time |
| Balance chart | Visual trend of deposits and withdrawals |
| ETH transactions | Tracks incoming and outgoing transfers |
| Gas cost tracking | Deducted from the balance |
| ERC-20 tokens | Not included – only ETH is analyzed |

---

