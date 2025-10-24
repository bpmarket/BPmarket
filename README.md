

🪙 BP.market — Decentralized Prediction Market Platform

BP.market is a decentralized prediction market platform built on the Binance Smart Chain (BSC).
It enables users to trade on the outcomes of real-world events — from politics and sports to crypto trends and technology — in an open, transparent, and efficient environment.

⸻

🌐 Overview

BP.market allows anyone to create, trade, and earn from event-based markets using blockchain technology.
Market prices reflect collective crowd expectations, rewarding users when their predictions prove correct.

🔧 Core Features

🎯 Prediction Market Trading
	•	Users can trade tokens representing different outcomes of real-world events.
	•	Market prices dynamically adjust based on supply and demand using an Automated Market Maker (AMM) model.
	•	Rewards are distributed automatically once event outcomes are confirmed.

🧩 User-Created Markets & Revenue Sharing
	•	Anyone can create their own market for topics they care about.
	•	Market creators receive a revenue share from trading fees generated in their markets.
	•	Encourages a community-driven ecosystem where users both contribute and earn.

🕹 Centralized Oracle Resolution
	•	Uses a centralized oracle system for fast and accurate result verification.
	•	Ensures minimal disputes and faster settlement cycles compared to decentralized oracle setups.

⚡ Low Fees & High Performance
	•	Built on BSC, leveraging its low gas fees and high transaction throughput for efficient trading.

⸻

💡 Key Advantages

Advantage	Description
Efficiency & Reliability	Centralized oracle ensures quick and accurate market resolution.
Transparency	All trades, markets, and transactions are recorded on-chain and verifiable.
Community-Driven Growth	Users can create and manage their own markets, earning revenue shares.
Versatile Use Cases	Supports markets in politics, sports, finance, technology, and entertainment.


⸻

🧮 AMM Algorithm Overview

The platform’s Automated Market Maker (AMM) is implemented in JavaScript and is responsible for maintaining market balance and pricing tokens dynamically.

Core AMM functionalities include:
	•– calculates real-time token prices based on liquidity pools.
	•– determines how much users pay for a given number of tokens.
	•– calculates how much users earn when selling tokens.
	•– estimates how many tokens a user can buy with a given amount.

All calculations ensure price stability and mathematical fairness using logarithmic depth functions.

⸻

⚙️ Backend Overview

The backend provides APIs and services for:

1. Market & Event Management
	•	Fetch market and event lists.
	•	View detailed market information.
	•	Retrieve trending and high-volume markets.

2. Trading Operations
	•	Calculate buy/sell prices in real time.
	•	Execute buy/sell transactions via smart contract logic (through AMM).
	•	Update user balances, pools, and transaction histories.

3. Admin Operations
	•	Initialize new prediction projects.
	•	Create market options and initialize liquidity pools.
	•	Manage settlement and result resolution.

4. Data Services
	•	Provides K-line (candlestick) data for historical price visualization.
	•	Supports InfluxDB for tracking trading activity over time.

⸻

🚀 Vision

To build a community-driven, data-accurate, and efficient prediction market ecosystem
where everyone can express beliefs through markets, discover collective intelligence,
and share the rewards of truthful outcomes.

⸻

📦 Tech Stack
	•	Blockchain: Binance Smart Chain (BSC)
	•	Backend: Node.js + Express
	•	Database: MySQL / InfluxDB (for time-series data)
	•	Frontend : Vue / React (modular integration ready)
	•	Deployment: Docker / Nginx

⸻

⚠️ Disclaimer

This repository provides backend logic and documentation for BP.market’s prediction framework.
It does not include production configurations, API credentials, or oracle resolution secrets.
All interfaces shown are for illustrative and development purposes only.

⸻

📜 License

This project is licensed under the MIT License — feel free to use and modify with attribution.

⸻
