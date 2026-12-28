# Governance and approval matrix

Approval roles are proposed and must be confirmed against the lab or organization's policy. The author is the implementer/portfolio owner, not automatically the approver. All actual approval references are unprovided.

| Checkpoint | Primary approver (proposed) | Evidence / requirement | Example NIST SP 800-53 Rev. 5 design reference | Current evidence |
|---|---|---|---|---|
| Device admission | Device owner + lab/cloud owner | Consent, inventory, supported OS, authorized scope | CM-8, CM-7 | Approval not evidenced |
| Privileged onboarding | IAM / access owner | Scoped Azure role, local admin authorization, expiry and access review | AC-2, AC-6 | Approval not evidenced |
| Script execution exception (if needed) | Security / policy owner | Approved script source, exception reference, scope, expiry | CM-5, CM-6 | MSI validation observed; exception approval not evidenced |
| DCR change | Change owner + SOC rule owner | Baseline and impact review, event selection, target association, change record | CM-3, CM-4 | Endpoint selected; final save/approval not evidenced |
| Telemetry handling | Privacy / GRC / data owner as required | Event classification, destination, retention and access scope | AU-2, AU-9, AU-11 | Review not evidenced |
| Monitoring readiness | SOC operations / service owner | Agent provisioning, DCR association, host-level ingestion and follow-up | AU-6, AU-12, CA-7 | Arc connected; host-level ingestion pending |
| Closure / publication | Change owner and lab data owner | Results, sign-off, approved sanitized evidence | CM-3, AU-9 | Publication approval not evidenced |

These are illustrative mappings only; compliance conclusions require the applicable requirements, control ownership and operating evidence. Never mark an approval as obtained without an actual record.

Reference: https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
