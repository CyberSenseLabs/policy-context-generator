# Cerule Health — Worked Example

A complete demonstration of the organisational context schema in use for a fictional organisation.

## The organisation

**Cerule Health Pty Ltd** is a fictional Australian B2B SaaS serving general practice medical clinics. Used as a stand-in for the kind of mid-sized regulated SaaS company that an ISMS consultant might engage with.

| Attribute | Value |
|---|---|
| Type | B2B SaaS |
| Headcount | 85 (8 contractors) |
| Headquarters | Sydney, NSW |
| Operating | AU, NZ |
| Legal form | Proprietary limited |
| Ownership | VC-backed |
| ISMS owner | Fractional CISO |
| Approving authority | CEO |
| Primary regulator profile | Privacy Act 1988 (Cth) + NDB scheme |
| Secondary regulator profile | NZ Privacy Act 2020 |
| Monitoring | HIPAA (no US customers yet) |

## Files

| File | Contents |
|---|---|
| `org-context.json` | Populated context document validating against `../../schema/org-context-schema.json`. 26 tech stack entries, 10 teams, 8 roles, full governance and regulatory profile. |
| `Cerule_Health_Access_Control_Policy_v1.0.docx` | Generated Access Control Policy. Covers ISO/IEC 27001:2022 Clause 8.1 and ISO/IEC 27002:2022 controls 5.15, 5.16, 5.17, 5.18, 8.2, 8.3, 8.4, 8.5. ~30,000 characters, 57 traceable "shall" requirements. |
| `provenance.md` | Verification table mapping every contextualised claim in the policy to its source field in `org-context.json`, plus a separate table of operational defaults requiring explicit sign-off. |

## The contextualisation demonstrated

A generic template would say *"users shall use multi-factor authentication"*. The Cerule policy says, in concrete terms:

- **AWS IAM Identity Center** is the privileged-access path with just-in-time elevation capped at 8 hours
- **GitHub Enterprise Cloud** branch protection on `main` is mandatory with PR review
- **HashiCorp Vault** holds runtime secrets, not env files in source control
- **JML triggers** flow from Employment Hero to Okta within 4 business hours
- **Patient health information** enforces customer-clinic access rules at the application layer with full-fidelity database access logging
- **FIDO2/WebAuthn** is required for all privileged identities and any standing access to Restricted information

None of those concrete details exist without the context object.

## Why the provenance table matters

The provenance table is the audit-grade record that makes contextualised generation defensible. It documents:

1. **Direct mappings**: every concrete detail in the policy traces to a specific field in the context document.
2. **Operational defaults**: every number, threshold, or process artifact that wasn't drawn from context is listed separately, with reasoning, for explicit sign-off.

This is also a build-time check. Any text in the output that can't point to either a context field or an operational default is a candidate for review — the kind of check that catches context bleed from one client into another's policy.
