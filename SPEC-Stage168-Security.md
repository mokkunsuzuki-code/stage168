# MIT License © 2025 Motohiro Suzuki

# QSP Stage168
## Security Considerations, Threat Model, and Non-Goals
### (Research Grade / Internet-Draft Style)

---

## Status of This Memo

This document specifies the **Security Considerations, Threat Model, and Non-Goals**
for **QSP (Quantum Secure Protocol)** at **Stage168**.

This document is **not** an Internet Standards Track specification.
It is published for **research review, third-party security evaluation,
and preparation for formal verification**.

Distribution of this document is unlimited.

---

## 1. Introduction

QSP (Quantum Secure Protocol) is a research-grade secure communication protocol
designed to integrate **post-quantum cryptography (PQC)** and
**quantum key distribution (QKD)** within a **fail-safe, explicitly staged
handshake architecture**.

This document defines the **explicit security claims, assumptions, and boundaries**
under which QSP operates.
It intentionally separates **security claims from implementation details**
and serves as the normative foundation for **formal verification in Stage169**.

---

## 2. Design Philosophy

QSP is designed according to the following principles:

- **Fail-Closed on Integrity Violations**  
  Any detected cryptographic or protocol violation MUST result in immediate
  session termination.

- **Controlled Fail-Open on QKD Quality Degradation**  
  QKD quality degradation MUST NOT silently corrupt cryptographic state.
  Instead, a defined fallback mechanism MAY be used.

- **Explicit Commit Boundaries**  
  Cryptographic state transitions occur only at explicitly defined commit points.

- **Auditability**  
  Security-relevant events MUST be externally observable and suitable for logging.

These principles directly inform the threat model and security claims
defined in this document.

---

## 3. Threat Model

### 3.1 Attacker Capabilities

The attacker is assumed to have the following capabilities:

- Full control over the classical communication channel, including:
  - Message interception
  - Message modification
  - Message replay
  - Message reordering
  - Message suppression
- Ability to arbitrarily delay messages
- Passive eavesdropping on the quantum channel
- Active disturbance of the quantum channel
  (e.g., inducing increased quantum bit error rate)

---

### 3.2 Attacker Limitations

The attacker is assumed NOT to have:

- Access to endpoint internal memory
- Ability to compromise endpoint execution environments
- Ability to break correctly implemented cryptographic primitives
- Ability to retroactively modify committed cryptographic state

---

### 3.3 Cryptographic Assumptions

QSP assumes:

- Correctness and security of selected PQC primitives
  (e.g., key encapsulation mechanisms and digital signatures)
- Correct execution of QKD key generation, subject to observable quality metrics
- Availability of cryptographically secure randomness at endpoints

Violation of these assumptions is considered **out of scope**
unless explicitly stated otherwise.

---

## 4. Security Goals

Under the threat model defined above, QSP claims the following security properties.

---

### 4.1 Mutual Authentication

Endpoints MUST authenticate each other prior to accepting any application data.

Unauthenticated peers MUST NOT reach a committed session state.

---

### 4.2 Key Secrecy

Session keys derived by QSP MUST remain confidential against attackers
who fully control the classical communication channel,
provided cryptographic assumptions hold.

---

### 4.3 Agreement

Both endpoints MUST agree on:

- Negotiated cryptographic algorithms
- Derived session key material
- Protocol epoch and commit state

Any detected disagreement MUST result in explicit session termination.

---

### 4.4 Fail-Closed Integrity

Any detected deviation from protocol correctness, including but not limited to:

- Invalid cryptographic signatures
- Malformed protocol messages
- Transcript or state mismatch

MUST result in immediate session closure.

Silent continuation after integrity failure is explicitly prohibited.

---

### 4.5 Controlled Fail-Open for QKD Quality

Degradation in QKD quality (e.g., excessive QBER) MUST NOT lead to silent
key corruption.

QSP explicitly allows a controlled fallback mechanism that preserves:

- Cryptographic correctness
- Explicit state transitions
- Auditability

---

### 4.6 Auditability

Security-relevant events, including:

- Handshake transitions
- Commit decisions
- Failure conditions

MUST be externally observable and suitable for post-hoc security analysis.

---

## 5. Non-Goals

QSP explicitly does NOT claim the following properties:

- Resistance to denial-of-service (DoS) attacks
- Traffic flow confidentiality (packet size, timing, or volume)
- Side-channel resistance at the implementation level
- Security against compromised endpoints
- Security against broken or malicious cryptographic primitives

These limitations are intentional and MUST be considered by any deployment
or evaluation.

---

## 6. Relationship to Stage167 Implementation

Stage167 provides a reference implementation demonstrating:

- Enforcement of fail-closed behavior
- Explicit commit and pre-commit boundaries
- Controlled handling of QKD fallback
- Audit-friendly state transitions

Stage168 does not depend on any specific implementation.
All security claims in this document are **implementation-independent**.

---

## 7. Preparation for Formal Verification (Stage169)

This document defines the security claims eligible for formal analysis.

Future work in Stage169 MAY formally verify a subset of the properties defined
here, such as:

- Mutual authentication
- Key secrecy
- Agreement

Properties not selected for formal verification remain governed by
the threat model and assumptions defined in this document.

---

## 8. Security Considerations

All security guarantees claimed by QSP are valid only under the threat model
and assumptions specified in this document.

Any deployment, extension, or modification that violates these assumptions
invalidates the corresponding security guarantees.

---

## 9. Conclusion

Stage168 establishes the explicit security boundaries of QSP.

By clearly separating **security goals**, **assumptions**, and **non-goals**,
QSP enables meaningful third-party review, rigorous formal verification,
and structured evolution toward standardization and academic publication.

---

## Author

Motohiro Suzuki  
Research-grade protocol development