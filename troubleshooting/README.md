# Troubleshooting

## Performed in Capstone
- Monitored Event Logs (System, Application, Security) and identified meaningful events.
- Monitored Server Performance using Performance Monitor / Resource Monitor (CPU, memory, disk, network) and captured a baseline.
- Monitored Windows Services and configured Print Spooler recovery actions.
- Diagnosed and resolved a Permission issue:
  - **Problem:** A user (Administrator) could not access `\\SRV02\hr`.
  - **Investigation:** Share and NTFS permissions were compared.
  - **Root Cause:** Missing Administrator permission at the share level.
  - **Resolution:** Administrator was granted Full Control on the HR share.
  - **Validation:** The `\\SRV02\hr` share was accessed successfully.
- Diagnosed and resolved a Network issue:
  - **Problem:** A domain user could not sign in to CLIENT1; domain unavailable.
  - **Investigation:** Pinged CLIENT1 from SRV02, no response.
  - **Root Cause:** CLIENT1 was disconnected from the organizational network.
  - **Resolution:** CLIENT1 was reconnected to the network.
  - **Validation:** Connectivity verified via ping, and user signed in successfully.

## Evidence Required
- Troubleshooting log documenting scenarios with root cause and resolution.
- Performance baseline screenshot.
