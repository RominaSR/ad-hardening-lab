# 01 · NTLM relay over SMB

[⬅ Lab setup](00-lab-setup.md) · [README](../README.md) · Next: [02 · LSASS dump ➡](02-lsass-dump.md)

**MITRE ATT&CK:** [T1557.001 · LLMNR/NBT-NS Poisoning and SMB Relay](https://attack.mitre.org/techniques/T1557/001/)

## 🎯 The idea

An administrator on WIN-DC mistypes a share name (`\\SRVUNAMED`). DNS cannot resolve it, so Windows **shouts the question to the whole network**. The attacker answers "that's me!", receives the administrator's authentication, and **forwards it live** to another server, WIN-APP, which accepts it because it does not require SMB signing.

```mermaid
sequenceDiagram
    participant DC as WIN-DC (victim)
    participant K as KALI (attacker)
    participant APP as WIN-APP (target)
    DC->>DC: DNS: "SRVUNAMED"? → not found
    DC-->>K: LLMNR / NBT-NS broadcast: "who is SRVUNAMED?"
    K-->>DC: Responder: "it's me, 192.168.11.64"
    DC->>K: NTLM authentication (Administrateur)
    K->>APP: MultiRelay forwards the same authentication
    APP-->>K: Accepted (signing not required) → SYSTEM shell
```

The attacker **never learns the password**. It only replays a live authentication, like a fake card reader that transmits your badge signal to another door in real time.

## 📚 Key concepts

| Term | Meaning |
|---|---|
| **SMB** (*Server Message Block*) | Windows file and printer sharing protocol, TCP port 445 |
| **NTLM** (*NT LAN Manager*) | Legacy Windows challenge/response authentication protocol |
| **LLMNR** (*Link-Local Multicast Name Resolution*) / **NBT-NS** (*NetBIOS Name Service*) | Fallback name-resolution protocols that ask the whole local network when DNS fails |
| **Poisoning** | Answering those broadcast questions with a lie |
| **Relay** | Forwarding a captured authentication to a different server in real time |
| **SMB signing** | Each SMB packet is signed with a key bound to the original session; a relayed authentication cannot produce valid signatures |
| **SMBv1** | First version of SMB, obsolete and insecure (exploited by WannaCry) |

## ① Attack

**Prerequisite:** the target must have `signing:False` (confirmed in [Lab setup](00-lab-setup.md#4-map-the-network-black-box-reconnaissance)).

### 1. Configure Responder

Responder must only **poison** names and leave SMB (445) and HTTP (80) free for the relay tool:
```bash
nano /root/Responder/Responder.conf
```
Set `SMB = Off` and `HTTP = Off`. (`nano` is a simple terminal text editor: `Ctrl+O` saves, `Ctrl+X` quits.)

![Responder.conf with SMB and HTTP off](../images/01-relay/01-responder-conf.png)

### 2. Terminal 1: start the poisoner
```bash
cd /root/Responder
python3 Responder.py -I eth0 -v
```
- `-I eth0` is the interface to listen on (the LAN).
- `-v` is verbose mode: it shows every event.

![Poisoners LLMNR / NBT-NS / MDNS ON, SMB and HTTP servers OFF](../images/01-relay/02-responder-running.png)

### 3. Terminal 2: start the relay
```bash
python3 /root/Responder/tools/MultiRelay.py -t 192.168.11.19 -u ALL
```
- `-t 192.168.11.19` is the target the authentication is forwarded to (WIN-APP).
- `-u ALL` relays any user.

> 💡 The first time, MultiRelay may complain that `MultiRelay/bin/` is empty. See [Troubleshooting](99-troubleshooting.md#multirelay-bin-folder-is-empty).

![MultiRelay fingerprints its target: SMB signing False, WIN-APP, ESDOWN domain](../images/01-relay/03-multirelay-ready.png)

### 4. The bait: a typo on WIN-DC

Logged on to WIN-DC as `ESDOWN\Administrateur`, type a non-existent share in File Explorer:
```
\\SRVUNAMED
```
![The mistyped share name](../images/01-relay/04-windc-bait.png)

### 5. Result

Responder poisons both protocols:

![LLMNR and NBT-NS poisoned answers sent to 192.168.11.20](../images/01-relay/05-responder-poisoning.png)

MultiRelay receives the NTLMv2 authentication from WIN-DC, forwards it, and gets in:

![Relay chain: hash received, Administrateur whitelisted, admin rights on C$, authenticated](../images/01-relay/06-multirelay-relay-success.png)

**✅ PROOF:** commands now run as **SYSTEM** on WIN-APP. (`autorite nt\systme` is the French *autorité NT\système*, with the accents dropped by the terminal.)

![whoami on WIN-APP returns NT AUTHORITY\SYSTEM](../images/01-relay/07-PROOF-whoami-system.png)

## ② Hardening

Two independent layers: **(a)** stop the poisoning, **(b)** make relaying useless.

### a) GPO `Hardening-SMB` (on WIN-DC, linked to the domain)

`gpmc.msc` → right-click `esdown.local` → *Create a GPO in this domain, and Link it here* → `Hardening-SMB` → *Edit*:

**SMB signing:** *Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options*

| English | French (screenshots) | Value |
|---|---|---|
| Microsoft network server: Digitally sign communications (always) | Serveur réseau Microsoft : communications signées numériquement (toujours) | Enabled |
| Microsoft network client: Digitally sign communications (always) | Client réseau Microsoft : communications signées numériquement (toujours) | Enabled |

![Server-side signing](../images/01-relay/08-gpo-smb-signing-server.png)
![Client-side signing](../images/01-relay/09-gpo-smb-signing-client.png)

**LLMNR:** *Computer Configuration → Policies → Administrative Templates → Network → DNS Client*

| English | French | Value |
|---|---|---|
| Turn off multicast name resolution | Désactiver la résolution de noms multidiffusion | **Enabled** (= LLMNR off) |

![LLMNR disabled](../images/01-relay/10-gpo-llmnr.png)

### b) NetBIOS and SMBv1: on each machine (WIN-DC and WIN-APP)

There is no simple GPO setting for NetBIOS over TCP/IP, so use PowerShell (as administrator):
```powershell
Get-CimInstance Win32_NetworkAdapterConfiguration -Filter "IPEnabled=true" | Invoke-CimMethod -MethodName SetTcpipNetbios -Arguments @{TcpipNetbiosOptions=2}
```
- `Get-CimInstance Win32_NetworkAdapterConfiguration` reads the network adapter configuration.
- `-Filter "IPEnabled=true"` keeps only the adapters that have an IP.
- `|` passes the result to the next command.
- `SetTcpipNetbios … TcpipNetbiosOptions=2` sets 0 = default (via DHCP), 1 = enabled, **2 = disabled**.

```powershell
Set-SmbServerConfiguration -EnableSMB1Protocol $false -Force
```
This turns off the SMBv1 server. `-Force` skips the confirmation prompt.

```powershell
gpupdate /force
```
This applies GPOs immediately instead of waiting for the ~90-minute refresh cycle.

![ReturnValue 0 = success](../images/01-relay/11-netbios-smbv1-off.png)

Check that the GPO is applied with `gpresult /r` (summary of applied GPOs):

![Hardening-SMB in the list of applied GPOs](../images/01-relay/12-gpresult.png)

## ③ Verification

```bash
crackmapexec smb 192.168.11.0/24
```
**✅ PROOF:** WIN-APP now shows `signing:True` and `SMBv1:False`.

![signing:True, SMBv1:False on both servers](../images/01-relay/13-PROOF-signing-true.png)

> 💡 The OS string changed from *Windows Server 2016 Datacenter Evaluation* to *Windows 10.0 Build 14393*. SMBv1 used to leak the full product name; without it the tool only sees the kernel version. Disabling SMBv1 also **reduces information disclosure**.

Replay the whole attack with a new name (`\\SRVUNAMED3`; Windows caches names it already failed to resolve):

![Windows gives up without broadcasting](../images/01-relay/14-windc-name-not-found.png)

**✅ PROOF:** Responder receives **no question at all**: there is nothing left to poison. MultiRelay never connects.

![Responder listening, no poisoned answer](../images/01-relay/15-PROOF-responder-silent.png)

## 🔍 Detection

- Sudden LLMNR/NBT-NS answers coming from a workstation that is not a DNS server
- Event **4624** (logon) with logon type 3 and an NTLM package, coming from an unexpected source IP
- IDS rules on LLMNR (UDP 5355) and NBT-NS (UDP 137) responses

## 💡 Lessons

- **Defence in depth:** even if an attacker finds another way to coerce an authentication (PetitPotam, printer bug…), SMB signing still breaks the relay.
- **Side effects to plan for in production:** SMB signing costs some performance on very busy file servers; LLMNR/NetBIOS removal can break very old applications that rely on network browsing. Audit before enforcing.
- An alternative modern relay tool: `impacket-ntlmrelayx -t smb://192.168.11.19 -smb2support`.

[⬅ Lab setup](00-lab-setup.md) · [README](../README.md) · Next: [02 · LSASS dump ➡](02-lsass-dump.md)
