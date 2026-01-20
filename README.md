MIT License © 2025 Motohiro Suzuki
QSP Stage168
Security Considerations, Threat Model, and Non-Goals

(Research Grade / Internet-Draft Style)

Status of This Memo

This document specifies the Security Considerations, Threat Model, and Non-Goals
for QSP (Quantum Secure Protocol) at Stage168.

This document is not an Internet Standards Track specification.
It is published for research review, third-party evaluation, and formal analysis preparation.

1. Introduction

QSP (Quantum Secure Protocol) is a research-grade secure communication protocol
designed to integrate post-quantum cryptography (PQC) and
quantum key distribution (QKD) within a fail-safe, explicitly staged handshake.

This document defines the explicit security claims and assumptions
under which QSP operates.
It intentionally separates security claims from implementation details
and serves as the normative foundation for subsequent formal verification (Stage169).

2. Design Philosophy

QSP adopts the following design principles:

Fail-Closed on Integrity Violations
Any detected cryptographic or protocol violation results in immediate connection termination.

Fail-Open on QKD Quality Degradation
QKD failures do not silently corrupt security; instead, a controlled fallback is used.

Explicit Commit Boundaries
Cryptographic state transitions occur only at clearly defined commit points.

Auditability
All security-relevant decisions are externally observable and loggable.

These principles are central to the threat model described below.

3. Threat Model
3.1 Attacker Capabilities

The attacker is assumed to have the following capabilities:

Full control over the classical communication channel:

Message interception

Message modification

Message replay

Message reordering

Message suppression

Ability to delay messages arbitrarily

Passive eavesdropping on the quantum channel

Active disturbance of the quantum channel (e.g., inducing QBER increase)

The attacker does not have:

Access to endpoint internal memory

Ability to break standard cryptographic primitives

Ability to retroactively alter committed cryptographic states

3.2 Cryptographic Assumptions

QSP assumes:

Correctness and security of selected PQC primitives (e.g., KEM, signature)

Correct execution of QKD key material generation (subject to observable quality metrics)

Secure randomness at endpoints

Failure of these assumptions is out of scope unless explicitly stated.

4. Security Goals

Under the defined threat model, QSP claims the following security properties.

4.1 Mutual Authentication

Endpoints authenticate each other prior to accepting any application data.
Unauthenticated peers cannot reach a committed session state.

4.2 Key Secrecy

Session keys derived by QSP remain confidential against attackers
who control the classical channel but do not break cryptographic primitives.

4.3 Agreement

Both endpoints agree on:

The negotiated cryptographic algorithms

The session key material

The protocol epoch and commit state

Disagreement results in explicit session termination.

4.4 Fail-Closed Integrity

Any detected deviation from protocol correctness
(e.g., invalid signatures, malformed messages, transcript mismatch)
results in immediate session closure.

Silent continuation after integrity failure is explicitly prohibited.

4.5 Controlled Fail-Open for QKD Quality

Degradation in QKD quality (e.g., excessive QBER) does not
cause silent key corruption.

Instead, QSP explicitly transitions to a defined fallback mode,
preserving cryptographic correctness and auditability.

4.6 Auditability

Security-relevant events (handshake transitions, failures, commits)
are externally observable and can be recorded for post-hoc analysis.

5. Non-Goals

QSP explicitly does not claim the following properties:

Resistance to denial-of-service (DoS) attacks

Traffic flow confidentiality (packet size, timing, volume)

Side-channel resistance at implementation level

Protection against compromised endpoints

Security against broken or malicious cryptographic primitives

These limitations are intentional and must be considered by adopters.

6. Relationship to Stage167 Implementation

Stage167 provides a reference implementation demonstrating:

Fail-closed enforcement

Explicit commit boundaries

QKD fallback handling

Audit-friendly state transitions

Stage168 does not depend on that implementation.
All claims in this document are implementation-independent.

7. Preparation for Formal Verification (Stage169)

This document defines the security claims eligible for formal analysis.

Future work (Stage169) will formally analyze a subset of the above goals,
such as:

Authentication

Agreement

Key secrecy

Properties not selected for formal verification remain governed by this threat model
and are not retroactively strengthened by formal results.

8. Security Considerations

Security claims made by QSP are valid only under the threat model
and assumptions stated in this document.

Any deployment or extension that violates these assumptions
invalidates the corresponding security guarantees.

9. Conclusion

Stage168 establishes the explicit security boundaries of QSP.
It enables:

Meaningful third-party review

Rigorous formal verification

Clear academic and standardization evaluation

By separating claims, assumptions, and non-claims,
QSP avoids ambiguous security assertions and enables structured evolution.

Author

Motohiro Suzuki
Research-grade protocol development