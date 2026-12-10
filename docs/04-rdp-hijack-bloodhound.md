# 04 · RDP session hijacking & attack-path analysis (BloodHound)

[⬅ 03 · WMI](03-wmi-lateral-movement.md) · [README](../README.md) · Next: [05 · Pass-the-Hash ➡](05-pass-the-hash.md)

**MITRE ATT&CK:** [T1563.002 · Remote Service Session Hijacking: RDP](https://attack.mitre.org/techniques/T1563/002/) · [T1087.002 · Account Discovery: Domain Account](https://attack.mitre.org/techniques/T1087/002/) · [T1033 · System Owner/User Discovery](https://attack.mitre.org/techniques/T1033/)

## 🎯 The idea

If an administrator closes a Remote Desktop window with the **X** instead of signing out, their session stays **alive in memory, "disconnected"**, with all their rights. Any **local administrator** of that server can, through the SYSTEM account, **step into that session without a password**.

**BloodHound** shows the attacker *where* such sessions are, and how to chain them into a path to Domain Admin.

```mermaid
flowchart LR
    D["DSIDIOUS<br/>(local admin, can RDP)"] -- CanRDP / AdminTo --> A["WIN-APP"]
    A -- HasSession --> AD["ADMINISTRATEUR"]
    AD -- MemberOf --> DA["ADMINS DU DOMAINE<br/>(Domain Admins)"]
```

## 📚 Key concepts

| Term | Meaning |
|---|---|
| **RDP** (*Remote Desktop Protocol*) | Windows remote desktop, TCP 3389 |
| **Disconnected session** | Session whose window was closed but which was never signed out: programs and credentials stay in memory |
| **SYSTEM** | Most privileged local account; Windows does not ask SYSTEM for the user's password when switching sessions |
| **PsExec** | Sysinternals tool that runs programs remotely or under another identity |
| **BloodHound** | Tool that models Active Directory as a graph to reveal attack paths |
| **Neo4j** / **Cypher** | Graph database used by BloodHound / its query language |
| **SID** (*Security Identifier*) | Unique ID of an account; the built-in Administrator always ends in **-500**, Domain Admins in **-512** |

## ① Attack: hijack the session

### 1. Leave a session behind (the bad habit)
On WIN-DC:
```
mstsc /v:192.168.11.19
```
`mstsc` is the Remote Desktop client, and `/v:` names the server. Log on as `ESDOWN\Administrateur`.

The certificate warning is normal in a lab: WIN-APP uses a **self-signed** certificate, not one issued by a trusted certificate authority. In a company this is itself an **audit finding** (users trained to click "Yes" are exposed to man-in-the-middle attacks); the fix is an internal PKI (*Public Key Infrastructure*).

![Self-signed RDP certificate warning](../images/04-rdp/01-rdp-certificate.png)

Then **close the window with the X**:

![Your remote session will be disconnected: programs keep running](../images/04-rdp/02-rdp-close-with-x.png)

### 2. The attacker arrives
On WIN-APP's console, log on as `ESDOWN\dsidious` (a local administrator). In an elevated `cmd`:
```
query user
```
`query user` lists the sessions on this machine.

**✅ PROOF:** `administrateur … ID 3 … Déco` (*Disc*): the Domain Admin's session is still there.

![query user: dsidious active, administrateur disconnected](../images/04-rdp/03-query-user-disconnected.png)

### 3. Become SYSTEM and take over
```
C:\Tools\PsExec64.exe -accepteula -s -i taskmgr
```
- `-accepteula` accepts the licence silently.
- `-s` runs the program as **SYSTEM**.
- `-i` makes it **interactive**, i.e. visible on your desktop.
- `taskmgr` is Task Manager.

In this SYSTEM Task Manager, go to the **Users** tab → right-click *Administrateur (Disconnected)* → **Connect**.

![Task Manager running as SYSTEM shows the disconnected session](../images/04-rdp/04-taskmgr-system.png)

**✅ PROOF:** you land on the Domain Admin's desktop **without typing a password**; `whoami` → `esdown\administrateur`.

![whoami inside the hijacked session](../images/04-rdp/05-PROOF-hijacked-session.png)

> 💡 Equivalent one-liner from a SYSTEM shell: `tscon 3 /dest:console` (3 = session ID from `query user`).

## ① bis: find the path with BloodHound (from Kali)

### 1. Collect (any domain user can read the directory)
```bash
mkdir -p /root/bh && cd /root/bh
bloodhound-python -d esdown.local -u dsidious -p '<password>' -dc WIN-DC.esdown.local -ns 192.168.11.20 -c All,LoggedOn --zip
```
- `-d`, `-u`, `-p` are the domain and **an ordinary user account**. Single quotes stop the shell from interpreting `!` or `$` in the password.
- `-dc` is the domain controller name, and `-ns 192.168.11.20` is the DNS server to use (the DC).
- `-c All,LoggedOn` collects everything **plus logged-on sessions** (the `HasSession` edges).
- `--zip` puts all the JSON files into one archive, easier to upload.

**✅ PROOF:** even before opening the GUI, the collector reveals that the SID ending in **-500** (built-in Domain Administrator) is logged on to **WIN-APP**.

![bloodhound-python: user ...-500 is logged in on WIN-APP](../images/04-rdp/06-bloodhound-python.png)

> ⚠️ `bloodhound-python` says *for BloodHound **LEGACY** (4.2 and 4.3)*. Its output is **not compatible with BloodHound CE**. See [Troubleshooting](99-troubleshooting.md#bloodhound-ce-wont-start--wrong-version).

### 2. Start Neo4j and BloodHound Legacy 4.3.1
```bash
neo4j start                                     # or `neo4j console`, and keep that terminal open
/opt/BloodHound-linux-x64/BloodHound --no-sandbox
```
- `neo4j start` runs the database in the background. With `neo4j console`, **closing that terminal stops the database** and BloodHound shows "No database found".
- `--no-sandbox` is required because Electron apps refuse to run as root without it.

Login: `bolt://localhost:7687` / `neo4j` / *your Neo4j password* (Bolt is Neo4j's binary protocol). Then **Upload Data** → the `.zip`.

> 💡 For readable screenshots: ⚙ *Settings* → **Node Label Display: Always Display** and **Edge Label Display: Always Display**.

### 3. Understand the data with Cypher (Neo4j Browser, `http://localhost:7474`)

**What is in the database?**
```cypher
MATCH (n) RETURN labels(n) AS type, count(*) AS total
```
- `MATCH (n)`: parentheses are a **node**; `n` is a variable; no condition = every node.
- `labels(n)` is the node's type (User, Computer…), and `count(*)` counts per type.

![24 users, 60 groups, 9 computers, 1 domain](../images/04-rdp/07-cypher-node-count.png)

**Who has a session where?**
```cypher
MATCH (c:Computer)-[:HasSession]->(u:User) RETURN c.name AS machine, u.name AS user
```
- `(c:Computer)` is a node labelled Computer.
- `-[:HasSession]->` is a **relationship** (square brackets) of type HasSession, with its direction.
- `c.name` reads a node **property**.

![WIN-APP has sessions from DSIDIOUS and ADMINISTRATEUR](../images/04-rdp/08-cypher-hassession.png)

**Shortest path from dsidious to Domain Admins:**
```cypher
MATCH p=shortestPath((u:User {name:'DSIDIOUS@ESDOWN.LOCAL'})-[*1..]->(g:Group))
WHERE g.objectid ENDS WITH '-512' RETURN p
```
`-[*1..]->` means one or more hops of any type. The `-512` filter targets Domain Admins **in any language** (here it is called *Admins du domaine*).

### 4. BloodHound's built-in analysis

**Analysis → Find Domain Admin Logons to non-Domain Controllers**

**✅ PROOF:** `WIN-APP —HasSession→ ADMINISTRATEUR —MemberOf→ ADMINS DU DOMAINE`.

![Domain Admin session on a non-DC server](../images/04-rdp/09-PROOF-bloodhound-da-logon.png)

**Analysis → Find Shortest Paths to Domain Admins** reveals the whole picture, including other weaknesses worth reporting:

![All shortest paths to Domain Admins](../images/04-rdp/10-bloodhound-paths-to-da.png)

| Edge seen | Meaning | Risk |
|---|---|---|
| ITADMIN —**GenericWrite**→ Admins du domaine | ITADMIN can modify the group, so it can add itself | Direct escalation |
| Opérateurs de compte —**GenericAll**→ … | Full control over the object | Escalation |
| Administrateurs clés —**AddKeyCredentialLink**→ … | Can add a key to an account and authenticate as it (*Shadow Credentials*) | Escalation |
| GPOs —**GPLink**→ ESDOWN.LOCAL | Whoever can edit a domain-linked GPO controls every machine | Sensitive ACLs |

> 💡 Click any edge → **Help** → *Info / Abuse / Opsec*: BloodHound's built-in explanations are an excellent way to learn.

## ② Hardening: GPO `Hardening-RDP`

*Computer Configuration → Policies → Administrative Templates → Windows Components → Remote Desktop Services → Remote Desktop Session Host → Session Time Limits*

| English | French | Value |
|---|---|---|
| Set time limit for disconnected sessions | Définir le délai d'expiration des sessions déconnectées | Enabled · **1 minute** |

![Disconnected sessions ended after 1 minute](../images/04-rdp/11-gpo-disconnected-sessions.png)

Then `gpupdate /force` on WIN-APP.

## ③ Verification

1. RDP from WIN-DC as Administrateur → close with the **X** → `query user` on WIN-APP right away: the session shows as *Disc*.
2. Wait **2 minutes** → `query user` again.

**✅ PROOF:** only `dsidious` remains. The abandoned Domain Admin session was ended automatically, so there is nothing left to hijack or to enumerate.

![Administrateur session gone](../images/04-rdp/12-PROOF-no-more-session.png)

A fresh `bloodhound-python` collection should return **nothing** for *Find Domain Admin Logons to non-Domain Controllers*.

## 🔍 Detection

- Event **4778** (*session reconnected*) where the reconnecting session belongs to a different user
- `tscon.exe` or `taskmgr.exe` launched as SYSTEM (event 4688 / Sysmon 1, parent `PSEXESVC.exe`)
- Event **7045** / Sysmon 6: installation of the `PSEXESVC` service

## 💡 Lessons

- The GPO is a **safety net**. The real control is **tiering**: Domain Admin accounts only log on to Tier-0 assets (DCs, admin workstations), never to application servers.
- Train admins to **sign out**, and monitor *"Domain Admin logons to non-DCs"*: it is one of the first queries an auditor runs.
- BloodHound is used by both attackers and defenders. Running it regularly on your own domain is one of the best ways to find privilege paths before someone else does.

[⬅ 03 · WMI](03-wmi-lateral-movement.md) · [README](../README.md) · Next: [05 · Pass-the-Hash ➡](05-pass-the-hash.md)
