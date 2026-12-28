# Endpoint onboarding and DCR change request

**Record status:** Draft — approval not evidenced  
**Requester / implementer:** Grace Ogunniyi  
**Implementation evidence date:** 2026-12-27

- Change / ticket ID: [assigned by owner]
- Environment: shared SOC training lab
- Request: register one Windows endpoint with Azure Arc and associate it with the existing Windows Security Events via AMA DCR.
- Business justification: improve centralized endpoint security monitoring and gain practical SOC implementation experience.
- Scope: one authorized endpoint; preserve existing approved DCR resources and settings.
- Risks: unauthorized access, changes to existing device selection, event overcollection, duplicate ingestion, missing logs, disclosure of shared-lab identifiers.
- Mitigations: least privilege, verified installer, policy-approved script execution, preserve DCR baseline, check collection and destination, validate host logs, sanitize evidence.
- Rollback: under rule-owner authorization, restore approved baseline / remove only the new association; assess agent removal separately.
- Acceptance: Arc Connected, DCR association verified, AMA provisioning successful, endpoint SecurityEvent rows present and sanitized validation evidence retained.

| Review | Reviewer | Decision/date | Evidence or ticket reference |
|---|---|---|---|
| Endpoint / lab-owner authorization | [name or role] | Not evidenced | [reference] |
| IAM / privilege approval | [name or role] | Not evidenced | [reference] |
| Security exception (if required) | [name or role] | Not evidenced | [reference] |
| DCR / change approval | [name or role] | Not evidenced | [reference] |
| Privacy / GRC review (if required) | [name or role] | Not evidenced | [reference] |
| SOC validation / closure | [name or role] | Pending | [reference] |
| Repository publication / evidence release | [name or role] | Not evidenced | [reference] |

This template records requirements; it is not an approved ticket. Since screenshots are from a previous lab session, record the actual authorization timeline honestly. Do not backdate an approval. Use the official system of record for approvals; this repository is only a portfolio copy.
