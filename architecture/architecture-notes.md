# Architecture Notes

The first project uses a deliberately small architecture:

1. A Mac workstation connects to the Azure VM through RDP.
2. An Azure Network Security Group restricts TCP 3389 to one approved public IP.
3. The Windows 11 VM runs Microsoft Defender Antivirus and the Defender for Endpoint sensor.
4. Endpoint telemetry is sent to Microsoft Defender XDR.
5. Advanced Hunting queries the data using KQL.
6. Microsoft Sentinel is connected as the SIEM workspace for later projects.

Future projects will add custom detections, Sentinel analytics rules, watchlists, workbooks, and Logic Apps automation.
