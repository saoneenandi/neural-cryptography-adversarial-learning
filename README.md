# 🔐 Neural Cryptography with Adversarial Learning

**Can two neural networks learn to keep a secret from a third?**

[**▶ Try the live demo**](https://saoneenandi.github.io/neural-cryptography-adversarial-learning/)

Alice and Bob learn their own encryption from scratch while Eve learns to break it. Everything trains live in your browser, with backpropagation and Adam written in plain JavaScript.

| Bob's accuracy | Eve's accuracy | Security gap |
|:---:|:---:|:---:|
| **97.9%** | **52.1%** | **45.8 points** |

<sub>PyTorch run in Google Colab, epoch 5000, single batch of 64 messages. 50% is random guessing.</sub>

## The setup

```mermaid
flowchart LR
    P[Plaintext] --> A[Alice]
    K[Shared key] --> A
    A -->|Ciphertext| B[Bob]
    K --> B
    A -.->|Intercepted| E[Eve]
    B --> PB[Bob's guess]
    E --> PE[Eve's guess]
```

| Network | Sees | Layers | Parameters |
|---|---|---|---|
| Alice | Plaintext and key | 32 → 64 → 64 → 16 | 7,312 |
| Bob | Ciphertext and key | 32 → 64 → 64 → 16 | 7,312 |
| Eve | Ciphertext only | 16 → 64 → 64 → 16 | 6,288 |

Hidden layers use tanh and outputs are linear. Bits are encoded as −1 and +1.

## Training objective

Each step draws 64 random messages and keys, updates Eve, then updates Alice and Bob together.

$$L_{Eve} = \mathrm{MSE}(P, \hat{P}_{Eve})$$

$$L_{AB} = \mathrm{MSE}(P, \hat{P}_{Bob}) - \lambda \, L_{Eve}$$

Adam, learning rate 0.0008, λ = 1.

The demo also offers a bounded alternative, $L_{Bob} + \lambda \max(0,\, 1 - L_{Eve})^2$, which stops rewarding Alice once Eve's error reaches guessing level.

## Results

| Epoch | Bob | Eve |
|---:|---:|---:|
| 0 | 49.0% | 47.5% |
| 500 | 87.6% | 61.7% |
| 1000 | 93.3% | 57.5% |
| 3000 | 97.5% | 54.6% |
| 5000 | 97.9% | 52.1% |

When Eve trained alone against an untrained Alice, she reached 81.9%.

### What this does and does not show
- Bob learns to decode reliably, and the co-trained Eve ends close to chance.
- It does **not** prove security. Eve gets only one update per step against a changing Alice.
- A fairer test freezes Alice and trains a new Eve. The demo includes this as **Attack with a new Eve**.

## Demo features
- Type a message and compare what Alice sends, Bob reads and Eve reads
- Watch training through an animated channel and accuracy graph
- Change λ or the loss function
- Learn the basics with a four-step XOR lesson
- Look up terms and technical details in their own tabs

## Run locally

```bash
git clone https://github.com/saoneenandi/neural-cryptography-adversarial-learning.git
cd neural-cryptography-adversarial-learning
```

Then open `index.html` in a modern browser. No installation or build step is needed.

## Limitations
- A learning experiment, **not** a secure cipher. Do not use it to protect real data.
- Results vary between runs, and the browser version differs from the PyTorch run.
- The message demo reuses one key for every two-character block.

## Future work
- Stronger attackers and more Eve updates per step
- Longer messages and keys
- Repeated runs with different seeds, reporting mean and spread
- Baselines against XOR and Caesar ciphers

## Reference
M. Abadi and D. G. Andersen, [Learning to Protect Communications with Adversarial Neural Cryptography](https://arxiv.org/abs/1610.06918), 2016.

## Author
**Saonee Nandi**
