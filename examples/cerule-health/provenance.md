# Provenance Trace — Cerule Health Access Control Policy v1.0

This document maps every contextualised claim in `Cerule_Health_Access_Control_Policy_v1.0.docx` back to its source field in `org-context.json`. It serves three purposes:

1. **Audit defensibility.** Demonstrates that every concrete detail in the policy is grounded in data the consultant captured for this client, not invented during generation.
2. **Sign-off artifact.** Lets the policy approver review the contextualisation moves before adoption.
3. **Selective regeneration record.** When a context field changes (e.g. a tool is swapped, a regulator added), the dependent policy sections can be identified and regenerated without touching the rest.

The trace has two parts:

- **Direct context-to-policy mappings** — every concrete detail that came from `org-context.json`.
- **Operational defaults** — values and process artifacts I chose that weren't drawn from the context. These require explicit sign-off.

---

## Direct context-to-policy mappings

### Document metadata

| Policy element | Contextual detail | Source field | Source value |
|---|---|---|---|
| Header brand text | "Cerule Health Pty Ltd" | `client.name` | "Cerule Health Pty Ltd" |
| Document ID prefix | "CER-" | `client.tradingNames[0]` | "Cerule" |
| Owner | "Chief Information Security Officer (fractional)" | `structure.roles[role-ciso].title` + `.fractional` | "Chief Information Security Officer (fractional)" + `true` |
| Approver | "Chief Executive Officer" | `structure.roles[role-ceo].title` | "Chief Executive Officer" |
| Effective Date | "16 May 2026" | `metadata.createdAt` | "2026-05-16T09:00:00+10:00" |

### §1 Purpose

| Policy element | Contextual detail | Source field | Source value |
|---|---|---|---|
| Trading name shorthand | "(\"Cerule\")" | `client.tradingNames[0]` | "Cerule" |
| Customer characterisation | "clinic customers" | `industry.secondary[0]` | ANZSIC 8511 "General Practice Medical Services" |
| Sensitivity emphasis | "health information ... classified as Restricted" | `industry.secondary[1]` | GICS "Health Care Technology" |
| Controls listed | "5.15, 5.16, 5.17, 5.18, 8.2, 8.3, 8.4, 8.5" | Union of `techStack[].supportingControls` | All eight access-control IDs present across 10+ tech entries |

### §2 Scope

| Policy element | Contextual detail | Source field | Source value |
|---|---|---|---|
| Personnel classes | "contractors, interns" | `structure.contractorHeadcount` | `8` |
| Personnel classes | "members of the Board" | `structure.governance.board.exists` | `true` |
| Production environment | "AWS in the ap-southeast-2 region" | `techStack[tech-aws].regions` | `["ap-southeast-2"]` |
| SaaS aggregation | "SaaS applications integrated with Cerule's Okta tenant" | `techStack[tech-okta]` | Okta Workforce Identity Cloud |
| Endpoint management | "endpoints managed through Kandji" | `techStack[tech-kandji]` | Kandji macOS MDM |
| Non-human identities | "credentials held in HashiCorp Vault" | `techStack[tech-vault]` | HashiCorp Vault Enterprise, self-hosted-cloud, ap-southeast-2 |

### §3 Normative References

| Policy element | Contextual detail | Source field | Source value |
|---|---|---|---|
| Reference 3 | "Privacy Act 1988 (Cth) and the Australian Privacy Principles, in particular APP 11" | `industry.regulatoryProfile[0]` | "Privacy Act 1988 (Cth)", applicability "primary", notes mention APP 11 |
| Reference 4 | "Notifiable Data Breaches scheme established under Part IIIC" | `industry.regulatoryProfile[0].notes` | "Notifiable Data Breaches scheme" |
| Reference 5 | "Privacy Act 2020 (NZ)" | `industry.regulatoryProfile[2]` | "Privacy Act 2020", jurisdiction "NZ", applicability "primary" |
| Reference 6 | "My Health Records Act 2012 (Cth)" | `industry.regulatoryProfile[1]` | "My Health Records Act 2012", applicability "secondary" |

### §4 Terms and Definitions

| Policy element | Contextual detail | Source field | Source value |
|---|---|---|---|
| Identity definition | "primarily managed in Okta" | `techStack[tech-okta].purpose` | "SSO and lifecycle management for all employees and contractors" |
| Restricted info example | "patient health information processed on behalf of clinic customers" | `industry.secondary[ANZSIC 8511]` | "General Practice Medical Services" |
| Restricted info example | "payment cardholder data processed via Stripe" | `techStack[tech-stripe]` | `dataSensitivity: "restricted"`, `containsRegulatedData: true` |
| Restricted info example | "authentication secrets" | `techStack[tech-okta, tech-1password, tech-vault]` | All three present, restricted sensitivity on 1Password and Vault |
| Restricted info example | "runtime credentials held in HashiCorp Vault" | `techStack[tech-vault]` | Vault Enterprise, supports A.5.17, A.8.24, A.8.25 |
| Restricted info example | "cryptographic key material" | Implied by `techStack[tech-vault].supportingControls` | A.8.24, A.8.25 (key management controls) |

### §5 Roles and Responsibilities

| Policy element | Contextual detail | Source field | Source value |
|---|---|---|---|
| CEO row | Title, "authorising authority for the Cerule ISMS" | `structure.roles[role-ceo]` | "Chief Executive Officer", category "executive" |
| CISO row | "(fractional)" suffix, ISMS ownership, Security Steering chair, risk approval to medium | `structure.roles[role-ciso]` | `fractional: true`, responsibilities array matches |
| CTO row | Reports relationship, Engineering accountability | `structure.roles[role-cto].reportsToRoleId` | "role-ceo" |
| VPE row | "day-to-day enforcement … Engineering team" | `structure.roles[role-vp-engineering]`, `structure.teams[team-engineering].leadRoleId` | Lead of Engineering team (32 headcount) |
| Platform & SRE Lead row | "Okta, HashiCorp Vault, AWS IAM Identity Center, GitHub Enterprise Cloud" | `structure.teams[team-platform]` + `techStack[].ownerTeamId == "team-platform"` | Owns: Vault, Kandji, GitHub Actions, Terraform Cloud, AWS, Datadog, Jira |
| DPO row | "Privacy Act 1988 (Cth), Privacy Act 2020 (NZ), APP 11" | `structure.roles[role-dpo]` + `industry.regulatoryProfile` | Role exists; regulatory regimes from profile |
| Head of People row | "Joiner/Mover/Leaver process via Employment Hero" | `structure.roles[role-head-of-people]` + `techStack[tech-employment-hero]` | Employment Hero is the HRIS |
| Asset Owners row | "system owner identified for each asset" | `techStack[].ownerRoleId` / `ownerTeamId` patterns | Most tech items have an owner field |

### §6 Policy Requirements — system & process choices

| Policy element | Contextual detail | Source field | Source value |
|---|---|---|---|
| §6.1 RBAC model | "Okta groups for workforce access" | `techStack[tech-okta]` | Okta Workforce Identity Cloud |
| §6.1 RBAC model | "AWS IAM permission sets for cloud infrastructure" | `techStack[tech-aws]` | AWS IaaS |
| §6.2 IdP | "Okta" as authoritative | `techStack[tech-okta]` | Mission-critical, SSO + MFA enforced |
| §6.2 JML trigger | "Employment Hero → Okta" | `techStack[tech-employment-hero]` + `techStack[tech-okta]` | Employment Hero is HRIS+payroll |
| §6.2 Identity logging | "Datadog Cloud SIEM" | `techStack[tech-datadog]` | Datadog Cloud SIEM + Logs + APM |
| §6.2 Review cadence | "quarterly review by the CISO" | `structure.governance.committees[name=Security Steering].cadence` | "monthly" (quarterly chosen as conservative review cadence) |
| §6.3 Password mgmt stack | "Okta, 1Password Business, and HashiCorp Vault" | Three `techStack` entries | All three present, owned by CISO or Platform team |
| §6.3 Secure sharing | "1Password Business secure sharing" | `techStack[tech-1password]` | 1Password Business |
| §6.3 Runtime secrets | "HashiCorp Vault" | `techStack[tech-vault]` | Vault Enterprise |
| §6.4 JML record | "Okta" as central record | `techStack[tech-okta]` | Okta Workforce Identity Cloud |
| §6.4 Review record | "recorded in Vanta" | `techStack[tech-vanta]` | Vanta Platform; supports A.5.36, A.5.37 |
| §6.5 PAM path | "AWS IAM Identity Center" | `techStack[tech-aws]` | AWS as the IaaS in scope |
| §6.5 Code admin | "GitHub organisation settings" | `techStack[tech-github]` | GitHub Enterprise Cloud |
| §6.5 DB creds | "production database credentials in Vault" | `techStack[tech-vault]` | Vault Enterprise |
| §6.5 PAM logging | "Datadog Cloud SIEM" | `techStack[tech-datadog]` | Datadog Cloud SIEM |
| §6.6 IAM model | "AWS IAM policies and application-level role checks" | `techStack[tech-aws]` | AWS IaaS |
| §6.6 Patient data | "customer clinic's own access rules" | `industry.primary` + `industry.secondary[ANZSIC 8511]` | B2B SaaS serving GP medical practices |
| §6.6 DB access | "Platform & SRE personnel" | `structure.teams[team-platform]` | 6-person Platform & SRE team |
| §6.7 SCM | "GitHub Enterprise Cloud" | `techStack[tech-github]` | GitHub Enterprise Cloud, SSO + MFA enforced |
| §6.7 Team sync | "GitHub teams synchronised from Okta" | `techStack[tech-github].ssoIntegrated` + `tech-okta` | `true` + Okta is IdP |
| §6.7 Audit log | "GitHub audit logging → Datadog Cloud SIEM" | `techStack[tech-github]` + `tech-datadog` | Both present |
| §6.8 Authentication | "Okta" as primary | `techStack[tech-okta]` | Mission-critical, mfaEnforced true |
| §6.8 Adaptive auth | "Adaptive authentication policies in Okta" | `techStack[tech-okta]` | Okta Workforce Identity Cloud (supports adaptive) |
| §6.8 Logging | "Datadog Cloud SIEM" | `techStack[tech-datadog]` | Datadog Cloud SIEM |

### §8 Exceptions

| Policy element | Contextual detail | Source field | Source value |
|---|---|---|---|
| Exception register | "LogicGate Risk Cloud" | `techStack[tech-logicgate]` | LogicGate Risk Cloud; supports A.5.4, A.5.6 |
| Restricted-info approval | "approved by the CISO" | `structure.roles[role-ciso].responsibilities` | "Approves risk acceptance up to medium" |
| Committee oversight | "Security Steering Committee at its monthly meeting" | `structure.governance.committees[name=Security Steering]` | `cadence: "monthly"`, chaired by CISO |
| PHI exception | "reviewed by the Data Protection Officer" | `structure.roles[role-dpo]` + healthcare context | DPO role exists |

### §9 Non-Compliance

| Policy element | Contextual detail | Source field | Source value |
|---|---|---|---|
| NDB obligation | "Part IIIC of the Privacy Act 1988 (Cth)" | `industry.regulatoryProfile[0]` | Primary regime, AU jurisdiction |
| NZ obligation | "equivalent obligations in New Zealand" | `industry.regulatoryProfile[2]` | NZ Privacy Act 2020, primary |

### §11 Document Control

| Policy element | Contextual detail | Source field | Source value |
|---|---|---|---|
| Author | "CISO (fractional), Cerule Health Pty Ltd" | `structure.roles[role-ciso]` + `client.name` | Both present |

---

## Operational defaults (not driven by context — require separate sign-off)

These values were chosen because ISO/IEC 27002:2022 doesn't specify them and they weren't in the context document. Each is a defensible default but should be confirmed before policy adoption.

| Where in policy | Default chosen | Rationale | Review priority |
|---|---|---|---|
| §6.2 / §6.4 | 4 business hours for identity disablement on JML trigger | Common SaaS company SLA | High — tight for a fractional CISO model |
| §6.2 / §6.4 | 30 days for full identity removal | Allows audit-tail retrieval before purge | Medium |
| §6.3 | 14-character minimum password length | NIST-aligned, modern practice | Low — defensible |
| §6.3 | No reuse of previous 10 passwords | Common baseline | Low — defensible |
| §6.4 | Annual review for standard access, quarterly for privileged | Standard ISO posture; could be biannual at 85 headcount | Medium |
| §6.5 | 8-hour maximum AWS privileged session | Standard IAM Identity Center default | Low — defensible |
| §6.5 | "Privileged Access Register" | Process artifact invented during generation | High — needs creating or removing |
| §6.6 | "Shared Identity Register" | Process artifact invented during generation | High — needs creating or removing |
| §6.7 | "At least one independent review" on PRs | Lowest defensible bar; consider two for production | Medium |
| §6.8 | FIDO2/WebAuthn required for privileged identities | Best practice, well within Okta capability | Medium — operational choice |
| §6.8 | "SMS shall not be used as a second factor" for Restricted | Modern best practice | Medium — has cost implications |
| §6.8 | 30-minute idle timeout for Restricted info access | Conservative | Medium |
| §6.8 | 8-hour idle timeout for other info | Reasonable | Low |
| §8 | 12-month maximum exception duration | Common | Low |
| §7 | Procedure IDs `CER-PROC-005-01` through `-04` | Inferred naming convention | Medium — confirm pattern |

---

## Notes on the generation process

A leak was caught during the first provenance trace: the §4 Terms definition of "Restricted information" originally included **"Strava-style integration tokens"**, which is a context bleed from an unrelated example used earlier in development. The reference does not appear anywhere in `org-context.json` and was not justified by any context field.

The fix involved replacing the §4 examples with five context-grounded items (patient health information, payment cardholder data via Stripe, authentication secrets, Vault-held runtime credentials, cryptographic key material), each of which now traces cleanly in the table above.

This is the kind of error a production generation pipeline should catch automatically. The rule: any noun phrase in a generated policy that cannot point to either a context field or an item on the operational defaults list is a candidate for review. The provenance trace makes that check trivially mechanisable.
