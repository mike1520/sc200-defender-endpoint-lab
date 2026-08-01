# Microsoft Defender for Endpoint P2 Lab

A cloud-hosted Microsoft security operations lab built in Azure to demonstrate secure endpoint deployment, Microsoft Defender for Endpoint onboarding, telemetry validation, and KQL-based threat hunting.

## Project status

**Complete — Foundation project**

The project established a functioning Windows 11 endpoint in Azure, secured remote access, onboarded the device into Microsoft Defender for Endpoint P2, and validated endpoint telemetry in Advanced Hunting.

## Architecture

```mermaid
flowchart LR
    A[Mac workstation] -->|RDP restricted to one public IP| B[Azure NSG]
    B --> C[Windows 11 Azure VM]
    C --> D[Microsoft Defender for Endpoint P2]
    D --> E[Microsoft Defender XDR]
    E --> F[Advanced Hunting / KQL]
    E --> G[Microsoft Sentinel workspace]
```

## Technologies

- Microsoft Azure
- Windows 11 Pro
- Microsoft Defender for Endpoint Plan 2
- Microsoft Defender XDR
- Microsoft Sentinel
- Azure Network Security Groups
- Trusted Launch, Secure Boot, and vTPM
- PowerShell
- Kusto Query Language (KQL)
- Azure CLI and Cloud Shell

## Implemented controls

- Trusted Launch with Secure Boot and vTPM
- RDP restricted to a single approved public IP using an NSG
- Standard SSD managed disk
- Automatic VM shutdown for cost control
- Automatic deletion of the OS disk, NIC, and public IP with the VM
- Defender for Endpoint P2 onboarding
- Device inventory and sensor-health validation
- Endpoint timeline validation
- KQL-based PowerShell process hunting

## Validation evidence

| Validation | Result |
|---|---|
| Azure VM deployment | Successful |
| Windows 11 endpoint | Running and reachable |
| RDP restriction | Limited to one source IP |
| Defender sensor | Active |
| Security operations status | Full |
| Device inventory | Endpoint visible |
| Timeline telemetry | Populated |
| Advanced Hunting | Query returned PowerShell process events |
| Cost control | VM stopped and deallocated after use |

## Example hunting query

```kusto
DeviceProcessEvents
| where Timestamp > ago(30m)
| where DeviceName =~ "VM-SC200-WIN11"
| where FileName in~ ("powershell.exe", "pwsh.exe")
| project
    Timestamp,
    DeviceName,
    FileName,
    ProcessCommandLine,
    InitiatingProcessFileName,
    AccountName
| order by Timestamp desc
```

## Key troubleshooting outcomes

The lab required troubleshooting across multiple Azure and Defender control planes:

- Defender for Endpoint licensing and tenant-provisioning propagation
- Missing Defender endpoint-management menus
- Azure resource-provider registration
- Regional VM SKU restrictions
- `NotAvailableForSubscription` errors
- Azure quota interpretation
- Cloud Shell and Azure CLI SKU discovery
- NSG attachment and inbound-rule verification
- Defender onboarding and telemetry validation

The most important technical finding was that economical B-series VM sizes were restricted in several U.S. regions for the subscription but available in Canada East. Azure CLI queries were used to identify a compatible, unrestricted `Standard_B2as_v2` size.

## Repository structure

```text
.
├── README.md
├── SECURITY.md
├── architecture/
│   └── architecture-notes.md
├── docs/
│   ├── implementation-guide.md
│   ├── security-decisions.md
│   ├── troubleshooting-log.md
│   └── validation-results.md
├── kql/
│   └── powershell-process-hunting.kql
└── screenshots/
    ├── 01-device-inventory-redacted.png
    ├── 02-device-health-active.png
    └── 03-advanced-hunting-redacted.png
```

## Next project

The follow-on project will focus on endpoint investigation and response:

- Generate safe Defender alerts
- Investigate incidents and device timelines
- Analyze process trees
- Run response actions
- Document analyst findings and disposition
