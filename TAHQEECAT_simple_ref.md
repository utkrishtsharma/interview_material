# ⚛️ Quantum Networks, QKD & PQC — The Simple Guide
> **All the science. All the math. All the code. Just explained like you're 16.**
> Think of every `🔑` as a key concept. Every `⚠️` as a trap people fall into. Every `💡` as an "aha moment."

---

# 🗺️ The Full Map

```
                        ┌─────────────────────┐
                        │   QUANTUM PHYSICS    │  ← START HERE
                        │      (The Trunk)     │
                        └──────────┬──────────┘
           ┌──────────────┬────────┴────────┬──────────────┐
           ▼              ▼                 ▼              ▼
      ┌─────────┐   ┌──────────┐    ┌───────────┐  ┌──────────┐
      │ BRANCH A│   │ BRANCH B │    │ BRANCH C  │  │ BRANCH D │
      │   QKD   │   │ NETWORKS │    │    PQC    │  │   QEC    │
      │(Sending │   │(Building │    │(Hack-proof│  │(Fixing   │
      │  keys)  │   │internet) │    │  crypto)  │  │ errors)  │
      └────┬────┘   └────┬─────┘    └─────┬─────┘  └────┬─────┘
           │             │                │              │
        BB84           Teleport        Kyber          Shor Code
        MDI-QKD        Repeaters       Dilithium      Surface Code
        TF-QKD         QuNetSim        Lattice Math   Syndromes
        CV-QKD         Purification    PQC Browser    Privacy Amp
```

---

# 🌱 TRUNK: Quantum Physics — The Basics

## T.1 The Qubit — What Is It?

**Classical bit** = a light switch. Either `0` (off) or `1` (on). Nothing else.

**Qubit** = a *spinning coin*.
- While spinning in the air → it's **both heads AND tails** at the same time.
- The moment it *lands* (you measure it) → it picks one: heads or tails.
- That "both at once" is called **SUPERPOSITION**.

### The Math:

```
|ψ⟩ = α|0⟩ + β|1⟩
```

Read this as:
```
"My qubit is  α  parts |0⟩  +  β  parts |1⟩"
    where α and β are complex numbers
    and |α|² + |β|² = 1   ← probabilities must add to 100%
```

| Symbol | What it means |
|--------|--------------|
| `\|ψ⟩` | "psi" — the name for our qubit's state |
| `\|0⟩` | the "0" direction = `[1, 0]` as a column vector |
| `\|1⟩` | the "1" direction = `[0, 1]` as a column vector |
| `α`    | how much |0⟩ is in the mix (complex number) |
| `β`    | how much |1⟩ is in the mix (complex number) |
| `\|α\|²` | probability of measuring 0 |
| `\|β\|²` | probability of measuring 1 |

**Example:**
```
|ψ⟩ = (1/√2)|0⟩ + (1/√2)|1⟩

Probability of getting 0 = |1/√2|² = 1/2 = 50%
Probability of getting 1 = |1/√2|² = 1/2 = 50%
← This is a "perfectly balanced" qubit, like a fair coin.
```

---

## T.2 The Bloch Sphere — Visualizing a Qubit

Imagine a globe (like Earth). Every point on the surface = one possible qubit state.

```
         North Pole
             |0⟩
              │
    |−⟩ ─────┼───── |+⟩     ← Equator = equal superpositions
              │
             |1⟩
         South Pole
```

**The formula:**
```
|ψ⟩ = cos(θ/2)|0⟩ + e^(iφ)·sin(θ/2)|1⟩

θ = angle from North Pole  (0 to 180°)
φ = angle around equator   (0 to 360°)
```

| State | Position on globe |
|-------|-------------------|
| `\|0⟩` | North Pole |
| `\|1⟩` | South Pole |
| `\|+⟩ = (|0⟩+|1⟩)/√2` | On equator, facing forward |
| `\|-⟩ = (|0⟩-|1⟩)/√2` | On equator, facing back |

> 💡 **Why a globe?** Because two qubits that are "globally different" (e.g., multiply everything by `e^(iγ)`) look identical when measured. That removes one dimension, leaving us with a sphere.

---

## T.3 Quantum Gates — The "Operations" on Qubits

Gates = transformations. They rotate the qubit around the Bloch sphere.
**Rule:** All gates must be reversible and preserve probabilities (unitary: U†U = I).

### The Important Gates:

```
┌────────┬──────────────────────────────────────────────────────┐
│  Gate  │  What it does                                        │
├────────┼──────────────────────────────────────────────────────┤
│   X    │  Bit flip: |0⟩↔|1⟩   (like NOT gate)               │
│   Z    │  Phase flip: |1⟩ → -|1⟩  (|0⟩ unchanged)           │
│   Y    │  Bit flip + Phase flip combined                      │
│   H    │  Hadamard: creates superposition                     │
│        │  |0⟩ → |+⟩ = (|0⟩+|1⟩)/√2                         │
│        │  |1⟩ → |-⟩ = (|0⟩-|1⟩)/√2                         │
│   S    │  Phase gate: adds 90° phase to |1⟩                  │
│   T    │  Adds 45° phase to |1⟩                              │
└────────┴──────────────────────────────────────────────────────┘
```

### As actual matrices (2×2):

```
X = [0  1]    Z = [1   0]    H = 1/√2 × [1   1]
    [1  0]        [0  -1]                [1  -1]

Y = [0  -i]   S = [1  0]     T = [1       0     ]
    [i   0]       [0  i]         [0   e^(iπ/4)  ]
```

### Two-Qubit Gate — CNOT (Controlled-NOT):

```
     Control ──●──    If control = |1⟩ → flip target
     Target  ──⊕──    If control = |0⟩ → do nothing

CNOT matrix (4×4, acting on |control, target⟩):
[1 0 0 0]
[0 1 0 0]
[0 0 0 1]
[0 0 1 0]
```

**Key identities to memorize:**
```
H·X·H = Z     ← Hadamard "swaps" X and Z errors
H·Z·H = X
H·H   = I     ← two Hadamards cancel out
X·X   = I     ← two NOT gates cancel out
```

---

## T.4 Entanglement — The Spooky Connection

**Imagine:** You put two gloves (one left, one right) in two boxes without looking, then ship one box to Tokyo. The moment you open YOUR box and see "right glove" — you instantly know Tokyo has the "left glove." But is that quantum?

**No.** That's just correlation. The gloves were always decided.

**Quantum entanglement is weirder:** The gloves have NO definite handedness until one box is opened. Then BOTH gloves simultaneously "decide" — even if one is on Mars. Einstein called this "spooky action at a distance." It's real and has been experimentally verified thousands of times.

### The 4 Bell States (maximally entangled qubit pairs):

```
|Φ⁺⟩ = (|00⟩ + |11⟩)/√2   ← "both same, added"
|Φ⁻⟩ = (|00⟩ - |11⟩)/√2   ← "both same, subtracted"
|Ψ⁺⟩ = (|01⟩ + |10⟩)/√2   ← "both opposite, added"
|Ψ⁻⟩ = (|01⟩ - |10⟩)/√2   ← "both opposite, subtracted"
```

**How to BUILD |Φ⁺⟩ (circuit diagram):**
```
Alice: |0⟩ ──[H]──●──  ← H creates superposition, then CNOT entangles
                   │
Bob:   |0⟩ ────────⊕──

Result: (|00⟩ + |11⟩)/√2
  → If Alice measures 0, Bob gets 0
  → If Alice measures 1, Bob gets 1
  → 100% correlated, but random
```

---

## T.5 No-Cloning Theorem — Why You Can't Copy a Qubit

**Question:** Why not copy the qubit, measure the copy, and leave the original untouched?

**Answer:** You CANNOT copy an unknown quantum state. Here's the proof:

```
ASSUME: There exists a machine U that copies any qubit:
  U|ψ⟩|0⟩ = |ψ⟩|ψ⟩   ← take |ψ⟩, leave copy in blank qubit

Test it on two different states |ψ⟩ and |φ⟩:
  U|ψ⟩|0⟩ = |ψ⟩|ψ⟩
  U|φ⟩|0⟩ = |φ⟩|φ⟩

Take the inner product (overlap) of both equations:
  Left side:  ⟨φ|ψ⟩ · ⟨0|0⟩  = ⟨φ|ψ⟩
  Right side: ⟨φ|ψ⟩ · ⟨φ|ψ⟩  = ⟨φ|ψ⟩²

So: ⟨φ|ψ⟩ = ⟨φ|ψ⟩²

This is only true if ⟨φ|ψ⟩ = 0 (orthogonal) or = 1 (identical).
For any OTHER state, this is a CONTRADICTION.
→ The cloning machine U cannot exist. ∎
```

> 🔑 **Why this matters for security:** Eve (the eavesdropper) CANNOT intercept a qubit, copy it, and forward the original unchanged. Any interception DISTURBS the qubit. Alice and Bob can detect this!

---

## T.6 Density Matrices — When Things Get Noisy

A pure qubit |ψ⟩ is perfect and isolated. Real qubits interact with the environment → become "mixed."

**Density matrix** ρ = a way to describe messy/noisy quantum states.

```
Pure state:   ρ = |ψ⟩⟨ψ|        Tr(ρ²) = 1
Mixed state:  ρ = Σᵢ pᵢ|ψᵢ⟩⟨ψᵢ|  Tr(ρ²) < 1

Maximally mixed (total noise):
ρ = I/2 = [0.5   0 ]   ← center of Bloch sphere, no useful info
          [0   0.5 ]
```

**Fidelity** (how close two states are, 0 to 1):
```
F(ρ, σ) = (Tr√(√ρ · σ · √ρ))²

For pure states: F(|ψ⟩, |φ⟩) = |⟨ψ|φ⟩|²
  F=1 → identical states
  F=0 → completely different states
```

**Trace Distance** (another "how different are they" measure):
```
D(ρ, σ) = ½ Tr|ρ - σ|     where |A| = √(A†A)
  D=0 → identical
  D=1 → perfectly distinguishable
```

---

# 🔐 BRANCH A: Quantum Key Distribution (QKD)

**The Big Idea in one sentence:**
> Alice and Bob use quantum physics to share a secret key. If anyone tries to spy, the laws of physics make it detectable.

**Why is this hard classically?**
```
Alice wants to send a secret to Bob.
She encrypts it with a key.
Bob needs the SAME key to decrypt.
But how does Alice send Bob the key secretly?
→ This is the "key distribution problem."

Classical solution: RSA (math problems)
Quantum solution: QKD (physics laws)
```

---

## A.1 BB84 — The Original QKD Protocol (1984)

### The Intuition:

Imagine Alice sends Bob ping-pong balls, each painted with a secret color. But she paints them with one of two types of paint:
- **Type Z paint:** The color is obvious.
- **Type X paint:** The color becomes scrambled unless you use the right type of light to see it.

Bob randomly picks which type of light to use. Half the time he picks wrong → the color looks random and useless. They keep only the balls where Bob picked the right light type.

### The Actual States:

```
BASIS Z:  |0⟩ = ↑  (vertical photon)   = bit 0
          |1⟩ = ↓  (horizontal photon) = bit 1

BASIS X:  |+⟩ = ↗  (diagonal +45°)     = bit 0
          |-⟩ = ↘  (diagonal -45°)     = bit 1

The trick: If you measure a Z-basis photon in X-basis → 50/50 random result
           If you measure an X-basis photon in Z-basis → 50/50 random result
           → Wrong basis = garbage result
```

### Step-by-Step Protocol:

```
Step 1: Alice prepares
  ┌──────┬──────┬────────────────────────────┐
  │ Bit  │ Basis│ State sent                 │
  ├──────┼──────┼────────────────────────────┤
  │  0   │  Z   │ |0⟩                        │
  │  1   │  Z   │ |1⟩                        │
  │  0   │  X   │ |+⟩ = (|0⟩+|1⟩)/√2        │
  │  1   │  X   │ |-⟩ = (|0⟩-|1⟩)/√2        │
  └──────┴──────┴────────────────────────────┘

Step 2: Bob measures in random basis (Z or X)

Step 3: SIFTING — Alice & Bob compare bases over phone
  (not the actual bits! just which basis they used)

  Alice: Z  X  Z  X  Z  Z  X  X
  Bob:   Z  Z  Z  X  X  Z  X  Z
         ✓  ✗  ✓  ✓  ✗  ✓  ✓  ✗
         Keep these ↑↑↑↑↑↑↑↑

  ~50% of bits survive sifting

Step 4: ERROR CHECKING
  Sacrifice ~10% of sifted bits. Compare them.
  → If error rate (QBER) > 11%: ABORT. Eve is listening.
  → If QBER < 11%: Continue.

Step 5: ERROR CORRECTION (Cascade/LDPC)
  Fix the remaining errors using classical communication.

Step 6: PRIVACY AMPLIFICATION (Toeplitz hashing)
  Squeeze the key to remove any info Eve might have.
  → FINAL SECRET KEY ✓
```

### Why Eve Gets Caught:

```
Eve's attack: Intercept qubit → Measure it → Send a new qubit to Bob

The problem:
  Eve doesn't know Alice's basis.
  She guesses wrong 50% of the time.
  When she guesses wrong, she sends Bob the WRONG state.
  Bob measures wrong result.

  QBER introduced by Eve ≈ 25%
  (50% chance wrong basis × 50% chance wrong result = 25% error)

  Alice & Bob check error rate → "25%?! Eve is there!" → ABORT
```

### Security Math — Key Rate:

```
How much final key per raw bit? (The Devetak-Winter formula)

K ≥ I(A:B) - χ(A:E)

In English:
  K ≥ (info Alice-Bob share) - (max info Eve can have)

For BB84:
  I(A:B) = 1 - H(QBER)          ← classical mutual information
  χ(A:E) ≤ H(QBER)              ← Holevo bound limits Eve's info

  K ≥ 1 - 2·H(QBER)

where H(Q) = -Q·log₂Q - (1-Q)·log₂(1-Q)   ← binary entropy

K > 0 only when QBER < 11% ← That's the threshold!
```

### BB84 in Qiskit Code (with comments):

```python
from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator
import random

def bb84_simulation(n_bits=100, eve_present=False):
    """
    Full BB84 simulation. Returns (alice_key, bob_key, qber).

    HOW IT WORKS:
    - We simulate n_bits separate photon transmissions
    - Each photon = 1 quantum circuit with 1 qubit
    - We track Alice's choices and Bob's measurements
    """
    simulator = AerSimulator()

    # STEP 1: Alice randomly picks bits and bases
    alice_bits  = [random.randint(0, 1) for _ in range(n_bits)]   # 0 or 1
    alice_bases = [random.choice(['Z', 'X']) for _ in range(n_bits)]  # Z or X

    # Bob also picks random bases to measure in
    bob_bases   = [random.choice(['Z', 'X']) for _ in range(n_bits)]
    bob_results = []

    for i in range(n_bits):
        qc = QuantumCircuit(1, 1)   # 1 qubit, 1 classical bit

        # --- Alice ENCODES her bit in her chosen basis ---
        if alice_bits[i] == 1:
            qc.x(0)                 # flip |0⟩ to |1⟩ if bit is 1
        if alice_bases[i] == 'X':
            qc.h(0)                 # apply Hadamard to go to X basis
                                    # |0⟩→|+⟩ or |1⟩→|-⟩

        # --- EVE intercepts (intercept-resend attack) ---
        if eve_present:
            eve_basis = random.choice(['Z', 'X'])
            if eve_basis == 'X':
                qc.h(0)             # Eve rotates to X basis before measuring
            qc.measure(0, 0)        # Eve measures — this COLLAPSES the qubit!
            qc.reset(0)             # Eve re-prepares a new qubit
            if eve_basis == 'X':    # Eve sends in the same basis she measured
                qc.h(0)
            # Eve introduces ~25% errors because she often picks the wrong basis

        # --- Bob MEASURES in his randomly chosen basis ---
        if bob_bases[i] == 'X':
            qc.h(0)                 # rotate back from X basis before measuring
        qc.measure(0, 0)

        # Run on simulator (1 shot = 1 photon detection event)
        compiled = transpile(qc, simulator)
        result   = simulator.run(compiled, shots=1, memory=True).result()
        bob_results.append(int(result.get_memory()[0]))

    # STEP 3: SIFTING — keep only bits where bases matched
    sifted_alice = []
    sifted_bob   = []
    for i in range(n_bits):
        if alice_bases[i] == bob_bases[i]:       # same basis? → keep this bit
            sifted_alice.append(alice_bits[i])
            sifted_bob.append(bob_results[i])

    # STEP 4: QBER estimation using 20% of sifted bits
    sample_size = max(1, len(sifted_alice) // 5)
    errors = sum(
        1 for a, b in zip(sifted_alice[:sample_size], sifted_bob[:sample_size])
        if a != b
    )
    qber = errors / sample_size                  # quantum bit error rate

    # Final key = remaining sifted bits (after removing sample)
    return sifted_alice[sample_size:], sifted_bob[sample_size:], qber

# Test it!
key_a, key_b, qber = bb84_simulation(n_bits=200, eve_present=False)
print(f"No Eve  → QBER: {qber:.1%}  (should be ~0%)")

key_a, key_b, qber_eve = bb84_simulation(n_bits=200, eve_present=True)
print(f"Eve present → QBER: {qber_eve:.1%}  (should be ~25%)")
```

---

## A.2 MDI-QKD — What If the Detectors Are Hacked?

### The Problem:

In real life, Bob's detector can be hacked. For example:
- **Blinding attack:** Shine a bright laser at the detector → it acts like a classical switch, not a quantum detector → Eve controls what Bob "sees."

If the detector is compromised, BB84 is broken even though the quantum channel is fine.

### The Solution — Untrusted Middle Node:

```
NORMAL QKD:
  Alice ──quantum──► Bob's Detector (can be hacked!)

MDI-QKD:
  Alice ──quantum──► Charlie (untrusted!) ◄── quantum── Bob
                           │
                     Bell Measurement
                           │
                    Announces result
                    over classical channel

  Alice and Bob derive key from Charlie's announcement
  Charlie can be Eve's spy device → DOESN'T MATTER
  Because he only broadcasts classical info, not the key!
```

### How It Works:

```
1. Alice prepares a qubit in random basis/bit
2. Bob prepares a qubit in random basis/bit
3. Both send their qubits to Charlie

4. Charlie performs Bell State Measurement (BSM):
   Projects both qubits onto one of the 4 Bell states:
   |Φ⁺⟩, |Φ⁻⟩, |Ψ⁺⟩, |Ψ⁻⟩

5. Charlie publicly announces WHICH Bell state he measured
   (This tells Alice and Bob if their bits are correlated or anti-correlated)

6. Alice & Bob keep only the rounds where Charlie got a valid result

7. Error correction + Privacy amplification → Secret key
```

### Decoy States (to stop photon-number attacks):

Real lasers don't always emit exactly 1 photon. They emit a Poisson distribution:
```
P(n photons) = μⁿ × e^(-μ) / n!

where μ = average photon number (e.g., 0.1)

P(0 photons) = e^(-0.1) ≈ 90%   ← mostly empty pulses
P(1 photon)  ≈ 9%                ← what we want
P(2 photons) ≈ 0.5%              ← dangerous! Eve can steal one

Eve's PNS attack: when 2 photons come, steal one, let the other through.
She learns the key without introducing errors!

Fix → DECOY STATES:
  Randomly vary the laser power (μ, ν₁, ν₂)
  Compare statistics between intensities
  → Mathematically prove the single-photon contribution
  → Detect any PNS attack
```

### Key Rate Formula:

```
R_MDI ≥ Q₁₁ × [1 - H(e₁₁)]  -  Q_μμ × f_EC × H(E_μμ)

Q₁₁  = how often both Alice AND Bob sent single photons and Charlie clicked
e₁₁  = phase error rate for those events
Q_μμ = total gain (click rate from signal pulses)
E_μμ = total error rate (QBER in signal pulses)
f_EC = error correction efficiency (usually ~1.16)
H()  = binary entropy function
```

---

## A.3 TF-QKD — Beating the Distance Limit

### The Problem — PLOB Bound:

QKD key rate drops with distance because photons get lost in fiber.

```
FIBER LOSS: About 0.2 dB per km at 1550nm (telecom wavelength)

After 100 km: transmittance η = 10^(-100×0.2/10) = 10^(-2) = 1%
After 200 km: η ≈ 0.01%
After 500 km: η ≈ 0.000001%

KEY RATE SCALES AS:
  Standard BB84/MDI: K ∝ η  (linear)
  At 500km → K ≈ 0 bits/second → Useless!

PLOB bound (theoretical maximum for any direct QKD):
  K_PLOB = -log₂(1 - η)  ≈  η/ln(2)  for small η
```

### The TF-QKD Breakthrough:

```
IDEA: Instead of sending full qubits, Alice and Bob each send
      HALF a photon (a weak coherent state) to Charlie.
      Charlie makes them INTERFERE (like wave interference).

      Key rate now scales as √η instead of η!

  Standard QKD: K ∝ η        → at 500km: K ~ 10⁻⁶
  TF-QKD:       K ∝ √η       → at 500km: K ~ 10⁻³
                                   1000× better!
```

### SNS-TF-QKD (Send-or-Not-Send variant):

```
Each round, Alice and Bob independently decide:
  → "SEND"     (send a weak coherent state |α⟩)
  → "NOT SEND" (send vacuum |0⟩, nothing)

Z basis (for the actual key):
  SEND     = bit 1
  NOT SEND = bit 0

X basis (for estimating Eve's info):
  Send with different random phases (phase-randomized coherent states)

Charlie clicks when he detects ONE photon from interference.
After many rounds:
  Alice & Bob compare notes → extract correlated bits → process into key
```

---

## A.4 CV-QKD — Using Laser Light Instead of Single Photons

### The Problem with Single-Photon QKD:

```
Single-photon detectors (SNSPD):
  Cost: $50,000+
  Temperature: -270°C (superconducting!)
  Speed: ~100 MHz
  Very hard to deploy

Continuous Variable (CV) approach:
  Use standard telecom lasers and room-temperature homodyne detectors
  Much cheaper, already in fiber networks
  Tradeoff: shorter range (~100 km practical)
```

### How It Works:

```
Gaussian Modulation:
  Alice randomly picks two numbers from a Gaussian bell curve:
    x_A ~ N(0, V_A)    ← amplitude quadrature
    p_A ~ N(0, V_A)    ← phase quadrature (perpendicular)

  Encodes as coherent state: |α⟩  where α = (x_A + i·p_A)/2

Channel adds noise:
  x_B = √T × x_A + noise
  where T = transmittance,  noise ~ N(0, T×ε + 1)

Bob measures with homodyne detector:
  Homodyne:   measures EITHER x OR p  (half the data per shot)
  Heterodyne: measures BOTH x AND p   (but adds quantum noise)
```

### Key Rate:

```
K = β × I(A:B) - χ(E:B)

β       = reconciliation efficiency (~0.95)
I(A:B)  = classical mutual information Alice↔Bob
χ(E:B)  = Holevo bound (Eve's maximum info)

Reconciliation challenge:
  Data is continuous (Gaussian), not binary
  Need to convert to bits efficiently
  Use LDPC codes with rate close to Shannon limit
  This is the hard part of CV-QKD engineering!
```

---

## A.5 QKD Post-Processing Pipeline (Full Picture)

```
RAW SIFTED KEY (n bits, some errors, Eve has partial info)
         │
         ▼
┌─────────────────────────────────────────┐
│         ERROR CORRECTION                │
│                                         │
│  Method 1: CASCADE (interactive)        │
│  ┌─ Divide key into blocks             │
│  ├─ Compare XOR parities over phone    │
│  ├─ Binary search for each error       │
│  └─ Repeat with shuffled permutations  │
│  Leaks: ~1.16 × H(QBER) bits/bit       │
│                                         │
│  Method 2: LDPC (one-shot)             │
│  ┌─ Alice sends syndrome: s = H×key   │
│  └─ Bob decodes using belief prop      │
│  Leaks: exactly k = n - rank(H) bits   │
└───────────────────┬─────────────────────┘
                    │ (confirmed key, but Eve knows some bits)
                    ▼
┌─────────────────────────────────────────┐
│         PRIVACY AMPLIFICATION           │
│                                         │
│  Goal: make Eve's info ≈ 0              │
│                                         │
│  Tool: TOEPLITZ MATRIX HASHING          │
│  ┌─ Pick random Toeplitz matrix M      │
│  │  (m × n matrix, only need n+m-1    │
│  │   random bits to define it)         │
│  └─ Final key = M × confirmed_key      │
│               (mod 2 arithmetic)       │
│                                         │
│  A Toeplitz matrix T:  T_{ij} = t_{i-j}│
│  [t₀  t₋₁ t₋₂ ...]                    │
│  [t₁  t₀  t₋₁ ...]   ← diagonal bands│
│  [t₂  t₁  t₀  ...]                    │
└───────────────────┬─────────────────────┘
                    │
                    ▼
        FINAL SECRET KEY ✓
        (Eve knows < 1 bit about this)
```

```python
import numpy as np

def toeplitz_privacy_amplification(confirmed_key: list, output_length: int) -> list:
    """
    Privacy amplification using random Toeplitz matrix over GF(2).

    confirmed_key:  list of 0/1 bits, length n
    output_length:  m bits we want out  (m < n)
    """
    n = len(confirmed_key)
    m = output_length

    # A Toeplitz matrix needs only n+m-1 random bits (efficient!)
    seed = np.random.randint(0, 2, n + m - 1)

    # Build the Toeplitz matrix T (m rows × n cols)
    # T[i,j] = seed[j - i + (m-1)]  ← depends only on (j - i)
    T = np.zeros((m, n), dtype=int)
    for i in range(m):
        for j in range(n):
            T[i, j] = seed[j - i + m - 1]

    # Final key = T × key_vector (mod 2 = XOR arithmetic)
    key_vec   = np.array(confirmed_key)
    final_key = (T @ key_vec) % 2          # matrix multiply then mod 2

    return final_key.tolist()

# Example
raw = [1,0,1,1,0,0,1,0,1,1,0,1,0,1,0,1]      # 16 bits from error correction
final = toeplitz_privacy_amplification(raw, output_length=8)
print(f"Before PA: {raw}  ({len(raw)} bits)")
print(f"After PA:  {final}  ({len(final)} bits)")
# Eve knew some info about the 16-bit key
# But after this compression, her info about the 8-bit key is negligible
```

---

# 🌐 BRANCH B: Quantum Networks & Simulation

## B.1 What Is a Quantum Network?

**Classical internet:** sends 0s and 1s (electrical/optical signals).
**Quantum internet:** sends QUBITS (quantum states), enables entanglement between distant nodes.

```
QUANTUM NETWORK STACK:
┌─────────────────────────────────────────┐
│  APPLICATION LAYER                       │
│  QKD sessions, teleportation, sensing   │
├─────────────────────────────────────────┤
│  TRANSPORT LAYER                         │
│  Acknowledgements, retransmission       │
├─────────────────────────────────────────┤
│  NETWORK LAYER                           │
│  Routing qubits through the network     │
├─────────────────────────────────────────┤
│  LINK LAYER                              │
│  Entanglement generation & storage      │
├─────────────────────────────────────────┤
│  PHYSICAL LAYER                          │
│  Photons in fiber / free space          │
└─────────────────────────────────────────┘
```

**Simulation Frameworks:**

| Framework | Best for | Speed | Detail |
|-----------|----------|-------|--------|
| QuNetSim | Quick prototyping, learning | Fast | Low |
| NetSquid | Hardware-realistic noise | Medium | High |
| SeQUeNCe | Large-scale networks | Parallel | High |

---

## B.2 Quantum Teleportation

**Teleportation ≠ Star Trek.** We teleport the *quantum state*, not matter.

### The 4-Step Protocol:

```
SETUP: Alice wants to send state |ψ⟩ to Bob.
       They share a Bell pair |Φ⁺⟩ beforehand.

       Alice has: |ψ⟩ (unknown state)  +  qubit A (her half of Bell pair)
       Bob has:   qubit B (his half of Bell pair)

┌─────────────────────────────────────────────────────────────┐
│ STEP 1: Alice does a Bell Measurement on (|ψ⟩, qubit A)    │
│   This projects the system into one of 4 Bell states.       │
│   Result = two classical bits (00, 01, 10, or 11)          │
│   IMPORTANT: |ψ⟩ is DESTROYED here (no-cloning is safe!)   │
├─────────────────────────────────────────────────────────────┤
│ STEP 2: Alice sends those 2 classical bits to Bob           │
│   (This is why teleportation doesn't break light speed:     │
│    you need classical communication to complete it!)        │
├─────────────────────────────────────────────────────────────┤
│ STEP 3: Bob applies a correction gate based on the 2 bits   │
│   Got 00? → do nothing    Got 01? → apply X gate            │
│   Got 10? → apply Z gate  Got 11? → apply X then Z gate     │
├─────────────────────────────────────────────────────────────┤
│ STEP 4: Bob's qubit B is now in state |ψ⟩ ✓                │
└─────────────────────────────────────────────────────────────┘
```

### The Circuit:

```
|ψ⟩ ─────────────●──[H]──[M1]─────────────────────────── (destroyed)
                  │                          │
|0⟩ ──[H]──●────⊕───────[M2]─────────────│─────────────── (used up)
            │                   ╔═════╗    │
|0⟩ ────────⊕──────────────────╣ BOB ╠────╡ applies Z^M1 X^M2
                                ╚═════╝    │
                                   Bob's qubit is now |ψ⟩ ✓
```

### QuNetSim Code (annotated):

```python
from qunetsim.components import Host, Network
from qunetsim.objects import Qubit

def teleportation_demo():
    """
    Alice teleports a qubit state to Bob.
    We prepare |ψ⟩ = S·H|0⟩, teleport it, then verify Bob got it.
    """
    # Set up the network
    network = Network.get_instance()
    network.start()
    alice = Host('Alice')
    bob   = Host('Bob')
    alice.add_connection('Bob')
    bob.add_connection('Alice')
    network.add_host(alice)
    network.add_host(bob)
    alice.start()
    bob.start()

    # --- The state Alice wants to teleport: |ψ⟩ = S·H|0⟩ ---
    psi = Qubit(alice)
    psi.H()    # |0⟩ → |+⟩ = (|0⟩+|1⟩)/√2
    psi.S()    # |+⟩ → (|0⟩+i|1⟩)/√2  = Y eigenstate

    # --- Create Bell pair between Alice and Bob ---
    epr_alice = Qubit(alice)
    epr_bob   = Qubit(alice)
    epr_alice.H()               # |0⟩ → |+⟩
    epr_alice.cnot(epr_bob)     # CNOT → |Φ⁺⟩ = (|00⟩+|11⟩)/√2

    # Send Bob's half of the Bell pair to him
    epr_id = alice.send_qubit('Bob', epr_bob, await_ack=True)

    # --- Alice's Bell Measurement on (psi, epr_alice) ---
    psi.cnot(epr_alice)         # CNOT: psi=control, epr_alice=target
    psi.H()                     # Hadamard on psi

    m1 = psi.measure()          # classical bit 1
    m2 = epr_alice.measure()    # classical bit 2

    # --- Send the 2 classical bits to Bob ---
    alice.send_classical('Bob', f"{m1}{m2}", await_ack=True)

    # --- Bob receives bits and corrects his qubit ---
    msg      = bob.get_classical('Alice', wait=5)
    c1, c2   = int(msg.content[0]), int(msg.content[1])
    received = bob.get_qubit('Alice', epr_id)

    if c2 == 1: received.X()    # bit-flip correction
    if c1 == 1: received.Z()    # phase-flip correction

    # --- VERIFY: undo the preparation to check we get |0⟩ ---
    received.S_dagger()         # undo S gate
    received.H()                # undo H gate
    result = received.measure() # should be 0 if teleportation worked!
    print(f"Result (should be 0): {result}")

    network.stop(stop_hosts=True)
```

---

## B.3 Entanglement Swapping — Connecting Strangers

### Why This Matters:

Direct entanglement = share fiber between two nodes.
At 200km, you lose ~99.9% of photons. Practically impossible.

**Solution:** Split the 200km into two 100km segments. Create entanglement over each segment. Then "swap" the entanglement to get end-to-end entanglement.

```
Before swapping:
  Alice ←──── |Φ⁺⟩ ────► Repeater ←──── |Φ⁺⟩ ────► Bob
               pair 1                    pair 2

After swapping (BSM at Repeater):
  Alice ←─────────────── |Φ⁺⟩ ─────────────────► Bob
                  (they've never directly interacted!)
```

### The Math:

```
Start with:
  |Φ⁺⟩_A,R₁  ⊗  |Φ⁺⟩_R₂,B

Expand (R₁ and R₂ are the repeater's two qubits):
  = ¼ × Σ_{m ∈ {Φ⁺,Φ⁻,Ψ⁺,Ψ⁻}} |m⟩_{R₁R₂} ⊗ (σ_m|Φ⁺⟩_{A,B})

Repeater measures R₁,R₂ in Bell basis → gets result |m⟩
Announces result to Bob
Bob applies correction σ_m to his qubit
→ Alice and Bob now share |Φ⁺⟩ ✓
```

---

## B.4 Entanglement Purification (DEJMPS)

### The Problem:

Long-distance entanglement is always NOISY. We model noise as a Werner state:
```
ρ = F|Φ⁺⟩⟨Φ⁺| + (1-F)/3 × (|Φ⁻⟩⟨Φ⁻| + |Ψ⁺⟩⟨Ψ⁺| + |Ψ⁻⟩⟨Ψ⁻|)

F = fidelity (how "good" the entanglement is)
F=1.0 → perfect Bell pair
F=0.5 → completely useless (random noise)
F<0.5 → worse than useless
```

### DEJMPS Protocol — Take 2 Bad Pairs, Get 1 Better Pair:

```
INPUTS: 2 noisy Bell pairs (fidelity F each)
        Alice holds: qubits a₁ and a₂
        Bob holds:   qubits b₁ and b₂

CIRCUIT (Alice's side mirrors Bob's side):

a₁ ──[Rx(π/2)]──●──[Measure]── result mₐ
                 │
a₂ ──[Rx(π/2)]──⊕

Bob does the same to b₁ and b₂.

DECISION:
  If mₐ == m_b (both got 0, or both got 1):
    → KEEP pair (a₂, b₂) as the purified output ✓
  If mₐ ≠ m_b:
    → DISCARD everything, start over ✗
```

### Fidelity Update Formula:

```
F' = (F² + ((1-F)/3)²)  /  (F² + 2F(1-F)/3 + 5((1-F)/3)²)

Example:
  F = 0.75  →  F' ≈ 0.82
  F = 0.82  →  F' ≈ 0.89
  F = 0.89  →  F' ≈ 0.94
  ...keeps improving until F → 1.0
  (as long as starting F > 0.5)
```

### Qiskit Code:

```python
from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator
import numpy as np

def dejmps_circuit(fidelity=0.75):
    """
    DEJMPS purification on 4 qubits: [a1, a2, b1, b2]
    Qubits 0,1 = Alice's two qubits
    Qubits 2,3 = Bob's two qubits
    """
    qc = QuantumCircuit(4, 2)    # 4 qubits, measure 2

    # --- Prepare two Bell pairs (|Φ⁺⟩ on (0,2) and (1,3)) ---
    qc.h(0); qc.cx(0, 2)        # pair 1: Alice(q0) ↔ Bob(q2)
    qc.h(1); qc.cx(1, 3)        # pair 2: Alice(q1) ↔ Bob(q3)

    # --- Simulate noise on pair 2 (imperfect entanglement) ---
    noise_angle = 2 * np.arccos(np.sqrt(fidelity))
    qc.rz(noise_angle, 1)        # phase rotation = decoherence

    qc.barrier()                 # visual separator in circuit

    # --- DEJMPS Step: Bilateral Rx(π/2) rotation ---
    # Alice applies Rx(+π/2) to her qubits
    qc.rx( np.pi/2, 0)
    qc.rx( np.pi/2, 1)
    # Bob applies Rx(-π/2) to his qubits (opposite sign!)
    qc.rx(-np.pi/2, 2)
    qc.rx(-np.pi/2, 3)

    # --- CNOT: pair 1 controls pair 2 ---
    qc.cx(0, 1)                  # Alice: q0 → q1
    qc.cx(2, 3)                  # Bob:   q2 → q3

    # --- Measure the target qubits (pair 2) ---
    qc.measure(1, 0)             # Alice measures a2 → classical bit 0
    qc.measure(3, 1)             # Bob measures b2   → classical bit 1

    # RESULT INTERPRETATION:
    # '00' or '11' → Alice and Bob agree → KEEP (a1,b1) as purified pair
    # '01' or '10' → Disagree → DISCARD everything

    return qc

# Run it
sim = AerSimulator()
qc  = dejmps_circuit(fidelity=0.75)
counts = sim.run(transpile(qc, sim), shots=1000).result().get_counts()

print("Measurement results (a2, b2):")
for outcome, count in sorted(counts.items()):
    label = "✓ KEEP" if outcome in ['00','11'] else "✗ DISCARD"
    print(f"  |{outcome}⟩ : {count:4d} shots  {label}")

success = (counts.get('00',0) + counts.get('11',0)) / 1000
print(f"\nPurification success rate: {success:.1%}")
```

---

## B.5 Quantum SDN — Traffic Control for the Quantum Internet

**Classical SDN analogy:** Instead of each router deciding its own routes, a central "controller" (like a traffic cop) sees the whole network and makes all routing decisions. Routers just forward as told.

**Quantum SDN:** The controller decides:
- Which QKD protocol to use on each link (BB84, MDI, CV?)
- When to attempt entanglement generation
- When to purify pairs vs. use them
- How to route qubits through a multi-node network

```
┌───────────────────────────────────────────────┐
│         Q-SDN CONTROLLER                       │
│  (has global view of whole quantum network)   │
│                                               │
│  ┌──────────────┐  ┌──────────────────────┐  │
│  │ Protocol     │  │ Entanglement          │  │
│  │ Selector     │  │ Scheduler             │  │
│  │ BB84/MDI/CV  │  │ (when to gen/purify)  │  │
│  └──────────────┘  └──────────────────────┘  │
└─────────────────────┬─────────────────────────┘
                      │ REST API (JSON over HTTP)
         ┌────────────┼────────────┐
         ▼            ▼            ▼
      Node A        Node B        Node C
   (QKD transceiver + quantum memory + classical switch)
```

### REST API for QKD Session Management:

```python
from fastapi import FastAPI
from pydantic import BaseModel
import sqlite3, time, hashlib, os

app = FastAPI(title="Q-SDN Controller API", version="1.0")

class EntanglementRequest(BaseModel):
    source_node:    str    # e.g., "Alice"
    dest_node:      str    # e.g., "Bob"
    protocol:       str    # "BB84" | "MDI-QKD" | "CV-QKD" | "TF-QKD"
    min_fidelity:   float  # 0.0 to 1.0
    key_length_bits: int   # how many secret bits needed

def get_db():
    conn = sqlite3.connect("qsdn.sqlite")    # persistent database
    conn.row_factory = sqlite3.Row
    return conn

@app.post("/sessions/create")
def create_session(req: EntanglementRequest):
    """
    Start a new QKD session. Assigns protocol, returns session ID.
    Uses Unix socket (never exposed to network → safer than TCP port).
    """
    session_id = hashlib.sha256(
        f"{req.source_node}{req.dest_node}{time.time()}".encode()
    ).hexdigest()[:16]           # 16-char hex session ID

    conn = get_db()
    conn.execute(
        "INSERT INTO sessions VALUES (?,?,?,?,?)",
        (session_id,
         f"{req.source_node},{req.dest_node}",
         req.protocol,
         time.time(),            # timestamp for audit trail
         "active")
    )
    conn.commit()

    return {
        "session_id": session_id,
        "selected_protocol": req.protocol,
        "estimated_key_rate_bps": _estimate_key_rate(req)
    }

@app.get("/sessions/{session_id}")
def get_session(session_id: str):
    row = get_db().execute(
        "SELECT * FROM sessions WHERE session_id=?", (session_id,)
    ).fetchone()
    return dict(row) if row else {"error": "Session not found"}

@app.delete("/sessions/{session_id}")
def terminate_session(session_id: str):
    get_db().execute(
        "UPDATE sessions SET status='terminated' WHERE session_id=?",
        (session_id,)
    )
    return {"status": "terminated", "session_id": session_id}

def _estimate_key_rate(req: EntanglementRequest) -> float:
    """Rough key rate estimate (bits/sec) based on protocol."""
    base = {"BB84": 1e6, "MDI-QKD": 1e5, "TF-QKD": 2e5, "CV-QKD": 5e6}
    return base.get(req.protocol, 1e5) * req.min_fidelity
```

> 💡 **Why FastAPI over Unix sockets?** Unix sockets never touch the network stack — they're kernel-internal. No IP address, no port, no firewall. Way harder to attack remotely than a localhost:5000 port.

---

# 🛡️ BRANCH C: Post-Quantum Cryptography (PQC)

## C.1 Why Does This Matter? (The Threat)

**Today:** Banks, governments, WhatsApp use RSA and ECC for encryption. These are based on math problems that are hard for classical computers.

**The problem:** A powerful enough quantum computer running **Shor's Algorithm** solves RSA in polynomial time. That means it could crack today's encryption in *hours*, not billions of years.

```
WHAT QUANTUM COMPUTERS CAN BREAK:
┌────────────────────┬──────────────────┬──────────────────────┐
│  Algorithm         │ Classical security│ After quantum attack │
├────────────────────┼──────────────────┼──────────────────────┤
│ RSA-2048           │ 2¹⁰⁴⁸ operations  │ BROKEN (Shor)        │
│ ECC-256 (Bitcoin!) │ 2¹²⁸ operations   │ BROKEN (Shor)        │
│ DH key exchange    │ 2¹²⁸ operations   │ BROKEN (Shor)        │
│ AES-256            │ 2²⁵⁶ operations   │ Weakened to 2¹²⁸     │
│                    │                  │ (Grover) → still OK  │
│ SHA-256            │ 2²⁵⁶ operations   │ Collision harder by  │
│                    │                  │ 2× only → still OK   │
└────────────────────┴──────────────────┴──────────────────────┘

Shor's Algorithm: O((log N)³) → polynomial time. RSA cracked!
Grover's Algorithm: O(√N) → quadratic speedup. Halves key strength.
```

**PQC = Cryptography that even a quantum computer can't break.**

---

## C.2 Lattice-Based Cryptography — The New Foundation

### What is a Lattice?

```
Imagine a grid of dots in very high-dimensional space (1000+ dimensions).

2D example (easy to picture):
  · · · · · · ·
  · · · · · · ·
  · · · · · · ·   ← each · is a lattice point
  · · · · · · ·

A lattice = all integer combinations of some basis vectors

HARD PROBLEMS in lattices:
  SVP (Shortest Vector Problem): Find the SHORTEST vector in the lattice.
  LWE (Learning With Errors):    Given scrambled equations, find the secret.
```

### LWE (Learning With Errors) — The Core:

```
SIMPLE EXAMPLE (3 equations):
  3s₁ + 2s₂ + 1s₃ = 7  (mod 17)  + small error e₁
  1s₁ + 4s₂ + 3s₃ = 11 (mod 17)  + small error e₂
  2s₁ + 1s₂ + 4s₃ = 5  (mod 17)  + small error e₃

  Given these noisy equations, find secret (s₁, s₂, s₃).
  
  In matrix form: b = A·s + e   (all mod q)
  A = public random matrix
  s = secret vector we want to find
  e = small error vector (like ±2)
  b = what you see publicly

  EASY task:  Given s, compute b.
  HARD task:  Given (A, b), find s.
              → Even a quantum computer can't do this efficiently!
```

### RING-LWE (Faster):

Same as LWE but in a polynomial ring: R = ℤ_q[x]/(xⁿ + 1)
This makes it O(n log n) instead of O(n²) — much faster.

---

## C.3 NIST PQC Standards (The New Crypto)

In 2024, NIST (USA's standards body) finalized these quantum-safe algorithms:

```
┌──────────────────┬───────────────────┬──────────────────────────────────────┐
│ Algorithm        │ Type              │ What it does + How                   │
├──────────────────┼───────────────────┼──────────────────────────────────────┤
│ CRYSTALS-Kyber   │ Lattice (RLWE)    │ Key Encapsulation: Alice encrypts    │
│ (FIPS 203)       │                   │ a random key using Bob's public key. │
│                  │                   │ Like RSA but quantum-safe.           │
│                  │                   │ Kyber-512=128bit, 768=192bit         │
├──────────────────┼───────────────────┼──────────────────────────────────────┤
│ CRYSTALS-        │ Lattice           │ Digital signatures: "This message    │
│ Dilithium        │ (Module-LWE/SIS)  │ came from me." Fast sign+verify.    │
│ (FIPS 204)       │                   │ 3 security levels                    │
├──────────────────┼───────────────────┼──────────────────────────────────────┤
│ FALCON           │ Lattice (NTRU)    │ Signatures with SMALLER signature   │
│ (FIPS 205)       │                   │ size than Dilithium. More complex   │
│                  │                   │ to implement (floating point traps) │
├──────────────────┼───────────────────┼──────────────────────────────────────┤
│ SPHINCS+         │ Hash-based        │ Signatures using only hash functions │
│ (FIPS 206)       │                   │ No lattices needed. Conservative    │
│                  │                   │ choice. Slower, larger signatures.  │
└──────────────────┴───────────────────┴──────────────────────────────────────┘
```

### Kyber Key Encapsulation (Simplified):

```
KEY GENERATION (Bob):
  A ← random matrix in R_q^(k×k)        ← public random seed
  s, e ← small random vectors (error)   ← private key s
  t = A·s + e                            ← public key = (A, t)

  Bob shares: pk = (A, t)
  Bob keeps:  sk = s

ENCAPSULATION (Alice wants to send Bob a secret key):
  r, e₁, e₂ ← small random vectors
  u = Aᵀ·r + e₁                         ← first part of ciphertext
  v = tᵀ·r + e₂ + ⌊q/2⌋·m              ← second part (m = random seed)
  Send ciphertext (u, v) to Bob
  Alice's shared key = derive_from(m)

DECAPSULATION (Bob recovers the secret):
  m' = round( v - sᵀ·u )                ← small errors cancel out!
  Bob's shared key = derive_from(m')

  Both Alice and Bob now have the same key, but no eavesdropper can find it
  because finding s from (A, t) = LWE problem (quantum-hard)
```

---

## C.4 Your PQC Browser Architecture (The Army Submission)

### Full System (3-Layer + Backend):

```
╔══════════════════════════════════════════════════════════════╗
║               PyQt5 USER INTERFACE                           ║
║   Real-time security dashboard  |  Threat map (offline)     ║
╠══════════════════════════════════════════════════════════════╣
║               LAYER 3: PQC SECURITY                          ║
║   Kyber-768 key encapsulation (quantum-safe key exchange)    ║
║   Dilithium-3 message signing (quantum-safe signatures)      ║
║   AES-256-GCM symmetric encryption (fast bulk data)         ║
║   Timestamped packets with HMAC (replay attack protection)   ║
╠══════════════════════════════════════════════════════════════╣
║               LAYER 2: P2P ROUTING                           ║
║   LPI (Low Probability of Intercept) — DRDO-inspired        ║
║   No central DNS/server → no single point to attack          ║
║   Offline graph routing (Dijkstra on stored topology)        ║
║   Onion-style relaying (multiple hops, each encrypted)       ║
╠══════════════════════════════════════════════════════════════╣
║               LAYER 1: SECURE BROWSER CORE                   ║
║   Hardened Chromium (JavaScript JIT disabled)                ║
║   Sandboxed renderer process                                 ║
║   Certificate pinning (reject fake TLS certs)               ║
╠══════════════════════════════════════════════════════════════╣
║               FastAPI ← over Unix socket (not TCP!)          ║
║               SQLite: sessions | certificates | history      ║
╚══════════════════════════════════════════════════════════════╝
```

### Timestamped Packets (Anti-Replay Protection):

```python
import time, hashlib, hmac, os

def create_packet(payload: bytes, pqc_key: bytes) -> dict:
    """
    Wrap payload in a tamper-evident, timestamped packet.
    Even if Eve records and replays old packets later, they'll be rejected.
    """
    timestamp = int(time.time() * 1000)   # milliseconds since epoch
    nonce     = os.urandom(16)            # random 16 bytes (never reuse!)

    # HMAC = Hash-based Message Authentication Code
    # Covers: timestamp + nonce + payload
    # → Any change to any of these → MAC mismatch → rejected
    mac = hmac.new(
        pqc_key,
        timestamp.to_bytes(8, 'big') + nonce + payload,
        hashlib.sha3_256
    ).digest()

    return {
        "timestamp": timestamp,
        "nonce":     nonce.hex(),
        "payload":   payload.hex(),
        "mac":       mac.hex()
    }

def verify_packet(packet: dict, pqc_key: bytes, max_skew_ms=5000) -> bool:
    """
    Verify a received packet.
    Rejects: old packets (replay), tampered packets, wrong key.
    max_skew_ms = 5000 means reject packets older than 5 seconds.
    """
    now = int(time.time() * 1000)
    ts  = packet["timestamp"]

    # REPLAY CHECK: reject if packet is too old
    if abs(now - ts) > max_skew_ms:
        return False    # "This packet is 10 seconds old → replay attack!"

    # TAMPER CHECK: recompute MAC and compare
    payload      = bytes.fromhex(packet["payload"])
    nonce        = bytes.fromhex(packet["nonce"])
    expected_mac = hmac.new(
        pqc_key,
        ts.to_bytes(8, 'big') + nonce + payload,
        hashlib.sha3_256
    ).digest()

    # constant-time comparison (prevents timing attacks)
    return hmac.compare_digest(expected_mac, bytes.fromhex(packet["mac"]))
```

---

# 🔧 BRANCH D: Quantum Error Correction (QEC)

## D.1 Why Is This Hard?

**Classical:** Bit is 0 or 1. Copy it 3 times → [0,0,0]. One flips → [0,0,1]. Majority vote → 0. Done.

**Quantum problems:**
```
1. No Cloning      → Can't copy the qubit to check it!
2. Continuous noise → Errors aren't just bit-flips; they're continuous rotations.
3. Measurement     → Looking at the qubit destroys its quantum state!

Solutions:
  1. Encode into entangled multi-qubit states (not copies, but code spaces)
  2. Syndrome measurement: check PARITIES without revealing the state
  3. Ancilla qubits: measure them, not the data qubits
```

---

## D.2 3-Qubit Repetition Code

**Protects against:** bit-flip errors (X gate applied accidentally)

```
ENCODING:
  Logical 0 = |000⟩    (physical 3 qubits)
  Logical 1 = |111⟩
  
  Superposition: α|0⟩ + β|1⟩  →  α|000⟩ + β|111⟩

ENCODING CIRCUIT:
  |ψ⟩ = α|0⟩+β|1⟩  ─────●─────●──  data qubit 0
                          │     │
  |0⟩              ──[CNOT]─────── data qubit 1
                                │
  |0⟩              ──────[CNOT]──  data qubit 2
```

**Error Detection WITHOUT measuring the qubits directly:**
```
Measure: Z₁Z₂ = "do qubits 1 and 2 agree?"
         Z₂Z₃ = "do qubits 2 and 3 agree?"

┌─────────────┬─────────────┬────────────────┐
│  Z₁Z₂ result│  Z₂Z₃ result│  Error location│
├─────────────┼─────────────┼────────────────┤
│     +1      │     +1      │  No error       │
│     -1      │     +1      │  Qubit 1 flipped│
│     +1      │     -1      │  Qubit 3 flipped│
│     -1      │     -1      │  Qubit 2 flipped│
└─────────────┴─────────────┴────────────────┘

FIX: Apply X gate to the identified qubit.

NOTE: This ONLY fixes bit-flip errors (X).
      It CANNOT fix phase-flip errors (Z).
      For both: need Shor's 9-qubit code.
```

---

## D.3 Shor Code — 9 Qubits, Fixes Everything

**Idea:** Nest two codes — an outer phase-flip code wrapping an inner bit-flip code.

```
OUTER CODE (protects against Z/phase errors):
  |0⟩_L = |+++⟩  where |+⟩ is itself encoded...
  |1⟩_L = |---⟩

INNER CODE (protects against X/bit errors):
  Each |+⟩ = (|000⟩+|111⟩)/√2   (3-qubit repetition)
  Each |-⟩ = (|000⟩-|111⟩)/√2

FULL ENCODING (9 physical qubits):
  |0⟩_L = (|000⟩+|111⟩)(|000⟩+|111⟩)(|000⟩+|111⟩) / 2√2
  |1⟩_L = (|000⟩-|111⟩)(|000⟩-|111⟩)(|000⟩-|111⟩) / 2√2

Can correct: 1 arbitrary single-qubit error (any combination of X, Y, Z)
```

---

## D.4 Stabilizer Codes — The General Framework

**Key insight:** Instead of writing out the full quantum state, describe the code by its *symmetries*.

```
A STABILIZER GROUP S is a set of Pauli operators that all:
  1. Commute with each other: [gᵢ, gⱼ] = 0
  2. Fix the code space: g|ψ⟩ = +|ψ⟩  for all g ∈ S

For the 3-qubit code:
  Stabilizers: S = {Z₁Z₂, Z₂Z₃}

  Z₁Z₂ |000⟩ = (+1)(+1)|000⟩ = |000⟩  ✓
  Z₁Z₂ |111⟩ = (-1)(-1)|111⟩ = |111⟩  ✓

  An error E anticommutes with some stabilizer gᵢ:
  → measuring gᵢ gives -1 → "there's an error affecting gᵢ"
  → this gives us the SYNDROME without revealing the actual state!
```

---

## D.5 Surface Codes — The Practical Choice

Qubits on a 2D grid. Best known code for physical hardware.

```
DATA QUBIT LAYOUT:
  d─a─d─a─d
  │ │ │ │ │
  b─d─b─d─b
  │ │ │ │ │
  d─a─d─a─d

  d = data qubit (stores information)
  a = ancilla for X-stabilizer (vertex stabilizer XXXX)
  b = ancilla for Z-stabilizer (plaquette stabilizer ZZZZ)

ERROR THRESHOLD: ~1% per gate operation
  → If physical error rate < 1%, logical error rate decreases as you scale up!
  → Logical error rate: L ~ (p/p_th)^(d/2)  where d = code distance

ADVANTAGE over other codes:
  Only needs nearest-neighbor interactions
  Compatible with superconducting qubit arrays (IBM, Google)
  Highly scalable: just add more qubits
```

---

# 💻 BRANCH E: IBM Quantum / Qiskit

## E.1 Bell States + CHSH Inequality (Proving Entanglement is Real)

### CHSH Inequality — The Ultimate Proof of Entanglement:

```
SETUP: Alice measures her qubit at angle a or a'
       Bob measures his qubit at angle b or b'

Define correlation: E(a,b) = P(same result) - P(different result)

CHSH value: S = E(a,b) - E(a,b') + E(a',b) + E(a',b')

LOCAL REALISM (hidden variables): |S| ≤ 2    ← Bell inequality
QUANTUM MECHANICS:                |S| ≤ 2√2 ≈ 2.828  ← Tsirelson bound

If we measure S > 2 → quantum entanglement is REAL, not just hidden info!

OPTIMAL ANGLES for maximum violation:
  a  = 0°
  a' = 90°
  b  = 45°
  b' = 135°
  
  Predicted: S = 2√2 ≈ 2.828
```

```python
from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator
import numpy as np

def chsh_correlation(theta_a: float, theta_b: float, shots=8192) -> float:
    """
    Measure E(a,b) = ⟨AB⟩ for CHSH test.
    theta_a, theta_b = measurement angles in RADIANS.
    Returns value in [-1, +1].
    """
    qc = QuantumCircuit(2, 2)

    # Prepare Bell state |Φ⁺⟩ = (|00⟩+|11⟩)/√2
    qc.h(0)             # |0⟩ → |+⟩
    qc.cx(0, 1)         # CNOT → entangled!

    # Rotate to measurement angles
    qc.ry(2 * theta_a, 0)    # Alice measures at angle theta_a
    qc.ry(2 * theta_b, 1)    # Bob measures at angle theta_b
    qc.measure([0, 1], [0, 1])

    sim    = AerSimulator()
    counts = sim.run(transpile(qc, sim), shots=shots).result().get_counts()

    # E(a,b) = P(both same) - P(different)
    # = P(00) + P(11) - P(01) - P(10)
    p00 = counts.get('00', 0) / shots
    p11 = counts.get('11', 0) / shots
    p01 = counts.get('01', 0) / shots
    p10 = counts.get('10', 0) / shots

    return p00 + p11 - p01 - p10

# Optimal CHSH angles
a,  a_ = 0.0,         np.pi/4      # Alice: 0° and 45°
b,  b_ = np.pi/8,    -np.pi/8     # Bob: 22.5° and -22.5°

E_ab   = chsh_correlation(a,  b)
E_ab_  = chsh_correlation(a,  b_)
E_a_b  = chsh_correlation(a_, b)
E_a_b_ = chsh_correlation(a_, b_)

S = E_ab - E_ab_ + E_a_b + E_a_b_
print(f"S = {S:.4f}")
print(f"Classical limit: 2.0000")
print(f"Quantum limit:   {2*np.sqrt(2):.4f}")
print(f"Bell inequality violated? {abs(S) > 2}")
```

---

## E.2 Deutsch-Jozsa Algorithm

**Problem:** You're given a magic black box (oracle) computing `f(x) → {0 or 1}`.
The oracle is PROMISED to be either:
- **Constant:** always outputs 0, or always outputs 1
- **Balanced:** outputs 0 for exactly half the inputs, 1 for the other half

**Question:** Which one is it?

```
Classical computer: must query up to 2^(n-1) + 1 times in worst case.
Quantum computer:   ALWAYS answers in exactly 1 query!

WHY? Quantum interference. The H gates create all possible inputs simultaneously.
The oracle phases them. The final H gates cancel phases of the balanced case.

RESULT after final measurement:
  Constant oracle → ALL qubits measure to |0⟩ (all zeros)
  Balanced oracle → AT LEAST ONE qubit is 1 (never all zeros)
```

```python
def deutsch_jozsa(oracle_type='balanced', n=3):
    """
    n-bit Deutsch-Jozsa algorithm.
    1 quantum query → determine constant vs balanced.
    """
    qc = QuantumCircuit(n + 1, n)   # n input qubits + 1 ancilla (output qubit)

    # INITIALIZE ancilla to |−⟩ = H|1⟩
    # This makes the oracle "write" into phase instead of amplitude
    qc.x(n)           # flip ancilla: |0⟩ → |1⟩
    qc.h(n)           # Hadamard: |1⟩ → |-⟩ = (|0⟩-|1⟩)/√2

    # APPLY H to all input qubits → equal superposition of all 2ⁿ inputs
    qc.h(range(n))

    qc.barrier()      # visual divider

    # ORACLE (the black box)
    if oracle_type == 'constant':
        pass          # f(x) = 0 everywhere → identity (do nothing)

    elif oracle_type == 'balanced':
        # f(x) = x₀ (first bit of input)
        qc.cx(0, n)   # CNOT: control=q0 (input), target=ancilla

    qc.barrier()

    # APPLY H again to input qubits (interference step)
    qc.h(range(n))

    # MEASURE input qubits
    qc.measure(range(n), range(n))

    return qc

sim = AerSimulator()
for oracle in ['constant', 'balanced']:
    qc     = deutsch_jozsa(oracle_type=oracle, n=3)
    counts = sim.run(transpile(qc, sim), shots=100).result().get_counts()
    verdict = 'CONSTANT' if '000' in counts else 'BALANCED'
    print(f"Oracle={oracle:10s} | Counts={counts} | → {verdict}")
```

---

# 🚀 BRANCH F: Advanced SDN Projects

## F.1 Hybrid DV-CV SDN Simulator

### Choosing the Right Protocol Per Link:

```
┌──────────────────────┬────────────────────┬───────────────────────┐
│ Property             │ DV-QKD (BB84/MDI)  │ CV-QKD (GMCS)        │
├──────────────────────┼────────────────────┼───────────────────────┤
│ Photon type          │ Single photons      │ Coherent laser light  │
│ Detector             │ SNSPD (-270°C, $$$) │ Homodyne (room temp) │
│ Key rate             │ Lower               │ Higher (short range)  │
│ Max distance         │ ~500km (TF-QKD)     │ ~100km practical      │
│ Fiber compatibility  │ Dedicated dark fiber│ Standard telecom      │
│ Cost                 │ Very high           │ Moderate              │
└──────────────────────┴────────────────────┴───────────────────────┘
```

```python
def select_protocol(link: dict) -> str:
    """
    Q-SDN controller automatically picks the best QKD protocol.
    link = { distance_km, loss_dB, has_snspd, has_quantum_memory }
    """
    d    = link['distance_km']
    snspd = link['has_snspd']
    qmem  = link['has_quantum_memory']

    if d > 300 and snspd:
        return 'TF-QKD'      # long distance, beats PLOB bound
    elif d > 100 and qmem:
        return 'MDI-QKD'     # repeater available, secure against detector attacks
    elif d < 80 and not snspd:
        return 'CV-QKD'      # short range, cheap detectors
    else:
        return 'BB84'        # default workhorse
```

---

## F.2 ML-Optimized Entanglement Distribution

### The Problem:

```
Quantum memories have a "coherence time" T₂ — they forget their state after ~ms.
Links are probabilistic — entanglement generation succeeds maybe 1% of attempts.

Question: Given a complex network, WHEN should each node try to generate
          entanglement vs. wait vs. purify existing pairs vs. swap?

This is a sequential decision problem → Reinforcement Learning!
```

### RL Formulation:

```
STATE s  = (fidelity of each stored pair,
            age of each pair,
            queue depth at each node,
            link success probability)

ACTION a = (try_entangle on link L,
            perform_purification on pair P,
            perform_swapping,
            wait)

REWARD r = +1.0  if end-to-end Bell pair delivered with F > threshold
         = -0.01 per time step (urgency to use memory before it decays)
         = -1.0  if memory expires (wasted resource)

Learn policy π(s) → a via Q-learning or actor-critic
```

```python
import numpy as np
from sklearn.ensemble import GradientBoostingClassifier

def build_training_data(n=1000):
    """
    Features: [link_fidelity, memory_age_ms, queue_depth, distance_km]
    Labels: 0=wait, 1=entangle, 2=purify, 3=swap
    """
    np.random.seed(42)
    X = np.column_stack([
        np.random.uniform(0.7, 1.0, n),
        np.random.exponential(10, n),
        np.random.randint(0, 5, n),
        np.random.uniform(10, 200, n)
    ])
    y = np.where(X[:,0] > 0.90, 1,
        np.where(X[:,0] < 0.75, 2,
        np.where(X[:,1] > 50, 3, 0)))
    return X, y

X, y = build_training_data()
clf  = GradientBoostingClassifier(n_estimators=100, max_depth=4, random_state=0)
clf.fit(X, y)

state = np.array([[0.82, 15.0, 2, 80.0]])
action_names = {0: 'wait', 1: 'entangle', 2: 'purify', 3: 'swap'}
print(f"Recommended action: {action_names[clf.predict(state)[0]]}")
```

---

## F.3 Quantum Dot Source Characterization

### What is a Quantum Dot?

A quantum dot is a tiny semiconductor crystal (2-10 nanometers wide). When you shine a laser on it, it emits **exactly ONE photon at a time** — perfect for QKD!

### Three Key Metrics:

```
1. BRIGHTNESS = how many photons we collect per excitation pulse
   Limited by: collection optics, quantum efficiency, excitation method
   Goal: as high as possible (>50% is excellent)

2. PURITY = g²(0) — "two-photon suppression"
   
   SETUP: Hanbury Brown-Twiss (HBT) experiment:
   
     Quantum dot
          │
          ▼
     [50:50 beamsplitter]
          /          \
         ▼            ▼
    Detector 1    Detector 2
         \            /
          ▼          ▼
       [Time-Correlator]
       plots: coincidences vs. time delay τ
   
   ┌─────────────────────┬─────────────────────────────────────────────┐
   │  g²(0) value        │  Meaning                                    │
   ├─────────────────────┼─────────────────────────────────────────────┤
   │  0.0                │  Perfect single-photon source (ideal)       │
   │  < 0.5              │  Confirmed non-classical (single photon!)   │
   │  1.0                │  Classical laser (Poisson distribution)     │
   │  > 1.0              │  Bunched light (thermal/chaotic source)     │
   └─────────────────────┴─────────────────────────────────────────────┘

3. INDISTINGUISHABILITY — Hong-Ou-Mandel (HOM) visibility
   
   SETUP: Two photons from the same QD arrive at a beamsplitter:
   
     photon 1 ──►[50:50 BS]◄── photon 2
                    │  │
                   D₁  D₂
   
   If photons are IDENTICAL → quantum interference → they ALWAYS exit together
   → Coincidence rate = 0!
   
   HOM Visibility = (R_classical - R_quantum) / R_classical
   V = 1.0 → perfectly indistinguishable photons (ideal)
   
   Why it matters: Multi-photon protocols (MDI-QKD, teleportation) REQUIRE
   indistinguishable photons. Bad indistinguishability → high QBER.
```

---

# 📝 BRANCH G: Interview Q&A — Full Answers

## G.1 Core Conceptual Questions

**Q: Why use QKD instead of just using stronger classical encryption?**

> Classical encryption (RSA, ECC) is based on math problems being hard to solve. Hard today, but maybe not tomorrow — especially with quantum computers running Shor's algorithm. QKD security comes from PHYSICS LAWS (no-cloning, measurement disturbance), not math. Laws of physics don't become easier with better computers.

---

**Q: What is the difference between QKD and PQC?**

```
┌─────────────────┬──────────────────────┬──────────────────────────┐
│                 │        QKD           │         PQC              │
├─────────────────┼──────────────────────┼──────────────────────────┤
│ Security basis  │ Laws of physics      │ Hard math problems       │
│ Hardware needed │ Quantum channel,     │ Just a regular computer  │
│                 │ photon detectors     │                          │
│ Distance limit  │ Yes (~hundreds km)   │ No limit (just internet) │
│ Deployment      │ Specialized hardware │ Software update          │
│ Cost            │ Very expensive       │ Cheap                    │
│ Security proof  │ Unconditional*       │ Computational assumption │
└─────────────────┴──────────────────────┴──────────────────────────┘
*Unconditional = even infinite computing power can't break it
```

---

**Q: Why does Eve introduce exactly 25% QBER in BB84 intercept-resend?**

```
Eve intercepts every qubit. For each one:

Step 1: Eve picks a random basis (Z or X) to measure in.
        Probability she picks the WRONG basis = 50%

Step 2: IF she picks wrong basis:
        Her measurement result is random (50% chance it's wrong)
        She re-sends a qubit in the wrong state
        Bob (using the right basis) gets a random result

Combined error:
  P(error | wrong basis) × P(wrong basis) = 50% × 50% = 25% ✓
```

---

**Q: Can MDI-QKD work if Charlie is completely evil?**

> Yes! That's literally the point of MDI. Charlie can be Eve's own spy device. He only ever announces **classical** information (which Bell state he measured). Alice and Bob can verify their own data to detect any manipulation, regardless of what Charlie does. Security proofs for MDI-QKD formally cover "adversarial Charlie."

---

**Q: Why does TF-QKD beat the PLOB bound?**

```
PLOB bound applies to protocols that directly transmit entanglement or qubits.
Key rate ≤ -log₂(1-η) ≈ η  (linear in transmittance)

TF-QKD doesn't transmit entanglement directly.
Alice and Bob each send HALF A PHOTON (coherent states) to Charlie.
Charlie performs SINGLE-PHOTON INTERFERENCE (not BSM).

The key correlations come from which-path interference, and
mathematically this scales as √η instead of η.

At 300km:  η ≈ 10⁻³
Standard:  K ∝ 10⁻³      (1 bit per 1000 photons)
TF-QKD:    K ∝ √10⁻³ ≈ 0.03  (30× better!)
```

---

## G.2 Math/Derivation Questions

**Q: Derive the BB84 secure key rate.**

```
Use the Devetak-Winter formula:
  K ≥ I(A:B) - χ(A:E)

I(A:B) = Shannon mutual information between Alice and Bob
       = 1 - H(QBER)         where H(Q) = -Q log₂Q - (1-Q)log₂(1-Q)

χ(A:E) = Holevo bound on Eve's information (can't exceed this)
       ≤ H(QBER)

So:
  K ≥ 1 - H(QBER) - H(QBER) = 1 - 2H(QBER)

K > 0 requires:
  H(QBER) < 0.5
  QBER < 11%  ← That's where the 11% threshold comes from!
```

---

**Q: What is the Holevo bound and why does it limit Eve?**

```
For any quantum channel where Alice sends states ρᵢ with probabilities pᵢ:

χ = S(Σᵢ pᵢ ρᵢ) - Σᵢ pᵢ S(ρᵢ)

where S(ρ) = -Tr(ρ log₂ ρ) = von Neumann entropy

I(X:M) ≤ χ    ← Holevo theorem: accessible information ≤ Holevo χ

Eve's states become highly mixed from partial information
→ S(ρ_Eve) is high → χ is bounded
→ Even with perfect quantum memory, Eve can't extract more than H(QBER) bits/bit
```

---

**Q: Prove CHSH maximum for quantum = 2√2.**

```
For |Φ⁺⟩, the correlation function is: E(a, b) = -cos(a - b)

CHSH: S = E(a,b) - E(a,b') + E(a',b) + E(a',b')

Using optimal angles a=0, a'=π/2, b=π/4, b'=-π/4:

  E(0, π/4)    = -cos(-π/4)  = -1/√2
  E(0, -π/4)   = -cos(π/4)   = -1/√2
  E(π/2, π/4)  = -cos(π/4)   = -1/√2
  E(π/2, -π/4) = -cos(3π/4)  = +1/√2

  |S| = |-1/√2 - (-1/√2) + (-1/√2) + 1/√2|

Using the operator norm argument (Tsirelson 1980):
  ||CHSH operator||_∞ = 2√2
  → Maximum achievable |S| = 2√2 ≈ 2.828  ✓
```

---

## G.3 System Design Question

**Q: Design a QKD-secured communication system for two Army posts 200km apart.**

```
PHYSICAL LAYER:
  Protocol: TF-QKD (200km > 100km safe limit for standard QKD)
  Fiber: Dedicated dark fiber (no WDM noise from other traffic)
  Detectors: SNSPD (>90% efficiency, needed for TF-QKD)
  Mid-node: Charlie station at 100km mark for TF-QKD interference

NETWORK LAYER:
  Q-SDN Controller at each post
  REST API for session management
  Classical authenticated channel alongside quantum
  Fallback: PQC (Kyber + Dilithium) if QKD unavailable

KEY MANAGEMENT:
  Keys in HSM (Hardware Security Module, FIPS 140-3 Level 3)
  Most sensitive traffic: OTP with QKD-generated keys
  Auto key-refresh every hour
  Automatic abort + zeroization if QBER > 11%

MONITORING:
  Real-time QBER dashboard (alert at QBER > 5%)
  OTDR: optical tampering detection on fiber
  Auto abort at QBER > 11% → switch to PQC backup

REDUNDANCY:
  Free-space QKD link (satellite/line-of-sight backup)
  PQC-encrypted classical fallback (always available)
```

---

## G.4 FPGA / Hardware Questions

**Q: What FPGA skills are relevant to quantum networks?**

```
FPGA ROLES IN QKD HARDWARE:

1. TIMING ELECTRONICS (most critical)
   TCSPC = Time-Correlated Single Photon Counting
   
   Photon arrives → electrical pulse → FPGA timestamps it
   Resolution: 100 picoseconds (= 0.1 nanoseconds)
   → Critical for: HOM dip, timing sidechannel immunity

2. SIFTING HARDWARE
   BB84 sifting at GHz clock rates:
   - Alice's basis announcements → serial data stream into FPGA
   - XOR comparison at full line rate
   - Output: sifted key bits to classical processor

3. POST-PROCESSING ACCELERATION
   LDPC Decoding:    belief-propagation on FPGA 10-100x faster than CPU
   Privacy Amp:      Toeplitz matrix-vector multiply in hardware
   NIST randomness:  SP800-90B entropy tests in real time on FPGA

4. P4 LANGUAGE FOR QUANTUM SDN
   P4 = programming language for packet processing pipelines
   Run on FPGA-based SmartNICs
   Process QKD classical control messages at <100ns latency
   (critical because quantum memories decay in milliseconds)
```

---

## G.5 Fiber Optics / Instrumentation

```
┌──────────────────┬───────────────────────────────┬────────────────────────────┐
│ Term             │ What it is                    │ Why it matters for QKD     │
├──────────────────┼───────────────────────────────┼────────────────────────────┤
│ Attenuation      │ Light power loss in fiber     │ 0.2 dB/km @ 1550nm        │
│                  │ (dB/km)                       │ Limits QKD range           │
├──────────────────┼───────────────────────────────┼────────────────────────────┤
│ Chromatic        │ Different colors travel at    │ Spreads photon timing      │
│ dispersion       │ different speeds              │ Smears our timestamp       │
├──────────────────┼───────────────────────────────┼────────────────────────────┤
│ PMD              │ Two polarizations travel at   │ Scrambles qubit            │
│ (Pol. Mode Disp.)│ slightly different speeds     │ polarization encoding!     │
├──────────────────┼───────────────────────────────┼────────────────────────────┤
│ WDM              │ Multiple wavelengths on one   │ QKD shares fiber with      │
│                  │ fiber (like multi-lane highway)│ classical traffic at diff λ│
├──────────────────┼───────────────────────────────┼────────────────────────────┤
│ OTDR             │ Send laser pulse, analyze     │ Detect physical fiber      │
│                  │ reflections vs. time          │ tapping or cutting         │
├──────────────────┼───────────────────────────────┼────────────────────────────┤
│ SNSPD            │ Superconducting Nanowire      │ >90% efficiency            │
│                  │ Single Photon Detector (-270°C)│ ~10 dark counts/second    │
├──────────────────┼───────────────────────────────┼────────────────────────────┤
│ SPAD             │ Single-Photon Avalanche Diode │ Cheaper, room temperature  │
│                  │ (semiconductor detector)      │ ~50% efficiency, more noise│
└──────────────────┴───────────────────────────────┴────────────────────────────┘
```

---

# ⚡ Quick Revision — The "Must Know Cold" List

```
╔══════════════════════════════════════════════════════════════════╗
║               15 THINGS TO KNOW COLD                            ║
╠══════════════════════════════════════════════════════════════════╣
║  1. BB84      States used, 4-step protocol, QBER threshold 11% ║
║  2. BB84      Key rate formula: K ≥ 1 - 2H(QBER)               ║
║  3. MDI-QKD   Why (detector attacks), how (BSM at Charlie)      ║
║  4. MDI-QKD   Decoy states: P(n) = μⁿe^{-μ}/n!                 ║
║  5. TF-QKD    PLOB bound (K∝η), TF-QKD beats it (K∝√η)        ║
║  6. CV-QKD    Gaussian modulation, homodyne, reconciliation      ║
║  7. No-cloning Proof: linearity of QM → can't clone unknown     ║
║  8. Bell states All 4: Φ±, Ψ±. How to make |Φ⁺⟩: H then CNOT  ║
║  9. CHSH      S ≤ 2 (classical), S ≤ 2√2 (quantum). S>2 = ✓   ║
║ 10. Teleport  4 steps: EPR → BSM → 2 classical bits → correct  ║
║ 11. E-swapping Connect strangers through BSM at middle node     ║
║ 12. DEJMPS    2 noisy pairs → 1 better pair. Keep if m_a=m_b   ║
║ 13. 3-qubit   |0_L⟩=|000⟩. Syndromes: Z₁Z₂ and Z₂Z₃           ║
║ 14. Surface   Threshold ~1%. XXXX vertex, ZZZZ plaquette        ║
║ 15. Toeplitz  T_{ij}=t_{i-j}. Needs only n+m-1 random bits     ║
╠══════════════════════════════════════════════════════════════════╣
║  KYBER:     b = As + e (LWE). pk=(A,b), sk=s                   ║
║  DILITHIUM: Fiat-Shamir + abort. Module-LWE + Module-SIS       ║
║  SPHINCS+:  Hash-only. Stateless. Conservative. Slower.         ║
╠══════════════════════════════════════════════════════════════════╣
║  YOUR 30-SECOND PITCH:                                          ║
║  "I spent 2 years building from quantum foundations up to        ║
║  full protocol implementations — BB84 through TF-QKD in         ║
║  Qiskit, network simulations in QuNetSim and NetSquid, and a    ║
║  real PQC system submitted to the Army Design Bureau. I'm        ║
║  particularly interested in the hardware-software interface:     ║
║  FPGA-accelerated QKD post-processing and SDN control of         ║
║  quantum networks — exactly what TAHQEECAT is building."         ║
╚══════════════════════════════════════════════════════════════════╝
```

---

*Run all code with: `pip install qiskit qiskit-aer qunetsim fastapi numpy scikit-learn`*
*Math notation: |ψ⟩ = "ket psi" · ⟨ψ| = "bra psi" · ⟨φ|ψ⟩ = inner product (overlap)*
