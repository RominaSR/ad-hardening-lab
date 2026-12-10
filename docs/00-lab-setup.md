# 00 · Lab setup

[⬅ Back to README](../README.md) · Next: [01 · NTLM relay ➡](01-ntlm-relay-smb.md)

## 🎯 Goal

Build an **isolated** Active Directory lab where offensive tools can be run safely, then map the network before attacking anything.

## 1. The appliance

The ESD training appliance (`CyberdefenseV3.2.ova`, 34.2 GB) contains six VMs:

| VM | OS | RAM | Role |
|---|---|---|---|
| KALI | Kali Linux | 3 GB | Attacker workstation |
| PFSense | pfSense 2.4.5 (FreeBSD) | 0.5 GB | Firewall / router between the lab networks |
| WIN-DC | Windows Server 2016 | 2 GB | Domain Controller of `esdown.local` |
| WIN-APP | Windows Server 2016 | 2 GB | Application server (the main target) |
| WIN-DEV | Windows Server 2016 | 2 GB | Development server |
| W10 | Windows 10 | 2 GB | Workstation |

**Host requirements:** about 12 GB of RAM if all six run at once (plus 4 GB for the host), and up to 279 GB of disk. An Intel/AMD CPU is required: these VMs do not boot on Apple Silicon Macs.

**Import:**
1. Check the download is complete by comparing its fingerprint with the one published by the school:
   ```
   certutil -hashfile "CyberdefenseV3.2.ova" SHA256
   ```
   - `certutil` is a built-in Windows tool that can compute file hashes.
   - `-hashfile <file> SHA256` computes the file's SHA-256 fingerprint. A single missing byte changes the whole value, so a match proves the file is intact.
2. VirtualBox → *File → Import Appliance*. Choose a destination disk with enough space (an external SSD works well) and *Generate new MAC addresses for all network adapters*, which avoids address conflicts.
3. Take a **snapshot** of every VM immediately: it is your "reset" button.

## 2. ⚠️ Isolate the network first

As shipped, **PFSense (adapter 1) and KALI were attached to *Bridged Adapter***. Bridged mode connects a VM directly to the host's physical network, as if it were another device in your home. Poisoning tools such as Responder would then also attack your real computers and phones.

![pfSense adapter 1 bridged to the host Wi-Fi](../images/00-lab/01-pfsense-bridged-before.png)
![Kali bridged to the host Wi-Fi](../images/00-lab/02-kali-bridged-before.png)

**Fix, with all VMs powered off:**

| VM | Adapter | Before | After |
|---|---|---|---|
| KALI | 1 | Bridged | **Internal Network `LAN`** (same segment as the Windows servers) |
| KALI | 2 | (none) | **NAT**, *cable disconnected* by default (see below) |
| PFSense | 1 (WAN) | Bridged | **Internal Network `WAN`**, an empty network with no exit |
| PFSense | 2 / 3 | `LAN` / `WEB` | unchanged |
| WIN-DC, WIN-APP, WIN-DEV, W10 | 1 | Internal Network `LAN` | unchanged ✅ |

![The Windows VMs were already on the internal LAN network](../images/00-lab/03-vm-win-dc-internal-network.png)

**Network modes in one sentence each:**
- **Bridged**: the VM is a full member of your physical network. ❌ Never use it for an attack lab.
- **Internal network**: a private virtual switch between VMs only; even the host cannot see it.
- **NAT**: the VM reaches the Internet *through* the host, but devices on your home network cannot reach the VM, and broadcast traffic (what Responder relies on) does not leak out.

### Getting Internet on Kali only when needed

Some steps need a download (Sysinternals tools, BloodHound). Kali's adapter 2 (NAT) is kept **unplugged**, and plugged in only for downloads:

*VM window → Devices → Network → Adapter 2 → Connect Network Adapter*, then in Kali:
```bash
dhclient eth1
```
`dhclient` asks the NAT network's DHCP server (*Dynamic Host Configuration Protocol*, the service that hands out IP addresses) for an address on `eth1`, the NAT card.

**Golden rule:** cable plugged = downloads only; cable unplugged = every attack.

## 3. Boot order and addressing

Boot **pfSense first** (it is the router and the LAN DHCP server), then WIN-DC, WIN-APP and finally KALI.

![pfSense console: WAN has no address (isolated), LAN 192.168.11.254, WEB 172.16.10.254](../images/00-lab/04-pfsense-interfaces.png)

`Configuring WAN interface...` may hang for a minute or two at boot. pfSense is waiting for a DHCP answer that will never come on the empty `WAN` network. That is normal.

## 4. Map the network (black-box reconnaissance)

**Kali's own address:**
```bash
ip a
```
`ip` is Linux's network tool and `a` is short for *address*: it lists every interface and its IP. Look for `inet 192.168.11.x` on `eth0`.

![Kali got 192.168.11.64 from pfSense](../images/00-lab/05-kali-ip.png)

**Who is alive on the LAN?**
```bash
nmap -sn 192.168.11.0/24
```
- `nmap` is the reference network scanner.
- `-sn` (*no port scan*) only asks each address "are you alive?". It is fast and quiet.
- `192.168.11.0/24` covers the whole subnet, .1 to .254.

![Four hosts answer: .19, .20, .254 and Kali itself](../images/00-lab/06-nmap-discovery.png)

**Who are they?** SMB is the Windows file-sharing protocol, and Windows introduces itself when a conversation starts:
```bash
crackmapexec smb 192.168.11.0/24
```
- `crackmapexec` (successor: `netexec` / `nxc`) is a Swiss-army knife for Windows networks.
- `smb` opens an SMB session with every live host on TCP port 445.

![WIN-DC (.20) signing:True, WIN-APP (.19) signing:False](../images/00-lab/07-crackmapexec-smb-enum.png)

| Host | IP | Finding |
|---|---|---|
| WIN-DC | 192.168.11.20 | Domain Controller · `signing:True` · `SMBv1:True` |
| WIN-APP | 192.168.11.19 | **`signing:False`** ← relay target for chapter 01 · `SMBv1:True` |
| pfSense | 192.168.11.254 | Gateway (does not speak SMB) |
| KALI | 192.168.11.64 | Attacker |

📌 Two surprises compared with the course booklet: the real domain is **`esdown.local`** (not `esdown.fr`), and the lab passwords differ from those in the documentation. In a real engagement you never trust documentation blindly; you **enumerate**.

## 5. Before every exercise

- [ ] Snapshot every VM (e.g. `ex4-before-attack1`)
- [ ] `ip a show eth0` on Kali: if there is no IPv4, see [Troubleshooting](99-troubleshooting.md#kali-lost-its-ip-address)
- [ ] Kali's NAT cable unplugged
- [ ] If a Windows Server shuts down by itself, see [Troubleshooting](99-troubleshooting.md#windows-server-shuts-down-by-itself)

[⬅ Back to README](../README.md) · Next: [01 · NTLM relay ➡](01-ntlm-relay-smb.md)
