# Azure Arc & Microsoft Sentinel: Secure Hybrid Endpoint Onboarding

**Grace Ogunniyi** | [Cloudadapt](https://github.com/Cloudadapt)  
**Professional learning portfolio:** Identity & Access Management (IAM) · Cloud Security · GRC  
**Lab date:** December 27, 2026

## 1. Project overview

As an IAM student with a background in IT audit and cybersecurity, I completed a hands-on hybrid endpoint onboarding exercise within a shared SOC training environment. I registered a Windows endpoint with Azure Arc and configured the resource selection for centralized Windows Security Event monitoring in Microsoft Sentinel.

This project documents the technical implementation from installation through monitoring configuration and explains the identity, authorization, change control and security monitoring requirements that govern the process. It is a practical learning project designed to demonstrate how IAM supports secure cloud operations, rather than a production deployment or compliance certification.

**Business use case:** Organizations need visibility into machines hosted outside Azure. Registering approved endpoints, managing access to cloud resources, and collecting selected authentication and security events helps security operations teams identify unauthorized activity while supporting auditability and governance.

### Project objectives

- Register an authorized non-Azure Windows endpoint with Azure Arc.
- Understand local administrator privileges, Microsoft Entra authentication, Azure RBAC and machine identity.
- Configure centralized security event collection with Azure Monitor Agent (AMA) and a Data Collection Rule (DCR).
- Understand how Microsoft Sentinel supports investigations of identity-related security events.
- Establish evidence and approval requirements for a controlled implementation.

## 2. Solution architecture

![Hybrid endpoint architecture: Azure Arc, Entra ID, Azure Monitor Agent, DCR, Log Analytics and Microsoft Sentinel](architecture/architecture.png)

*Logical target architecture. Blue arrows represent the intended security-event data flow; dashed arrows indicate management, policy and authorization relationships. All tenant-specific identifiers have been omitted.*

### Architecture components

| Component | Purpose |
|---|---|
| Windows endpoint | Generates authentication, account management and other configured security events. |
| Azure Connected Machine agent | Registers the endpoint with Azure Arc and enables management of the cloud resource. |
| Microsoft Entra ID and Azure RBAC | Authenticate the operator and authorize actions within the assigned resource scope. |
| Azure Arc machine identity | Represents the onboarded machine through a system-assigned managed identity; separate from the human operator. |
| Azure Monitor Agent (AMA) | Collects configured telemetry from the monitored endpoint; separate from the Connected Machine agent. |
| Data Collection Rule (DCR) | Defines the approved collection scope, selected event types and destination for associated resources. |
| Log Analytics Workspace | Receives and stores Windows Security events in the SecurityEvent table when configured through the Sentinel connector. |
| Microsoft Sentinel | Uses the workspace's data for SIEM analytics, hunting and incident investigation. |

**Key design principle:** Azure Arc provides the management and registration layer. The Azure Monitor Agent, configured by the DCR, sends security data to the workspace; Azure Arc itself is not the data pipeline.

## 3. Lab environment and tools

| Configuration | Lab setup |
|---|---|
| Endpoint | Windows 11 Pro, training device (hostname redacted) |
| Azure region | Central US |
| Subscription/resource group | Designated shared SOC lab (identifiers redacted) |
| Onboarding mode | Manual, portal-generated PowerShell script |
| Data connector | Windows Security Events via AMA |
| Collection rule | Existing shared-lab Windows Security DCR |
| Toolset | Microsoft Azure Portal, PowerShell, Entra ID/RBAC concepts, Azure Monitor, Log Analytics, Sentinel and KQL |

**Prerequisites:** Authorized endpoint and tenant access, a supported OS, local administrator privileges for installation, approved network connectivity and assigned Azure permissions. For production use, confirm Microsoft's support guidance: Windows 10/11 client systems are supported by Azure Arc-enabled servers only in server-like operating conditions; do not assume ordinary intermittently connected desktops are suitable.

## 4. Implementation walkthrough

### Step 1 — Establish authorization and privileged access

Before introducing a machine to a shared cloud environment, identify the owner, verify the intended scope and determine the access required.

| Access type | Purpose | Approval/oversight |
|---|---|---|
| Local administrator | Install the Connected Machine agent on the target endpoint | Device owner / endpoint administrator |
| Scoped Azure RBAC | Register the target machine in the designated resource group | IAM / cloud resource owner |
| DCR and monitoring permissions | Associate the endpoint with approved telemetry collection | SOC rule owner / change authority |
| Log Analytics / Sentinel access | View security events and investigate monitoring results | SOC / data owner |

The Azure Connected Machine Onboarding role is designed for registration; selecting a resource group in the portal may also require Reader access. DCR modifications need separate appropriate permissions. Use named identities, MFA when required, and time-bound access or PIM where available. Do not share administrator credentials or request unnecessary tenant-wide administrative rights.

**Governance checkpoint:** Obtain required approvals through the authorized system of record. If a security policy exception is necessary, document its purpose, scope, duration and owner before proceeding.

### Step 2 — Generate the Azure Arc onboarding script

1. Sign in to the [Microsoft Azure Portal](https://portal.azure.com).
2. Search for **Azure Arc** and navigate to **Infrastructure → Machines**.
3. Select **Onboard/Create → Onboard existing machines**.
4. Select the approved Azure subscription and resource group.
5. Choose the authorized Azure region. For my lab endpoint, this was **Central US**.
6. Select **Windows** as the operating system. Retain approved connectivity settings and opt out of automatic SQL Server onboarding if it is outside the intended scope.
7. Select the manual **Download and run script** option, review the configuration and download the generated PowerShell script directly from the Azure portal.
8. Transfer it only to the machine authorized for onboarding. Original tenant-specific scripts are not published in this portfolio.

**Why this matters:** The script ties the endpoint to a defined Azure resource scope; choosing the wrong tenant, subscription or resource group can result in unauthorized enrollment or inappropriate resource visibility.

### Step 3 — Install the Azure Connected Machine agent

On the Windows device:

1. Open Windows PowerShell using **Run as administrator**.
2. Navigate to the directory containing the downloaded script.

```powershell
Set-Location "$env:USERPROFILE\Downloads"
Get-Location
Get-ChildItem -Filter *.ps1
```

3. Review the downloaded script and confirm it came from the approved Azure environment. Run it using the actual downloaded filename; this example assumes OnboardingScript.ps1.

```powershell
.\OnboardingScript.ps1
```

4. If execution is blocked, first inspect the policy:

```powershell
Get-ExecutionPolicy -List
```

Do not bypass an organizational policy or ignore unverified-download warnings. If a lab security owner explicitly permits it, a reviewed trusted script can be unblocked and a session-scoped RemoteSigned policy used:

```powershell
# Only when authorized by the applicable security policy:
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
Unblock-File -Path .\OnboardingScript.ps1
.\OnboardingScript.ps1
```

5. Complete the browser sign-in prompted by the onboarding workflow using an authorized Azure identity. Return to PowerShell and allow installation and registration to finish.

The installation output from my lab shows the agent package signature and certificate chain checks succeeded, the agent installed successfully, and the machine connected to Azure.

![Evidence 01: signature validation, agent installation and connected machine result](evidence/01-agent-installation.png)

*Figure 1 — PowerShell onboarding output. Resource URLs and unique identifiers have been excluded.*

**IAM checkpoint:** Local administrator authorization permits agent installation; Azure authentication and RBAC authorize registration. These are distinct permission boundaries. The managed machine identity used after registration is also distinct from the human operator.

### Step 4 — Verify machine identity and Azure Arc registration

To match the local endpoint against the registered cloud resource, run:

```powershell
hostname
azcmagent show
```

Use the hostname to locate the corresponding machine in **Azure Arc → Machines → Refresh**. Confirm the machine status, OS, resource scope and region. The azcmagent show command is an additional verification command readers can use; the captured evidence demonstrates the hostname command and portal status.

![Evidence 04: hostname verification command](evidence/04-hostname-verification.png)

*Figure 2 — Local hostname command; identifying output redacted.*

![Evidence 02: Arc Connected status and Windows 11 Pro](evidence/02-arc-connected.png)

*Figure 3 — Endpoint displayed as Connected in Azure Arc.*

![Evidence 03: target endpoint in Arc inventory](evidence/03-arc-inventory.png)

*Figure 4 — Azure Arc inventory excerpt; only the relevant resource is shown.*

At this stage, the machine is registered and manageable via Azure Arc. Security log collection is a separate configuration, requiring the AMA and a DCR association.

### Step 5 — Locate the Microsoft Sentinel data connector

1. In the Azure portal lab, open **Microsoft Sentinel** and select the approved workspace.
2. Navigate to **Configuration → Data connectors**.
3. Search for **Windows Security Events via AMA**.
4. Select the connector and choose **Open connector page**.
5. If unavailable, check the Content Hub for the Windows Security Events solution and confirm the required permissions. In the Microsoft Defender portal, the corresponding path is **Microsoft Sentinel → Configuration → Data connectors**; the lab screenshots use the Azure portal.

![Evidence 05: Windows Security Events via AMA connector](evidence/05-sentinel-connector.png)

*Figure 5 — The Windows Security Events via AMA connector is available and connected at workspace level.*

**Technical distinction:** The workspace's connector status and aggregate events do not establish that an individual newly registered endpoint is sending events. Validate the target separately.

### Step 6 — Configure the Data Collection Rule (DCR)

A DCR specifies the data source, collection/filter settings, resource associations and destination. In this lab, an existing rule was used rather than creating another rule.

1. On the Windows Security Events via AMA connector page, locate the approved Windows Security DCR under **Configuration**.
2. Select the edit/pencil icon to open the rule.
3. Review the Basic tab, including the subscription and resource group.

![Evidence 06: DCR being edited](evidence/06-dcr-edit.png)

*Figure 6 — Existing Data Collection Rule opened; environment identifiers redacted.*

4. Select **Next: Resources**, expand the intended subscription and resource group, and locate the Arc-enabled endpoint.
5. Select the target device while preserving all already-approved resource associations. This wizard can replace the previous selection; unintentionally deselecting machines can interrupt their monitoring.

![Evidence 07: Central US endpoint selected](evidence/07-dcr-resource-selection.png)

*Figure 7 — Target endpoint selected as a resource in the rule's configuration.*

6. Continue to **Collect**, reviewing the approved event set (All, Common, Minimal, or a suitable custom filter) and confirming the intended workspace.
7. After change authorization, select **Review + create** and submit the configuration. Check the resulting deployment and rule association, then verify that the Windows AMA extension provisions successfully.

**Change management checkpoint:** Review impact on existing devices, event selection, retention, destination, access scope and duplicate collection. Document the approved baseline and change reference. The captured lab evidence demonstrates the endpoint selection stage; the final save and agent checks below are the completion criteria for the procedure.

### Step 7 — Verify telemetry and investigate identity-related events

After applying the DCR, verify the Azure Monitor Agent extension and the association for the specific endpoint. In Azure Arc, open the target machine's extensions and confirm successful provisioning of AzureMonitorWindowsAgent. Verify the DCR's resource association in Azure Monitor.

Open **Logs** in the approved Sentinel/Log Analytics workspace. Run the following queries individually, substituting the real hostname privately for LAB-ENDPOINT.

**Query A — Confirm agent heartbeat within the chosen workspace**

```kusto
Heartbeat
| where TimeGenerated > ago(24h)
| where tostring(split(Computer, ".")[0]) =~ "LAB-ENDPOINT"
| summarize LastHeartbeat=max(TimeGenerated) by Computer
```

**Query B — Confirm endpoint-specific SecurityEvent ingestion**

```kusto
SecurityEvent
| where TimeGenerated > ago(24h)
| where tostring(split(Computer, ".")[0]) =~ "LAB-ENDPOINT"
| summarize EventCount=count(), LastEvent=max(TimeGenerated) by Computer
```

**Query C — Investigate successful and failed authentication**

```kusto
SecurityEvent
| where TimeGenerated > ago(24h)
| where tostring(split(Computer, ".")[0]) =~ "LAB-ENDPOINT"
| where EventID in (4624, 4625)
| summarize EventCount=count() by Computer, EventID
```

**Query D — Review identity and privileged access events**

```kusto
SecurityEvent
| where TimeGenerated > ago(24h)
| where tostring(split(Computer, ".")[0]) =~ "LAB-ENDPOINT"
| where EventID in (4672, 4720, 4726, 4740)
| project TimeGenerated, Computer, EventID, Activity
| order by TimeGenerated desc
```

The expected outcome is recent endpoint-specific heartbeat and security-event records. A heartbeat alone is not proof of security-event ingestion. These queries are supplied as a validation and investigation guide; no host-specific execution output is claimed.

| Event ID | IAM/SOC relevance |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4672 | Special privileges assigned to a new logon |
| 4720 | User account creation |
| 4726 | User account deletion |
| 4740 | User account lockout |

Event generation depends on the Windows audit policy, actual activity and selected DCR event set. Events are investigative signals, not automatically evidence of malicious activity.

## 5. IAM, risk and compliance considerations

| Security risk | Control or required review | Proposed control owner | NIST SP 800-53 Rev. 5 reference |
|---|---|---|---|
| Unauthorized asset registration | Approved inventory and device-owner authorization | Cloud / asset owner | CM-8 |
| Excessive administrator privileges | Scoped RBAC, least privilege and time-bound access | IAM | AC-2, AC-6 |
| Untrusted script or unauthorized exception | Verify installer and approve policy exceptions | Security / policy owner | CM-5, CM-6 |
| Disruption of shared monitoring | Baseline review and authorized DCR change | Change authority / SOC | CM-3, CM-4 |
| Excessive or confidential telemetry collection | Approved event scope, protected logs, retention review | Privacy / GRC / data owner | AU-2, AU-9, AU-11 |
| Missing monitoring coverage | Agent health, association and host-level event verification | SOC / service owner | AU-12, CA-7 |

These control references are illustrative design mappings, not a certification or an assertion of formal approval. Actual approval responsibilities, workflow and applicable regulation depend on the organization's policies. Reviewers should record decisions in the authorized change/approval system.

### Evidence and confidentiality

All screenshots are cropped and redacted excerpts of genuine lab captures. The architecture omits tenant names and resource identifiers. The portfolio excludes credentials, full resource IDs, other participants' device details, raw logs and original tenant-specific onboarding scripts. Before public release, obtain the lab/data owner's permission and apply any applicable information-handling and privacy requirements. Redaction by itself does not establish legal or regulatory compliance.

## 6. Troubleshooting and operational lessons

| Issue | Investigation |
|---|---|
| Installation script blocked | Verify source, inspect execution policy and consult the authorized security owner. |
| Authentication rejected | Confirm tenant, resource scope, RBAC and required MFA. |
| Machine not listed or disconnected | Confirm hostname, azcmagent status and required network endpoints. |
| AMA not provisioned | Inspect the extension deployment and required permissions. |
| No target events in Sentinel | Confirm DCR association, agent heartbeat, event collection policy, destination, time range and actual event generation. |
| Unexpected duplicate logs or missing devices | Review overlapping DCRs and preserve the authorized resource baseline; coordinate any rollback with the rule owner. |

## 7. Project outcomes and professional relevance

The evidence demonstrates hands-on agent deployment, Azure Arc registration and identity verification, navigation of the Sentinel data connector, and resource selection within the existing DCR. I also documented a repeatable post-deployment validation procedure and the governance checkpoints required for a controlled change.

The exercise connects my IAM learning with enterprise security operations: understanding human and workload identities, applying scoped permissions, recognizing authorization boundaries, collecting authentication telemetry and retaining reliable evidence for audit and control review.

**Core competencies developed:** Microsoft Entra ID and Azure RBAC concepts · Azure Arc · Microsoft Sentinel · PowerShell · Azure Monitor · KQL · SIEM · Identity governance · Least privilege · Security monitoring · Change management · IT audit and control validation

## 8. References and supporting material

- [Azure Arc onboarding quickstart](https://learn.microsoft.com/en-us/azure/azure-arc/servers/quick-enable-hybrid-vm)
- [Azure Arc prerequisites and Windows client guidance](https://learn.microsoft.com/en-us/azure/azure-arc/servers/prerequisites)
- [Azure Arc identity and authorization](https://learn.microsoft.com/en-us/azure/azure-arc/servers/security-identity-authorization)
- [Microsoft Sentinel Windows agent-based connectors](https://learn.microsoft.com/en-us/azure/sentinel/connect-services-windows-based)
- [Azure Monitor Agent installation and validation](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-install)
- [Windows event collection with Azure Monitor Agent](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/data-collection-windows-events)
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)

**Supporting files:** [Implementation runbook](docs/implementation.md) · [Approval matrix](docs/grc-approval-matrix.md) · [Change approval template](docs/change-approval.md) · [KQL validation queries](queries/security-event-validation.kql)

---

**Grace Ogunniyi** | [Cloudadapt](https://github.com/Cloudadapt)  
Identity & Access Management | Cloud Security | IT Audit & GRC
