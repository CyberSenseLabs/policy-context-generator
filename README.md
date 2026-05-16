# policy-context-generator

A machine-readable schema for codifying organisational context, designed to feed contextualised ISO/IEC 27001:2022 ISMS policy generation.

## Why this exists

Off-the-shelf GRC platforms (Vanta, Drata, Hyperproof, AuditBoard) collect evidence well but treat policy as generic templates with the organisation name swapped in. ISMS consultants produce tailored policies, but the work doesn't scale across clients.

The bridge is a **structured representation of an organisation's context** — its identity, structure, regulatory profile, and technology stack — that downstream tooling can consume to generate policies tailored to that specific organisation. This repo holds the schema for that context object and a worked example showing what a contextualised policy actually looks like, alongside the provenance trace that makes the generation auditable.

The schema is framed around **ISO/IEC 27001:2022 Clause 4 (Context of the Organization)**, which is the standard's own recognition that context must be determined before controls are selected.

## What's here

```
.
├── schema/
│   └── org-context-schema.json     # Authoritative JSON Schema (Draft 2020-12)
├── examples/
│   └── cerule-health/              # Fictional AU healthcare SaaS, ~85 staff
│       ├── README.md
│       ├── org-context.json        # Populated context document
│       ├── Cerule_Health_Access_Control_Policy_v1.0.docx
│       └── provenance.md           # Context → policy verification trace
├── LICENSE
└── README.md
```

## The schema in brief

- **Top-level sections**: `organisation`, `industry`, `structure`, `techStack`, plus metadata.
- **Organisation**: archetype (34 enum values, e.g. `saas-b2b`, `healthcare-provider`, `managed-security-service-provider`), size, legal form, ownership, geography, registration IDs.
- **Industry**: primary + secondary classifications using external schemes (ANZSIC-2006, NAICS-2022, GICS, ISIC Rev. 4), plus regulatory profile with applicability rating.
- **Structure**: teams (25 function categories), roles (20 category enum, plus `fractional` flag for the common SMB pattern), governance (board + committees with cadence).
- **Tech stack**: flat array of deployed technologies, each carrying a `category` from a **71-item functional enum** (IAM, PAM, MFA, secrets management, EDR, MDM, DLP, KMS, CSPM, SIEM, SOAR, GRC, risk register, and so on). Each item can declare which ISO 27001:2022 Annex A controls it supports.

JSON Schema validation reference:

```bash
pip install jsonschema
python3 -c "
import json
from jsonschema import validate, Draft202012Validator
schema = json.load(open('schema/org-context-schema.json'))
example = json.load(open('examples/cerule-health/org-context.json'))
Draft202012Validator.check_schema(schema)
validate(instance=example, schema=schema)
print('OK')
"
```

## Worked example: Cerule Health

`examples/cerule-health/` is a complete demonstration. It contains:

- A populated context document describing a fictional AU-based B2B SaaS serving GP medical practices, with 85 staff, AWS in `ap-southeast-2`, Okta + Vault + GitHub + Datadog as the security stack, a fractional CISO, and a regulatory profile covering Privacy Act 1988 (Cth), the NDB scheme, and the NZ Privacy Act 2020.
- An **Access Control Policy** generated for that organisation, covering ISO/IEC 27001:2022 Clause 8.1 and ISO/IEC 27002:2022 controls 5.15, 5.16, 5.17, 5.18, 8.2, 8.3, 8.4, and 8.5. The policy names specific systems, references actual data sensitivity classes, and reflects the org's regulatory exposure rather than generic boilerplate.
- A **provenance table** (`provenance.md`) mapping every contextualised claim in the policy back to its source field in the context document. This is the audit-grade record that makes contextualised generation defensible: every concrete detail in the policy traces to data in the context object, and operational defaults that weren't context-driven are listed separately for explicit sign-off.

## Design decisions worth noting

- **No OSCAL dependency.** OSCAL was considered as an extension target; the verdict was that it is FedRAMP-derived and adds complexity without serving the ISO 27001 SMB consulting use case. The schema stands alone. Optional OSCAL interop can be added later without breaking changes.
- **Controlled vocabularies wherever downstream logic depends on values.** Organisation type, size, legal form, role category, team function, tech stack category — all enums. Pattern-matching at generation time, no fuzzy logic.
- **Flat tech stack, not nested by category.** Grouping happens at query time. Means "find every tool that supports A.8.16" is a filter, not a tree walk.
- **External industry schemes with explicit declaration.** No invented industry codes. `industry.primary.scheme` is one of `ANZSIC-2006`, `NAICS-2022`, `GICS`, `ISIC-Rev4`, or `custom`.
- **Annex A control references on tech items.** `techStack[].supportingControls` ties inventory directly to ISO 27001:2022 Annex A — feeds control-context mappings without separate lookup tables.

## Status

Schema v1.0.0. Validates as JSON Schema Draft 2020-12. Single worked example. Repo is in active development.

## License

MIT — see `LICENSE`.
