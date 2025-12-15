# Textbook RSA Interactive Simulator

An interactive, math-first RSA simulator built for education: it exposes the *entire* pipeline from message encoding to modular exponentiation, and makes the “who knows what” model explicit (Alice / Bob / Eve) using a public-network visualization.

This repository accompanies an educational YouTube video that explains RSA and its mathematical foundations:
- Video: https://www.youtube.com/watch?v=hm8s6FAc4pg

> This project demonstrates **textbook RSA** for learning. It is deterministic and does **not** implement modern protections expected from production cryptosystems.

---

## Key features

- **Correct arithmetic with `BigInt`**
  - Modular exponentiation (square-and-multiply)
  - Modular inverse via Extended Euclidean Algorithm
  - Live validation checks: `gcd(e, φ(N)) = 1` and `(e·d) mod φ(N) = 1`
- **Message encoding is explicit**
  - `text → UTF‑8 bytes → hex → ONE integer M_raw`
  - Shows both `M_raw` and an optional representative in `ℤ_N`:
    - `M_effective = M_raw`
    - `M_effective = M_raw mod N`
    - `M_effective = SHA‑256(message) mod N` (educational “fit-to-modulus” option)
- **Adversary perspective**
  - Public key broadcast + ciphertext transmission modeled as packets on a public network
  - Eve can copy traffic but cannot derive the private exponent without factoring `N`
- **Step-by-step flow**
  - Threat model → key generation → broadcast → encoding → encryption → transmission → decryption → practical notes

---

## Screenshot

![App screenshot](screenshot.png)

---

## Mathematical model

### Key generation

- Choose primes `p, q`
- Compute:
  - `N = p·q`
  - `φ(N) = (p−1)(q−1)`
- Choose a public exponent `e` such that `gcd(e, φ(N)) = 1`
- Compute private exponent `d`:
  - `d ≡ e⁻¹ (mod φ(N))`

The simulator displays these values and validates:
- `gcd(e, φ(N)) = 1`
- `(e·d) mod φ(N) = 1`

### Encoding as an integer

The simulator converts the message into a single integer:

1. `bytes = UTF8(message)`
2. `hex = bytesToHex(bytes)`
3. `M_raw = int(hex, 16)` 

Because RSA encrypts values in `ℤ_N`, it also exposes:
- `M_modN = M_raw mod N`
- `M_hashmodN = SHA‑256(message) mod N`

### Encryption / decryption

Textbook RSA operations:

- Encryption:
  - `C = M^e mod N`
- Decryption:
  - `M = C^d mod N`

Exponentiation uses **square-and-multiply**:
- Complexity: `O(log e)` modular multiplications

---



## Notes for maintainers

- The app relies on browser-native APIs:
  - `BigInt`
  - `TextEncoder`
  - `crypto.subtle.digest` (SHA‑256)

---

## Attribution

- UI icons: `lucide-react`
- Animation: `framer-motion`
- Styling: Tailwind CSS (CDN)
