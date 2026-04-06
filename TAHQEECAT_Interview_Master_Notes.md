# TAHQEECAT Interview Master Notes
### TowArds Trusted node free Hybrid Quantum sEcure CommunicATion networks
#### IIT Delhi — Senior Project Assistant Position (IITD/IRD/058/2026)
#### Prepared for: Utkrisht Sharma | Interviewers: Prof. Bhaskar Kanseri & Dr. Anuj Agrawal

---

> **How to use this document:** Read top-to-bottom once slowly. Then use the section headers to revisit weak spots. The "🎤 Say This In Interview" boxes are your verbal answers — practice them out loud. The "🔗 Your Projects" boxes are where you connect your work to theirs.

---

## 🗺️ Big Picture: What Is TAHQEECAT and Why Does It Matter?

TAHQEECAT is a research project at IIT Delhi funded by India's National Quantum Mission (NQM), which has allocated ₹6,000 crore for quantum technology development from 2023 to 2031. The project sits at the intersection of two major research thrusts happening at IIT Delhi right now.

The first thrust is Prof. Bhaskar Kanseri's EQUIP lab (Experimental Quantum Interferometry and Polarization), which has been doing groundbreaking experimental QKD work — they demonstrated trusted-node-free QKD over 380 km in standard telecom fiber in 2023, which was an international first for the DPS-QKD protocol, and then demonstrated free-space entanglement-based QKD over 1 km on the IIT Delhi campus in June 2025 in collaboration with DRDO.

The second thrust is Dr. Anuj Agrawal's networking research — he did his PhD on elastic optical networks, then spent time at IIT Gandhinagar and Trinity College Dublin working specifically on quantum entanglement distribution over optical networks, including routing and spectrum allocation for broadband EPR pair sources (his 2024-2025 papers with the JSAC group).

TAHQEECAT brings both together: **take the experimental QKD advances and figure out how to build actual large-scale networks with them, eliminating the weakest link — the trusted node.**

---

## 🔴 PART 1: THE CORE PROBLEM — Trusted Nodes and Why We Need to Eliminate Them

### 1.1 What is a Trusted Node? (The Root Problem)

Here is the problem that TAHQEECAT is fundamentally trying to solve. Imagine Alice in Delhi wants to share a secret key with Bob in Mumbai — that's about 1,400 km. Single-photon QKD has a hard range limit because photons get absorbed in fiber (about 0.2 dB/km loss at 1550 nm wavelength). By the time you reach ~200 km, the photon detection rate becomes too low to generate a useful key.

The classical engineering solution was to put **relay nodes** in between. Alice does QKD with Node 1 in Nagpur (say, 700 km), Node 1 does QKD with Bob in Mumbai (another 700 km). The key gets "relayed" through Node 1.

**The security catastrophe:** Node 1 has to decrypt the key from Alice, then re-encrypt it for Bob. This means Node 1 knows the full key. If Node 1 is compromised — by a hacker, a corrupt operator, a foreign intelligence agency, or even the hosting government — the entire communication is broken. You have to **trust** Node 1 completely, which is why it's called a **trusted node**. This is an enormous vulnerability.

In classical networks, we accept this risk because we have no alternative. In quantum networks, this is considered a fundamental design flaw. Every trusted node is a potential Achilles' heel in what is supposed to be an unconditionally secure system.

```
❌ THE TRUSTED NODE PROBLEM:

   ALICE ──QKD──→ [NODE 1: knows key!] ──QKD──→ BOB
                  ↑
                  Anyone who hacks this node breaks EVERYTHING
                  Security is only as good as the WEAKEST LINK
```

### 1.2 The Trusted-Node-Free Vision

A truly trusted-node-free network means that even if every relay node is compromised, Alice and Bob's key remains secret. The physics, not the infrastructure operator, guarantees security. There are three main strategies to achieve this:

**Strategy 1: Extend the direct range** — Push QKD to work over longer distances directly without any relay. IIT Delhi's 380 km DPS-QKD achievement does exactly this. The team at EQUIP lab used baseline error optimization to minimize QBER to below 2.5%, which is an international record.

**Strategy 2: Use quantum repeaters** — Unlike trusted nodes, quantum repeaters don't decrypt anything. They use entanglement swapping and quantum error correction to extend entanglement end-to-end. The security guarantee comes from quantum mechanics itself. This requires quantum memories, Bell state measurements, and entanglement purification.

**Strategy 3: MDI-QKD and TF-QKD** — These protocols allow an untrusted middle node (Charlie) to perform measurements without ever learning the key. Charlie's only job is to announce measurement results; he cannot reconstruct Alice and Bob's key even if he tries.

```
✅ THE TRUSTED-NODE-FREE SOLUTION:

   ALICE ──────────────────────────────→ BOB
         ↕ quantum mechanics guarantees ↕
   No middle node ever learns the key.
   Hacking the relay gives you NOTHING.
```

---

## 🟡 PART 2: QKD PROTOCOLS — From Simple to Advanced

### 2.1 BB84 — The Foundation

BB84 (Bennett and Brassard, 1984) is the original QKD protocol and the foundation for everything else. You implemented this on IBM Quantum using Qiskit — know it inside out.

**The core idea:** Alice sends single photons encoded in random quantum states. Bob measures them in random bases. After measurement, they publicly compare which bases they used and keep only the bits where they matched. An eavesdropper (Eve) cannot intercept without disturbing the quantum states, which Alice and Bob can detect by checking a sample of their key bits for errors.

**The four states used in BB84:**

Alice randomly chooses between two bases:
- The **rectilinear (+) basis**: she sends either |0⟩ (horizontal polarization) or |1⟩ (vertical polarization).
- The **diagonal (×) basis**: she sends either |+⟩ = (|0⟩+|1⟩)/√2 (diagonal) or |−⟩ = (|0⟩−|1⟩)/√2 (anti-diagonal).

Bob randomly chooses one of these two bases to measure in. If he picks the same basis Alice used, he gets the right answer. If he picks the wrong basis, his result is random.

**The four-step protocol:**

Step 1 (Quantum): Alice sends photons. Bob measures in random bases. Both record their choices.

Step 2 (Sifting): Alice and Bob publicly announce their basis choices (NOT the values). They keep only the bits where they used matching bases. This discards ~50% of bits — called the sifted key.

Step 3 (Error estimation): They sacrifice a small fraction of sifted bits to check for errors. The QBER (Quantum Bit Error Rate) tells them if Eve was listening. A QBER below 11% means they can still generate a secure key.

Step 4 (Classical post-processing): They run error correction (like Cascade or LDPC codes) to fix remaining errors, then privacy amplification (using Toeplitz matrices) to compress the key and eliminate any information Eve might have.

**The key rate formula:**
```
K ≥ 1 - 2·H(QBER)

where H(QBER) = -QBER·log₂(QBER) - (1-QBER)·log₂(1-QBER)

K > 0 requires QBER < 11%
```

**The QBER threshold of 11% is where it comes from:** If QBER rises above 11%, then H(QBER) > 0.5, and K ≤ 0 — there is no secure key left to extract after accounting for Eve's information.

**🔗 Your Project:** You implemented full BB84 simulation in Qiskit with eavesdropper detection tested. The IBM Quantum hardware run proves you understand real noise (not just simulated noise), because real hardware has non-zero error rates even without any eavesdropper — you had to distinguish legitimate noise from eavesdropping.

### 2.2 MDI-QKD — Removing Trust from Detectors

**Why BB84 is vulnerable even beyond channel attacks:** The detectors in real QKD systems have side-channels. Detector blinding attacks (Lydersen et al., 2010) showed that an adversary can send bright classical pulses to "blind" the single-photon detector, making it behave like a classical threshold detector that always gives predictable results. This completely breaks the security proof of BB84.

**The MDI-QKD insight (Lo, Curty, Qi — 2012):** Put the detectors at an untrusted middle node called Charlie. Alice and Bob each prepare quantum states and send them to Charlie. Charlie performs a Bell State Measurement (BSM) and announces his result publicly. Alice and Bob can then derive a shared key from the correlations in their state preparations. The genius here is that Charlie's measurement result reveals nothing about the individual states — only whether they were correlated in a certain way.

Even if Charlie is Eve herself, she gains no information about Alice and Bob's key. The detectors can be completely untrusted. This is the MDI (Measurement Device Independent) part.

**Decoy states in MDI-QKD:** In practice, perfect single-photon sources don't exist. Weak coherent pulses (laser pulses attenuated to ~0.1 photons/pulse on average) are used, but these sometimes emit 2 or more photons — giving Eve a photon-number splitting (PNS) attack opportunity. Decoy states fix this by randomly varying the mean photon number μ between "signal" (μ_s ≈ 0.5) and "decoy" (μ_d ≈ 0.1) states. The statistics from decoy states allow Alice and Bob to bound exactly how many single-photon events occurred, making PNS attacks detectable.

The photon number distribution follows a Poisson distribution:
```
P(n photons | mean μ) = μⁿ · e^{-μ} / n!

Vacuum state (μ=0.1 decoy): P(0) ≈ 0.9, P(1) ≈ 0.09, P(2) ≈ 0.005
Signal state (μ=0.5):        P(0) ≈ 0.6, P(1) ≈ 0.3, P(2) ≈ 0.08
```

By comparing yield and QBER between decoy and signal states, they can isolate the single-photon component and compute a secure key from only those events.

**🔗 Your Project:** You implemented MDI-QKD including Bell state measurement simulation and decoy state analysis. You understand why BSM results are post-selected and why Charlie's announcement is classical — that's the key architectural insight that makes the node untrusted.

### 2.3 Twin-Field QKD (TF-QKD) — Breaking the PLOB Bound

**The range problem even with MDI-QKD:** All standard QKD protocols (including MDI-QKD) face a fundamental distance limit called the **PLOB bound** (Pirandola-Laurenza-Ottaviani-Banchi, 2017). This bound states:

```
Key rate K ≤ -log₂(1 - η) ≈ η    (for small η)

where η = fiber transmittance = 10^{-αL/10}
At 300 km, α = 0.2 dB/km: η = 10^{-6}  → K ∝ 10^{-6}  (essentially zero)
```

The PLOB bound is a no-go theorem — you cannot exceed it with any protocol that sends photons directly through the fiber. It's like a brick wall for QKD range.

**TF-QKD's clever workaround (Lucamarini et al., 2018):** Alice and Bob each send a weak coherent pulse representing half a photon to Charlie. Charlie doesn't do a BSM — he performs single-photon **interference** between Alice and Bob's pulses. This is the crucial difference. The key is derived from which-path interference patterns.

Mathematically, this means the key rate scales as √η instead of η:
```
TF-QKD key rate: K ∝ √η

At 300 km: η ≈ 10^{-6}
Standard QKD: K ∝ 10^{-6}
TF-QKD:       K ∝ √(10^{-6}) = 10^{-3}    → 1000× improvement!
```

TF-QKD effectively treats the 600 km Alice-to-Bob link as two separate 300 km Alice-to-Charlie and Bob-to-Charlie links, but without trusting Charlie at all.

**The SNS-TF-QKD variant** (Wang et al.) uses "sending or not sending" — Alice and Bob each independently decide whether to send a pulse, and key bits are only extracted from "coincidence" events where both send. This makes the protocol more robust to intensity fluctuations and implementation imperfections.

**Why IIT Delhi's work is relevant:** The 380 km DPS-QKD demonstration shows that with careful engineering of error sources (laser linewidth, modulation bandwidth, detector noise, fiber dispersion), you can push standard protocols much further than previously thought. TF-QKD with this quality of engineering could potentially reach 600-800 km in standard telecom fiber.

**🔗 Your Project:** You studied TF-QKD including the PLOB bound derivation and SNS variant. Being able to explain WHY the √η scaling happens (interference-based measurement vs. direct photon detection) is exactly the kind of physical intuition they will probe.

### 2.4 CV-QKD — Continuous Variable Keys

All the protocols above (BB84, MDI-QKD, TF-QKD) are **Discrete Variable (DV) QKD** — they encode information in discrete quantum states (polarization, phase). CV-QKD encodes information in the continuous amplitudes of electromagnetic field quadratures (think of it as encoding in the position and momentum of a light field rather than individual photon polarizations).

**The GG02 protocol (Grosshans-Grangier, 2002):**

Alice prepares a coherent state |α⟩ where α is drawn from a Gaussian distribution. She encodes random key bits in the amplitude (x-quadrature) and phase (p-quadrature) of this state. Bob measures using **homodyne detection** (measuring one quadrature, x or p, using a local oscillator laser) or **heterodyne detection** (measuring both quadratures simultaneously, but noisier).

```
Coherent state: |α⟩ where α = x + ip (complex number)
Gaussian modulation: x ~ N(0, V_A), p ~ N(0, V_A)
Homodyne: Bob measures either x or p with a local oscillator
```

**Key advantages of CV-QKD:**
- Uses **standard telecom components** — no single-photon detectors needed. Room-temperature PIN photodiodes can do homodyne detection.
- Compatible with **dense WDM** (wavelength division multiplexing) — can share fiber with classical traffic.
- High raw key rates (MHz clock rates vs. MHz-limited SNSPD detectors in DV systems).

**The challenge:** CV-QKD requires excellent reconciliation efficiency. The raw data at Alice and Bob is correlated but noisy — you need to run information reconciliation (like LDPC codes) to agree on a key. The **reconciliation efficiency β** appears directly in the key rate formula:

```
Key rate: K = β · I(A:B) - χ(B:E)

where:
I(A:B) = Shannon mutual information between Alice and Bob
χ(B:E) = Holevo information between Bob and Eve
β < 1 always (typically 0.90-0.95 for good LDPC codes)
```

At low SNR (long distances), getting β close to 1 is hard — this limits CV-QKD's practical range to roughly 100-150 km today, though research is pushing this further.

**🔗 Your Project:** You implemented Gaussian modulation, homodyne detection, and reconciliation efficiency analysis. The hybrid aspect of TAHQEECAT likely involves combining CV-QKD (for short urban links with dense integration) with DV-QKD (for long haul intercity links) — your Hybrid DV-CV SDN Simulator project is directly aligned with this.

### 2.5 DPS-QKD — IIT Delhi's Specialty

**Differential Phase Shift QKD** is the protocol used in IIT Delhi's world record 380 km demonstration. It deserves special attention because this is the home team's flagship protocol.

In DPS-QKD, Alice sends a train of weak coherent pulses. She randomly sets the phase of each pulse to either 0 or π (representing 0 or 1). The **differential** means the key information is in the phase difference between consecutive pulses, not the absolute phase.

Bob uses a Mach-Zehnder interferometer with a 1-bit delay — the current pulse interferes with the previous pulse. The interferometer clicks at one output port if the phases are the same (differential phase = 0) and the other port if phases differ (differential phase = π). Bob records which port detected a photon and at which time slot.

**Why DPS-QKD is attractive for long distances:**
- It uses phase encoding in time bins, which is highly resistant to polarization mode dispersion (a major fiber noise source at long distances).
- The baseline error optimization method used by IIT Delhi minimizes errors from all sources simultaneously — laser linewidth, modulation bandwidth, detector timing jitter, and fiber dispersion.
- The QBER achieved was below 2.5% at 380 km, an international record.

**Security:** DPS-QKD is proven secure against collective and individual attacks. The no-cloning theorem prevents Eve from copying the phase difference without leaving detectable errors.

**🎤 Say This In Interview:** "The IIT Delhi 380 km DPS-QKD result is exciting to me because it shows that aggressive engineering of error sources — not new physics — can dramatically extend range. The baseline error optimization simultaneously addresses laser linewidth, detector noise, and dispersion, reducing QBER to below 2.5%, which is the international best for this protocol. This is a template for how to push any phase-encoded QKD system further."

---

## 🟢 PART 3: QUANTUM NETWORKS — How QKD Scales to Infrastructure

This is where Dr. Anuj Agrawal's work comes in directly. Going from a point-to-point QKD link to a multi-user quantum network is a separate and fascinating engineering problem.

### 3.1 The Network Architecture Problem

A QKD network needs to answer: when many users want secure keys with each other simultaneously, how do you route the entanglement or quantum signals efficiently across shared optical fiber infrastructure?

This is essentially the same resource allocation problem that classical optical networks face, but with quantum constraints that make it much harder.

**Classical optical networks** already use Wavelength Division Multiplexing (WDM) — packing hundreds of different-color data streams onto a single fiber. Elastic Optical Networks (EONs) extend this by assigning flexible spectrum slices rather than fixed wavelengths, improving spectrum utilization. Dr. Agrawal's PhD thesis and early papers were specifically on routing and spectrum allocation (RSA) in elastic optical networks.

**Quantum optical networks** add new constraints on top of this. You cannot amplify quantum signals (no-cloning theorem forbids it). Entanglement is fragile — it decays through noise channels. Photon loss is the primary enemy. And unlike classical bits, you cannot store quantum information easily (quantum memories are still emerging technology).

### 3.2 Entanglement Distribution — The Quantum Network Primitive

The most powerful primitive in quantum networking is entanglement distribution — getting an entangled pair (EPR pair / Bell state) shared between two distant nodes. Once they share entanglement, Alice and Bob can use it for:

- **E91 QKD** (Ekert protocol): use Bell inequality violations to verify security and extract keys.
- **Quantum teleportation**: transmit an arbitrary quantum state using entanglement + 2 classical bits.
- **Distributed quantum computing**: connect quantum computers.
- **Quantum sensing**: improve measurement precision beyond classical limits.

**Dr. Agrawal's 2024 JSAC paper** ("Routing and Spectrum Allocation in Broadband Quantum Entanglement Distribution") addresses precisely this problem. Given a network with a broadband quasi-deterministic EPR pair source (which generates time-frequency entangled photon pairs across many wavelengths simultaneously), how do you route and assign wavelengths to distribute entangled pairs to many users?

Key findings from this paper:
- The routing problem (finding paths) and spectrum allocation problem (assigning wavelengths) can be solved separately — allowing a **polynomial-time optimal routing algorithm**.
- For spectrum allocation, max-min fairness (giving the weakest link the most spectrum) is NP-hard in general, so they identify polynomial-time approximation algorithms that perform nearly as well.

**Dr. Agrawal's 2024 arXiv paper** ("Strategies for entanglement distribution in optical fiber networks") compares different distribution protocols under realistic noisy fiber conditions. Interestingly, protocols where only a non-entangled "carrier photon" is sent to remote nodes (rather than directly sending an entangled photon) can achieve higher rates than standard direct distribution, provided the optical CNOT gate success probability is high enough.

**🔗 Your Project:** Your Project 2 (ML-Optimized Entanglement Distribution) aligns perfectly with the RSA work. Your experience with NetSquid for quantum network simulation means you understand how to model photon loss, gate noise, and timing jitter in a network context.

### 3.3 Quantum Teleportation — Moving Quantum States

Quantum teleportation is often misunderstood but is absolutely fundamental to quantum networking. It allows Alice to transfer an unknown quantum state |ψ⟩ to Bob using:
- One pre-shared entangled pair (Bell state)
- Two classical bits

**The four steps:**

Step 1: Alice and Bob share a Bell state |Φ⁺⟩ = (|00⟩ + |11⟩)/√2. Alice also has the unknown state |ψ⟩ = α|0⟩ + β|1⟩.

Step 2: Alice performs a Bell State Measurement (BSM) on her half of the entangled pair and the unknown state |ψ⟩. This projects the joint system into one of four possible outcomes.

Step 3: Alice sends 2 classical bits telling Bob which outcome she got.

Step 4: Bob applies the corresponding Pauli correction (I, X, Z, or XZ) to his half of the entangled pair. His qubit is now in state |ψ⟩.

**Crucially:** The quantum state |ψ⟩ was never transmitted through the channel. The classical channel carries only 2 bits. The entanglement does the "teleporting." This is not faster-than-light communication because Bob needs the 2 classical bits before he can reconstruct |ψ⟩.

**Why this matters for quantum networks:** Teleportation is how you move quantum information between network nodes without needing to actually send fragile qubits across long fiber links. The entanglement (EPR pair) can be distributed ahead of time when the channel is good, stored in quantum memories, and used later for teleportation when needed.

**🔗 Your Project:** You implemented quantum teleportation in Python/NetSquid and also with QuNetSim. This is a core simulation skill for TAHQEECAT.

### 3.4 Entanglement Swapping — Building Long-Distance Networks

Entanglement swapping is the key operation that allows quantum repeaters to work. It answers the question: how do you create entanglement between Alice and Bob who have never interacted, using only a middle node Charlie?

```
BEFORE SWAPPING:
   Alice ─────────────── Charlie ─────────────── Bob
         (share Bell pair A-C)     (share Bell pair C-B)
   Alice and Bob share NO entanglement.

SWAPPING OPERATION:
   Charlie performs BSM on his two qubits (one from Alice's pair, one from Bob's pair).
   Charlie announces 2 classical bits.

AFTER SWAPPING:
   Alice ─────────────────────────────────────────── Bob
              (now share Bell pair A-B!)
   Charlie's qubits are gone. Alice and Bob are entangled.
```

This is the fundamental primitive of quantum repeaters. By chaining multiple swapping operations through a sequence of nodes, you can extend entanglement to arbitrary distances — without any node ever learning the content of the quantum communication.

### 3.5 Entanglement Purification — Fighting Decoherence

Real optical fibers and imperfect devices introduce noise. An entangled pair that travels through 200 km of fiber arrives in a noisy, partially-mixed state — not a perfect Bell state. Using a noisy pair for teleportation or QKD introduces errors.

**Entanglement purification** (also called entanglement distillation) solves this: take two noisy entangled pairs, apply local operations and classical communication (LOCC), and output one higher-fidelity pair. You sacrifice one pair to improve the other.

**The DEJMPS protocol** (Deutsch-Ekert-Jozsa-Macchiavello-Palma-Sanpera) is the standard two-to-one purification protocol:

```
Start: Two imperfect Bell pairs shared between Alice and Bob
       Each has fidelity F with the target Bell state |Φ⁺⟩

Step 1: Alice applies CNOT from qubit 1 to qubit 2 (source → target)
Step 2: Bob applies CNOT from qubit 1 to qubit 2

Step 3: Both measure their "target" qubit (qubit 2)
Step 4: They compare measurement results over classical channel

KEEP: if Alice's result = Bob's result  → pair 1 has higher fidelity
DISCARD: if results differ → both pairs are discarded

Output fidelity: F' = (F² + ((1-F)/3)²) / (F² + (2F(1-F)/3) + 5((1-F)/3)²)
For F = 0.75: F' ≈ 0.84  → significant improvement!
```

**🔗 Your Project:** You implemented DEJMPS as a 4-qubit circuit with CNOT gates. You measured the CHSH parameter S > 2 to verify entanglement, which directly validates the purification is working.

### 3.6 Quantum SDN — Software-Defined Quantum Networks

Software-Defined Networking (SDN) separates the control plane (decisions about routing) from the data plane (actual packet forwarding). In classical networks, SDN controllers like OpenFlow/ONOS have revolutionized network management. Quantum networks need the same.

A **Quantum SDN (Q-SDN) controller** has to deal with unique challenges that classical SDN doesn't face:
- Quantum states degrade with time (decoherence) — routing decisions need to be made in microseconds or milliseconds, not minutes.
- No amplification means path selection must minimize total loss, not just minimize hops.
- Entanglement is consumed by use — the controller must track which pairs have been used.
- Classical and quantum channels must be co-managed.

**Dr. Agrawal's multicore fiber and elastic optical networking background is directly relevant here.** His papers on routing in spectrally-spatially flexible optical networks (SS-FONs), crosstalk mitigation in multicore fiber, and routing and spectrum allocation in EONs are all about managing complex multi-dimensional resource constraints in optical networks — the exact same class of problem in quantum optical networks.

**🔗 Your Project:** Project 4 (SDN Quantum Network Testbed) used NetSquid with a custom API and SDN-controlled simulation. Project 1 (Hybrid DV-CV SDN Simulator) combined DV-QKD and CV-QKD under unified SDN control. These are precisely the architecture skills TAHQEECAT needs.

---

## 🔵 PART 4: POST-QUANTUM CRYPTOGRAPHY — The Classical Security Layer

TAHQEECAT is about **hybrid** quantum-secure networks. "Hybrid" means combining quantum key distribution with post-quantum cryptography (PQC). Understanding why you need both — and how they complement each other — is essential.

### 4.1 Why QKD Alone Is Not Enough

QKD is information-theoretically secure — its security is guaranteed by the laws of physics, not by computational hardness. So why do you need PQC at all?

Several reasons:

**Practical QKD limitations:**
- Requires specialized hardware (photon sources, SNSPDs) and dedicated fiber links — expensive to deploy everywhere.
- Key generation rate is limited (kilobits/second, not gigabits/second).
- Coverage is limited — can't run QKD to every smartphone.
- Authentication of the classical channel in QKD itself requires pre-shared secret keys (or PQC authentication).

**The "harvest now, decrypt later" threat:** An adversary could record encrypted classical traffic today and decrypt it in 10-15 years when large quantum computers exist. For data that must remain secret for decades (medical records, state secrets, long-term contracts), this is a real threat even today.

**PQC fills the gap:** PQC algorithms run on classical hardware, scale to arbitrary users, and are computationally secure against quantum computers. They protect the vast majority of internet traffic where QKD is impractical.

**The hybrid strategy:** Use QKD for the most sensitive long-term key material (defense, banking, critical infrastructure). Use PQC for everything else. In a hybrid handshake, the session key is derived from BOTH sources — an attacker must break BOTH QKD AND PQC simultaneously to learn the key. This is the hybrid approach at the heart of TAHQEECAT.

### 4.2 NIST PQC Standards (2024)

NIST finalized the first PQC standards in August 2024:

**CRYSTALS-Kyber (ML-KEM in FIPS 203)** — Key Encapsulation Mechanism:

Kyber is based on the Module Learning With Errors (MLWE) problem. The basic idea: create a "noisy linear system" that is easy to create but hard to invert without knowing the secret.

```
Key generation:
  - Choose random matrix A (public) and secret vector s (private key)
  - Compute b = A·s + e   where e is a small random error vector
  - Public key = (A, b).  Private key = s.

Encapsulation (sending a key):
  - Choose random r, compute c₁ = Aᵀ·r + e₁,  c₂ = bᵀ·r + e₂ + encode(message)
  - Ciphertext = (c₁, c₂)

Decapsulation (recovering the key):
  - Compute bᵀ·r - sᵀ·c₁ ≈ message   (the small errors cancel)
  - The "≈" becomes "=" after rounding
```

The hardness assumption: given (A, b = A·s + e), it is computationally infeasible to find s. A quantum computer with Shor's algorithm cannot solve MLWE. The best known quantum algorithm only provides a marginal speedup over classical algorithms.

**CRYSTALS-Dilithium (ML-DSA in FIPS 204)** — Digital Signature Algorithm:

Dilithium is for authentication — proving that a message came from the legitimate party. It's based on the Module Learning With Errors and Module Short Integer Solution (MSIS) problems. The security is based on the Fiat-Shamir with Aborts transform: generate a random "challenge polynomial," compute a response, check if the response is "too long" (reject to prevent leaking secret info), and repeat.

Dilithium replaces RSA and ECDSA for digital signatures in a post-quantum world.

**SPHINCS+ (SLH-DSA in FIPS 205)** — Hash-Based Signatures:

SPHINCS+ derives security purely from the hardness of finding hash collisions — not from any algebraic structure. It is the most conservative choice because its security assumptions are minimal. The downside is larger signature sizes (~50 KB vs. ~2.5 KB for Dilithium). It is stateless (doesn't require tracking how many times you've signed, unlike older hash-based schemes), which makes it practical.

**🔗 Your Project:** Your PQC browser submitted to the Army Design Bureau is a direct, complete system implementation. The layered architecture (secure core rendering layer → P2P routing layer → PQC encryption layer) with FastAPI over Unix sockets, SQLite certificate management, and LPI protocols is exactly the kind of end-to-end thinking that makes you stand out. Emphasize that only 18 solutions were submitted nationwide and yours is under review for Patent/Design Bureau status.

---

## 🟣 PART 5: QUANTUM ERROR CORRECTION — Making Qubits Reliable

### 5.1 Why Errors Happen

Quantum states are exquisitely fragile. Any interaction with the environment — vibration, heat, electromagnetic noise, even stray air molecules — causes the qubit's quantum state to change randomly. This is called **decoherence**. In a fiber quantum network, every kilometer of fiber introduces small errors from polarization mode dispersion, photon scattering, and detector imperfections.

There are two fundamental types of qubit errors:

**Bit flip errors (X errors):** The qubit spontaneously flips from |0⟩ to |1⟩ or vice versa. Like a classical bit error.

**Phase flip errors (Z errors):** The relative phase between |0⟩ and |1⟩ flips: α|0⟩ + β|1⟩ becomes α|0⟩ − β|1⟩. There is no classical analog. This is uniquely quantum.

QEC must handle both types without ever measuring (and thereby collapsing) the quantum state. This seemingly impossible requirement is solved by encoding logical qubits in entangled states of multiple physical qubits, and measuring only error syndromes — not the data itself.

### 5.2 The 3-Qubit Repetition Code

The simplest QEC code. Encode one logical qubit in three physical qubits:

```
Logical |0_L⟩ = |000⟩
Logical |1_L⟩ = |111⟩

Any superposition: α|0_L⟩ + β|1_L⟩ = α|000⟩ + β|111⟩
```

If a single qubit flips, the majority vote reveals the error. To detect which qubit flipped without measuring any qubit's value, measure the **syndromes** — parity checks:

```
Syndrome 1: Measure parity of qubits 1 and 2: Z₁⊗Z₂
Syndrome 2: Measure parity of qubits 2 and 3: Z₂⊗Z₃

If Z₁Z₂ = +1, Z₂Z₃ = +1  → No error
If Z₁Z₂ = -1, Z₂Z₃ = +1  → Qubit 1 flipped
If Z₁Z₂ = +1, Z₂Z₃ = -1  → Qubit 3 flipped
If Z₁Z₂ = -1, Z₂Z₃ = -1  → Qubit 2 flipped
```

This detects and corrects any single bit flip. The syndrome measurement tells you where the error is without revealing the logical value being protected. After identifying the error, apply X gate to the flipped qubit to correct it.

### 5.3 The Surface Code — The Scalable Future

The surface code is currently the leading candidate for fault-tolerant quantum computing. It encodes one logical qubit in a 2D grid of physical qubits, with alternating "vertex" stabilizers (XXXX measurements) and "plaquette" stabilizers (ZZZZ measurements).

**Error threshold: ~1%.** This means if each physical qubit operation has error rate below ~1%, adding more physical qubits makes the logical error rate exponentially smaller. No other code has achieved such a high threshold with a practical layout.

For quantum networking, surface code patches at network nodes would allow quantum memories to maintain quantum states for long enough to synchronize entanglement swapping across multiple hops — a prerequisite for practical quantum repeaters.

### 5.4 Privacy Amplification — QEC for Keys

In QKD, after error correction, Alice and Bob have the same key but Eve may have partial information. Privacy amplification compresses the key using a universal hash function, reducing Eve's information to essentially zero at the cost of a shorter key.

The standard method uses a **Toeplitz matrix** T as the hash function:

```
A Toeplitz matrix has the property: T_{ij} = t_{i-j}
This means it is completely defined by its first row and column.
An m×n Toeplitz matrix (for hashing n bits to m bits) requires only n+m-1 random bits,
not m×n bits.
```

This is critical for efficiency: if you needed m×n truly random bits for the hash function, you'd need almost as many bits as your key — defeating the purpose. The Toeplitz structure provides universal hashing with only n+m-1 bits of seed randomness.

**🔗 Your Project:** You implemented Cascade protocol (interactive error correction), LDPC codes, privacy amplification with Toeplitz matrices, and quantum error correction including the 3-qubit repetition code and DEJMPS. This complete stack — from raw key exchange through post-processing to final secure key — is exactly what an end-to-end QKD system needs.

---

## ⚪ PART 6: SIMULATION FRAMEWORKS — Your Toolbox

### 6.1 QuNetSim

QuNetSim (Quantum Network Simulator) is a Python framework developed at ETH Zurich for simulating quantum networks at the protocol level. It abstracts away the low-level physics and lets you write network protocols that work with qubits as first-class objects.

**Key capabilities:**
- Send qubits between network hosts across simulated channels
- Implement and test QKD protocols (BB84, E91, etc.)
- Test quantum teleportation and entanglement swapping end-to-end
- Model eavesdroppers and error channels

**Why it's good for protocol research:** You think at the protocol level, not the physics level. Great for verifying that your protocol logic is correct before worrying about hardware realities.

**🔗 Your Project:** You reproduced the core papers — "A distributed simulation framework for quantum networks" and the QNetsim QUNETSIM framework paper — and implemented send_qubit and teleport_qubit with mathematical correctness proofs. This means you understand not just how to run simulations but how to validate that the simulation output matches theoretical predictions.

### 6.2 NetSquid

NetSquid (Network Simulator for Quantum Information using Discrete events) is developed by QuTech (TU Delft + TNO) and is the most physically detailed quantum network simulator available. It simulates quantum networks at the component level — modeling actual hardware like memory coherence times, photon detector dark counts, fiber attenuation, and gate error rates.

**Key capabilities:**
- Discrete-event simulation (efficient for asynchronous quantum network events)
- Physical models of noise, decoherence, photon loss
- Quantum memory with realistic coherence time models
- Entanglement generation protocols with realistic success probabilities
- SDN-style controller support

**Why it's essential for TAHQEECAT:** When you're designing a real quantum network, you need to know whether your protocols work under realistic hardware constraints. NetSquid lets you test this before building expensive hardware.

**🔗 Your Project:** You used NetSquid's core module for quantum teleportation, entanglement swapping, quantum random number generation, and quantum state tomography. You also built the SDN-Controlled simulation (Project 4) using NetSquid with a custom API. This is professional-level use of the field's leading simulator.

### 6.3 SeQUeNCe

SeQUeNCe (Simulator of QUantum Network Communication) is developed by Argonne National Lab. It's at a middle level of abstraction — more physical than QuNetSim but more network-focused than NetSquid. It has built-in support for quantum repeater protocols, entanglement management, and resource management.

**Why SeQUeNCe matters for TAHQEECAT:** SeQUeNCe is specifically designed for quantum network architecture research — exactly the layer between physical QKD links and the network-level routing and scheduling that Dr. Agrawal works on. It has modules for quantum memory management, entanglement distribution scheduling, and classical network integration.

### 6.4 IBM Quantum / Qiskit

While QuNetSim, NetSquid, and SeQUeNCe simulate quantum networks, Qiskit lets you run actual quantum circuits on real IBM quantum hardware. This is fundamentally different — you're not simulating noise, you're experiencing it.

**What real IBM hardware teaches you:** The noise in IBM quantum processors is well-characterized — each gate has a known error rate, each qubit has known T₁ (energy relaxation) and T₂ (dephasing) times. Running BB84 on real hardware means your eavesdropper detection must account for hardware noise, not just Eve. This teaches you to distinguish signal (Eve) from background (hardware noise) — a critical skill for any real QKD system.

**🔗 Your Projects:** You ran BB84, MDI-QKD, all 4 Bell states, CHSH violation (S > 2), Deutsch protocol, and DEJMPS on IBM Quantum hardware. The fact that you measured S > 2 on real hardware is significant — this is a direct experimental verification of quantum entanglement, the same physics underlying E91 QKD.

---

## 🟤 PART 7: DR. ANUJ AGRAWAL'S WORK — Deep Dive

Since Dr. Agrawal is likely on your interview panel, knowing his work in detail is essential. Here is a thorough map of his research trajectory.

### 7.1 Research Journey

Dr. Agrawal's career forms a coherent arc from classical optical networks to quantum optical networks:

**Phase 1 (PhD, IIT Indore, 2021): Elastic Optical Networks**
His dissertation and early papers focused on routing and spectrum allocation in elastic optical networks (EONs), with later extensions to spectrally-spatially flexible optical networks (SS-FONs) using multicore fiber. Key problems: how to assign flexible spectrum slices to connections, how to minimize inter-core crosstalk, how to handle network failures (survivability).

The key insight from this phase: optical network resource allocation is fundamentally a combinatorial optimization problem (NP-hard in general). Finding near-optimal polynomial-time algorithms is the engineering challenge.

**Phase 2 (IIT Gandhinagar + Trinity College Dublin, 2021-present): Quantum Networks**
He took the same optimization mindset from classical optical networks and applied it to quantum entanglement distribution. The problems are structurally similar but physically different. Key papers:

**"Routing and Spectrum Allocation in Broadband Quantum Entanglement Distribution" (JSAC 2025)** — This paper models a network with a broadband EPR pair source that generates entangled photons across many wavelengths simultaneously. The routing problem (finding which path entanglement flows through) can be decoupled from spectrum allocation (assigning wavelengths) — and the routing has an optimal polynomial-time solution. For spectrum allocation with max-min fairness, they identify two polynomial-time approximation algorithms using the Jain index to compare fairness.

**"Strategies for Entanglement Distribution in Optical Fiber Networks" (Physical Review Research 2025)** — Compares different protocols for distributing entanglement across noisy fiber. The key finding: protocols using a separable (non-entangled) carrier photon that generates entanglement at the destination node (via optical CNOT gates) can outperform direct entanglement distribution when CNOT success probability is sufficient. This relates to the "meeting in the middle" vs. "source-based" entanglement distribution strategies.

**"Control Protocol for Entangled Pair Verification in Quantum Optical Networks" (ICC 2025)** — Addresses a practical network management problem: how do you verify that an entangled pair has been successfully distributed before consuming it for QKD or teleportation? They propose a protocol for this verification that integrates with classical network control.

### 7.2 Key Technical Concepts from His Work

**EPR Pair Source Types:**

A heralded EPR source generates entangled photon pairs where the generation event is announced (heralded) — you know when a pair was created. A broadband source generates pairs across many wavelengths simultaneously (like a frequency comb of entangled pairs). The time-frequency entanglement means both time-bin and frequency-bin correlations can carry quantum information.

**Routing in Quantum Networks vs. Classical:**

In classical networks, the routing objective is usually to minimize latency or maximize throughput. In quantum networks, you additionally want to maximize entanglement generation rate (which depends on channel fidelity and loss) and minimize decoherence. The path that is shortest in hops might not be best for quantum — a longer path with lower loss might generate more usable entanglement per second.

**The Jain Fairness Index:**

When allocating spectrum to many users, Jain's fairness index measures how equally spectrum is distributed:

```
Jain index J = (Σᵢ xᵢ)² / (n · Σᵢ xᵢ²)

J = 1.0  → perfectly fair (all users get same allocation)
J = 1/n  → maximally unfair (one user gets everything)
```

In entanglement distribution, max-min fairness means maximizing the minimum EPR pair rate across all user pairs — ensuring no user pair is starved of entanglement.

**🎤 Say This In Interview:** "I found your paper on routing and spectrum allocation for broadband EPR pair sources very interesting because the decoupling of routing and spectrum allocation problems is not obvious. It comes from the property that the broadband source generates entanglement across all wavelengths simultaneously, so the routing objective depends only on the path loss, independent of which wavelengths are used. I'd love to understand whether this decoupling holds when you introduce quantum memory at nodes — since memory bandwidth is also a constraint."

---

## ⚫ PART 8: THE HYBRID NETWORK ARCHITECTURE

### 8.1 What "Hybrid" Means in TAHQEECAT

"Hybrid" in this context has two distinct meanings that often get confused:

**Meaning 1: DV + CV Hybrid** — A network that uses both discrete variable QKD (photon-based, single photon detectors) for long-haul intercity links and continuous variable QKD (coherent state, homodyne detection) for short metropolitan area links. DV-QKD is better at long distances; CV-QKD integrates better with existing telecom infrastructure. A hybrid architecture uses each where it is strongest.

**Meaning 2: QKD + PQC Hybrid** — Using quantum key distribution for key material alongside post-quantum cryptographic algorithms running on classical hardware. The final session key is derived from both: even if QKD is compromised (hardware attack), PQC protects the session. Even if PQC is broken by a quantum computer, QKD provides unconditional security. Only breaking both simultaneously compromises the key.

TAHQEECAT is building toward a full network architecture that is hybrid in both senses.

### 8.2 The Full Stack

A complete hybrid quantum-secure network has the following layers:

**Layer 0 — Physical:** Optical fiber (standard telecom grade, dark fiber, or WDM), free-space optical links, single-photon sources, photon detectors (SNSPD or SPAD), phase modulators, interferometers. IIT Delhi's EQUIP lab results live at this layer.

**Layer 1 — QKD Protocol:** BB84, DPS-QKD, MDI-QKD, TF-QKD, or CV-QKD running on the physical layer. Generates raw key bits. Classical post-processing (sifting, error correction, privacy amplification) produces a final secret key.

**Layer 2 — Key Management:** Keys stored in Hardware Security Modules (HSM, ideally FIPS 140-3 Level 3). Key freshness management (how often to refresh?). Key distribution to applications. This layer is where QKD keys meet classical crypto.

**Layer 3 — Network Control (Q-SDN):** Software-defined controller managing entanglement distribution, routing, spectrum allocation, quantum memory management, and classical channel orchestration. Dr. Agrawal's routing/RSA work is at this layer.

**Layer 4 — PQC / Classical Crypto:** CRYSTALS-Kyber for key encapsulation, CRYSTALS-Dilithium for authentication. This layer runs everywhere — on servers, phones, IoT devices. It protects traffic where QKD hardware isn't deployed.

**Layer 5 — Application:** Encrypted data streams using AES-256 (keyed by QKD-derived or PQC-encapsulated keys), authenticated with Dilithium signatures.

### 8.3 The India Context

India's National Quantum Mission (2023-2031, ₹6,000 crore) has identified quantum communication as one of its four priority areas. Key milestones already achieved by IIT Delhi in collaboration with DRDO:

- 2022: First Indian intercity quantum link, Vindhyanchal to Prayagraj, over commercial underground dark fiber.
- 2023: DPS-QKD over 380 km in standard telecom fiber (world record for DPS protocol, QBER < 2.5%).
- 2024: Entanglement-based QKD over 100 km spool of telecom-grade fiber.
- 2025: Entanglement-based free-space QKD over 1+ km on IIT Delhi campus (240 bps secure key rate, QBER < 7%).

TAHQEECAT is the next phase: moving from point-to-point demonstrations to actual network infrastructure.

---

## 🔶 PART 9: CONNECTING YOUR PROJECTS TO TAHQEECAT

### 9.1 Your Project Map to TAHQEECAT Research Areas

Every project you listed maps to a specific research need in TAHQEECAT. Here is that mapping explicitly:

**BB84 on IBM Quantum (Qiskit)** maps to → QKD protocol physics, QBER analysis, eavesdropper detection at real hardware noise levels. Demonstrates you understand the difference between theoretical and experimental QBER.

**MDI-QKD implementation** maps to → The trusted-node-free design philosophy central to TAHQEECAT. Understanding why Charlie's BSM result cannot leak Alice and Bob's key even if Charlie is malicious is the conceptual heart of the project.

**TF-QKD and SNS-QKD** maps to → Long-range quantum networking. The PLOB bound discussion shows you understand fundamental information-theoretic limits, not just implementations.

**CV-QKD with Gaussian modulation and homodyne detection** maps to → The DV-CV hybrid architecture. CV-QKD's telecom-component compatibility makes it ideal for urban access networks.

**Quantum teleportation (QuNetSim, NetSquid)** maps to → Fundamental quantum network primitive. State transmission without channel exposure.

**Entanglement swapping** maps to → Quantum repeater architecture. The mechanism for trusted-node-free long-distance networking.

**DEJMPS purification (4-qubit circuit)** maps to → Noisy network resilience. Real quantum networks have imperfect entanglement; purification makes them usable.

**Bell states and CHSH violation (S > 2)** maps to → Entanglement verification. Dr. Agrawal's 2025 ICC paper on "Control Protocol for Entangled Pair Verification" is precisely about verifying that distributed entanglement is good enough to use.

**Hybrid DV-CV SDN Simulator (Project 1)** maps to → The hybrid network architecture combining both QKD modalities under unified network control.

**ML-Optimized Entanglement Distribution (Project 2)** maps to → Dr. Agrawal's RSA work. ML-based routing optimization for entanglement distribution is a natural extension of his polynomial-time approximation algorithms.

**SDN Quantum Network Testbed (Project 4)** maps to → Q-SDN controller architecture. NetSquid simulation with custom REST API is exactly the testing environment for Dr. Agrawal's routing algorithms.

**PQC Browser for Army (ADB submission)** maps to → The PQC layer of the hybrid stack. FastAPI over Unix sockets + SQLite certificate management + LPI protocols is a production-level PQC implementation.

**Quantum Repeater on IBM Quantum Cloud (Project 5)** maps to → Hardware implementation of the repeater concepts. IBM cloud deployment shows you can move from simulation to real hardware.

### 9.2 Your 30-Second Opening Pitch

Practice this until it's natural:

*"I spent two years building from quantum foundations up through complete protocol implementations — starting with BB84 and working through MDI-QKD, TF-QKD, and CV-QKD in Qiskit on real IBM hardware. In parallel, I did network-level simulations in QuNetSim and NetSquid covering teleportation, entanglement swapping, DEJMPS purification, and SDN-controlled quantum networks. I also built a complete post-quantum cryptography system — a layered secure browser submitted to the Army Design Bureau, one of only 18 submissions nationwide. What ties all of this together for me is exactly the TAHQEECAT vision: combining the best of QKD and PQC into a hybrid architecture that eliminates trusted nodes using protocols like MDI-QKD and TF-QKD. I'm particularly excited about the hardware-software interface — FPGA-accelerated post-processing and network-layer routing optimization — which is where Dr. Agrawal's entanglement distribution work and the EQUIP lab's experimental results come together."*

---

## 🔴 PART 10: ANTICIPATED INTERVIEW QUESTIONS AND ANSWERS

### 10.1 Conceptual Questions

**Q: What is a trusted node, and why is eliminating it important?**

A trusted node is an intermediate relay in a QKD network that must decrypt and re-encrypt the quantum key. The node therefore knows the key, creating a single point of failure — if it is compromised, the entire communication is broken. This violates the spirit of QKD, which aims for unconditional security based on physics, not trust in infrastructure. Eliminating trusted nodes means the security guarantee holds even if every relay node is compromised — only Alice and Bob can ever know the key.

**Q: How does MDI-QKD achieve trusted-node-free operation?**

In MDI-QKD, the detectors are moved to an untrusted middle node Charlie. Alice and Bob each prepare quantum states and send them to Charlie. Charlie performs a Bell State Measurement and announces only the measurement result — a two-bit classical number indicating which Bell state was observed. Crucially, this announcement reveals correlation information (whether Alice and Bob's states were matched in a certain way) but reveals nothing about the individual states Alice and Bob prepared. Even if Charlie is Eve, she gains zero information about the key. The detectors are completely untrusted, which also eliminates all detector side-channel attacks.

**Q: Why does TF-QKD beat the PLOB bound?**

The PLOB bound applies to protocols that directly transmit entanglement or quantum states through the channel. TF-QKD doesn't transmit entanglement — Alice and Bob each send weak coherent pulses to Charlie who performs single-photon interference (not a Bell state measurement). The key correlations come from interference between Alice's and Bob's photons at Charlie. Mathematically, this interference-based scheme means the key rate scales as the square root of the channel transmittance (√η) instead of linearly (η). At 300 km where η ≈ 10⁻⁶, this is a 1,000-fold improvement in key rate.

**Q: What is the PLOB bound, more precisely?**

The Pirandola-Laurenza-Ottaviani-Banchi (PLOB) bound from 2017 states that the secret key capacity of a lossy optical channel with transmittance η is at most −log₂(1 − η). For small η, this is approximately η. It is an absolute upper limit — no protocol that works by direct transmission through the channel can exceed it. It is the quantum communication analog of the Shannon capacity bound in classical communications.

**Q: Explain the difference between DV-QKD and CV-QKD for practical deployment.**

DV-QKD encodes key information in discrete quantum states of single photons (polarization, phase, time-bin). It requires single-photon detectors (SNSPD or SPAD) and single-photon sources. SNSPD detectors offer >90% efficiency but operate at cryogenic temperatures (~3K), which is expensive. DV-QKD can operate over long distances (hundreds of km) and is the basis for most research demonstrations including IIT Delhi's 380 km result.

CV-QKD encodes information in the continuous amplitude quadratures of coherent laser pulses. It uses standard homodyne or heterodyne detection with room-temperature photodiodes — no cryogenics needed. This makes it far cheaper and more compatible with existing telecom infrastructure. CV-QKD can share wavelengths with classical WDM traffic. However, the practical range is more limited (roughly 100-150 km today), and reconciliation efficiency is a challenge at low SNR.

In a hybrid architecture, CV-QKD handles urban access networks (short distances, high key rates, telecom integration) while DV-QKD handles long-haul intercity links.

**Q: What is the QBER threshold and where does 11% come from?**

QBER is the fraction of key bits that are wrong after sifting. A positive secret key rate requires that the information Alice and Bob share exceeds what Eve could possibly have. Using the Devetak-Winter formula, the key rate is K ≥ 1 − 2H(QBER), where H(QBER) is the binary entropy function. For K > 0, we need H(QBER) < 0.5, which corresponds to QBER < 11%. Above 11%, the protocol must be aborted because no amount of privacy amplification can ensure security.

**Q: What is entanglement purification and why is it necessary in a quantum network?**

Entanglement purification (or distillation) is the process of taking multiple noisy, partially-entangled pairs and concentrating them into fewer, higher-fidelity pairs. It is necessary because real fiber channels introduce decoherence — photons that travel through 100 km of fiber arrive in a mixed state, not a perfect Bell state. Using such noisy pairs for teleportation or QKD introduces errors. Purification protocols like DEJMPS take two noisy pairs shared between Alice and Bob, apply local CNOT operations, measure one pair, and keep the other only if both measurements agree — producing a pair with higher fidelity at the cost of 50% of pairs (on average).

**Q: How does a quantum repeater differ from a trusted node?**

A trusted node decrypts and re-encrypts classical key material — it learns the key. A quantum repeater never touches the key or the quantum information content. Instead, it uses entanglement swapping: it creates and stores entangled pairs with its neighbors (Alice-Charlie pair and Charlie-Bob pair), then performs a Bell state measurement on its own two qubits. This BSM "swaps" the entanglement, creating a direct Alice-Bob entangled pair without Charlie ever learning any information about Alice's or Bob's quantum states. The repeater processes only entanglement, not information.

### 10.2 Design Questions

**Q: Design a trusted-node-free quantum network connecting Delhi, Mumbai, and Bangalore.**

The three cities are roughly 1,400 km apart from each other (Delhi-Mumbai), forming a triangle. A trusted-node-free design requires:

For the physical layer: TF-QKD for the Delhi-Mumbai and Delhi-Bangalore intercity links (>200 km), since standard QKD can't cover 1,400 km even with low QBER. Alternatively, satellite-based QKD for the longest links (China's Micius satellite demonstrated intercontinental QKD). Quantum repeaters placed at intermediate cities (Nagpur for Delhi-Mumbai, Hyderabad for Bangalore) could enable TF-QKD at each segment.

For the network layer: A Q-SDN controller at each city manages routing and entanglement distribution. Entanglement swapping at Nagpur and Hyderabad creates end-to-end entanglement without trusted-node key relay. Purification (DEJMPS or better) ensures high-fidelity pairs for E91-based QKD.

For the security layer: QKD keys distributed via the quantum network feed a key management system (HSM) at each site. PQC (Kyber + Dilithium) runs in parallel for authentication and session establishment. The final session key is derived from both QKD and PQC material.

Monitoring: Real-time QBER dashboard with alert thresholds. OTDR on all fiber segments for physical tap detection. Automatic fallback to PQC-only mode if QBER exceeds 11%.

**Q: How would you integrate classical WDM traffic with QKD on the same fiber?**

This is the co-existence problem. Classical WDM traffic uses bright laser pulses; QKD uses single photons. The classical light generates Raman scattering photons across a broad spectrum that can overwhelm QKD detectors. The solution is careful wavelength separation:

Assign QKD photons to the O-band (~1310 nm) or at the edge of C-band (1530-1565 nm), placing maximum wavelength separation from dense classical traffic. Alternatively, use opposite-direction propagation — QKD photons travel from Alice to Bob on one fiber strand while classical traffic travels on the other strand of a fiber pair, minimizing Raman interference.

Deploy dense wavelength filters (>100 dB rejection) at both ends of the QKD link. Use SNSPD detectors with extremely low dark count rates to maintain acceptable signal-to-noise ratio. Dr. Agrawal's background in WDM networks and spectrum allocation is directly relevant to optimal wavelength planning.

**Q: What are the key metrics you would track in a quantum network testbed?**

QBER (most critical — must stay below 11%, abort if above). Secret key rate (bits per second). Entanglement generation rate (EPR pairs per second at each node pair). Entanglement fidelity (how close to a perfect Bell state). Coincidence detection rate in entanglement-based protocols. Memory coherence time (how long can you store entanglement before using it). Channel loss (dB) and photon detection efficiency. False alarm rate on eavesdropper detection. Recovery time after protocol abort. Classical channel authentication overhead.

### 10.3 Your Project-Specific Questions

**Q: Tell me about your PQC browser for the Army Design Bureau.**

The browser was a solo submission and was among only 18 accepted nationwide by the Army Design Bureau. It implements a layered security architecture: the core rendering engine is isolated in a secure sandbox; communication uses a peer-to-peer routing layer to avoid single points of compromise; all data is encrypted using post-quantum algorithms. The backend is a FastAPI server running over Unix domain sockets (which never leave the local machine, eliminating network attack surfaces) with SQLite for session and certificate management. Packets are timestamped for post-intercept sync detection. The UI provides real-time security status indicators and an offline threat map using graph-based threat modeling. The LPI (Low Probability of Intercept) protocols are inspired by DRDO tactical communication systems, making traffic analysis harder even for state-level adversaries.

**Q: How does your Hybrid DV-CV SDN Simulator work?**

The simulator models a quantum network where some links run DV-QKD (simulated using single-photon channels with Poisson-distributed photon numbers) and others run CV-QKD (simulated using Gaussian-distributed coherent states with homodyne measurement). An SDN controller layer abstracts both link types, presenting unified "quantum channel" objects to the routing layer. The routing algorithm selects link types based on link distance and required key rate — DV links for >100 km, CV links for <100 km — optimizing network-wide key throughput. The API allows real-time reconfiguration, simulating network failure and recovery.

---

## 📋 QUICK REVISION: THE "KNOW COLD" LIST

Before the interview, you should be able to answer these instantly without thinking:

**Protocol fast-facts:**

BB84 uses 4 states in 2 bases. Key rate: K ≥ 1 − 2H(QBER). Secure for QBER < 11%. Vulnerable to detector side-channels.

MDI-QKD puts detectors at Charlie. Charlie performs BSM. Alice and Bob derive key from correlations. Immune to all detector attacks. Uses decoy states with Poisson photon numbers.

TF-QKD achieves K ∝ √η vs. K ∝ η for standard QKD. Beats PLOB bound. Uses single-photon interference (not BSM) at Charlie.

CV-QKD uses Gaussian coherent states. Homodyne detection. Room-temperature components. Limited to ~150 km today. Key rate limited by reconciliation efficiency β.

DPS-QKD uses differential phase shifts in a time-bin sequence. IIT Delhi achieved 380 km with QBER < 2.5% (world record). Baseline error optimization addresses laser linewidth, detector noise, dispersion simultaneously.

**Network fast-facts:**

Teleportation = BSM at Alice + 2 classical bits + Pauli correction at Bob. Requires pre-shared entangled pair.

Entanglement swapping = BSM at middle node Charlie + 2 classical bits → creates Alice-Bob entanglement through Charlie without Charlie learning anything.

DEJMPS purification: 2 noisy pairs → CNOT → measure qubit 2 at both Alice and Bob → keep if measurements match → higher fidelity pair.

PLOB bound: K ≤ −log₂(1−η) ≈ η. TF-QKD beats this by scaling as √η.

EPR pair = Bell state |Φ⁺⟩ = (|00⟩+|11⟩)/√2. Built with H gate then CNOT.

CHSH violation: S > 2 proves quantum entanglement (classical max S = 2, quantum max S = 2√2 ≈ 2.828).

**PQC fast-facts:**

Kyber (ML-KEM): based on MLWE. Public key = (A, b = As + e). Hard to find s given A and b.

Dilithium (ML-DSA): digital signatures. Based on MLWE + MSIS. Uses Fiat-Shamir with aborts.

SPHINCS+: hash-only signatures. Most conservative assumption. Stateless. Larger keys (~50 KB).

Hybrid = XOR/KDF of QKD key + Kyber-encapsulated key. Breaking either source alone is not enough.

**QEC fast-facts:**

3-qubit code: |0_L⟩ = |000⟩. Syndromes: Z₁Z₂ and Z₂Z₃. Corrects any single bit flip.

Surface code: error threshold ~1%. XXXX vertex stabilizers, ZZZZ plaquette stabilizers. Best known for scalable fault tolerance.

Privacy amplification: Toeplitz matrix hash. Only n+m−1 random bits needed for m×n matrix.

**IIT Delhi / TAHQEECAT facts:**

Prof. Bhaskar Kanseri leads EQUIP lab. Experimental QKD, DPS-QKD, free-space QKD.

Dr. Anuj Agrawal: background in elastic optical networks (PhD IIT Indore 2021), now at Trinity College Dublin working on quantum entanglement distribution, routing and spectrum allocation.

380 km DPS-QKD: world record for this protocol, QBER < 2.5%, enabled by baseline error optimization.

June 2025: Free-space entanglement-based QKD over 1 km on IIT Delhi campus. 240 bps secure key rate. QBER < 7%. DRDO collaboration.

National Quantum Mission: ₹6,000 crore, 2023-2031. Quantum communication is one of four priority areas.

---

## 🎯 FINAL DAY PREPARATION

Read this list the morning of the interview:

One — The core question of TAHQEECAT is: "How do we build quantum networks that are secure without trusting any intermediate node?" Your answer touches MDI-QKD, TF-QKD, quantum repeaters, and entanglement swapping.

Two — Dr. Agrawal's angle is the networking layer: routing, spectrum allocation, fairness in entanglement distribution. Mention his JSAC 2025 paper on broadband EPR source RSA and his Physical Review Research paper on entanglement distribution strategies.

Three — Prof. Kanseri's angle is the physical layer: DPS-QKD, baseline error optimization, free-space QKD, EQUIP lab results. Mention the 380 km world record and the June 2025 free-space demonstration.

Four — "Hybrid" means two things: DV+CV hybrid (different QKD technologies for different link types) and QKD+PQC hybrid (physics-based + computation-based security together). TAHQEECAT needs both.

Five — Your strongest differentiators are: real IBM hardware runs (not just simulation), PQC army submission (production-level, nationally recognized), and the breadth from physical qubit operations through network-layer SDN control. No other candidate likely has all three.

---

*All concepts in this document reflect the state of the art as of 2025. Core references: IIT Delhi EQUIP lab (QBER < 2.5% @ 380 km, 2023; free-space 1 km, 2025), Anuj Agrawal et al. JSAC 2025 (broadband EPR RSA), arXiv:2411.07306 (entanglement distribution strategies), Lo-Curty-Qi MDI-QKD (2012), Lucamarini et al. TF-QKD (2018), PLOB bound (2017), NIST PQC FIPS 203/204/205 (2024).*
