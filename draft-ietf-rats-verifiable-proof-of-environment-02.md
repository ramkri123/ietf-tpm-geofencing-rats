%%%
title = "Verifiable Proof of Environment Attestation Profile"
abbrev = "V-PEA"
category = "std"
docName = "draft-ietf-rats-verifiable-proof-of-environment-02"
ipr = "trust200902"
consensus = true
area = "Security"
workgroup = "RATS"
keyword = ["environment attestation", "geofencing", "residency", "attestation", "TPM", "GNSS", "RATS", "workload identity"]
date = 2026-12-07

[seriesInfo]
name = "Internet-Draft"
value = "draft-ietf-rats-verifiable-proof-of-environment-02"
stream = "IETF"
status = "standard"

[[author]]
initials = "R."
surname = "Krishnan"
fullname = "Ram Krishnan"
organization = "JPMorgan Chase & Co."
  [author.address]
  email = "ramkri123@gmail.com"
  country = "United States"

[[author]]
initials = "N."
surname = "Smith"
fullname = "Ned Smith"
organization = "Independent"
  [author.address]
  email = "ned.smith.ietf@gmail.com"
  country = "United States"

[[author]]
initials = "D."
surname = "Lopez"
fullname = "Diego R. Lopez"
organization = "Telefonica"
  [author.address]
  email = "diego.r.lopez@telefonica.com"
  country = "Spain"

[[author]]
initials = "A."
surname = "Prasad"
fullname = "A Prasad"
organization = "Oracle"
  [author.address]
  email = "a.prasad@oracle.com"
  country = "United States"

[[author]]
initials = "S."
surname = "Addepalli"
fullname = "Srinivasa Addepalli"
organization = "Aryaka"
  [author.address]
  email = "srinivasa.addepalli@aryaka.com"
  country = "United States"

[[author]]
initials = "H."
surname = "Birkholz"
fullname = "Henk Birkholz"
organization = "Fraunhofer SIT"
  [author.address]
  email = "henk.birkholz@ietf.contact"
  street = "Rheinstrasse 75"
  code = "64295"
  city = "Darmstadt"
  country = "Germany"

%%%

.# Abstract

Operators of regulated, sovereign, and high-assurance deployments require hardware-rooted, machine-verifiable proof that a workload executes in its approved environment. Current remote attestation mechanisms address two relevant properties in isolation: platform integrity — that the hardware and software stack are in an approved, untampered state — and physical residency — that the hardware resides within an approved geographic boundary. Neither property alone is sufficient: integrity without residency permits a valid platform to operate outside approved boundaries; residency without integrity permits a compromised platform to claim valid placement.

This document defines the **Verifiable Proof of Environment Attestation Profile (V-PEA)**, a profile of the RATS Architecture (RFC 9334) in which a platform binds location Claims to its own integrity Evidence in a single Evidence structure (`lah-bundle`) signed by a TPM quote. V-PEA does not generate location Claims: they are produced by location sources, such as GNSS receivers, mobile network operators, or timing-based anchors, and V-PEA binds them to the particular platform that will receive a credential or key. V-PEA defines two Evidence dimensions: **WHAT** — hardware provenance (TPM Attestation Key registered and manufacturer-endorsed), platform integrity (firmware and OS state matching reference values), and workload agent software integrity (binary digest matching an approved value); and **WHERE** — physical residency within an approved geographic boundary, as reported by one or more location sources. A single TPM quote binds WHAT and WHERE into one signed statement: neither dimension can be forged or transplanted without invalidating the other. This document specifies the binding for TPM 2.0; the binding does not depend on a TPM, and other platform roots of trust can provide it.

For the WHERE dimension, V-PEA supports Transparent Zero-Knowledge Proofs (ZKPs), enabling an Attester to prove geographic compliance without disclosing precise coordinates. A positive V-PEA Attestation Result enables a Relying Party to issue hardware-rooted credentials or authorize operations — combining verified execution environment (WHAT) with verified physical placement (WHERE) — before releasing sensitive assets or granting access. Integration with workload identity systems is described in the WIMSE Integration appendix.

An informative artificial intelligence (AI) inference use case considers
model-based guardrails evaluated under specified execution conditions
and processing sensitive data subject to residency requirements. It
illustrates how V-PEA's host-rooted binding of integrity
and residency composes with evaluation approvals and complementary
evidence about the serving model, runtime and configuration to support
authorization under evaluated and approved conditions.

{mainmatter}

# Introduction

Operators of sovereign and high-assurance workloads need cryptographic assurance that sensitive computation occurs only on approved, untampered hardware within approved geographic boundaries. Current attestation and location mechanisms address these concerns in isolation and incompletely. The gaps fall into two categories:

- **WHAT — incomplete execution environment verification:** Platform attestation typically confirms hardware presence (e.g., "a valid TPM is present") without verifying the workload agent binary itself or binding platform state (firmware, OS boot chain) explicitly to the issued credential. A compromised or substituted agent binary may still pass basic node attestation.
- **WHERE — unverifiable physical residency:** Geographic placement is recorded as an administrative label or inferred from network signals (IP geolocation) that are trivially spoofed via VPNs or proxies. There is no mechanism to prove "inside the approved zone" with a hardware root of trust, without disclosing precise coordinates, or without trusting an intermediary.

This document defines the Verifiable Proof of Environment Attestation Profile (V-PEA), a profile of the RATS Architecture [@!RFC9334] that provides hardware-rooted Evidence for both dimensions. V-PEA enables a Verifier to appraise Evidence that:

1. **WHAT:** the Workload Identity Agent (Target Environment) is running on an approved, manufacturer-endorsed TPM whose platform state (PCRs) and agent binary digest match Reference Values — establishing hardware provenance, platform integrity, and software integrity; and
2. **WHERE:** that platform is physically resident within an approved geographic boundary, as reported by one or more location sources whose Claims are bound to the platform, optionally without revealing precise coordinates (privacy-preserving residency via ZKP).

WHAT and WHERE together provide the cryptographic basis for a Relying Party to issue credentials or authorize operations. The Workload Identity Agent is the foundation for the identities of the workloads on its platform: every workload identity it vouches for rests on this proof. For integration with specific workload identity systems, see the WIMSE Integration appendix.

The intended use of workload outputs determines which execution-environment
properties need to be assured. For sensitive data, applicable law,
regulation, contracts or organizational policy may restrict where data
can be stored or processed. Residency assurance therefore needs to apply
to the platforms and activities covered by that policy. An enterprise
may also rely on a model-based guardrail to block harmful
customer-visible content. Numerical
precision, kernels, batching and hardware can affect model outputs even
when the weights and decoding settings are unchanged [@Yuan2025]
[@TML2025]. When a deployment change falls outside the applicable approval,
earlier evaluation results alone do not establish that the guardrail
retains its approved detection performance. An unvalidated change could
therefore weaken a relied-upon control, allowing content that policy
intended to block or unnecessarily blocking legitimate content.

The relevant unit of approval is the model together with its supported
execution conditions, including applicable hardware configurations. A
model deployment profile maps the intended use to required properties,
relevant conditions across the application, inference software and
hardware stack, and corresponding evidence requirements. Multiple
evaluated configurations can satisfy the same profile; use of one
specific physical device is not implied.

The host-rooted binding already used for geolocation is the starting
point for this composition. V-PEA binds collected location Claims to the
platform's integrity Evidence and a fresh challenge; source trust and
association to the platform remain appraisal requirements. The
informative AI inference use case in (#ai-inference-use-case) and
(#ai-inference-applicability) describes the additional relationships
needed to associate model, runtime, accelerator and serving-instance
evidence with that appraised platform and with an applicable evaluation
approval. The use case determines the required conditions; the composed
assurance mechanisms make those conditions verifiable and support their
enforcement. The informative appendix identifies AI-specific binding requirements
for complementary mechanisms; it does not add those bindings to the
V-PEA Evidence format or expand its Target Environment.

Related RATS proposals already address model admission and runtime
binding [@I-D.elekula-rats-ai-model-admission-profile], and inference
execution and result binding [@I-D.elekula-rats-ai-inference-binding].
The focus here is their possible composition with V-PEA's host-rooted platform and
residency assurance, evaluation approval, and a guardrail release
decision. (#ai-related-work) explains the relationship and the binding
properties already addressed by that work.

## Scope and Layered Attestation {#scope}

V-PEA does not define how location is determined. Location Claims are produced by location sources, for example GNSS receivers, Mobile Network Operators (MNOs), timing-based anchors, or cloud provider region statements. V-PEA profiles how a platform binds those Claims to its own integrity Evidence, and how a Verifier appraises the result. Location sources fall into two groups:

- A location source that is a device attached to the platform and can produce its own Evidence (for example, a GNSS module or cellular modem with its own root of trust) is an Attester in its own right. The platform is then the lead Attester of a composite Attester ([@!RFC9334], Section 3.3), and the device's Evidence is collected in the same way as Evidence from any other attached component, such as a smart NIC. V-PEA defines no location-specific collection mechanism for such devices.
- Any other location source, such as an attached sensor without its own attestation capability or an external input such as an MNO location statement, is a Claim source (see (#key-terms)) whose output the Evidence assembler collects as Claims.

In both cases, the platform's TPM quote binds what is collected to platform integrity Claims and a fresh nonce. This binding is what V-PEA adds: it ties a location Claim to the particular platform, and the measured software on it, that will receive a credential or key, so that the Claim cannot be reused by another platform or replayed later.

This document specifies the binding for a TPM 2.0 root of trust, as used by server attestation systems in production (for example, Keylime). The binding itself does not depend on a TPM. Another platform root of trust can provide it if it offers: an attestation key that cannot leave the root of trust and is endorsed as belonging to genuine hardware; signed Evidence of the platform's measured state; and a caller-chosen field in that signed Evidence that can carry the digest defined in (#tpm-quote-verification). Examples include platform roots of trust on servers, TEEs or secure elements on mobile devices, and DICE-based devices. Profiles for such roots of trust are left for future work.

Within the platform, V-PEA profiles a two-layer Attester, following the layered attestation model defined in [@!RFC9334], Section 3.2. Using the terminology of RFC 9334 Figure 3:

| Layer | RFC 9334 Role | V-PEA Entity | Responsibility |
| :--- | :--- | :--- | :--- |
| **Layer A** (immutable root) | Attesting Environment | TPM | Establishes WHAT (hardware provenance): manufacturer-endorsed TPM identity (EK cert). Signs a quote over platform state (PCRs), the agent binary digest, and the collected location Claims, binding WHAT and WHERE. |
| **Layer B** (measured agent) | Target Environment + Evidence assembler | Workload Identity Agent | Subject of WHAT verification: its binary digest (`target-environment-image-digest`) is measured by the TPM. Collects Claims from the TPM and the location sources, constructs the `lah-bundle`, and conveys Evidence to the Verifier. |
| Outside the platform layers | Claim source, or Attester within a composite Attester | Location sources (for example, GNSS receiver, MNO) | Produce location Claims or Evidence; not part of the platform's Attesting Environment. MNO location statements (`mno-location`), when present, are integrated as a signed Claim source for WHERE. |

The binding of individual workloads to the local Workload Identity Agent — and the credential issuance that follows a positive Attestation Result — are out of scope for this profile. Those concerns are addressed by complementary work such as [@I-D.mw-wimse-transitive-attestation] and the WIMSE Architecture [@I-D.ietf-wimse-arch]. See the WIMSE Integration appendix for a mapping.

## Relationship to Related Work

[@I-D.richardson-rats-geographic-results] defines how a Verifier encodes geographic location conclusions — jurisdiction-level results such as country, subdivision, and city — as EAT Attestation Result Claims for consumption by a Relying Party. That draft addresses the **output encoding** side of the attestation pipeline.

V-PEA addresses the complementary **input side**: the Evidence profile the Attester produces, the hardware-binding mechanism (TPM quote) that makes location evidence verifiable, and the verification procedure the Verifier applies to produce an Attestation Result. V-PEA Evidence is what a Verifier appraises to yield the kind of geographic result claims that [@I-D.richardson-rats-geographic-results] encodes.

The two documents are intended to compose: a Verifier that appraises a V-PEA `lah-bundle` could express its conclusion as an Attestation Result using the geographic Claims defined in [@I-D.richardson-rats-geographic-results]. V-PEA is self-contained; use of that encoding is OPTIONAL and is one possible way a Verifier may express its conclusions — consumers MAY enforce geofence policy directly from the Attestation Result, use the V-PEA X.509 extension (OID `1.3.6.1.4.1.65284.1.1`) as the trust signal, or adopt any other result encoding their deployment requires.

One gap in the combined stack is not addressed by either document: the mapping from a raw location fix or geofence proof to a named legal jurisdiction (for example, from "inside polygon P" to "in jurisdiction X"). This mapping raises its own trust questions — who maintains the polygon-to-jurisdiction database, under what authority, and how that mapping is kept current — and is deferred to future work.

### Platform Ownership and Confidential Computing

Intel's Platform Ownership Endorsement (POE) architecture enables remote parties to establish who is in physical possession of the hardware running workloads, using CoRIM-formatted endorsements tied to Platform Instance Identities (PIIDs). POE addresses a complementary concern to V-PEA: POE establishes platform **ownership** (who controls the hardware), while V-PEA establishes platform **residency** (where the hardware is). In deployments using Intel SGX or Intel TDX, a POE could serve as an additional Endorsement consumed by the V-PEA Verifier, strengthening confidence that the Attester is both owned by an approved party and resident within an approved boundary.

### Geolocation Methods as Composable Claim Sources

V-PEA is designed so that different geolocation methods (GNSS, MNO/CAMARA, timing-based, provider region attestation, latency-bounded anchor networks such as SovCert, and emerging quantum-derived location proofs) can independently produce Claims that feed into a common Evidence structure and ultimately into a common Attestation Result format. Each method has distinct security properties and threat models (see Security Considerations). Implementations SHOULD treat geolocation methods as composable and independently appraised Claim sources rather than requiring a single method. This design allows the security considerations for each method to be evaluated independently while the Attestation Result remains uniform.

### Other Potentially Related Work

The "Sovereign Certificates" initiative (sovcert.org) proposes latency-bounded location inference using dedicated network anchors. The initiative appears to be a single-entity effort without broad community review or standardization process participation. Nonetheless, the SovCert proposal is structurally compatible with V-PEA: SovCert "anchors" produce signed location measurements that are functionally equivalent to other geolocation Claim sources (GNSS, MNO/CAMARA, timing-based). A SovCert location statement could be integrated into the V-PEA Evidence structure as an additional signed Claim source, following the same composable model used for MNO location evidence (see (#mno-location)). Future revisions of this document will assess formal integration if the initiative matures or publishes through a recognized standards body.

## Separation of Concerns {#separation-of-concerns}

Location attestation involves three separable concerns:

1. **Expressing and carrying** location Claims and results in standard formats, for example the EAT location Claim ([@RFC9711], Section 4.2.10), geographic Attestation Results [@I-D.richardson-rats-geographic-results], and the RATS Conceptual Message Wrapper (CMW) [@RFC9999].
2. **Collecting** location Claims: from devices attached to a platform, which follows the composite Attester model ([@!RFC9334], Section 3.3) in the same way as any other component (see, for example, [@I-D.sun-rats-composite-eat]); and from external inputs, such as GNSS signals, MNO location statements, or timing to a known point [@I-D.ramki-ptp-hardware-rooted-attestation], or through Endorsements.
3. **Processing** location Claims under privacy and regulatory policy, including mapping a location to a legal jurisdiction.

V-PEA addresses the binding of collected location Claims to platform integrity Evidence, within the second concern, together with appraisal guidance for location sources (see (#location-trust-levels)). It does not define a location-specific collection mechanism for attached devices, and it does not define processing policy. The optional zero-knowledge proof (`privacy-technique = "zkp"`) is a privacy-preserving form in which a location Claim is expressed, not a processing policy.

This revision carries location Claims in the `lah-bundle` (see (#v-pea-evidence-structure)). Expressing the same content as EAT Claims carried in a CMW collection ([@RFC9999], Section 8.2), including Evidence from location sources that are themselves Attesters, is planned for a future revision.

# Conventions and Definitions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [@!RFC2119] [@!RFC8174] when, and only when, they appear in all capitals, as shown here.

## Abbreviations

- **AK**: Attestation Key
- **BMC**: Baseboard Management Controller
- **DAA**: Direct Anonymous Attestation
- **DICE**: Device Identifier Composition Engine
- **EAT**: Entity Attestation Token
- **EK**: Endorsement Key
- **GNSS**: Global Navigation Satellite System
- **IMA**: Integrity Measurement Architecture
- **IMEI**: International Mobile Equipment Identity
- **IMSI**: International Mobile Subscriber Identity
- **LAH**: Location Anchor Host
- **MNO**: Mobile Network Operator
- **OOB**: Out-of-Band
- **PCR**: Platform Configuration Register
- **PoR**: Proof of Residency
- **SPDM**: Security Protocol and Data Model
- **STARK**: Scalable Transparent ARgument of Knowledge
- **SVID**: SPIFFE Verifiable Identity Document
- **TEE**: Trusted Execution Environment
- **TPM**: Trusted Platform Module
- **V-PEA**: Verifiable Proof of Environment Attestation Profile
- **ZKP**: Zero-Knowledge Proof

# Key Terms {#key-terms}

Data Residency:
: Requirement that data processing and storage remain within an approved geographic boundary.

Geofencing:
: Enforcement that agents and services execute only on approved hosts within an approved geographic boundary.

Attesting Environment:
: An environment capable of collecting Claims about a Target Environment and producing Evidence. In V-PEA, the TPM serves as the Attesting Environment.

Target Environment:
: An environment about which Claims are collected by an Attesting Environment. In V-PEA, the Workload Identity Agent is the Target Environment measured by the TPM.

Workload Identity Agent:
: On-host component (Target Environment) whose binary integrity is measured by the TPM. Once verified, it assembles the V-PEA Evidence structure.

Location Anchor Host (LAH):
: Host or device that acts as the Attester ([@!RFC9334]). Contains the TPM (Attesting Environment) and the Workload Identity Agent (Target Environment), and collects location Claims from one or more location sources (for example, a GNSS receiver or an MNO-connected modem).

Location Source:
: A device or service that produces location Claims, for example a GNSS receiver, an MNO, a timing-based anchor, or a cloud provider region statement. V-PEA does not define how a location source determines location. A location source is either a Claim source or, if it is an attached device that can produce its own Evidence, an Attester within a composite Attester (see (#scope)).

Claim Source (Geolocation):
: A location source whose output the Evidence assembler collects as Claims (for example, coordinates or a ZKP proof), such as a sensor without its own attestation capability or an external service. The Claim source is not an Attesting Environment; a hash of its output is covered by the TPM quote, alongside platform integrity Claims.

Corroborated Location:
: A Verifier's conclusion about the location of a platform, reached by appraising location Claims from one or more independent location sources, and accompanied by a quality indicator that maps to a location trust level (see (#location-trust-levels)). Earlier revisions called this "Composite Geolocation".

Proof of Residency (PoR):
: Conclusion that a platform resides within an approved geofence boundary for a specific attestation interval, as determined by a Verifier appraising V-PEA Evidence.

Silicon Root of Trust:
: Hardware trust anchor (for example, TPM) that supports measured boot, protects attestation keys, and acts as the Attesting Environment.

Transparent Zero-Knowledge Proof:
: ZKP that does not require a trusted setup; used to prove "inside an approved zone" without revealing precise coordinates.

V-PEA (Verifiable Proof of Environment Attestation Profile):
: RATS Evidence profile defined in this document. Binds WHAT (hardware provenance, platform integrity, workload agent software integrity) and WHERE (physical residency as reported by location sources, optionally via ZKP) into a single Evidence structure (`lah-bundle`) signed by a TPM quote, providing the cryptographic basis for issuing a verified workload identity credential (WHO).

N_fusion:
: Fresh nonce issued by the Relying Party for each attestation interval. Corresponds to the `nonce` field in the `lah-bundle`. Provides freshness per [@!RFC9334], Section 10.

# Use Cases

This profile supports hardware-rooted attestation of execution environments for platforms running workload agents and (optionally) user devices. Use cases span server-centric enforcement, user-centric enforcement, and compliance and risk reduction.

## Server-centric Enforcement

Enterprises need cryptographic proof that identity agents run only on approved hosts within an approved geographic boundary, and that credentials are issued only from verified platforms.

- **Platform-to-platform (general):** Relying Parties accept credentials only when the issuing Attester's Evidence demonstrates platform integrity and "in-zone" residency, preventing credentials from being used outside the approved boundary.

- **Agentic AI platforms:** An AI agent platform may issue credentials for sensitive operations only when its Attester presents hardware-rooted integrity Evidence and a verifiable "in-zone" proof (optionally privacy-preserving), binding identity to both platform state and residency.

- **Federated / edge AI (key or model release):** High-value artifacts (e.g., decryption keys or model weights in federated learning) are released only when the partner/edge Attester demonstrates integrity and residency within the required boundary. This is useful for intermittently connected sites.

- **Server verification:** Clients validate that a server endpoint is operating within an approved boundary (e.g., by policy tied to the Attestation Result for that server's platform).


## User-centric Enforcement

Enterprises may also need trustworthy location signals for user-facing access decisions.

- **Geofenced access control:** User access is permitted only when the user (or user device) proves it is within an allowed boundary, ideally without requiring precise location disclosure.

- **On-premises boundaries:** Customer-premises equipment can define an enterprise boundary, with a network or enterprise infrastructure providing supporting evidence for policy enforcement.

- **Restricted support geographies:** Administrative or support actions can be allowed only when the operator proves presence within allowed geographies, reducing policy and insider-risk exposure.


## Compliance and Risk Reduction

V-PEA provides audit-ready Evidence to support data residency and sovereignty controls, and it can also reduce non-compliance risk from misconfiguration or spoofable signals. Even when not mandated, "in-zone" proofs help address: configuration drift, edge relocation/proxying, contractual residency requirements, and location-privacy minimization (proving "inside the zone" without storing coordinates).

## AI Inference Under Evaluated Deployment Conditions {#ai-inference-use-case}

An enterprise may use a model to screen customer-visible responses for
harmful content while processing sensitive data within an approved
geographic boundary. Its model deployment profile identifies which model
artifacts, application settings, inference software, numerical settings,
and accelerator configurations require evaluation and approval. Several
approved combinations may satisfy the same profile.

In this use case, V-PEA supplies host-rooted platform-integrity and
residency attestation as one input to the authorization decision.
The additional evidence needs an established relationship to the
appraised platform and the authorized serving instance. Evidence about
the inference workload, its loaded model, and its execution configuration
requires complementary mechanisms: attestation of the Workload Identity
Agent alone does not establish those properties. The informative example
in (#ai-inference-applicability) describes the composition, its evidence
boundaries, and additional binding requirements without extending the V-PEA
Evidence structure or defining an AI evaluation policy.

The scenarios in (#ai-deployment-scenarios) illustrate guardrail migration,
incident replay under changing server load, and regional failover. They
show why a deployment may need assurance of approved execution conditions
as well as residency, without requiring one hardware version for all uses.

# Verifiable Proof of Environment Attestation Profile (V-PEA)

V-PEA is a profile of the RATS Architecture [@!RFC9334] that binds location Claims (WHERE) to hardware-rooted Evidence of the platform (WHAT) in a single attestation structure signed by a TPM quote. WHAT — the Workload Identity Agent (Target Environment) is the approved, unmodified binary running on an approved, untampered TPM platform. WHERE — the platform physically resides within an approved geographic boundary. The Attester (Location Anchor Host) produces a `lah-bundle` that a Verifier appraises; a positive Attestation Result authorizes the Relying Party to issue credentials or authorize operations — but only when both WHAT and WHERE pass. For integration with specific workload identity systems, see the WIMSE Integration appendix.

## RATS Role Mapping

V-PEA instantiates the RATS Architecture [@!RFC9334] with the following role assignments.

| RATS Role ([@!RFC9334]) | V-PEA Entity | Function |
|:-------------------------|:-------------|:---------|
| Attester | Location Anchor Host (LAH) | Contains the Attesting Environment (TPM) and Target Environment (Workload Identity Agent). Produces V-PEA Evidence (the `lah-bundle`), including TPM quotes and location Claims collected from location sources. |
| Verifier | Verifier (for example, Keylime Verifier or HPE OneView) | Appraises V-PEA Evidence — validates TPM quotes, checks PCRs against Reference Values, verifies geolocation proofs — and produces an Attestation Result. |
| Endorser | TPM Manufacturer | Provides Endorsements (EK certificate chain) vouching for the TPM's identity and signing capability. |
| Reference Value Provider | Platform administrator or supply chain entity | Supplies Reference Values: known-good PCR values, approved agent binary digests (`target-environment-image-digest`), and geofence boundary definitions. |
| Relying Party | Credential issuer or policy decision point | Consumes the Attestation Result and applies its Appraisal Policy for Attestation Results to decide whether to issue credentials, release keys, or authorize operations. |
| Verifier Owner | Security administrator | Configures the Appraisal Policy for Evidence: freshness windows, required trust levels, approved PCR sets, and geofence policy. |
| Relying Party Owner | Policy administrator | Configures the Appraisal Policy for Attestation Results: which Verifiers are trusted, minimum result freshness, and required Claims in the Attestation Result. |

Note: The Mobile Network Operator (MNO), when present, provides a signed location statement (`mno-location`) that the Attester integrates into its Evidence as a signed Claim source. This is attester-collected Evidence — not a RATS Endorsement — because the MNO asserts network-observed location, not the Attester's identity or characteristics. The same model applies to other external signed location sources (such as SovCert anchors or quantum-derived proofs), which MAY similarly be integrated as signed Claim sources within the `lah-bundle`. Location information can also reach a Verifier as an Endorsement, for example a signed installation record or a provider region statement (see [@I-D.richardson-rats-geographic-results], Appendix A); a Verifier MAY consider such Endorsements alongside V-PEA Evidence when it appraises location.

## Evidence Flow

The V-PEA Evidence flow follows the RATS background-check model ([@!RFC9334], Section 5.2): the Attester conveys Evidence to the Verifier (possibly via a Relying Party), the Verifier appraises it using Reference Values and Endorsements, and conveys the Attestation Result to the Relying Party.

~~~
                                    Reference Value
Endorser                             Provider
(TPM Mfr)                            (Admin)
   |                                   |
   | EK cert                           | PCRs, agent digest,
   | chain                             | geofence polygons
   v                                   v
Attester (LAH)                      Verifier
  [TPM: Attesting Env]              Appraises Evidence
  [Agent: Target Env]  -- lah-bundle -->  against Reference Values
  [Location sources]                       and Endorsements
  [MNO (opt): signed Claim source]
                                        |
                          Attestation Result
                                        |
                                        v
                                  Relying Party
                            (applies Appraisal Policy
                             for Attestation Results)
~~~

The Attestation Result produced by the Verifier is the output of V-PEA's RATS pipeline. What the Relying Party does with the Attestation Result — issue a credential, release a key, authorize an operation — is a Relying Party policy decision outside the scope of this profile. See the WIMSE Integration appendix for one such consumption pattern.

## V-PEA Evidence Structure {#v-pea-evidence-structure}

The `lah-bundle` is the RATS Evidence structure defined by this profile. It is produced by the Attester (LAH), bound by a TPM quote, and conveyed to the Verifier for appraisal. It encodes both Evidence dimensions: WHAT (hardware provenance via `tpm-ak` and manufacturer endorsement; platform integrity via PCRs in the TPM quote; software integrity via `target-environment-image-digest`) and WHERE (geofence residency via `geolocation-proof-hash` and `geolocation-payload`, optionally as a privacy-preserving ZKP). All fields are bound by the `tpm-quote` into a single TPM-signed statement — neither dimension can be selectively forged or transplanted without invalidating the quote signature.

### Top-Level Structure

```json
{
  "lah-bundle": { },
  "mno-location": { }
}
```

When present, the `lah-bundle` fields are serialized using JSON Canonicalization Scheme (JCS) for hash computation. In the bundle, `tpm-ak` is carried as a PEM-encoded public key string, but hash inputs such as `tpm-ak-bytes` are derived from the raw DER bytes of the same public key.

### lah-bundle Fields

| Field | Type | Required | Description |
|:------|:-----|:--------:|:------------|
| `tpm-ak` | string (PEM) | Yes | TPM Attestation Key public key (PEM-encoded, `-----BEGIN PUBLIC KEY-----` format). Hardware identity anchor. Only the TPM that holds this key can produce `tpm-quote`; this identifies the platform that produced the quote, not the location sensor (see (#sensor-data-provenance)). |
| `geolocation-id-hash` | string (Base64URL) | Yes | SHA-256 over `tpm-ak-bytes` concatenated with any sensor-specific identifiers (see Sensor Type Input Recipes appendix for per-sensor constructions). Binds the sensor identifier reported by the platform to the TPM identity anchor. Sensor integrity is assumed to be established via an out-of-band channel (for example, hardware inventory or supply chain attestation). |
| `geolocation-proof-hash` | string (Base64URL) | Yes | SHA-256 commitment over `geolocation-payload`. Required in both privacy modes. When `privacy-technique=zkp`: `SHA-256(zkp-proof-bytes)`. When `privacy-technique=none`: `SHA-256(JCS({lat, lon, accuracy}))`. |
| `privacy-technique` | string enum | Yes | `"none"` = raw lat/lon/accuracy in payload. `"zkp"` = zero-knowledge proof URI in payload. Controls location privacy only; device identity privacy is always protected via `geolocation-id-hash`. |
| `geolocation-payload` | object | Yes | Inner location data. Structure depends on `privacy-technique` (see Payload Variants below). Committed to by `geolocation-proof-hash` and optionally signed by `mno-location.mno-sig`. |
| `nonce` | string (Base64URL) | Yes | Freshness nonce (N_fusion) issued by the Relying Party for each attestation interval, per [@!RFC9334], Section 10.2. Implementations may use chained nonce constructions for additional audit guarantees (see Nonce Chain and Merkle Audit Log appendix). |
| `timestamp` | integer (int64) | Yes | Unix epoch seconds. Set by the Attester (LAH) at bundle construction time. |
| `tpm-quote` | string (Base64URL) | Yes | `TPM2_Quote` produced by the AK in `tpm-ak`. Qualifying data = `SHA-256(JCS({tpm-ak, geolocation-id-hash, geolocation-proof-hash, privacy-technique, nonce, timestamp, target-environment-image-digest}))`. Binds WHAT (hardware identity: `tpm-ak`; platform state: PCRs; software integrity: `target-environment-image-digest`) and WHERE (`geolocation-id-hash`, `geolocation-proof-hash`) into a single TPM-signed statement. Neither dimension can be forged or transplanted without invalidating the quote signature. |
| `target-environment-image-digest` | string (hex SHA-256) | Yes | SHA-256 digest of the Target Environment (Workload Identity Agent) binary, measured at attestation time. This digest is computed over the measured binary image bytes or artifact bytes that the TPM records. Compared by the Verifier against Reference Values to detect agent binary compromise. |

### geolocation-payload Variants

**When `privacy-technique = "none"` (raw coordinates):**

| Field | Type | Required | Description |
|:------|:-----|:--------:|:------------|
| `lat` | number (float64) | Yes | Latitude, WGS-84 decimal degrees |
| `lon` | number (float64) | Yes | Longitude, WGS-84 decimal degrees |
| `accuracy` | number (float64) | Yes | Accuracy radius in meters |

`geolocation-proof-hash = Base64URL(SHA-256(JCS({lat, lon, accuracy})))`

**When `privacy-technique = "zkp"` (zero-knowledge proof):**

| Field | Type | Required | Description |
|:------|:-----|:--------:|:------------|
| `zkp-proof-uri` | string (URI) | Yes | URI to fetch full ZKP proof bytes from the proof depository. Verifier fetches bytes, computes `SHA-256(bytes)`, checks against `geolocation-proof-hash`. |
| `zkp-format` | string enum | Yes | ZKP proof system. Currently: `"plonky2"`. |

`geolocation-proof-hash = Base64URL(SHA-256(zkp-proof-bytes))`

### MNO Location Evidence (Signed Claim Source) {#mno-location}

The `mno-location` element carries a signed location statement from a Mobile Network Operator (MNO). In RATS terms, this is attester-collected Evidence — a signed Claim source — rather than a RATS Endorsement: the MNO asserts network-observed device location within carrier visibility but does not vouch for the Attester's identity or platform characteristics. This element is OPTIONAL at the top level; when present, its fields are REQUIRED.

| Field | Type | Required | Description |
|:------|:-----|:--------:|:------------|
| `mno-key-cert` | string (Base64URL DER) | Yes | MNO signing certificate. Verifiers SHOULD validate this certificate chains to a known MNO root before accepting the location statement. |
| `mno-sig` | string (Base64URL) | Yes | ECDSA/EdDSA signature over `JCS(geolocation-payload)` only. The MNO attests location within carrier visibility — does not sign host fields (`tpm-ak`, `nonce`, `tpm-quote`). |

## Attestation Result {#attestation-result}

Upon successful appraisal of the `lah-bundle`, the Verifier produces an Attestation Result ([@!RFC9334], Section 8.4). This profile does not mandate a specific encoding for the Attestation Result. Implementations MAY express results using:

- EAT Attestation Result Claims, including geographic Claims per [@I-D.richardson-rats-geographic-results];
- an X.509 extension (OID `1.3.6.1.4.1.65284.1.1`) embedded in a credential issued by a Relying Party acting as CA; or
- any other result encoding that satisfies the Relying Party's Appraisal Policy for Attestation Results.

The Attestation Result MUST convey at minimum:

| Claim | Description |
|:------|:------------|
| Platform integrity | Whether the TPM quote was valid and PCR values matched Reference Values. |
| Agent integrity | Whether `target-environment-image-digest` matched a known-good Reference Value. |
| Residency | Whether the geolocation proof (raw or ZKP) satisfied the configured geofence policy. |
| Freshness | The attestation interval (nonce and timestamp) for which the result is valid. |
| Trust level | The location trust level achieved (see (#location-trust-levels)). |

When the Attestation Result is embedded in an X.509 extension and marked CRITICAL, any downstream consumer that does not understand the extension MUST reject the credential, enforcing fail-closed behavior.

## TPM Quote Verification Procedure {#tpm-quote-verification}

The Verifier MUST perform the following steps to validate the `tpm-quote`:

1. Verify that `tpm-ak` is an accepted Attestation Key of a manufacturer-endorsed TPM (see Key Registry and Synchronization appendix)
2. Decode `tpm-quote` (Base64URL → bytes)
3. Parse `TPMS_ATTEST` structure
4. Assert `TPMS_ATTEST.magic == TPM_GENERATED_VALUE`
5. Assert `TPMS_ATTEST.type == TPM_ST_ATTEST_QUOTE`
6. Compute `expected_qd = SHA-256(JCS({tpm-ak, geolocation-id-hash, geolocation-proof-hash, privacy-technique, nonce, timestamp, target-environment-image-digest}))`
7. Assert `TPMS_ATTEST.extraData == expected_qd` (`extraData` carries the qualifying data supplied to `TPM2_Quote`)
8. Verify signature over `TPMS_ATTEST` bytes using `tpm-ak` public key (RSASSA-PKCS1-v1_5 or ECDSA)
9. Assert that `TPMS_ATTEST.attested.quote.pcrDigest` matches the digest of PCR values that the Appraisal Policy for Evidence accepts (for example, values that match Reference Values, or values obtained by replaying an event log whose entries the Verifier appraises)

If any step fails, the Verifier MUST reject the Evidence and MUST NOT produce a positive Attestation Result.

Step 4 ensures that the structure was generated by the TPM: a restricted Attestation Key can sign other data, but not data that begins with `TPM_GENERATED_VALUE`.

## Freshness and Replay Prevention

To prevent mix-and-match and replay attacks, Verifiers MUST enforce the following:

- Attestation Results MUST be fresh and MUST be bound to the appraisal event (for example, by cryptographically binding freshness values used for platform quotes within the Attestation Result).
- The `nonce` field in the `lah-bundle` MUST be a freshness value issued by the Relying Party for each attestation interval, per the nonce-based freshness model in [@!RFC9334], Section 10.2.
- Verifiers MUST reject Evidence where the `timestamp` falls outside the configured freshness window.

Where policy requires it, the Verifier can additionally require that the Target Environment measurement (`target-environment-image-digest`) matches an approved Reference Value, reducing the risk that a modified or unauthorized agent produces accepted Evidence.

# Security Considerations

V-PEA provides hardware-rooted assurance of both WHAT (approved, untampered execution environment) and WHERE (approved physical residency), enabling a Relying Party to issue credentials or authorize operations only when both dimensions pass appraisal. The security of issued credentials is only as strong as the weakest of these two dimensions. Implementers must address the following threats:

- **Replay and mix-and-match**: Use nonces and evidence stapling so that old location evidence cannot be combined with a fresh platform quote (or vice versa).
- **Location spoofing**: GNSS and mobile network signals must be treated as adversarial inputs; per-source threats and mitigations are detailed in the subsections below.
- **Relay and displacement**: When proximity mechanisms are introduced in future profiles, implementers should be aware that they are vulnerable to relay attacks and anchor displacement. Mitigations (such as tight RTT-based acceptance windows and anchor health attestation) are deferred to those future profiles.
- **Management controller compromise**: OOB paths reduce dependence on the host OS but introduce dependence on the management controller and its network. Protect this component with secure boot, authenticated updates, strong access controls, network segmentation, and audit logging.
- **Time and freshness**: Verifiers MUST enforce bounded freshness windows and MUST define recovery behavior (re-attestation, quarantine, or revocation) when clocks drift or evidence becomes stale.
- **Registry and allowlist integrity**: Protect Reference Value stores and Appraisal Policy configurations against tampering; treat them as high-value privileged assets.
- **Privacy**: Avoid unnecessary collection or retention of precise location data. Prefer "in-zone" proofs (ZKP) where policy permits. See the Privacy Applicability note below.

## Privacy Applicability

The relevance of location privacy varies significantly by deployment context:

- **Datacenter and server environments**: When an Attester is a server in a known datacenter, the physical location of the hardware is typically not sensitive — it may be a matter of public record or contractual documentation. In such deployments, `privacy-technique = "none"` (raw coordinates) is appropriate and the ZKP overhead is unnecessary.
- **User-facing and edge environments**: When an Attester is a user device or edge node, precise coordinates may constitute Personally Identifiable Information (PII). In such deployments, `privacy-technique = "zkp"` SHOULD be used to prove geofence compliance without disclosing exact location.
- **Mixed deployments**: Appraisal Policy for Evidence SHOULD allow the Verifier Owner to configure which privacy technique is acceptable per Attester class or per geofence policy.

Implementers SHOULD select the privacy technique appropriate to their deployment context rather than applying ZKP uniformly.

## Location Spoofing

### Fundamental Limitation: Sensor Data Provenance {#sensor-data-provenance}

It is important to acknowledge that binding location Claims to a TPM quote (hardware provenance) does NOT, by itself, guarantee that the underlying sensor data is correct. A TPM quote can faithfully cover whatever data the sensor provides — including spoofed data. The quote proves that the covered data came from the measured platform; it does not prove that the sensor's input signals were authentic.

Similarly, the TPM binding shows which platform reported a location Claim, not that the location sensor is physically attached to that platform. A location sensor that is an attached device with its own attestation capability can be appraised as an Attester within a composite Attester ([@!RFC9334], Section 3.3), which addresses attachment and the integrity of the sensor's firmware; it still does not make the received signals authentic.

Therefore, the security of V-PEA's geolocation Claims depends on BOTH:

1. **Hardware provenance** (addressed by the TPM quote and `target-environment-image-digest`): ensuring the data was processed by an approved, untampered platform.
2. **Sensor input integrity** (addressed by the mitigations below): ensuring the sensor received authentic signals rather than spoofed or replayed inputs.

Implementers MUST NOT rely solely on TPM binding as evidence of correct location. The Appraisal Policy for Evidence SHOULD require corroborating evidence from independent channels and SHOULD specify minimum signal authentication requirements commensurate with the geofence policy's sensitivity.

### GNSS Spoofing

GNSS signals are unauthenticated by default and can be spoofed via synthetic signal generators (e.g., software-defined radio replay of valid signals) or multipath injection. Implementers SHOULD apply mitigations proportional to the required assurance level:

- **Signal authentication**: Galileo OSNMA (Open Service Navigation Message Authentication) provides cryptographic authentication of navigation messages and is the strongest available civilian countermeasure. GPS GAIA offers equivalent protection for GPS III signals. Implementations SHOULD prefer authenticated GNSS signals where available.
- **Multi-constellation cross-validation**: Cross-checking fixes across independent constellations (GPS, Galileo, GLONASS, BeiDou) substantially raises the cost of spoofing; consistent simultaneous spoofing of all constellations requires significantly more attacker capability.
- **Anomaly detection**: Sudden position jumps, implausible velocity changes, and anomalous signal-to-noise ratios are indicators of spoofing or jamming. Evidence that fails these checks SHOULD be rejected.

### Mobile Network Spoofing

Mobile network location evidence is subject to distinct threats:

- **IMSI catchers and rogue base stations**: Attacker-controlled base stations can force a device onto a fake cell, yielding attacker-controlled location if evidence derives from device-reported cell identity.
- **SS7/Diameter abuse**: Attackers with access to legacy carrier signaling can issue location queries that yield false or manipulated carrier-side location data.
- **MNO root key compromise**: The `mno-location` element is only as trustworthy as the MNO signing root. Verifiers MUST validate the `mno-key-cert` certificate chain to a known MNO root and SHOULD treat a root compromise as requiring immediate policy revocation.

The CAMARA API model — where location is derived from carrier network infrastructure rather than device-reported cell identifiers — is more resistant to IMSI catcher attacks and is the RECOMMENDED approach when MNO corroboration is used.

Notwithstanding these mitigations, MNO-derived location is ultimately under the control of the carrier infrastructure. A compromised or coerced MNO can produce false location statements. Verifiers SHOULD treat MNO location statements as corroborating evidence rather than sole proof of residency, and Appraisal Policies SHOULD require independent corroboration (for example, GNSS + MNO) for high-assurance geofence policies.

### Location Trust Levels {#location-trust-levels}

The quality indicator defined in Corroborated Location (see (#key-terms)) SHOULD be mapped to a location trust level enforced by the Verifier as a precondition for a positive Attestation Result. The following non-normative tiers illustrate a conformant policy:

| Trust Level | Evidence Basis |
|:------------|:---------------|
| Low | Single unauthenticated GNSS fix, no corroboration |
| Medium | Multi-constellation GNSS with anomaly detection, or network-side MNO corroboration (CAMARA) alone |
| High | Authenticated GNSS (OSNMA or GAIA), or Medium GNSS + MNO corroboration |
| Highest | Authenticated GNSS + independent network-side MNO corroboration (CAMARA) + anomaly detection |

A location that is only configured or self-declared (for example, read from a configuration file), with no independent location source, is below Low and MUST NOT by itself yield a positive Attestation Result for a geofence policy.

The security value of multi-source corroboration derives from **channel independence**: GNSS and MNO evidence travel over different physical and logical channels. Requiring consistent evidence from both simultaneously raises the bar for spoofing. Verifiers SHOULD require a minimum trust level commensurate with the sensitivity of the enforced geofence policy, and SHOULD apply conservative policy (downgrade or reject the Attestation Result) when evidence quality degrades.

## Zero-Knowledge Proof Security

V-PEA's `privacy-technique = "zkp"` mode uses Plonky2 proofs (a STARK-based proof system using FRI commitments). The following properties and threats apply:

- **Circuit correctness is the primary attack surface.** A ZKP proves only what its arithmetic circuit encodes. Errors in the geofence boundary circuit — including precision errors, off-by-one boundary conditions, or incorrect coordinate system handling — yield proofs that are cryptographically valid but semantically incorrect. The geofence circuit MUST be independently audited before deployment.

- **No trusted setup.** Plonky2 is STARK-based and requires no trusted setup phase, eliminating the class of attacks arising from compromised SNARK setup parameters. Implementations substituting a different `zkp-format` MUST ensure it also provides transparent setup, or MUST document the resulting trust assumptions.

- **Computational soundness.** STARK security is computational, not unconditional, and relies on the collision resistance of the underlying hash function. Implementations SHOULD target at least 128-bit security and MUST document the proof system parameters (field size, hash function, FRI parameters) to enable independent security analysis.

- **URI availability.** When `privacy-technique = "zkp"`, the Verifier MUST reject Evidence if the `zkp-proof-uri` cannot be resolved or the fetched proof bytes do not match `geolocation-proof-hash`.

- **Proof freshness.** A valid ZKP proves location at proof-generation time. The nonce and timestamp freshness requirements that apply to `tpm-quote` apply equally to ZKP proofs: Verifiers MUST reject proofs whose `timestamp` falls outside the configured freshness window.

- **Prover integrity.** A compromised prover can produce false proofs even for a correctly specified circuit. This threat is mitigated by V-PEA's TPM binding: the `tpm-quote` covers `geolocation-proof-hash`, so a false proof can only be embedded in a bundle that also passes TPM quote verification for an approved platform. The ZKP privacy guarantee is only meaningful in conjunction with verified platform integrity.

# IANA Considerations

This document has no IANA actions.

The X.509 extension OID `1.3.6.1.4.1.65284.1.1` referenced in (#attestation-result) and (#wimse-integration) is allocated under Private Enterprise Number 65284 by its holder and requires no IANA action. If the working group adopts this document, an OID under an IETF-controlled arc is expected to be requested instead.

{backmatter}

# Contributors

The following individuals have contributed to this document:

Bala Siva Sai Akhil Malepati  
Independent  
Email: saiakhil2012@yahoo.com

Ghada Arfaoui  
Orange  
Email: ghada.arfaoui@orange.com

Michael Epley  
Red Hat  
Email: mepley@redhat.com

Vijay Masilamani  
Independent  
Email: saanvijay20@gmail.com

<reference anchor="Yuan2025" target="https://arxiv.org/abs/2506.09501v2">
  <front>
    <title>Understanding and Mitigating Numerical Sources of Nondeterminism in LLM Inference</title>
    <author initials="J." surname="Yuan" fullname="Jiayi Yuan"/>
    <author initials="H." surname="Li" fullname="Hao Li"/>
    <author initials="X." surname="Ding" fullname="Xinheng Ding"/>
    <author initials="W." surname="Xie" fullname="Wenya Xie"/>
    <author initials="Y.-J." surname="Li" fullname="Yu-Jhe Li"/>
    <author initials="W." surname="Zhao" fullname="Wentian Zhao"/>
    <author initials="K." surname="Wan" fullname="Kun Wan"/>
    <author initials="J." surname="Shi" fullname="Jing Shi"/>
    <author initials="X." surname="Hu" fullname="Xia Hu"/>
    <author initials="Z." surname="Liu" fullname="Zirui Liu"/>
    <date year="2025" month="October" day="24"/>
  </front>
  <seriesInfo name="arXiv" value="2506.09501v2"/>
</reference>

<reference anchor="TML2025" target="https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/">
  <front>
    <title>Defeating Nondeterminism in LLM Inference</title>
    <author initials="H." surname="He" fullname="Horace He">
      <organization>Thinking Machines Lab</organization>
    </author>
    <date year="2025" month="September" day="10"/>
  </front>
</reference>

<reference anchor="vLLMBatchInvariance" target="https://docs.vllm.ai/en/latest/features/batch_invariance/">
  <front>
    <title>Batch Invariance</title>
    <author><organization>vLLM Project</organization></author>
  </front>
  <annotation>Documentation retrieved 8 December 2026. Implementation support and limitations are version-dependent.</annotation>
</reference>

<reference anchor="Hong2024" target="https://arxiv.org/abs/2403.15447v3">
  <front>
    <title>Decoding Compressed Trust: Scrutinizing the Trustworthiness of Efficient LLMs Under Compression</title>
    <author initials="J." surname="Hong" fullname="Junyuan Hong"/>
    <author initials="J." surname="Duan" fullname="Jinhao Duan"/>
    <author initials="C." surname="Zhang" fullname="Chenhui Zhang"/>
    <author initials="Z." surname="Li" fullname="Zhangheng Li"/>
    <author initials="C." surname="Xie" fullname="Chulin Xie"/>
    <author initials="K." surname="Lieberman" fullname="Kelsey Lieberman"/>
    <author initials="J." surname="Diffenderfer" fullname="James Diffenderfer"/>
    <author initials="B." surname="Bartoldson" fullname="Brian Bartoldson"/>
    <author initials="A." surname="Jaiswal" fullname="Ajay Jaiswal"/>
    <author initials="K." surname="Xu" fullname="Kaidi Xu"/>
    <author initials="B." surname="Kailkhura" fullname="Bhavya Kailkhura"/>
    <author initials="D." surname="Hendrycks" fullname="Dan Hendrycks"/>
    <author initials="D." surname="Song" fullname="Dawn Song"/>
    <author initials="Z." surname="Wang" fullname="Zhangyang Wang"/>
    <author initials="B." surname="Li" fullname="Bo Li"/>
    <date year="2024" month="June" day="4"/>
  </front>
  <seriesInfo name="arXiv" value="2403.15447v3"/>
</reference>

<reference anchor="Egashira2024" target="https://arxiv.org/abs/2405.18137v2">
  <front>
    <title>Exploiting LLM Quantization</title>
    <author initials="K." surname="Egashira" fullname="Kazuki Egashira"/>
    <author initials="M." surname="Vero" fullname="Mark Vero"/>
    <author initials="R." surname="Staab" fullname="Robin Staab"/>
    <author initials="J." surname="He" fullname="Jingxuan He"/>
    <author initials="M." surname="Vechev" fullname="Martin Vechev"/>
    <date year="2024" month="November" day="4"/>
  </front>
  <seriesInfo name="arXiv" value="2405.18137v2"/>
</reference>

<reference anchor="AttestableAudits2025" target="https://arxiv.org/abs/2506.23706v1">
  <front>
    <title>Attestable Audits: Verifiable AI Safety Benchmarks Using Trusted Execution Environments</title>
    <author initials="C." surname="Schnabl" fullname="Christoph Schnabl"/>
    <author initials="D." surname="Hugenroth" fullname="Daniel Hugenroth"/>
    <author initials="B." surname="Marino" fullname="Bill Marino"/>
    <author initials="A. R." surname="Beresford" fullname="Alastair R. Beresford"/>
    <date year="2025" month="June" day="30"/>
  </front>
  <seriesInfo name="arXiv" value="2506.23706v1"/>
</reference>

<reference anchor="Modelwrap2026" target="https://tinfoil.sh/blog/2026-02-03-proving-model-identity">
  <front>
    <title>How Tinfoil Proves Exactly What Model Is Running</title>
    <author><organization>Tinfoil</organization></author>
    <date year="2026" month="February" day="3"/>
  </front>
</reference>

# Operational Guidance

## Gating Decisions on Attestation Results

A Relying Party consumes the Attestation Result produced by the Verifier and applies its Appraisal Policy for Attestation Results to make application-specific decisions. Common decision types include:

- **Credential issuance**: Issue or renew a workload credential only when the Attestation Result satisfies policy.
- **Key release**: Release decryption keys or model weights only to Attesters with a positive, fresh Attestation Result.
- **Access authorization**: Gate access to sensitive APIs or data stores on a valid Attestation Result.

In intermittently connected edge deployments, local operation can continue during outages, while centralized policy can be enforced on renewal and on release of high-value secrets once connectivity is available.

## Distributed Credential Issuance and Scaling

To support edge deployments and intermittent connectivity, credential issuance by a Relying Party may be distributed within a sovereign boundary.

- **Edge issuance**: Credentials may be issued by a Relying Party deployed within the same boundary as the Attesters.
- **Scoping**: Issued credentials should be scoped so they are not accepted outside the intended deployment boundary (for example, via trust bundle partitioning and policy).
- **Renewal gating**: Relying Parties should renew short-lived credentials only when the Attestation Result for integrity and residency is valid for the requested freshness window.

## Mobility and Handover

When an Attester moves between anchors or boundaries, the Target Environment (Workload Identity Agent) should trigger a new V-PEA attestation cycle that reflects the new LAH and current residency.

Verifiers should treat this as a normal re-attestation event:
- platform integrity continuity can remain stable, but
- residency Claims should be re-evaluated against the geofence policy for the new anchor/boundary.

## Location Anchor Hosts

To scale location sensing, a deployment may use dedicated anchors:

- **End-user anchors**: A user device (for example, a phone) can serve as an LAH for a nearby client device. The mechanism by which the anchor establishes its own location (and any proximity evidence it may provide) is out of scope for this document.
- **Data center anchors**: A small set of hosts can act as LAHs for a cluster. Timing-based mechanisms (for example, PTP-derived) may assist in establishing relative location; protocol details are deferred to future profiling work (see [@I-D.ramki-ptp-hardware-rooted-attestation]).

# Scalable Fleet Management

Large deployments need lifecycle management for the attestation keys referenced by V-PEA (for example, `tpm-ak`) and for the policies that authorize them.

## Nonce Chain and Merkle Audit Log

One way to satisfy the freshness requirements in this profile is through a chained nonce and Merkle audit log. Where `bundle[n]` denotes the JCS-canonicalized `lah-bundle` object at attestation interval `n`:

```
chain[n] = SHA-256(chain[n-1] || SHA-256(JCS(bundle[n])))
nonce[n]  = HMAC(secret, n || chain[n-1])
```

| Mechanism | Role |
|:----------|:-----|
| Chained nonce | Input control — Attester cannot submit without responding to the Verifier's current state. |
| Merkle chain | Audit output — proves inclusion of past bundles, detects gaps, and enables regulatory audit. |

## Key Registry and Synchronization

- A central Verifier maintains a registry of accepted AK public keys and associated metadata (for example, EK certificate chain, hardware identity, and status).
- An Edge Verifier may maintain a local registry to support disconnected operation and periodically synchronizes updates to the central registry.

## Key Rotation

To prevent rogue key injection during rotation:

- The central registry should accept a new AK only if the Edge Verifier provides a rotation proof that chains the new AK to previously accepted state.
- A rotation proof should be a JCS-canonicalized object signed by the previously accepted AK (or, if available, validated by a fresh hardware-rooted OOB quote).

### Example Rotation Proof

```json
{
 "new-ak-pub": "Base64URL_Encoded_Public_Key",
 "serial-number": "AK_Serial_XYZ",
 "timestamp": 1708845600,
 "hardware-uuid": "Host_Hardware_UUID",
 "signature": "Base64URL_Signature_from_Previous_AK"
}
```

## Credential Activation and Re-Verification

Credential activation (for example, `TPM2_MakeCredential`) is expensive to run on every request. Verifiers should perform it on events such as:

- Initial onboarding  
- Reboot / reset detection (for example, TPM clock/reset counters)  
- Policy violations or drift signals (for example, firmware or inventory changes)  
- Failure of location evidence checks  
- Explicit elevation to higher assurance policy  

Between full activations, Verifiers may accept fresh quotes from registered AKs as proof of continued compliance, subject to policy.

## Revocation and Health Signals

- The Edge Verifier should maintain a per-node health signal (for example, tamper, firmware policy violations).
- On severe health signals, the Verifier should revoke the relevant AK(s) and reject identities derived from them according to policy.

## Disconnected Operation (Leased Attestation Result)

For intermittent connectivity, the Verifier may produce Attestation Results with extended validity (a lease) under policy. If a lease is used:

- The Verifier should revoke or cease producing positive results locally on tamper/drift signals.
- The Attester should re-attest and satisfy current policy on reconnection before the Relying Party accepts a new Attestation Result or releases high-value secrets.

# Deployment Patterns {#deployment-patterns-informative}

Implementations commonly fall into the following patterns, differing in how platform integrity Evidence and the `tpm-quote` are collected:

- **In-band host attestation**: Evidence collected by host software (for example, Keylime-style deployments). In this pattern, the Relying Party generates `N_fusion` and shares it with the Verifier (for example, the Keylime Verifier) over a server-to-server channel. The Verifier then delivers `N_fusion` to the Attester on the host, which collects TPM and geolocation Claims, assembles the `lah-bundle`, and returns it via the host-side channel. This pattern is well-suited to commodity servers and cloud VMs where a BMC path is not available or not required.

- **Out-of-band management**: Evidence collected via a management controller / BMC path (for example, iLO-class OOB management such as HPE OneView). In this pattern, the Relying Party generates `N_fusion` and shares it with the Verifier (for example, HPE OneView) over a server-to-server channel. The Verifier delivers `N_fusion` to the host via the BMC / OOB path — bypassing the host OS entirely. The host TPM signs a quote over the `lah-bundle` with that nonce, and the bundle is returned via the same OOB path. This pattern is recommended for high-assurance environments where the host OS is part of the threat model.

- **Cloud-hosted attestation environments**: Provider mechanisms exposing measured boot and TPM-backed Claims (for example, Nitro-class enclaves or shielded VM instances). The cloud provider supplies a hardware-rooted quote that can serve as the `tpm-quote`; the geolocation Claim is typically derived from the provider's zone or region attestation. Implementations should verify that the provider's attestation scope satisfies the geofence policy.

# Policy Use

Relying parties and credential issuers can use V-PEA Attestation Results as inputs to authorization.

- **ABAC**: Residency and integrity Claims from the Attestation Result can be mandatory attributes for sensitive operations.
- **KMS gatekeeping**: Release of high-value assets (for example, decryption keys) should depend on a recent, positive Attestation Result.
- **Fail closed**: When the Attestation Result is embedded in an X.509 extension marked CRITICAL, any consumer that does not understand the extension will reject the credential.

# V-PEA Examples and Sensor Recipes

## Example Instance (privacy-technique = "zkp")

```json
{
  "lah-bundle": {
    "tpm-ak": "-----BEGIN PUBLIC KEY-----\nMIIB...\n-----END...",
    "geolocation-id-hash": "7f4a2c1b9e3d8f0a6b5c4d2e1f0a9b8c...",
    "geolocation-proof-hash": "c8bc2ed62a7a650d99e0884197cdf345...",
    "privacy-technique": "zkp",
    "geolocation-payload": {
      "zkp-proof-uri": "https://verifier.example/proof/c8bc2ed6...",
      "zkp-format": "plonky2"
    },
    "nonce": "ZmUyZjdmMzlmZGVlZWQxOTM1YjY0Mjk0...",
    "timestamp": 1740693456,
    "tpm-quote": "ARoAAQALAAUACwEA...",
    "target-environment-image-digest": "a1b2c3d4e5f6...(SHA-256 hex)"
  },
  "mno-location": {
    "mno-key-cert": "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8A...",
    "mno-sig": "MEYCIQDx9z2k..."
  }
}
```

## Sensor Type Input Recipes

The following recipes define how `geolocation-id-hash` is constructed from different sensor types. The Verifier sees only the opaque hash — never the raw identifiers.

| Sensor Type | geolocation-id-hash Input |
|:------------|:--------------------------|
| Mobile (CAMARA) | `SHA-256(tpm-ak-bytes \|\| IMEI-bytes \|\| IMSI-bytes)` |
| GNSS receiver | `SHA-256(tpm-ak-bytes \|\| sensor-serial-bytes \|\| sensor-class-id-bytes)` |

`geolocation-id-hash` binds a sensor identifier reported by the platform to the TPM Attestation Key. It is not attestation of the sensor itself: it does not show that the sensor is genuine or physically attached to the platform. Where a location sensor can produce its own Evidence, Verifiers SHOULD prefer that Evidence (see (#scope)).

# Implementation Status

[Note to RFC Editor: This section may be removed before publication as per [@RFC7942].]

A reference implementation of the V-PEA profile is publicly available:

- **Repository**: <https://github.com/lfedgeai/AegisSovereignAI>
- **Path**: `hybrid-cloud-poc/`
- **License**: Apache 2.0

The implementation demonstrates the **in-band host attestation** deployment pattern ((#deployment-patterns-informative)) using:

- **TPM 2.0** hardware root of trust (AK-based quotes, PCR 15 TOCTOU protection)
- **SPIRE** (Relying Party) with a custom `unifiedidentity` plugin that consumes V-PEA Attestation Results and embeds them as an X.509 extension (OID `1.3.6.1.4.1.65284.1.1`)
- **Keylime** (Verifier) with IMA measurement of the Target Environment binary (`target-environment-image-digest`)
- **Plonky2** STARK prover for `privacy-technique = "zkp"` geofence proofs
- **Geolocation sensor cascade**: Mobile/CAMARA, GNSS/GPS, and config-file fallback with IMEI/IMSI binding for `geolocation-id-hash`. The config-file fallback supplies a self-declared location for testing; under (#location-trust-levels) it does not by itself support a positive Attestation Result.

The implementation includes automated end-to-end tests (`./run-demo.sh`) that exercise the full attestation flow from TPM quote construction through ZKP proof generation and Attestation Result consumption.

The implementation uses the field name `tpm-quote-seal` from earlier revisions of this document; this revision renames the field to `tpm-quote`.

# WIMSE Integration {#wimse-integration}

This appendix describes how a WIMSE deployment consumes V-PEA Attestation Results. The mapping is informative and does not constrain V-PEA's RATS profile.

## Relationship to WIMSE Architecture

The WIMSE Architecture [@I-D.ietf-wimse-arch] defines a credential issuance and workload identity framework. V-PEA produces Attestation Results that WIMSE credential issuers consume as trust inputs. The following mapping shows how V-PEA RATS roles correspond to WIMSE entities:

| V-PEA RATS Role | WIMSE Entity | Function |
|:----------------|:-------------|:---------|
| Attester (LAH) | Platform hosting the SPIRE Agent | Produces V-PEA Evidence about the agent and platform. |
| Verifier | Platform integrity service (for example, Keylime) | Appraises Evidence and produces Attestation Results. |
| Relying Party | SPIRE Server (Credential Issuer / CA) | Consumes the Attestation Result; issues or renews X.509-SVIDs only when the result satisfies its Appraisal Policy for Attestation Results. |
| (out of V-PEA scope) | Workload | Receives its credential (for example, SVID) from the SPIRE Agent via transitive attestation [@I-D.mw-wimse-transitive-attestation]. |
| (out of V-PEA scope) | Downstream service consumer (mTLS peer) | Consumes the issued credential; trusts the CA signature as proxy for verified integrity and residency. |

## Workload Binding Fields

In a WIMSE deployment the Relying Party (SPIRE Server) may require additional context to associate the Attestation Result with a specific credential issuance event. The following fields are carried outside the V-PEA Evidence structure, typically in the credential issuance request or as Relying Party policy inputs:

| Field | Type | Description |
|:------|:-----|:------------|
| `workload-id` | string (SPIFFE ID) | The workload's SPIFFE identity URI (for example, `spiffe://example.org/python-app`). |
| `key-source` | string | Identifier for the origin of the workload's key material (for example, `"tpm-app-key"`). Deployment-specific. |

These fields are not part of V-PEA Evidence. They are consumed by the Relying Party when applying its Appraisal Policy for Attestation Results.

## X.509 Extension for Downstream Consumers

When the WIMSE Relying Party acts as a CA (for example, SPIRE Server issuing X.509-SVIDs), it MAY embed V-PEA Attestation Result information as an X.509 extension (OID `1.3.6.1.4.1.65284.1.1`). Implementations SHOULD mark this extension as CRITICAL so that any downstream consumer that does not understand it will reject the credential, enforcing fail-closed behavior for residency-constrained workloads.

# Data Residency References

India -- Reserve Bank of India (RBI): Payment System Data Localization (2018): From RBI Circular RBI/2017-18/153 (April 6, 2018): "All system providers shall ensure that the entire data relating to payment systems operated by them are stored in a system only in India. This data should include the full end-to-end transaction details / information collected / carried / processed as part of the message / payment instruction."

South Korea's Data Localization Regulations -- Geospatial Information Management Act (Spatial Data Act): Article 16, Paragraph 1: Prohibits the export of state-led survey data.

# Evaluated AI Inference Environments (Informative) {#ai-inference-applicability}

This appendix develops (#ai-inference-use-case) for a deployment that
requires both approved inference conditions and geographic residency.
It illustrates how V-PEA composes with application approval and other
attestation mechanisms. It does not define additional V-PEA Claims, an
AI evaluation methodology, an approval-record format, or a new
attestation protocol. Deployments with no residency requirement may
use other RATS profiles; this example does not make WHERE optional in
V-PEA.

## Model Deployment Profile and Configuration {#ai-deployment-profile}

A model deployment profile is an application requirements description.
It is distinct from an EAT or V-PEA attestation profile. It identifies
the model's intended role, the consequences of erroneous output, required
behavior and acceptance criteria, supported inputs, applicable deployment
conditions, and evidence and enforcement requirements. The following
examples illustrate the mapping; they are not mutually exclusive classes
or a standardized risk taxonomy.

| Model use | Required property | Relevant conditions |
|:----------|:------------------|:--------------------|
| Assistance with human review | Task quality and traceability | Model and prompt versions; retrieval sources |
| Content or security guardrail | Evaluated detection performance | Tokenization, truncation, thresholds, numerical and serving configuration |
| Input to a consequential decision | Evaluated decision quality | Input provenance, preprocessing, model configuration, independent policy enforcement |
| Processing confidential data | Confidentiality and integrity | Isolation, logging and egress controls, protected memory and transfers |
| Processing subject to residency policy | Appraised placement | Approved zone and source trust, observation age, association to execution components |

Only conditions relevant to the intended use need to be constrained.
Several evaluated configurations can satisfy one profile; a profile need
not pin every dependency or one physical device. A confidential guardrail
may combine several rows of the table.

Residency is a first-class deployment requirement where the applicable
law, regulation, contract or organizational policy restricts storage or
processing locations. The profile identifies the data, activities,
permitted zones and exceptions in scope. Location appraisal of an
inference host contributes evidence for those requirements; a complete
data-residency assessment also considers retrieval stores, logs,
telemetry, caches, outputs, backups, and external services as applicable.
Their locations and permitted data flows need separate coverage.
Geographic placement alone does not establish all sovereignty properties,
such as jurisdiction over an operator or access to data by third parties.

For each candidate deployment, a configuration manifest identifies the
artifacts and settings covered by evaluation. Depending on the profile,
these can include:

- Application conditions: model weights, adapters, tokenizer,
  preprocessing and input limits, prompt templates, retrieval
  dependencies, decoding settings, and decision thresholds.
- Inference conditions: quantization and calibration artifacts, compiled
  model representation, engine and library versions, kernels, weight,
  activation, accumulation and key/value-cache formats, batching controls,
  and parallelism configuration.
- Platform conditions: accelerator type and count, relevant hardware
  revisions or capabilities and topology,
  drivers and firmware, isolation and security modes, and protected
  communication paths. Residency policy applies to every execution
  component within its scope, including remote accelerators or workers.

The manifest identifies the representation consumed by the runtime,
including any transformations from the source model. A GPU's support
for a numerical format does not establish that the runtime uses that
format. Likewise, a format recorded in a model file need not describe
all intermediate computations. Generic ordering such as "equal or higher
precision" is not a substitute for the profile's acceptance criteria.
Exact output reproducibility, bounded numerical variation, and acceptable
task or guardrail performance are distinct possible requirements.

## Evaluation Approval {#ai-evaluation-approval}

An authenticated approval record identifies the profile and version,
approved model and configuration manifests by digest, evaluation method
and dataset identifiers or commitments, results and acceptance criteria,
permitted uses and input limits, approving authority, validity, and a
means of determining whether the approval remains applicable. The
evaluating and approving parties may be different. Their authority is
established by application policy; it does not follow from the platform
manufacturer's attestation endorsement.

The approved conditions include the supported batching and parallelism
behavior. For example, evaluation may cover a range of batch sizes or
require a validated batch-invariant implementation. Stable hardware
identity alone does not remove batching-related variation [@TML2025].
An approval for source weights does not automatically cover a quantized
or otherwise transformed model. Quantization can change trustworthiness,
and deliberately constructed models can hide harmful behavior until
quantization [@Hong2024] [@Egashira2024].

Evaluation and approval are application-governance records, not V-PEA
Evidence fields. A signature authenticates the record and its issuer;
confidence that the evaluation was performed as described requires trust
in the evaluator or additional verification of the evaluation process.
Attestable Audits [@AttestableAudits2025] explores linking attested
evaluations to subsequent inference. This example builds on that general
composition rather than claiming that the connection is new.

## Illustrative Deployment Scenarios {#ai-deployment-scenarios}

The following scenarios illustrate application requirements; they are
not reported guardrail experiments. A constraint on hardware refers to
an approved configuration or set of configurations, not necessarily the
same physical device used during evaluation.

### Guardrail Migration {#ai-guardrail-migration}

A content-screening guardrail is evaluated on a specified accelerator
and serving configuration. A capacity migration retains the model
weights but changes the accelerator type or count, numerical precision,
kernels or parallelism. Such configuration changes can alter generated
outputs even under greedy decoding [@Yuan2025]. Moving outside the
evaluated conditions can therefore reduce confidence in repeatability;
the same weights and residency result do not establish equivalent
behavior on the new configuration.

The approval process determines whether the destination configuration
is already covered or needs evaluation. For the guardrail, evaluation
includes verdict stability on borderline inputs and false-negative and
false-positive performance on the applicable test set. Exact output
agreement and detection performance are separate criteria. The cited
LLM results motivate those checks; they do not establish that a
particular guardrail's detection performance degrades on every hardware
change. Multiple configurations can be approved when they meet the
required criteria.

### Incident Replay Under Changing Load {#ai-incident-replay}

An operator needs to reproduce a guardrail verdict during incident
analysis. The model and GPU type are unchanged, but production load and
the resulting batches differ from the replay environment. Kernels whose
numerical results depend on batch size can change a request's output
under these conditions [@TML2025]. Keeping the tested hardware alone
therefore does not establish repeatability.

A profile requiring repeatable verdicts specifies the relevant input,
preprocessing, decoding and numerical conditions, including batching
controls or a validated batch-invariant implementation. vLLM documents
a batch-invariant mode with implementation-specific support
[@vLLMBatchInvariance]. The deployment records the version and settings
whose behavior was validated. This is an example of a software/runtime
condition composed with hardware and residency evidence; it does not
require V-PEA to mandate one inference engine or guarantee cross-platform
output identity.

### Regional Failover {#ai-regional-failover}

A guardrail handles sensitive content under a policy that restricts
inference to an approved zone. During failover, the destination may use
a different, already approved hardware/runtime configuration. The
combined decision can authorize it when both the configuration approval
and platform-bound residency appraisal pass. A matching model and
configuration outside the zone fail the residency condition; an in-zone
platform with an unapproved configuration fails the execution condition.
The association to the actual serving instance and any remote workers
is checked as described in (#ai-host-rooted-binding). This composition
supports migration among approved deployments while preventing a valid
location result for one host from authorizing inference elsewhere.

## Evidence Coverage and Additional Requirements {#ai-evidence-coverage}

The combined decision distinguishes the following assurance questions.
The final column identifies the checks needed for this use case. The
V-PEA row relies on this document's platform and residency appraisal;
the AI-specific rows require complementary mechanisms, not new
properties inferred from a positive V-PEA result.

| Assurance question | Available input | Additional requirement |
|:-------------------|:----------------|:-----------------------|
| Which platform and residency were appraised? | V-PEA Attestation Result | Apply source, time, zone and target-association policy |
| Which model and runtime serve inference? | Complementary measurements | Protected loading and binding to the execution instance |
| Which numerical conditions are enforced? | Measured runtime and configuration | Trusted enforcement of approved settings and transformations |
| Does an evaluation approval apply? | Authenticated approval record | Authorized issuer, matching configuration, scope and validity |
| Does a request reach that instance? | Bound channel or operation evidence | Protected dispatch and association of the result to the request |
| Is continued use authorized? | State and approval updates | Reappraisal, routing and session control, approved fallback |

The scope and layered-attestation boundaries in (#scope) still apply:
the V-PEA Target Environment is the Workload Identity Agent. Its
measurement does not measure every workload, loaded model or accelerator.
Each complementary measurement needs a trustworthy source and an
established relationship to the instance handling inference. Generic
measured-component encodings, such as [@RFC10013], represent measurements;
they do not themselves establish those relationships.

A CPU/platform quote does not automatically cover GPU-resident data,
remote workers, or their location. The deployment identifies the trusted
model loader, runtime, device-association and transfer mechanisms, and
which components are inside each attestation boundary. Modelwrap
[@Modelwrap2026] illustrates binding a model-weight commitment to an
attested enforcement mechanism. Verified model bytes alone do not prove
the numerical configuration used by every operation.

Freshness is assessed for each relevant input: platform and runtime
Evidence, location observations, approval state, and operation context.
A new attestation exchange does not establish that a location observation
or evaluation is recent. A shared nonce or a digest of several records
does not by itself prove that their subjects are the same workload or
that a request was executed there. Credentials or channel keys need an
established association with the approved execution instance; ordinary
application assertions alone are insufficient for a profile that
requires independently verifiable execution assurance.

## Applying Host-Rooted Binding to Inference {#ai-host-rooted-binding}

V-PEA's geolocation composition binds collected Claims to the particular
platform being appraised. The TPM quote protects that association with
platform integrity Evidence and a fresh challenge; the Verifier still
appraises the location source, observation age and association of the
observed subject to the platform. The same principle motivates the
additional requirements for this inference use case: acceptable Evidence
for host A cannot authorize an unrelated inference instance on host B.

For a combined deployment decision, the complementary mechanisms need
to establish the following relationships:

1. The AI measurement path is associated with the appraised platform.
   A protected measurement or evidence-generation mechanism identifies
   the loader, runtime and execution instance it observes. Any layered
   chain or workload-to-agent binding is verified under its own profile;
   measuring the Workload Identity Agent alone does not establish it.
2. The measured model and configuration are the ones admitted and
   enforced for that instance. A trustworthy loading and enforcement
   path covers relevant transformations, numerical modes and dynamic
   settings, with a defined response when they change. Quoting a digest
   supplied by an untrusted application does not establish actual use.
3. Relevant accelerator Evidence is associated with the instance and
   its data path. Independently attested components retain their own
   provenance. Protected communication and trusted device-association
   mechanisms prevent substitution or redirection to an unapproved
   accelerator. Remote execution components require their own coverage,
   including residency where policy requires it; their location cannot
   be inferred from the coordinating host's location.
4. The serving credential or channel key is associated with that
   approved instance through the attested enforcement path. Key
   possession or residence in a host TPM alone does not establish which
   workload uses the key or performs inference. Request and result
   binding then associate the application interaction with the instance
   authorized by the combined decision.
5. The applicable approval references the profile and configuration
   matched to the instance's Evidence. The approval issuer's authority,
   signature and approval state are checked separately. Covering an
   approval digest in platform Evidence does not make the platform its
   issuer or establish that an evaluation occurred.

These relationships may be established through layered or composite
Evidence, or through separate Attestation Results with verifiable
subject relationships. They do not require every source to share the
host's attestation key or every request to trigger a new TPM quote.
Other roots of trust can provide the platform binding described in
(#scope). A TPM quote alone supplies neither runtime memory isolation
nor observation of model loading and accelerator operations; those
properties depend on the complementary mechanisms and their threat
models. This appendix describes the required composition without
defining its AI-specific encodings or a complete TPM-to-inference
binding protocol.

## Illustrative Guardrail Flow {#ai-guardrail-flow}

Consider a model-based guardrail that screens proposed customer-visible
content within an approved zone. The guardrail is part of the release
decision. The deployment uses the following application procedure; the
AI-specific records and mechanisms below are complementary to V-PEA.

1. The application owner defines the profile, including harmful-content
   categories, supported inputs, acceptance criteria for false negatives
   and false positives, confidentiality and residency requirements, and
   behavior when screening is unavailable or evidence is incomplete.
2. An evaluator tests candidate model/configuration combinations under
   the required serving conditions. An authorized approver issues an
   approval referencing the profile, exact configuration manifests,
   evaluation results, permitted use, and validity. Independent business
   limits remain enforced by application policy.
3. The platform produces V-PEA Evidence. A Verifier appraises platform
   integrity and location under the applicable policy, including source
   trust, observation age and association to the quoted platform. The
   inference deployment also supplies complementary evidence of model
   loading, runtime, enforced configuration, relevant accelerators, and
   their association with that platform and execution instance, applying
   the binding requirements in (#ai-host-rooted-binding).
4. The Relying Party checks appropriately scoped Attestation Results
   and the approval record under its policies. It authorizes an instance
   only when the combined inputs cover the profile's required conditions.
   Admission or routing controls direct screening to that instance using
   a credential or channel key bound to it. Key release can be an
   additional gate, but release at startup alone does not establish
   continued compliance.
5. A protected dispatcher submits the exact proposed content and
   relevant decision context to the guardrail. An authenticated verdict
   binds that content, context, profile/configuration, request identifier
   and validity context. A release control independent of the generating
   agent checks the verdict's authenticity, its match to the outstanding
   request, its freshness and the applicable policy before releasing the
   content. It rejects replay or substitution. If content changes after
   screening, it is screened again.
6. Routing and release controls respond to approval expiry or
   withdrawal, relevant state changes, and evidence that no longer
   meets freshness policy. They hold release or use a separately approved
   fallback as the profile specifies. Existing sessions and in-flight
   requests are included in the enforcement policy, not only new
   connections or credential renewals.

A positive residency result remains useful even if an independent AI
condition fails, but it does not authorize inference under this combined
profile. Likewise, the guardrail verdict does not establish factual
correctness of the screened content. The composition supports reliance
on evaluated conditions; it does not prove all outputs safe or correct.

## Change Handling and Conformance Examples {#ai-conformance-examples}

The profile distinguishes a change already covered by an approval from
one requiring additional evaluation. For example, migration to another
explicitly approved platform configuration can retain approval; a new
quantization, kernel, threshold or fallback path is checked against the
approval's scope. Compatibility is established through the applicable
acceptance process, not inferred solely from a newer accelerator or
nominally higher precision.

Implementation checks for this illustrative profile can include:

- Retain valid V-PEA evidence but substitute an unapproved loaded model
  or compiled engine: no authorization under the combined profile.
- Retain the approved model file but enable an unapproved numerical
  mode or batching implementation: the configuration is rejected even
  when the accelerator supports both modes.
- Present valid runtime evidence or a valid channel key for a different
  execution instance: routing is not authorized without the required
  instance association.
- Combine valid integrity and residency Evidence for host A with valid
  runtime or accelerator Evidence for unrelated host B: a shared nonce
  or a digest of the records does not satisfy the subject-association
  requirements, and the combined authorization is rejected.
- Present fresh platform evidence with an expired or withdrawn approval:
  the approval does not authorize continued serving.
- Reuse an allowed verdict for different content, context or request:
  the release control rejects it.
- Change the admitted runtime or route to an unapproved fallback after
  admission: existing authorization does not cover the changed path.

Interoperable formats for the AI profile, configuration and approval
records, trustworthy coverage of dynamic runtime state, composition of
CPU/GPU evidence, and operation binding need complementary specifications
or deployment agreements. Independent implementations and negative
tests are needed to demonstrate those properties. This appendix does
not introduce them as new V-PEA protocol guarantees or redefine location
source formats, source authentication or observation-time appraisal.

## Relationship to Related Work {#ai-related-work}

RATS and EAT already provide foundations for hardware-backed Evidence,
layered and composite attestation, appraisal and application decisions
[@RFC9334] [@RFC9711]. Host-rooted binding is not exclusive to V-PEA.
This example applies V-PEA's particular integrity/residency composition
to an evaluated guardrail deployment and identifies the additional
relationships needed for that decision.

The AI Model Admission profile
[@I-D.elekula-rats-ai-model-admission-profile] addresses model
provenance, transformations, admitted representations and runtime
association. The AI Inference Binding architecture
[@I-D.elekula-rats-ai-inference-binding] addresses operation, execution
assurance and result binding, including component composition and
deployment profiles. The Attested Inference Receipts draft
[@I-D.tsyrulnikov-rats-attested-inference-receipt] specifies signed
inference claims and platform-attestation/signing-key bindings for its
TEE-provenance mode. These are individual Internet-Drafts and work in
progress. They already address substantial parts of the inference
assurance problem; this example neither replaces them nor characterizes
them as lacking hardware-rooted binding.

| Work | Existing focus | Focus of this example |
|:-----|:---------------|:----------------------|
| RATS and EAT | Attestation roles, Claims, composition and appraisal | Apply those foundations to evaluated inference with residency requirements |
| AI Model Admission | Model transformations, admission state and runtime association | Match observed deployment conditions to an authorized evaluation approval and appraised platform |
| AI Inference Binding | Request, execution and result assurance; component boundaries and profiles | Use those relationships in a guardrail release decision requiring both evaluated conditions and V-PEA residency |
| Attested Inference Receipts | Signed inference claims and attested workload-key provenance | Identify the additional execution, configuration, residency and approval coverage required by this use case |

Attestable Audits [@AttestableAudits2025] already explores the connection
between evaluation and subsequent inference, and Modelwrap
[@Modelwrap2026] supplies an implementation example of protected model
identity. The contribution here is the concrete use-case mapping,
host/platform association requirements, and composition of evaluation
approval, V-PEA integrity/residency appraisal and independent release
enforcement. It does not introduce a new cryptographic primitive or
require any of the proposed AI encodings. Interoperable AI-specific
binding and enforcement mechanisms remain complementary work.

# Document History

draft-ietf-rats-verifiable-proof-of-environment-00 was draft-lkspa-rats-verifiable-geo-fence-04, renamed when the RATS working group adopted it, with no content changes.

## Changes from draft-ietf-rats-verifiable-proof-of-environment-00

- Replaced "sealed" wording: the TPM quote is a signature by the Attestation Key, and nothing is sealed in the TPM 2.0 sense.
- Renamed the `tpm-quote-seal` field to `tpm-quote`.
- Corrected the `tpm-ak` and `geolocation-id-hash` descriptions, which overstated the binding: the quote identifies the platform that produced it, not the location sensor ((#v-pea-evidence-structure)).
- Stated that this document specifies the binding for TPM 2.0, that the binding does not depend on a TPM, and what another platform root of trust needs to provide (Abstract and (#scope)).
- Added checks to (#tpm-quote-verification) that the Attestation Key is accepted, that the quote's magic value is `TPM_GENERATED_VALUE`, and that the PCR digest matches accepted PCR values; corrected the field name to `extraData`.
- Described the Workload Identity Agent as the foundation for the identities of the workloads on its platform (Introduction).
- Noted that the reference implementation still uses the earlier field name (Implementation Status appendix).
- Added an Acknowledgments section.

## Changes from draft-lkspa-rats-verifiable-geo-fence-03

- Stated that V-PEA does not generate location Claims; it binds location Claims from location sources to platform integrity Evidence (Abstract and (#scope)).
- Described location sources that are attached devices with their own attestation capability as Attesters within a composite Attester ([@!RFC9334], Section 3.3); V-PEA defines no location-specific collection mechanism for them ((#scope)).
- Corrected the attester model table: location sources are not part of the platform's Attesting Environment ((#scope)).
- Added (#separation-of-concerns), which separates expressing and carrying location Claims, collecting them, and processing them under privacy and regulatory policy.
- Added the Location Source term, and renamed "Composite Geolocation" to "Corroborated Location", a Verifier-side conclusion ((#key-terms)).
- Noted, in the RATS Role Mapping section, that location information can also reach a Verifier as an Endorsement.
- Noted, in Security Considerations, that the TPM binding does not show that a location sensor is physically attached to the platform.
- Stated that a configured or self-declared location alone must not yield a positive Attestation Result ((#location-trust-levels)), and that `geolocation-id-hash` is not attestation of the sensor (V-PEA Examples and Sensor Recipes appendix).
- Replaced the IANA request with no IANA actions; the X.509 extension OID is allocated under a Private Enterprise Number.
- Converted citations so that the reference sections are generated, and listed optional and related documents as informative references.
- Corrected the WIMSE architecture reference to [@I-D.ietf-wimse-arch], and shortened values in the example instance so that all lines fit the 72-character limit.

{numbered="false"}
# Acknowledgments

The authors thank Mark Novak for his review of this document and for the discussions on roots of trust and on the separation of concerns for location claims that shaped this revision.
