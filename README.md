# diwai
The SecureMac Project Repository: Do It With AI

Public, redacted documentation for the **[DOMAIN.ORG] SecureMac Reference System #2**: a small-business NIST SP 800-171 reference system built on a Mac mini (host, firewall, local AI) and a Rocky Linux FIPS virtual server, documented as it is built. Identifiers (owner, organization, domain, IP addresses, ISP, contact details, serial numbers) are replaced with placeholders. The authoritative, unredacted copies are held in the system's access-controlled store.

## What is here

| Folder | Contents |
|:---|:---|
| `CyberSecurity/SSP/` | System Security Plan (current version only) |
| `CyberSecurity/POAM/` | Plan of Action and Milestones (current version only) |
| `CyberSecurity/Software_Inventory/` | Software Bill of Materials (current version only) |
| `CyberSecurity/Change_Records/` | Change records for the local-AI tooling (October 2026) |
| `CyberSecurity/Testing/` | Test results for that tooling |
| `CyberSecurity/Evidence/`, `CyberSecurity/Assessment_Records/` | Redacted example evidence notes and the August 2026 sweep session record |
| `CyberSecurity/Admin_Portal/` | The administrator's portal: overview, and the design of the Control-Health Alerts page (November 2026) |
| `CyberSecurity/Design_Notes/` | Design notes for work in progress, such as diagnosis and repair of failing checks with a local AI (tiers of commands, approvals; see also the Automated_Compliance repository) |
| `Policies/`, `Procedures/` | The system's policies and procedures |
| `Training/`, `Assessments/` | Training material and earlier assessments |

## Status (2026-12-13)

- **System Security Plan** v2.18 (amendment 93), **POA&M** v1.32 (amendment 20), **SBOM** v3.18.
- **NIST SP 800-171 Rev 2 self-assessment:** 105 of 110 requirements met; weighted SPRS score 101 of 110.
- **Local AI, fully offline-capable:**
  - LM Studio is the single model server;
  - an offline, read-only document library for the AI;
  - Aider (coding assistant) runs on a leash;
  - a **repair library** in which a fix runs only if the ISSO approved its exact code with a hardware key (YubiKey, PIN + touch), shows the planned change, needs a typed yes, keeps a backup and can be undone.
- See `CyberSecurity/Testing/AI_Tooling_Test_Results_2026-10.md` for the evidence.
