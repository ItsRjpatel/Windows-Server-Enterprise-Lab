# DHCP Configuration

## Performed in Capstone
- Created a DHCP scope for `192.168.50.0/24`.
- Configured DHCP Exclusions to protect the static server/gateway addresses (`192.168.50.1–20`).
- Configured DHCP Reservations for devices needing a fixed address.
- Set scope options (router/gateway 003, DNS servers 006, DNS domain name 015).
- Verified a client (CLIENT01) receives a lease.

## Evidence Required
- DHCP configuration report: scope, exclusion range, reservation table, scope options.
- Screenshot of `ipconfig /all` from CLIENT01 showing the DHCP-assigned lease.
