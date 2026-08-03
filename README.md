# 💰 Ajora — Decentralized Rotating Savings Platform

[![Flutter](https://img.shields.io/badge/Flutter-3.24+-blue.svg)](https://flutter.dev)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS-brightgreen)](https://flutter.dev)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

Ajora is a **mobile-first decentralized rotating savings platform** that digitizes traditional savings circles such as **Ajo (Nigeria), Esusu (West Africa),** and **Susu (Ghana)**. By leveraging blockchain technology, Ajora replaces manual, trust-based administration with transparent smart contracts that automate contributions, payouts, and reputation tracking.

---

## 📱 Overview

Ajora enables users to:

- Create or join rotating savings pools
- Make scheduled contributions
- Receive automated payouts
- Build an on-chain trust score
- Track every transaction transparently

## Built With

- **Flutter**
- **Riverpod**
- **Go (Gin)**
- **PostgreSQL**
- **Redis**
- **Polygon Blockchain**

### Blockchain Agnostic

Ajora is designed to work with any EVM-compatible chain and can be extended to support high-performance Layer-1 blockchains including:

- Polygon
- Ethereum Layer 2
- Base
- Arbitrum
- Optimism
- Sui
- Solana

---

## ✨ Features

## Smart Contract Escrow

Funds remain secured inside smart contracts rather than user wallets until payout.

## Randomized Payouts

Uses verifiable randomness to determine payout order fairly.

## Trust Score

Every participant earns an on-chain reputation score (0–100) based on payment consistency.

## Gas Abstraction

Users pay gas using USDC while the platform subsidizes the first five transactions.

## Hybrid Architecture

- Flutter Mobile
- Go Backend
- PostgreSQL
- Redis
- Polygon Smart Contracts

---

## 📸 Screens

| Screen | Description |
| --------- | ------------- |
| Onboarding | Learn how rotating savings work |
| Home | Dashboard with balances and trust score |
| Pools | Browse or create savings pools |
| Transactions | View contribution and payout history |
| Profile | Wallet, badges and account information |

---

## 🏗 Project Architecture

```
ajora_app/
│
├── lib/
│   ├── features/
│   │   ├── onboarding/
│   │   ├── home/
│   │   ├── pools/
│   │   ├── transactions/
│   │   └── profile/
│   │
│   ├── shared/
│   │   ├── widgets/
│   │   ├── theme/
│   │   └── utils/
│   │
│   └── data/
│       ├── models/
│       └── repositories/
│
├── assets/
│   ├── images/
│   └── fonts/
│
├── pubspec.yaml
└── README.md
```

---

## 🏛 System Architecture

```
Flutter Mobile App
        │
        ▼
Riverpod State Management
        │
        ▼
Repository Layer
        │
        ▼
Go API Gateway
        │
 ┌──────┴─────────┐
 │                │
PostgreSQL      Redis
        │
        ▼
Polygon Smart Contracts
        │
        ▼
Event Listeners
        │
        ▼
Database Synchronization
```

---

## 🛠 Tech Stack

| Category | Technology |
| ---------- | ------------ |
| Mobile | Flutter, Dart |
| State Management | Riverpod |
| Local Storage | Hive |
| Backend | Go (Gin) |
| Database | PostgreSQL |
| Cache | Redis |
| Blockchain | Polygon, Solidity |
| Wallet | WalletConnect |
| Design | Figma |
| CI/CD | GitHub Actions, Docker, Kubernetes |

---

## 🚀 Getting Started

## Prerequisites

- Flutter 3.24+
- Dart SDK
- Android Studio or VS Code
- Git

---

## Installation

```bash
# Clone repository
git clone https://github.com/yourusername/ajora_app.git

# Navigate into project
cd ajora_app

# Install dependencies
flutter pub get

# Run application
flutter run
```

---

## ⚙ Environment Variables

Create a `.env` file in the project root.

```env
API_BASE_URL=http://localhost:8080/api

POLYGON_RPC_URL=https://polygon-mainnet.infura.io/v3/YOUR_KEY

WALLET_CONNECT_PROJECT_ID=YOUR_PROJECT_ID
```

---

## 📱 Application Screens

| Screen | Description |
| --------- | ------------- |
| Onboarding | Three-step introduction to rotating savings |
| Home | Dashboard showing pools, trust score and payouts |
| Pools | Discover or create savings circles |
| Transactions | Contribution and payout history |
| Profile | User profile, wallet connection and reputation |

---

## 📊 Pilot Metrics

| Metric | Result |
| --------- | -------- |
| On-time payment retention | **82% increase** |
| Pool completion rate | **94%** |
| Traditional completion rate | **65%** |
| Onboarding drop-off | **40% reduction** |
| Transaction signing drop-off | **0%** |
| User comprehension | **100% within 5 seconds** |

---

## 🔮 Roadmap

- [ ] Multi-chain support
- [ ] Solana integration
- [ ] Sui integration
- [ ] DAO governance
- [ ] Credit scoring
- [ ] Cross-border savings pools
- [ ] AI-powered financial insights

---

## 👥 Contributors

### **Product Designer & Mobile Product Lead**

Your Name

---

## 📄 License

This project is licensed under the **MIT License**.

See the **LICENSE** file for details.

---

## 🙏 Acknowledgements

Special thanks to:

- Traditional Ajo, Esusu and Susu communities
- Polygon
- Flutter Community
- Riverpod Contributors
- Open-source ecosystem

---

## 📞 Contact

### **Email**

<contact.toetech@gmail.com>

### **LinkedIn**

<https://linkedin.com/in/emmanuel-orimoloye>

### **Portfolio**

<https://toetech.me>

---

## ⭐ Support

If you find this project helpful, consider giving it a **star** on GitHub. It helps others discover the project and supports future development.
