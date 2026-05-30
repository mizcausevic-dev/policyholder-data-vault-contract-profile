# Changelog

## [0.1] — 2026-05-29

### Added

- Initial profile (`profile.json`).
- 15-category insurance-data taxonomy (ACORD-family + external consumer data + media + protected-class-data).
- 7-doctrine consent_basis taxonomy.
- 9 protection-level definitions including the insurance-specific `tokenized-and-not-as-model-input-by-default` for protected-class data.
- Retention-envelope required fields aligned to GLBA + state DOI 7-year floor + right-to-be-forgotten pathways.
- 5 vendor-due-diligence required artifacts.
- Audit-stream emission conventions.
- Canonical example: Coastguard Decision Card for VendorI ClaimsTriage v3.x — closes the InsurTech 6-pack reference loop (audit stream + bias lab + incident card all reference this Decision Card via shared identifiers).

### Not yet

- Reinsurer-specific overlay (reinsurance has different data-residency expectations).
- Commercial-lines-specific data categories (worker's comp PHI, D&O proprietary data).
- Specialty-lines-specific categories (marine cargo manifests, aviation passenger lists).
