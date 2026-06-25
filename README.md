# Windows Server RDS Learning Path 50 — Validate RD Gateway Event Logs

**Level:** Advanced · **Module:** 50/70

## Goal
Interpret RD Gateway and NPS events for successful, denied, disconnected and reconnected sessions.

## Setup
1. Synchronize time on Gateway, DC, Session Host and client.
2. Generate one successful Gateway connection.
3. Generate one denied test using a disposable user or unauthorized lab target.
4. Disconnect and reconnect an approved session.
5. Collect Gateway Operational, NPS and Security events.
6. Correlate user, source address, target, policy and reason code.
7. Build a reusable incident timeline.

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-TerminalServices-Gateway/Operational' -MaxEvents 200
Get-WinEvent -LogName Security -MaxEvents 200 | Where-Object Id -in 6272,6273
```

## Evidence
Store sanitized success and denial events, reason codes, policy names, source/target correlation and disconnect/reconnect timeline under `evidence/`.

## Troubleshooting
If events do not correlate, verify time, selected log, Gateway server and whether NPS handled the request locally or remotely.

## Security
Gateway logs expose external addresses and user identities. Restrict raw exports and retain them according to policy.

## Rollback
Remove only disposable test attempts and retain the operational logging baseline.

## Next
`Windows-Server-RDS-Learning-Path-51-Restrict-Direct-RDP-to-the-Session-Host`
