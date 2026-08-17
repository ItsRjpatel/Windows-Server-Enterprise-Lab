# Architecture

## Topology Diagram

```mermaid
graph TD
    CLIENT01[CLIENT01<br/>Domain Client<br/>DHCP] --> DC01
    DC01[DC01<br/>AD DS, DNS, DHCP<br/>192.168.50.10]
    DC01 --- CORE03[CORE03<br/>Additional DC<br/>192.168.50.12]
    DC01 --- SRV02[SRV02<br/>File Server, Storage, Backup<br/>192.168.50.11]
```
