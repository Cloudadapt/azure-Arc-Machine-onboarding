# Implementation and validation runbook

## 1. Prerequisites and authorization
- Confirm owner consent, shared-lab scope and Windows OS support for the applicable deployment method.
- Obtain permission for local administrator use and authorized Azure RBAC. Do not share admin credentials.
- Obtain change owner approval before editing shared DCR configuration; document privacy/retention review where required.
- Capture a baseline of existing rule resources, selected event set and destination in the restricted lab record.

## 2. Onboard to Azure Arc

Azure Portal > Azure Arc > Machines > Onboard/Create > Onboard existing machines. Select the approved subscription and resource group, Central US for this lab endpoint, Windows and the approved connectivity options. Generate the onboarding script and inspect its source before execution.

On the target endpoint in elevated PowerShell:

```powershell
Set-Location "$env:USERPROFILE\Downloads"
Get-ChildItem -Filter *.ps1
Get-ExecutionPolicy -List
# Replace with the actual downloaded file name after review and approval:
.\OnboardingScript.ps1
```

If execution is blocked, consult the administrator and approved script policy. For an authorized lab only, a reviewed script can be unblocked and a session-scoped RemoteSigned policy used when allowed; neither action should override organizational policy.

```powershell
# Only if explicitly permitted, after verifying the source:
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
Unblock-File -Path .\OnboardingScript.ps1
```

Authenticate with an authorized scoped Azure identity. Wait for completion. The actual lab screenshot records successful MSI signature validation, installation, and machine connection.

## 3. Verify the endpoint

```powershell
hostname
azcmagent show
```

Compare the local hostname against Azure Arc > Machines and capture Connected status. The provided evidence shows Windows 11 Pro, Central US and Connected. The monitoring extension was not installed in the inventory screenshot.

## 4. Configure security event collection

In the approved Sentinel workspace, open Data connectors > Windows Security Events via AMA > Open connector page. Locate the existing approved DCR and choose Edit > Resources. Select the target endpoint while preserving other approved resources. Review the Collect tab, event set and workspace destination; assess overlap with other rules and potential duplicate ingestion. Obtain or record the required change approval before Review + create/save.

The supplied evidence stops at resource selection, not final deployment confirmation.

## 5. Validate and close

- Verify the endpoint's actual DCR association using Azure Monitor / DCR resources or the association resource view.
- Verify AzureMonitorWindowsAgent provisioning succeeded on the endpoint.
- In the intended Log Analytics workspace, replace the placeholder computer name in the supplied KQL queries.
- Check recent security events and latest ingestion. If there are none, check agent health, network and audit policy/event set. A workspace-level connected connector or aggregate event count is insufficient.
- Record timestamp, endpoint alias, rule alias, extension status, query window and observed counts; capture sanitized screenshots.
- If the change fails, have the rule owner restore the recorded baseline or remove only the new association as authorized. Do not remove shared rules or agents used by other services.
- Record post-change review and approval/sign-off per lab policy.

No production deployment, formal approval or host-specific ingestion is claimed by the current evidence.
