# Neural Cryptography Simulator

Can two neural networks learn to keep a secret from a third?

**Author:** Saonee Nandi
**Live demo:** https://saoneenandi.github.io/neural-cryptography-adversarial-learning/

## Contents
[Overview](#overview) · [Features](#features) · [How to use](#how-to-use) · [Architecture](#architecture) · [Training](#training) · [Results](#results) · [Deploy](#deploy) · [Limitations](#limitations)

## Overview
- **Alice** turns a 16-bit plaintext and a 16-bit shared key into a ciphertext.
- **Bob** recovers the plaintext from the ciphertext and the key.
- **Eve** tries to recover the plaintext from the ciphertext alone.

No encryption rule is programmed. The networks learn it by training against each other.

## Features
- **Simulator tab:** type a message and compare what Alice sends, what Bob reads and what Eve reads
- **Live training** with an animated channel and an accuracy graph
- **Secrecy test:** a new Eve attacks the trained Alice for 3,000 steps
- **Learn by doing:** a four-step XOR lesson with clickable bits
- **Words explained tab:** plain definitions of every term
- **Technical details tab:** architecture, losses, bits and cipher code

## How to use
1. Type a secret message.
2. Press **Start training** and watch Bob's and Eve's accuracy.
3. Press **Attack with a new Eve** to test the secrecy.
4. Optional: change λ or the training rule under **Advanced settings**, then start over.

## Architecture
```mermaid
flowchart LR
    P[Plaintext 16 bits] --> A[Alice]
    K[Shared key 16 bits] --> A
    A -->|Ciphertext, 16 values| B[Bob]
    K --> B
    A -->|Intercepted| E[Eve]
    B --> PB[Bob's guess]
    E --> PE[Eve's guess]
```

| Network | Layers | Activation | Parameters |
|---|---|---|---|
| Alice | 32 → 64 → 64 → 16 | tanh, linear output | 7,312 |
| Bob | 32 → 64 → 64 → 16 | tanh, linear output | 7,312 |
| Eve | 16 → 64 → 64 → 16 | tanh, linear output | 6,288 |

## Training
Bits are encoded as -1 and +1. Each step uses a new batch of 64 messages and keys.

1. **Train Eve:** minimise `L_Eve = MSE(P, P_Eve)` with Alice fixed.
2. **Train Alice and Bob:** minimise `L_AB = L_Bob - λ · L_Eve`.

Optimizer: Adam, learning rate 0.0008. Default λ = 1.

The page also offers a bounded loss, `L_Bob + λ · max(0, 1 - L_Eve)²`, which stops rewarding Alice once Eve's error reaches guessing level.

## Metrics
- **Accuracy:** share of bits recovered with the correct sign. 50% is guessing.
- **Security gap:** Bob's accuracy minus Eve's accuracy.

## Results
From the original PyTorch run in Google Colab:

| Epoch | Bob | Eve |
|---|---|---|
| 0 | 49.0% | 47.5% |
| 500 | 87.6% | 61.7% |
| 1000 | 93.3% | 57.5% |
| 3000 | 97.5% | 54.6% |
| 5000 | 97.9% | 52.1% |

With Eve training alone against an untrained Alice, she reached 81.9%.

## Tech stack
HTML, CSS and plain JavaScript, with the networks, backpropagation and Adam written from scratch. No backend or build step. The original experiment used PyTorch.

## Project structure
```
neural-cryptography-simulator/
├── index.html   # interface, neural networks and training
└── README.md
```

## Run locally
Open `index.html` in a modern browser.

## Deploy
Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.

## Limitations
- This is a learning experiment, not a secure cipher. Do not use it to protect real data.
- There is no proof of security. A stronger attacker may recover more.
- Browser results vary between runs and differ from the Colab numbers.
- The message demo reuses one key for every two-character block.

## Future work
- Stronger Eve networks and more Eve updates per step
- Longer messages and keys
- Comparison experiments with XOR and Caesar ciphers
- Repeated runs with different random seeds

## Author
**Saonee Nandi**
