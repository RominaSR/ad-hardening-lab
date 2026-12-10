# Active Directory Attack & Hardening Lab

**Five real-world Active Directory attacks, each one exploited, fixed and re-tested in an isolated lab, with every step and command explained so that anyone can reproduce it.**

>  Done as hands-on work for the *Cyberdefense* module of the ESD Cybersecurity Academy Master's programme (Paris), then written up as a reusable, step-by-step learning resource.

---

## Overview

| | |
|---|---|
| **What** | Offensive → defensive walkthrough on a Windows Server 2016 domain (`esdown.local`): NTLM relay, LSASS credential dumping, WMI lateral movement, RDP session hijacking with BloodHound attack-path analysis, and Pass-the-Hash. |
| **Method** | For every technique: **① prove it works → ② harden → ③ prove it no longer works.** Every step is backed by a screenshot. |
| **Red side** | Responder, MultiRelay / ntlmrelayx, Mimikatz, WMIC, PsExec, Impacket (`wmiexec`), CrackMapExec, BloodHound + Neo4j (Cypher queries), nmap |
| **Blue side** | Group Policy (GPO), SMB signing, LLMNR/NetBIOS removal, SMBv1 removal, LSA protection (RunAsPPL), SeDebugPrivilege restriction, process-creation auditing (event 4688), Sysmon, RDP session time limits, NTLM restriction & auditing (event 4002) |
| **Frameworks** | Every technique is mapped to **MITRE ATT&CK**; the recommendations follow ANSSI/Microsoft hardening guidance (tiering, Protected Users, LAPS, Credential Guard). |
| **Soft skills** | Troubleshooting a broken lab (network isolation, DHCP, expired licences, tool incompatibilities: see [Troubleshooting](docs/99-troubleshooting.md)) and writing documentation that teaches. |

---

## Results at a glance

| # | Technique | MITRE ATT&CK | Before | Hardening | After |
|---|---|---|---|---|---|
| 1 | [NTLM relay over SMB](docs/01-ntlm-relay-smb.md) | T1557.001 | SYSTEM shell on WIN-APP via a mistyped share name | SMB signing required, LLMNR + NetBIOS + SMBv1 disabled | No poisoning, no relay  |
| 2 | [LSASS credential dumping](docs/02-lsass-dump.md) | T1003.001 | Domain Admin NTLM hash extracted with Mimikatz | SeDebugPrivilege removed + LSA runs as a protected process (RunAsPPL) | `privilege::debug` and LSASS access denied  |
| 3 | [WMI lateral movement & logging](docs/03-wmi-lateral-movement.md) | T1047 | Remote code execution with **zero** log trace | Process-creation auditing + command line, Sysmon | Full process tree `WmiPrvSE → powershell` logged  |
| 4 | [RDP session hijacking & attack paths](docs/04-rdp-hijack-bloodhound.md) | T1563.002 · T1087.002 | Domain Admin session taken over without a password; BloodHound shows the path | GPO: disconnected sessions ended after 1 min | Abandoned session gone, nothing to steal  |
| 5 | [Pass-the-Hash](docs/05-pass-the-hash.md) | T1550.002 | `Pwn3d!`: remote shell with the stolen hash | NTLM restricted (deny) + NTLM auditing | `STATUS_NOT_SUPPORTED`, blocked attempts logged (4002)  |

- The techniques form a **realistic kill chain**: the hash stolen in step 2 is reused in step 5, and the session found by BloodHound in step 4 is the reason the hash was in memory in the first place.

---

## Lab topology

```mermaid
flowchart LR
    subgraph LAN["Internal network 'LAN' · 192.168.11.0/24"]
        KALI["🐉 KALI<br/>attacker<br/>192.168.11.64/65"]
        DC["🏛️ WIN-DC<br/>Domain Controller<br/>192.168.11.20"]
        APP["🖥️ WIN-APP<br/>Application server<br/>192.168.11.19"]
    end
    PF["🧱 pfSense<br/>LAN .254 · WEB 172.16.10.254"]
    WAN["Internal network 'WAN'<br/>(empty: no Internet)"]
    KALI --- PF
    DC --- PF
    APP --- PF
    PF --- WAN
```

- Hypervisor: **VirtualBox 7** on a Windows 11 host (i9-14900HX, 32 GB RAM). VMs are stored on an external SSD.
- Domain: `esdown.local` (NetBIOS name `ESDOWN`), functional level Windows Server 2016.
- **The lab is fully isolated.** The training appliance shipped with *bridged* adapters (exposed to the home network). I switched them to internal networks before running any attack: see [Lab setup](docs/00-lab-setup.md).

---

## How to use this repository

| If you want to… | Start here |
|---|---|
| Get the big picture in 2 minutes | This page + [Lessons learned](docs/06-lessons-learned.md) |
| Rebuild the lab | [00 · Lab setup](docs/00-lab-setup.md) |
| Learn a technique step by step | Chapters [01](docs/01-ntlm-relay-smb.md) → [05](docs/05-pass-the-hash.md) |
| Fix something that broke | [99 · Troubleshooting](docs/99-troubleshooting.md) |

Each chapter has the same structure:

1. ** The idea**: what the attack does, in plain words, with a diagram
2. ** Key concepts**: every acronym and mechanism explained
3. **① Attack**: commands broken down argument by argument, with screenshots
4. **② Hardening**: the exact GPO paths and commands
5. **③ Verification**: replaying the attack to prove it is neutralised
6. **Detection &  lessons**: how a SOC would see it and what to recommend in a real audit

```
.
├── README.md
├── docs/
│   ├── 00-lab-setup.md
│   ├── 01-ntlm-relay-smb.md
│   ├── 02-lsass-dump.md
│   ├── 03-wmi-lateral-movement.md
│   ├── 04-rdp-hijack-bloodhound.md
│   ├── 05-pass-the-hash.md
│   ├── 06-lessons-learned.md
│   └── 99-troubleshooting.md
└── images/            # one folder per chapter; PROOF-* files are the evidence
```

>  The Windows VMs are in French, so screenshots show French GPO names. Each chapter gives the **English equivalent** of every setting.

---

##  Legal & ethical notice

Every technique shown here was run **only** inside an isolated virtual lab that I own and control. Using these techniques against systems you are not explicitly authorised to test is illegal (in France: articles 323-1 to 323-7 of the *Code pénal*; elsewhere, equivalent computer-misuse laws).

All accounts, passwords and hashes visible in the screenshots belong to a **disposable training domain** that does not exist outside this lab. Passwords are masked in the text.

The exercise statement belongs to ESD Cybersecurity Academy. The walkthrough, explanations, troubleshooting and write-up in this repository are my own work.

---


 *LinkedIn: https://www.linkedin.com/in/romina-romay-78497142/* · *rominaromay@hotmail.com*
