# Validation Results

## Defender onboarding

- Device name: `VM-SC200-WIN11`
- Device type: Workstation
- Operating system: Windows 11 64-bit
- Health state: Active
- Security operations: Full
- Risk level: No known risks at validation time

## Advanced Hunting

The following KQL query returned PowerShell process events associated with the lab endpoint:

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

This validated:

- Endpoint process telemetry collection
- Device-specific filtering
- Command-line visibility
- Initiating-process context
- User-account attribution
