# Evidence Integrity for Municipal Infrastructure Decisions

A fail-closed change and attestation workflow for a municipal data-centre assessment cockpit

Alexanja Senke · Interlink Bridge · 4 December 2026 · v0.1 · Non-peer-reviewed

Report DOI: [10.5281/zenodo.24826401](https://doi.org/10.5281/zenodo.24826401) (reserved at preparation; resolves upon publication).

## 1 | Purpose and scope

Municipalities evaluating data-centre projects face questions that extend beyond the initial permit: water and electricity demand, heat recovery, ownership changes, liability and eventual decommissioning. The Interlink Bridge project “Bevor das Rechenzentrum kommt – 100 Fragen zur kommunalen Entscheidungssicherheit” proposes a handbook and offline assessment cockpit to structure the evidence behind decisions.

The underlying research candidate contains 100 questions in ten topic areas, including 42 critical criteria. Its intended logic is fail-closed: unresolved critical evidence cannot be compensated by positive answers elsewhere. The cockpit records references and review information, not a binding approval. A HOLD state does not suspend statutory deadlines.

This note describes an experimental change-control and evidence-attestation workflow. It is not a public release of the complete handbook or cockpit, a legal opinion, a conformity assessment or an externally certified municipal product. It is a non-peer-reviewed technical research note.

### Research question

Can a controlled change to a municipal assessment document be linked to a complete, independently verifiable evidence inventory and an external time assertion, while preserving the previous version and the human decision boundary?

### German summary

Das Handbuch klärt auf. Das Cockpit dokumentiert den Nachweisstand. Die Kommune entscheidet. An einer synthetischen Änderung zur Rückbausicherheit wurde eine Nachweiskette mit Änderungsprüfung, SHA-256-Inventur, digitaler Signatur und externem RFC-3161-Laborzeitstempel erprobt. Die fachliche, rechtliche und produktive Freigabe bleibt ausdrücklich offen.

## 2 | Architecture and invariants

A transaction begins with a known baseline, a proposed change and an impact classification. The candidate is rebuilt separately. Its document, application and evidence inventory are checked against the declared change. Earlier files and receipts are retained; a new result must not silently inherit the review state of its predecessor.

| Layer | Required outcome |
| --- | --- |
| Change impact | Explicit changed field; affected outputs identified |
| Controlled rebuild | Baseline preserved; candidate separately derived |
| Manifest closure | Exact file inventory; byte sizes and SHA-256 |
| Attestation | Detached CMS; ECDSA P-384 / SHA-384 |
| Independent verification | Signature, expected certificate, file inventory and hashes |
| External time | RFC 3161 response bound to CMS signature value |
| Decision boundary | Separate evidence, trust and human release decisions |

### Cryptographic binding

For an evidence set E, the manifest M lists each relative path, byte count and SHA-256 digest. The detached CMS signature is computed over the exact bytes of M, not a reserialized JSON representation. A verifier must reject changed bytes, missing or additional files, and an unexpected signing certificate.

For the timestamp request, the message imprint is SHA-256 of the signature value within CMS SignerInfo. The RFC 3161 response is retained separately; the original CMS bytes are not rewritten. Verification checks the imprint, request nonce, response signature and the selected TSA trust material. This is a separate-token design, not a claim of a fully profiled CAdES or qualified-signature implementation.

## 3 | Experimental observations

The following results are reported by the project operator in Windows execution transcripts and associated project receipts. They describe the tested research candidate, not the new public demonstrator. The private final binary archive has not been supplied for independent re-verification of all original results.

| Experiment | Reported result |
| --- | --- |
| Windows cockpit acceptance | 11/11 human-observed checks (G04 R2 receipt) |
| Controlled F087 change | 145 PDF pages; two changed physical pages (22, 111); 143 pixel-identical; 436 links unchanged |
| Transaction attestation 012 | 54 evidence files; original 49-file transaction preserved |
| Negative controls | Changed bytes, missing/extra file, modified manifest and certificate mismatch rejected |
| Persisted verification 013 | 54 evidence files reverified |
| RFC 3161 lab 019 | Granted; imprint, nonce and TSA signature verified |
| Closure 020 | 81 ZIP member hashes verified; source unchanged |

### External timestamp observation

FreeTSA returned a timestamp dated 4 December 2026, 10:22:27 UTC. The project transcript reports successful offline verification at the token generation time using pinned provider certificates. TSA revocation was not checked. The signing certificate remained a local self-signed test identity.

The observed time is an assertion by the selected laboratory TSA, bound to the verified signature value. It is not a finding of factual correctness, legal authority, qualified electronic timestamp status or independently established signer identity.

## 4 | Transfer, limitations and availability

The research workflow separates evidence integrity from the decision to accept evidence. In a real municipal process, the responsible authority must evaluate provenance, applicability, completeness, conflicts, legal deadlines and the substance of the evidence. A valid digital signature does not establish any of these by itself.

### Remaining gates

External signer identity and authority; certificate and TSA revocation evidence; a suitable institutional trust policy; independent domain and rights review; a version-specific production acceptance decision. A qualified eIDAS timestamp is not demonstrated. Production admission remains HOLD.

### Public research demonstrator

The accompanying index.html is a new, standalone, simplified teaching example using two fictional questions about decommissioning and operator change. It has no network calls, real municipal data, persistence or cryptographic signing. Its interactive evidence gate illustrates a decision boundary only; it is not the validated RC4 cockpit. The private original source, raw evidence, certificates and archive are intentionally excluded.

### Reproducibility and availability

The note and illustrative demonstration are offered for public research discussion. The full experimental archive remains private. Reported outcomes are therefore not a public independently reproducible end-to-end certification. Reviewers are invited to challenge the evidence requirements, governance separation and deployment assumptions.

### References

[1] C. Adams et al., Internet X.509 Public Key Infrastructure Time-Stamp Protocol (TSP), RFC 3161 (2001), Appendix A. https://www.rfc-editor.org/rfc/rfc3161.html

[2] R. Housley, Cryptographic Message Syntax (CMS), RFC 5652 (2009). https://www.rfc-editor.org/info/rfc5652/

[3] Project records: G04 R2 acceptance receipt (1 Dec 2026 UTC); RC4 transaction and trust laboratory execution reports (2–4 Dec 2026). Private project material; reported results only.

Author: Alexanja Senke · Interlink Bridge. Version 0.1 · 4 December 2026. Documentation: CC BY-SA 4.0, to the extent rights are held. Demonstrator code: EUPL-1.2.
