# Implementation Guide

## 1. Azure foundation

- Resource group: `RG-SC200-LAB`
- Log Analytics workspace: `LAW-SC200-LAB`
- Microsoft Sentinel enabled
- Defender portal connected to the Sentinel workspace

## 2. Endpoint deployment

- Region: Canada East
- Image: Windows 11 Pro, version 25H2, x64 Gen2
- VM size: `Standard_B2as_v2`
- Security type: Trusted Launch
- Secure Boot: Enabled
- vTPM: Enabled
- OS disk: Standard SSD
- Auto-shutdown: Enabled
- Delete disk, NIC, and public IP with VM: Enabled

## 3. Network security

- NSG attached to the VM network interface
- TCP 3389 allowed only from the administrator's current public IP using a `/32` CIDR
- Default inbound deny rule retained

## 4. Defender onboarding

- Microsoft Defender for Endpoint Plan 2 assigned
- Defender deployment tool used for manual onboarding
- Device verified under Assets > Devices
- Health state verified as Active
- Security operations status verified as Full

## 5. Telemetry validation

- Device timeline reviewed
- Advanced Hunting used to query `DeviceProcessEvents`
- PowerShell process activity successfully returned
