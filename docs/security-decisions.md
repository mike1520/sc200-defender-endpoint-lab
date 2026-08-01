# Security Decisions

## Trusted Launch

Trusted Launch was retained because the selected VM size supported Secure Boot and vTPM. This provides stronger boot-chain protection and better represents a security-focused Windows endpoint deployment.

## RDP exposure

RDP was required for direct administrative access from a Mac. The NSG rule was restricted to one public IP rather than allowing access from the internet.

## Local administrator

A dedicated local administrator account was used for the lab. Microsoft Entra ID login was not enabled during the initial deployment to keep the first project focused on endpoint security and Defender onboarding.

## Cost controls

The VM uses automatic shutdown and is manually stopped and deallocated after each lab session. Attached resources are configured for cleanup when the VM is deleted.
