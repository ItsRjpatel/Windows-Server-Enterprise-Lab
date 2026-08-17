# Disaster Recovery

## Proposed Lab DR Target
The following RTO/RPO targets are proposed for the lab scenario (not measured production SLAs):

| Service | RTO | RPO | Recovery Strategy |
|---|---|---|---|
| Active Directory / DNS | 2 hours | 4 hours | Restore DC using System State backup; verify AD DS, DNS, authentication and replication. |
| File Services / SMB Shares | 4 hours | 1 hour | Restore file server/system image and recover shared data from the latest backup. Verify SMB shares, NTFS and share permissions. |

## Performed in Capstone
- Configured Windows Server Backup on SRV02.
- Scheduled a recurring backup to a backup target and ran a full backup.
- Performed a System State backup of DC01 to protect Active Directory.
- Demonstrated Bare-metal and System State recovery concepts.
- Showed how to restore a System Image using the Windows Recovery Environment from a network backup location (`\\DC01\BackupTarget`).

## Evidence Required
- Backup schedule + successful-backup log.
- System-state backup proof.
- One-page DR runbook.
