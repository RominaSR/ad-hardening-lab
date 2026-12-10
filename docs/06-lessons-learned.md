# 06 · Lessons learned & recommendations

[⬅ 05 · Pass-the-Hash](05-pass-the-hash.md) · [README](../README.md) · [Troubleshooting ➡](99-troubleshooting.md)

## The kill chain these five techniques form

```mermaid
flowchart TD
    A["1 · NTLM relay<br/>typo + LLMNR → SYSTEM on WIN-APP"] --> B["2 · LSASS dump<br/>Domain Admin hash in WIN-APP's memory"]
    B --> E["5 · Pass-the-Hash<br/>reuse the hash anywhere"]
    C["4 · BloodHound<br/>DA session found on WIN-APP"] --> D["4 · RDP hijack<br/>take over the DA session"]
    A --> C
    E --> F["3 · WMI lateral movement<br/>run code on other servers"]
    D --> G["🏴 Domain compromise"]
    F --> G
```

**One root cause shows up in almost every step:** a Domain Admin account logged on to an ordinary application server. It is what made the LSASS dump, the RDP hijack and the BloodHound path possible.

## Prevention vs detection

| # | Technique | Prevented? | Detected? |
|---|---|---|---|
| 1 | NTLM relay | ✅ SMB signing + LLMNR/NetBIOS off | ⚠️ needs network/IDS rules |
| 2 | LSASS dump | ✅ raised bar (PPL can be bypassed by a signed driver) | ⚠️ needs Sysmon 10 / EDR |
| 3 | WMI lateral movement | ❌ not blocked (by design) | ✅ 4688 + Sysmon 1 |
| 4 | RDP session hijack | ✅ disconnected sessions closed | ⚠️ 4778 / PsExec artefacts |
| 5 | Pass-the-Hash | ✅ NTLM denied | ✅ NTLM log 4002 |

A mature defence needs **both columns**: some techniques can only be detected, never fully prevented.

## Recommendations, ranked as an auditor would present them

| Priority | Recommendation | Effort | Side effects to plan |
|---|---|---|---|
| 1 | **Tiering**: Domain Admins only on Tier 0 (DCs, PAWs) | Medium–high | New admin workflows, dedicated admin workstations |
| 1 | **SMB signing** required + **SMBv1** removed everywhere | Low | Legacy devices (old NAS, XP/2003) |
| 1 | **LLMNR / NetBIOS** disabled | Low | Legacy name-browsing apps |
| 1 | Admin accounts in **Protected Users** | Low | No NTLM / no delegation for those accounts |
| 2 | **LAPS** for local administrator passwords | Low–medium | Password retrieval process for helpdesk |
| 2 | **Process-creation auditing + Sysmon**, centralised in a SIEM with alert rules | Medium | Log volume / storage |
| 2 | **RunAsPPL** + **Credential Guard** | Low–medium | Incompatible third-party LSA plugins |
| 2 | RDP: disconnected-session timeout; ban DA logons on non-DCs | Low | Users lose unsaved work in abandoned sessions |
| 3 | **NTLM: audit → restrict** | High | Apps/scripts using IPs or legacy auth |
| 3 | Review dangerous ACLs found by BloodHound (GenericWrite, GenericAll, AddKeyCredentialLink, GPO rights) | Medium | Delegation model to redesign |
| 3 | Internal PKI for RDP/TLS certificates | Medium | Certificate lifecycle management |

## Other findings in the lab (out of the exercise's scope)

- GPOs **`C_DisableAV`** (antivirus disabled) and **`C_Updatedisable`** (Windows Update disabled) linked to the domain
- Self-signed RDP certificates accepted by users
- Windows Server **evaluation licences expired** (servers shutting down hourly): an availability risk

## What I would do next

- Write the SOC detection rules from chapter 03 in Elastic/Sigma format
- Run **PingCastle** on the domain and compare its score before and after hardening
- Replace the GPO-only approach with a hardening baseline (Microsoft Security Baselines / ANSSI recommendations for AD)

[⬅ 05 · Pass-the-Hash](05-pass-the-hash.md) · [README](../README.md) · [Troubleshooting ➡](99-troubleshooting.md)
