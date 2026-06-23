# Zero Knowledge Proofs

This repository contains simple Python implementations demonstrating the fundamentals of **Zero-Knowledge Proofs (ZKP)** using Jupyter Notebooks.

## Project Overview

This project includes two demonstrations:

### 1. Colorblind Friend Zero-Knowledge Proof
**File:** `colorblind_friend.ipynb`

This notebook demonstrates the concept of proving knowledge of a secret without revealing it.

Features:
- Schnorr-style Zero-Knowledge Proof
- Fiat-Shamir transformation
- SHA-256 hashing
- Random commitment generation
- Proof verification
- Simple cheating probability simulation

---

### 2. Merkle Tree Anonymity
**File:** `merkle_anonymity.ipynb`

This notebook demonstrates how Merkle Trees can be used to verify membership while preserving anonymity.

Features:
- Merkle Tree construction
- SHA-256 hashing
- Root generation
- Membership proof generation
- Proof verification

---

## Technologies Used

- Python 3
- Jupyter Notebook
- hashlib
- secrets
- random
- json
- time

---

## Project Structure

```
Zero Knowledge Proofs/
│
├── colorblind_friend.ipynb
├── merkle_anonymity.ipynb
└── README.md
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/Zero-Knowledge-Proofs.git
```

Move into the project folder:

```bash
cd Zero-Knowledge-Proofs
```

Install Jupyter Notebook if needed:

```bash
pip install notebook
```

Launch Jupyter:

```bash
jupyter notebook
```

Open either notebook and run all cells.

---

## Learning Objectives

This project demonstrates:

- Zero-Knowledge Proof concepts
- Commitment schemes
- Challenge-response protocols
- Fiat-Shamir heuristic
- Merkle Trees
- Cryptographic hashing
- Proof verification

---

## Disclaimer

These implementations are intended for educational purposes only and should not be used in production cryptographic systems.

---

## Author

Fatima Bibi
