# 🚀 Crypto Firehose: Real-Time Data Ingestion System

**Learning Project: Production Engineering**

This project is a Proof-of-Concept (PoC) demonstrating how to handle high-frequency data (like cryptocurrency prices) without crashing your database or freezing your user interface.

## 🧠 The Concept (Why build this?)
Most beginners build apps that fetch data once (Request/Response). This system handles a **Stream** (Firehose) of data that never stops.

To survive the "firehose," we separate concerns:
1.  **Ingestor:** Catches the water (Data) quickly.
2.  **Broker (Redis):** Holds the water temporarily.
3.  **Worker:** Bottles the water (Saves to DB) carefully.
4.  **Server:** Serves the water to customers (Frontend) instantly.

## 🛠 Tech Stack
* **Runtime:** Node.js (JavaScript)
* **Database:** PostgreSQL (with TimescaleDB extension for time-series data)
* **Cache/Broker:** Redis
* **Containerization:** Docker & Docker Compose
* **Frontend:** React (Vite)

---

## 📂 Project Structure
We will build this incrementally.

```text
/crypto-firehose
├── /ingestor         # Service 1: Connects to Binance WebSocket
├── /server           # Service 2: Socket.io server for Frontend
├── /worker           # Service 3: Batches data and writes to SQL
├── /frontend         # Service 4: React Dashboard
├── docker-compose.yml # Infrastructure (Redis + SQL)
└── package.json      # Dependencies
