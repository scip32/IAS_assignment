# TFB2043 Information Assurance & Security Group Project

This repository contains the Cisco Packet Tracer submission materials for the January 2026 semester group project for `TFB2043: Information Assurance & Security`.

## Submission Info

| Item | Details |
| --- | --- |
| Course | TFB2043: Information Assurance & Security |
| Semester | January 2026 |
| Platform | Cisco Packet Tracer |
| Main file | `latest_asgm.pkt` |
| Config reference | `full_configuration_commands.txt` |
| Group number | `Group 9` |
| Project report | `Group9.pdf` |
| Turnitin report | `plagiarism_report.pdf` |
| Evidence folder | `picture/` |
| Presentation video | `https://youtu.be/Fh5DiOBwW9s?si=CDkNcNHr8tclwngB` |

| Field | Value |
| --- | --- |
| Group name / number | `Group 9` |
| Team members | `Zhi Siyuan (24006912); Zhang Jiashu (24005496); Chng Zhe Wei (22010417); MUHAMMAD HASIF AHLAMI BIN AHMAD HAZRUL (24008850)` |
| GitHub repository link | `https://github.com/scip32/IAS_assignment` |

## Project Overview

The project models a company network with `38 active employees` split across four departments:

- Information Technology (IT)
- Customer Service (CS)
- Human Resource (HR)
- Information Security (IS)

A central server room provides shared services, and each department uses a different topology style based on the assignment brief.

## Topology Design

| Area | Topology used | Implementation summary |
| --- | --- | --- |
| IT Department | Star | 14 wired hosts connected to `IT_SW`, then to `IT_R` |
| CS Department | Tree with wireless access | 14 wireless laptops connected through `CS_AP1`, `CS_AP2`, and `CS_AP3` via CS access/core switches |
| HR Department | Tree | HR access switches connect into `HR_CORE_SW`, then to `HR_R` |
| IS Department | Ring + mesh combination | Four interconnected IS nodes provide the required ring/mesh structure before reaching `IS_R` |
| Server Room | Central service segment | `CORE_R` connects to the server zone and the shared backbone through `CORE_SW` and `SRV_SW` |
| Whole campus | Tree / core-distribution style | All departmental routers connect to the backbone through `CORE_SW` |

The full topology is shown in `picture/Full topology/`.

## IP Addressing Plan

| Network | Subnet | Gateway / Router IP | Notes |
| --- | --- | --- | --- |
| IT | `10.10.10.0/27` | `10.10.10.1` | DHCP clients, up to 14 hosts |
| CS | `10.10.20.0/27` | `10.10.20.1` | Wireless clients, up to 14 hosts |
| HR | `10.10.30.0/28` | `10.10.30.1` | DHCP clients |
| IS | `10.10.40.0/28` | `10.10.40.1` | DHCP clients |
| Server zone | `10.10.50.0/28` | `10.10.50.1` | DNS/DHCP server and HTTP server |
| Backbone / transit | `10.10.60.0/28` | `10.10.60.1` on `CORE_R` | Inter-router connectivity |

### Key Static Addresses

| Device / Service | Address |
| --- | --- |
| `SRV_DNS_DHCP` | `10.10.50.2` |
| `SRV_HTTP` | `10.10.50.3` |
| `CORE_SW` management | `10.10.60.6` |
| `SRV_SW` management | `10.10.50.10` |
| `IT_SW` management | `10.10.10.30` |
| `CS_CORE_SW` management | `10.10.20.20` |
| `CS_ACC_SW1` management | `10.10.20.21` |
| `CS_ACC_SW2` management | `10.10.20.22` |
| `HR_CORE_SW` management | `10.10.30.10` |
| `HR_ACC_SW1` management | `10.10.30.11` |
| `HR_ACC_SW2` management | `10.10.30.12` |
| `IS_N1` management | `10.10.40.10` |
| `IS_N2` management | `10.10.40.11` |
| `IS_N3` management | `10.10.40.12` |
| `IS_N4` management | `10.10.40.13` |

## Services Implemented

| Service | Implementation |
| --- | --- |
| DHCP | Centralized on `SRV_DNS_DHCP` with helper addresses on departmental routers |
| DNS | `SRV_DNS_DHCP` hosts `dns.company.local` and `www.company.local` |
| HTTP | `SRV_HTTP` provides the web service reachable by clients |
| SSH | Enabled on routers and switches for secure remote administration |
| SNMP | Enabled with a read-only community for device monitoring |
| Wireless | CS laptops connect using SSID `CS_NET` with WPA2-PSK |

## Security Controls Implemented

The following security measures are present in the Packet Tracer build:

- Encrypted router and switch passwords using `service password-encryption`
- `enable secret` configured on routers and switches
- Local administrative user accounts configured for management access
- SSH version 2 enabled on network devices
- SNMP enabled for monitoring
- Department addressing separated by subnet
- Server access restricted to required protocols only

### Firewall / ACL Enforcement

The assignment requires the firewall to allow only `HTTP`, `ICMP`, `DHCP`, and `DNS`.

In this project, the final enforced control is the `CORE_R` fallback ACL named `SERVER_ONLY`, because the ASA 5505 transparent firewall mode is not fully supported in some Packet Tracer versions. The screenshot evidence in `picture/Firewall or ACL evidence/` shows:

- `show access-lists` for `SERVER_ONLY`
- `ip access-group SERVER_ONLY out` applied on `GigabitEthernet0/1`

The ACL permits only:

- `ICMP` to the server subnet
- `HTTP` to `10.10.50.3`
- `DNS` to `10.10.50.2`
- `DHCP` traffic to and from `10.10.50.2`

All other traffic to the server subnet is denied.

## Verification Summary

The evidence folder shows successful validation for:

- DHCP pool configuration
- DNS record configuration
- HTTP service status
- SSH enablement
- SNMP configuration
- Router and switch management IP addressing
- Wireless access in the CS department
- End-device IP assignment
- Ping tests from IT, CS, HR, and IS clients to:
  - the local gateway
  - `10.10.50.2`
  - `10.10.50.3`
- Browser access to `http://www.company.local`

Representative evidence is stored in:

- `picture/Full topology/`
- `picture/DHCP evidence/`
- `picture/DNS evidence/`
- `picture/HTTP evidence/`
- `picture/Browser evidence/`
- `picture/Firewall or ACL evidence/`
- `picture/SSH evidence.png`
- `picture/SNMP evidence.png`

## Activity 3: Remaining Cybersecurity Vulnerabilities

Even with encrypted passwords, SSH, and SNMP enabled, three realistic vulnerabilities still remain:

### 1. Shared Administrative Credentials

The configuration uses the same administrative username and password pattern across many devices. If one device is compromised, the same credentials may be reused to access the rest of the network.

**Mitigation:** Use unique per-device credentials or integrate centralized AAA with role-based access control. Password rotation and key-based SSH access should also be introduced.

### 2. SNMP Exposure and Legacy Community Strings

The project uses a read-only SNMP community string, which is still weaker than SNMPv3 because community strings can be intercepted or reused if management traffic is exposed.

**Mitigation:** Use SNMPv3 with authentication and encryption, and restrict SNMP access to a dedicated management subnet or an ACL-limited admin workstation only.

### 3. Limited Inter-Department Traffic Segmentation

The project enforces protocol restrictions for the server zone, but there is no strong department-to-department ACL policy shown between IT, CS, HR, and IS. This can allow lateral movement after a single endpoint is compromised.

**Mitigation:** Apply inter-VLAN or inter-router ACLs so departments can reach only the specific services they need, while blocking unnecessary east-west traffic.

## Repository Contents

```text
IAS project/
|-- latest_asgm.pkt
|-- full_configuration_commands.txt
|-- Group9.pdf
|-- plagiarism_report.pdf
|-- Group Project - TFB2043 IAS__Jan 2026.pdf
|-- picture/
`-- README.md
```

## Presentation Link

Presentation video:

`https://youtu.be/Fh5DiOBwW9s?si=CDkNcNHr8tclwngB`

## How To Review This Project

1. Open `latest_asgm.pkt` in Cisco Packet Tracer.
2. Review the logical topology in Realtime mode.
3. Check device CLI or Config tabs against `full_configuration_commands.txt`.
4. Open the screenshots in `picture/` for proof of configuration and testing.
5. Validate end-to-end connectivity with ping and browser tests.

## Submission Readiness Check

Currently present in this folder:

- Packet Tracer project file
- Full configuration reference
- Final project report PDF
- Turnitin / plagiarism report
- Evidence screenshots
- Assignment brief
- Presentation video link in `README.md`
- Repository `README.md`

Remaining item to complete before final submission:

- None

This folder is now in good shape for a GitHub-based project submission.
