# Troubleshooting Log

## Defender tenant provisioning

The Defender for Endpoint P2 license was active, but the endpoint-management sections were initially absent from the Defender portal. Microsoft support identified a possible service-provisioning delay. The endpoint menus appeared after entitlement propagation completed.

## Azure resource providers

The new Azure subscription did not initially have all required resource providers registered. The following were registered:

- `Microsoft.Compute`
- `Microsoft.Network`
- `Microsoft.Storage`
- `Microsoft.CloudShell`

## VM SKU restrictions

Low-cost B-series sizes returned `NotAvailableForSubscription` in multiple U.S. regions even though family quota was available.

Azure Cloud Shell and `az vm list-skus` were used to identify unrestricted sizes by region. Canada East exposed the required x64 B-series sizes, including:

- `Standard_B2als_v2`
- `Standard_B2as_v2`
- `Standard_B2ls_v2`
- `Standard_B2s_v2`

`Standard_B2as_v2` was selected for the Windows 11 lab.

## NSG verification

The NSG existed but the expected RDP rule was not initially visible in the effective rules view. A custom inbound rule was created:

- Priority: 300
- Protocol: TCP
- Destination port: 3389
- Source: administrator public IP `/32`
- Action: Allow

## Defender telemetry

The first test command failed because TCP port 80 was not listening and the command was incorrectly parsed in PowerShell. Although no formal alert was generated, Defender captured the PowerShell execution in `DeviceProcessEvents`, validating endpoint telemetry and Advanced Hunting.
