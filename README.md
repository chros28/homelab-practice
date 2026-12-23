# homelab-practice

A small Proxmox-based security lab where I practice vulnerability assessment, detection and troubleshooting. I attack my own isolated targets from Kali, then check what the SIEM (Wazuh) saw.

> Everything here runs on my own hardware in an isolated network. Only attack machines you own.

## What it looks like

```
                 Home router (ISP, unchanged)
                          |
        vmbr0 (home LAN, 192.168.1.0/24, internet)
          |                        |                       |
     Proxmox host            Wazuh server             Kali (net0)
   (web UI, backups)         (home NIC)             (updates only,
                                  |                  normally disconnected)
        vmbr1 (isolated lab, 10.0.0.0/24, no gateway, no internet)
          |                        |                       |
     Wazuh server             Kali (net1)           Metasploitable 2
     (lab NIC .6)               .4                    (target)
```

`vmbr1` has no physical port and no gateway, so lab traffic cannot reach the internet or my home network. I confirmed this by pinging the router from the target and getting no reply.

## Hardware

| Part | Spec |
|------|------|
| CPU | Intel i7-9700K |
| RAM | 16 GB DDR4 |
| SSD | ~240 GB (VM disks) |
| HDD | 2 TB (backups, ISOs) |
| GPU | RTX 2070 Super (not used yet) |

Host OS: Proxmox VE 9 on dedicated hardware.

## Machines

| VM | Role | Lab address |
|----|------|-------------|
| Kali Linux | Attacker, with a Wazuh agent | 10.0.0.4 |
| Metasploitable 2 | Intentionally vulnerable target | 10.0.0.x |
| Ubuntu Server 24.04 | Wazuh 5.0.0 (manager, indexer, dashboard), also monitored by its own agent | 10.0.0.6 |

## Status

**Done**
- Isolated lab network (`vmbr1`) separate from the home network
- Kali and Metasploitable 2 set up with static lab addresses
- Service scan of Metasploitable with nmap and a write-up of the findings
- Wazuh 5.0.0 all-in-one server, with agents enrolled on Kali and the Wazuh server
- 2FA on the Proxmox root account
- Switched Proxmox to the no-subscription repositories

**Next**
- Scheduled backups to the HDD, and a test restore
- Attack-and-detect exercises: run an attack from Kali, find the alert in Wazuh, and write an incident note
- Windows endpoint with an agent (Sysmon), since most workplaces run Windows
- A firewall VM (OPNsense) and a second, newer target that can run a Wazuh agent

## Documentation

- [Vulnerability assessment of Metasploitable 2](findings/metasploitable-assessment.txt)
- [Troubleshooting log](documentation/troubleshooting-log.md), including the Wazuh certificate problem and its fix
- [IP configuration notes](documentation/ipconfiguration-troubleshooting.md)
- [Progress updates](updates/)

## What I've learned so far

- Diagnosing a connection problem in layers, with `ping`, `nc` and `tcpdump`, instead of guessing
- Isolating a lab on its own bridge and verifying the isolation
- Setting severity from CVSS and checking CVE details instead of trusting a first guess
- Reading vendor documentation to fix a real problem: Wazuh 5.0 refused agent enrollment for an address missing from its certificate, which I fixed by reissuing the certificate with the lab address

## Tools

Proxmox VE, Kali Linux, nmap, Metasploitable 2, Wazuh, Ubuntu Server, Linux networking (`nmcli`, `ip`, `ifconfig`)
