BD-Unified-Payment-Gateway
A lightweight API Adapter Layer designed to unify the fragmented MFS (Mobile Financial Services) landscape in Bangladesh. This project allows developers to integrate bKash, Nagad, and Rocket using a single, modern JSON interface.

🚀 The Problem
Integrating legacy financial APIs in Bangladesh is often painful due to outdated protocols (SOAP/XML), inconsistent documentation, and high setup barriers. This gateway acts as a Universal Translator.

✨ Features
Unified Interface: One API call for all MFS providers.

Built-in Mock Bank: A virtual bank environment for $0 development and testing.

Adapter Architecture: Modular design to easily add new banks (City Bank, DBBL, etc.).

Security First: Standardized tokenization and idempotency logic.

🛠 Tech Stack
Language: Python / Flask

Architecture: Strategy & Adapter Design Patterns

Testing: Postman / Mock Bank

🚦 Quick Start
Clone the repo: git clone https://github.com/your-username/repo-name

Install dependencies: pip install -r requirements.txt

Run the Mock Bank: python mock_bank.py

Run the Gateway: python app.py

🛡 Disclaimer
This is a developer-centric project for educational and proof-of-concept purposes. Not intended for production use without a proper security audit.
