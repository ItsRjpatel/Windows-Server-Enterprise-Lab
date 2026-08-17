# Domain Controller Configuration

## Performed in Capstone
- Identified the five Operation Master (FSMO) roles and the Global Catalog.
- DC01 (192.168.50.10) holds all five FSMO roles (Schema Master, Domain Naming Master, RID Master, PDC Emulator, and Infrastructure Master) and is a Global Catalog server.
- Added CORE03 (192.168.50.12) as an additional domain controller for redundancy.
- CORE03 is configured as a Global Catalog server.

## Evidence Required
- Output of `dcdiag`, `Get-ADForest` / `Get-ADDomain`, `netdom query fsmo` showing a healthy forest with FSMO and GC placement.
