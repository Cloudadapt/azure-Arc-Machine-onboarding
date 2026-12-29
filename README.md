# Azure Arc to Microsoft Sentinel | Windows Endpoint Onboarding and Security Event Validation

**Grace Ogunniyi** | Hands-on SOC / IAM / Cloud Security learning portfolio  
**Lab:** December 27–28, 2026 | **Environment:** Authorized shared SOC training lab  
**Status:** ✅ Azure Arc connected · ✅ Sentinel connector connected · ✅ Endpoint-specific KQL events verified · ⏳ Analytics-rule alert not yet validated

> **Scope and integrity:** This is a supervised learning lab, not a production deployment. Screenshots document observed results; approval matrices and governance notes are illustrative unless supported by actual approvals. Do not publish tenant IDs, credentials, other students' devices, or unredacted logs without permission.

## 1. Executive summary

**Business problem.** A SOC needs visibility into Windows endpoints that are not native Azure virtual machines. An endpoint must first be registered and authorized, then configured to send selected security telemetry to a central workspace, where analysts can verify and investigate events.

**What I did.** I onboarded a Windows 11 Pro machine named `GRACE` to Azure Arc with a portal-generated PowerShell script, verified its local hostname and Azure Arc `Connected` status, used an existing shared-lab Data Collection Rule (DCR) in the Windows Security Events via AMA workflow, and queried the `SecurityEvent` table in Microsoft Defender Advanced Hunting with the Microsoft Sentinel workspace `law-hls-soc` selected. My screenshot shows **7,302 matching records** for `GRACE` within the selected 24-hour query window.

**What this proves.** The endpoint was registered in Azure Arc and its Windows security events were queryable in the selected workspace. **It does not yet prove** that a Sentinel analytics rule generated an alert or incident.

## 2. Architecture and data flow

![Logical architecture for Azure Arc and Microsoft Sentinel](architecture.png)

*Figure 0. Logical architecture from the existing repository. The Azure Connected Machine agent registers and manages the machine; Azure Monitor Agent (AMA), governed by the DCR, handles security telemetry. The Log Analytics workspace stores the data, and Sentinel/Defender provides the investigation interface.*

| Component | Role in this lab | Evidence |
|---|---|---|
| Windows 11 Pro endpoint `GRACE` | Origin of Windows Security events | Local `hostname` screenshot |
| Azure Connected Machine agent / Azure Arc | Registers non-Azure machine as an Arc resource | Connected machine inventory |
| Microsoft Entra ID / Azure RBAC | Operator authentication and authorization boundaries | Governance discussion, not proof of assigned roles |
| Azure Monitor Agent (AMA) | Collects configured event telemetry | Event results support working ingestion path; extension installation should be checked separately |
| Existing DCR | Associates resources with configured collection and destination | DCR edit and resource-selection screenshots |
| Log Analytics workspace / Sentinel | Centralized security-event data and SIEM functionality | Connector screenshot and endpoint-specific query |
| Microsoft Defender Advanced Hunting | Interface used for the successful KQL validation | New validation screenshot |

**Important distinction:** Azure Arc registration alone does not mean security logs are arriving. A connected workspace-level connector alone does not prove that a particular host is sending events. The endpoint-specific query is the decisive evidence here.

## 3. Lab configuration and evidence map

| Item | Observed configuration |
|---|---|
| Machine hostname | `GRACE` |
| OS | Windows 11 Pro |
| Azure Arc status | `Connected` |
| Resource group shown | `RG-HLS-SOC-LAB` |
| Sentinel workspace | `LAW-HLS-SOC` / `law-hls-soc` |
| Data connector | Windows Security Events via AMA, `Connected` |
| DCR | Existing shared-lab rule, not a newly created rule |
| Query outcome | 7,302 displayed items for `GRACE` in the last 24 hours at query time |
| Analytics-rule alert | Not verified |

### Screenshot inventory

The following seven files are already in the repository. Keep their names and use the embedded figures below. Add the eighth screenshot as instructed after the walkthrough.

1. `01-agent-installation.png`: Connected Machine agent installation output.
2. `02-arc-connected.png`: Azure Arc connected status.
3. `03-arc-inventory.png`: Machine inventory.
4. `04-hostname-verification.png`: Local PowerShell `hostname` output.
5. `05-sentinel-connector.png`: Windows Security Events via AMA connector.
6. `06-dcr-edit.png`: Existing DCR configuration.
7. `07-dcr-resource-selection.png`: Endpoint selection for DCR association.
8. **Add** `08-security-event-validation.png`: Defender Advanced Hunting query and results for `GRACE`.

## 4. Step-by-step implementation

### Step 1: Confirm scope and prerequisites

- Use only a device and Azure tenant you are authorized to manage.
- Confirm local administrator access to the Windows endpoint and appropriate Azure registration permissions.
- Identify the approved subscription, resource group, region, Sentinel workspace and existing DCR.
- Coordinate changes to a shared DCR with the lab owner; changing resource selections can affect other participants.
- Verify network connectivity and the Windows/Arc support conditions for the intended use case.

**Why:** Identity, device ownership and change authorization are controls, not just administrative formalities. This README documents the technical lab; it does not claim formal enterprise approval.

### Step 2: Generate the onboarding script in Azure

1. Open the [Azure portal](https://portal.azure.com/).
2. Go to **Azure Arc → Machines → Onboard/Create → Onboard existing machines**.
3. Choose the approved subscription, resource group and region, and select Windows.
4. Choose the portal's manual **Download and run script** workflow.
5. Review the script and run it only on the approved target Windows machine. Do **not** commit the tenant-specific script or credentials to GitHub.

### Step 3: Install and register the agent on Windows

Open **Windows PowerShell as Administrator** on the target Windows machine, not in macOS or RHEL.

```powershell
Set-Location "$env:USERPROFILE\Downloads"
Get-ChildItem -Filter *.ps1
# After reviewing the trusted script and verifying its filename:
.\OnboardingScript.ps1
```

Complete the authorized browser sign-in and let the registration finish. Follow organizational execution-policy requirements rather than bypassing security controls.

![PowerShell agent installation](01-agent-installation.png)

*Figure 1. Lab evidence of Azure Connected Machine agent installation and connection. Review screenshot for sensitive values before publishing.*

### Step 4: Verify machine identity and Azure Arc connection

Run locally:

```powershell
hostname
```

Observed result: `GRACE`.

![Local hostname verification](04-hostname-verification.png)

*Figure 2. The Windows hostname identifies the local device as `GRACE`.*

In **Azure Arc → Machines**, refresh the list and find `GRACE`. Confirm `Connected` and the expected operating system and resource group.

![Azure Arc connected status](02-arc-connected.png)

*Figure 3. Connected status in Azure Arc.*

![Azure Arc inventory](03-arc-inventory.png)

*Figure 4. Machine inventory. Crop or blur unrelated lab machines before making this public.*

**Evidence conclusion:** Arc onboarding succeeded. At this point, security-event ingestion has not yet been proven.

### Step 5: Locate the Windows Security Events connector

1. Open **Microsoft Sentinel** and select `LAW-HLS-SOC`.
2. Navigate to **Configuration → Data connectors**.
3. Select **Windows Security Events via AMA**.
4. Confirm the connector's workspace-level status.

![Microsoft Sentinel Windows Security Events connector](05-sentinel-connector.png)

*Figure 5. Windows Security Events via AMA appears connected. Workspace-level activity can include other devices, so it is not host-specific validation.*

### Step 6: Use the existing Data Collection Rule

1. Open the connector page and locate the authorized **existing** DCR.
2. Review its resource scope, selected Windows event categories and Log Analytics destination.
3. Open the resource selection and select the approved Arc-enabled `GRACE` machine while preserving other approved associations.
4. If authorized, save/apply the change and check deployment and DCR association status.
5. Check the target machine's **Extensions** in Azure Arc for the AMA provisioning status. This is a useful additional verification because the earlier Arc inventory screenshot showed the monitoring extension as **Not installed** at that moment.

![Existing DCR configuration](06-dcr-edit.png)

*Figure 6. Existing rule opened for review.*

![DCR resource selection](07-dcr-resource-selection.png)

*Figure 7. Resource-selection stage. This screenshot alone does not prove that the rule was saved or that AMA installed successfully.*

**Why the distinction matters:** A DCR defines what to collect and where to send it; a Sentinel **analytics rule** is a separate detection configuration that can generate alerts when defined conditions match.

### Step 7: Verify endpoint-specific Windows security events with KQL

In this lab I used **Microsoft Defender → Advanced hunting**, with the Sentinel workspace `law-hls-soc` selected. I ran:

```kql
SecurityEvent
| where Computer contains "GRACE"
| where TimeGenerated > ago(24h)
| project TimeGenerated, Computer, EventID, Activity
| order by TimeGenerated desc
```

**Observed result:** The screenshot shows **7,302 items**, with `Computer` values of `GRACE`. Visible Event IDs include `4624`, `4672`, `4798` and `5379`.

![Endpoint-specific KQL security event validation](08-security-event-validation.png)

*Figure 8. **To upload:** December 28 Advanced Hunting screenshot showing the query, selected workspace, 7,302 items and `GRACE` in the Computer column. Redact any sensitive tenant information before publishing.*

| Event ID visible | Interpretation |
|---|---|
| 4624 | Successful logon |
| 4672 | Special privileges assigned to a new logon |
| 4798 | A user's local group membership was enumerated |
| 5379 | Credential Manager credentials were read |

These events are **not automatically malicious**. They provide useful audit and investigation signals whose significance depends on the user, process, frequency and context.

For a more precise future count, rather than relying on the query interface's displayed item total, run:

```kql
SecurityEvent
| where TimeGenerated > ago(24h)
| where Computer =~ "GRACE"
| summarize EventCount=count(), LatestEvent=max(TimeGenerated) by Computer
```

To investigate selected identity-related events:

```kql
SecurityEvent
| where TimeGenerated > ago(24h)
| where Computer =~ "GRACE"
| where EventID in (4624, 4625, 4672, 4798, 5379)
| summarize Events=count() by EventID, Activity
| order by Events desc
```

**Evidence conclusion:** Unlike the earlier connector screenshot, this result demonstrates security events attributable to the named endpoint in the selected workspace. The query does not by itself establish a specific threat, alert or incident.

## 5. Verification matrix

| Check | Evidence | Status |
|---|---|---|
| Local machine identity | `hostname` = `GRACE` | ✅ Verified |
| Azure Arc registration | `GRACE` shown `Connected` | ✅ Verified |
| Sentinel connector availability | Windows Security Events via AMA connected | ✅ Verified at workspace level |
| Existing DCR selected | DCR edit/resource screenshots | ✅ Configuration stage documented |
| DCR save and AMA extension health | Not independently shown in supplied captures | ◻ Additional check recommended |
| Host-specific event ingestion | `SecurityEvent` query shows `GRACE`, 7,302 items | ✅ Verified |
| Analytics rule produced alert | No alert evidence supplied | ⏳ Not verified |
| Incident investigated | No incident evidence supplied | ⏳ Not verified |

## 6. IAM, SOC and GRC learning outcomes

**IAM:** Distinguished local administrator privilege, human Azure authentication, scoped Azure RBAC and Arc machine identity. Understood the importance of least privilege and authorized registration.

**SOC:** Followed the telemetry path from endpoint onboarding through collection configuration to host-specific KQL verification. Interpreted common Windows security event types without equating them with compromise.

**IT Audit / GRC:** Built an evidence trail for control operation, change scope and monitoring coverage. Recognized that an intended control, a configured control and a tested control are different levels of assurance.

### Controls to consider in a production change

| Risk | Example control consideration |
|---|---|
| Unauthorized enrollment | Device owner approval and scoped onboarding rights |
| Excessive access | Least-privilege Azure RBAC, MFA and periodic access review |
| Shared DCR disruption | Approved change, preserved resource associations and rollback plan |
| Missing logs | Agent health, DCR association, heartbeat and host-specific event tests |
| Exposure of sensitive information | Redacted evidence, limited workspace access and retention review |

These are recommended control considerations, not claims that formal approvals or certifications were obtained.

## 7. Next milestone: analytics-rule alert validation (not yet completed)

A Sentinel analytics rule evaluates data against a defined detection condition. If the condition is met, it may create an alert and, depending on configuration, an incident.

In the **authorized shared lab only**:

1. Open **Microsoft Sentinel → Configuration → Analytics**.
2. Review an existing rule's status, query logic, schedule and alert/incident settings without modifying it.
3. Ask the lab owner which benign test or historical alert can be used to demonstrate the rule's behavior.
4. Capture a redacted screenshot of a genuine alert or incident **only after** validation.
5. Update this README's verification matrix with the rule name, test date and observed outcome.

**Current boundary:** This project validates endpoint onboarding and security-event ingestion, **not** detection-rule execution.

## 8. Troubleshooting checklist

- **Arc machine absent or offline:** Check hostname, agent state, sign-in scope and network connectivity.
- **Connector connected but no GRACE events:** Do not assume the workspace's aggregate event graph represents this host. Check AMA extension, DCR association, destination and collection filters.
- **Query returns no rows:** Check workspace, exact hostname, time window, Windows audit policy and whether relevant events occurred.
- **DCR change affects other hosts:** Stop and consult the shared-lab rule owner; preserve approved resource selections.
- **Analytics rule has no alert:** Review the rule's enabled state, query, schedule, threshold and alert configuration with an authorized owner.

## 9. Supporting repository files

- [Implementation runbook](implementation.md)
- [Governance and approval matrix](grc-approval-matrix.md)
- [Change approval considerations](change-approval.md)
- [KQL validation query file](security-event-validation.kql)
- [Architecture source](architecture.dot)

## 10. Microsoft documentation

- [Azure Arc-enabled servers onboarding](https://learn.microsoft.com/en-us/azure/azure-arc/servers/quick-enable-hybrid-vm)
- [Azure Arc prerequisites](https://learn.microsoft.com/en-us/azure/azure-arc/servers/prerequisites)
- [Azure Monitor Agent](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-install)
- [Collect Windows events using Azure Monitor Agent](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/data-collection-windows-events)
- [Microsoft Sentinel Windows-based connectors](https://learn.microsoft.com/en-us/azure/sentinel/connect-services-windows-based)

---
**Portfolio takeaway:** I registered and verified a Windows endpoint through Azure Arc, worked with an existing monitoring DCR in a shared lab, and validated host-specific Windows security events using KQL in the selected Microsoft Sentinel workspace. This exercise connects cloud identity governance, endpoint monitoring and audit-quality evidence.

