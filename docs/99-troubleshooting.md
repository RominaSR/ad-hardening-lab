# 99 · Troubleshooting

[⬅ README](../README.md)

Real problems met while building this lab, with their causes and fixes. Debugging is half the job.

---

## Wrong password on the lab accounts

**Symptom:** the passwords from the course documentation are rejected.
**Cause:** the appliance version differs from the documentation, and/or the keyboard layout differs. The VMs expect a French **AZERTY** keyboard: on a QWERTY host, `a`↔`q`, `z`↔`w` and symbols move.
**Fix:** type the password in the *username* field to see what really comes out; switch the layout with the language indicator (FRA/DEU…) on the logon screen; try every password listed in the various course documents.

---

## Windows Server shuts down by itself

![Unexpected shutdown](../images/troubleshooting/04-windc-license-shutdown.png)

**Cause:** the **evaluation licence** has expired; Windows Server then shuts down roughly every hour.
**Fix**, in an elevated `cmd`:
```
slmgr /dlv
slmgr /rearm
```
- `slmgr` is the *Software Licensing Manager*.
- `/dlv` displays detailed licence info, including the number of rearms left.
- `/rearm` resets the evaluation period (a limited number of times).

Then reboot.

---

## Kali lost its IP address

![eth0 with only an IPv6 link-local address](../images/troubleshooting/03-kali-no-ipv4.png)

**Cause:** Kali got its IP from pfSense via DHCP, as a **lease** (≈2 h, see `valid_lft` in `ip a`). The lease expired while pfSense was down, so `eth0` was left with no IPv4.
**Fix (static address, survives pfSense outages until reboot):**
```bash
ip addr add 192.168.11.64/24 dev eth0
```
- `ip addr add` adds an address.
- `dev eth0` selects the interface.

Remember that your attacker IP may change (it became `.65` later); update URLs accordingly.

---

## MultiRelay: `bin/` folder is empty

![MultiRelay asks for compiled helpers](../images/troubleshooting/01-multirelay-empty-bin.png)

**Cause:** MultiRelay uploads two small Windows programs to the target to run commands, and they are only shipped as C source.
**Fix:** compile them with MinGW, a compiler that builds Windows `.exe` files from Linux:
```bash
cd /root/Responder/tools
x86_64-w64-mingw32-gcc ./MultiRelay/bin/Runas.c -o ./MultiRelay/bin/Runas.exe -municode -lwtsapi32 -luserenv
x86_64-w64-mingw32-gcc ./MultiRelay/bin/Syssvc.c -o ./MultiRelay/bin/Syssvc.exe -municode
```
- `-o` is the output file.
- `-municode` makes it a Unicode Windows program.
- `-l…` links the Windows libraries for sessions and user profiles.

The "Crypto lib is not installed" warning can be ignored: it only prevents live hash dumping.

**Reading the shell:** a command name shown in **red** while typing means it doesn't exist (typo); **green** means it does. The number at the right of the prompt (`127 ✗`) is the **previous** command's exit code (0 = success, 127 = command not found).

---

## Responder: "Error starting TCP server on port …"

![Ports already in use](../images/troubleshooting/02-responder-ports-in-use.png)

**Cause:** a previous Responder instance is still running in the background.
**Fix:** `pkill -f Responder.py` (`pkill` kills processes by name; `-f` matches the full command line), then restart.

Also check the interface name: `eht0` ≠ `eth0` → `Interface not found`.

---

## Wrong case in a URL → 404

`http.server` on Linux is **case-sensitive**: `sysmon/Sysmon64.exe` → 404, `sysmon/sysmon64.exe` → 200. The URL root is the folder the server was started in, so don't repeat `/root/outils/` in the URL.

---

## BloodHound CE won't start / wrong version

![bloodhound.service failed, status=217/USER](../images/troubleshooting/05-bloodhound-ce-failure.png)

**Cause:** `apt install bloodhound` on a recent Kali installs **BloodHound CE** (PostgreSQL + API). On an older Kali its service fails (`217/USER`: the service account doesn't exist), and in any case `bloodhound-python` produces data for **BloodHound Legacy 4.x**, which CE cannot read.
**Fix:** use **BloodHound Legacy 4.3.1** with Neo4j 4.4:
```bash
cd /opt
wget https://github.com/SpecterOps/BloodHound-Legacy/releases/download/v4.3.1/BloodHound-linux-x64.zip
unzip BloodHound-linux-x64.zip
/opt/BloodHound-linux-x64/BloodHound --no-sandbox
```

---

## Neo4j: default password rejected

**Cause:** `bloodhound-start` (BloodHound CE) set a **random** Neo4j password; the Neo4j log shows *"Updating the initial password"*.
**Fix:** read it from the CE config file:
```bash
jq -r '.neo4j.secret' /etc/bhapi/bhapi.json
```
`jq` reads JSON; `.neo4j.secret` selects the `secret` field (= password) of the `neo4j` section; `-r` prints it without quotes.

Alternative (when the password still has to be changed):
```bash
cypher-shell -u neo4j -p neo4j -d system "ALTER CURRENT USER SET PASSWORD FROM 'neo4j' TO '<new>';"
```

---

## BloodHound: "No database found"

**Causes and fixes:**
1. **The Neo4j terminal was closed.** `neo4j console` *is* the running database. Use `neo4j start` (runs in the background) instead.
2. `localhost` resolved to IPv6 `::1` while Neo4j listens on IPv4: use `bolt://127.0.0.1:7687`.

---

## BloodHound shows `Users: 0` although data was imported

**Cause:** a display bug of the *Database Info* panel with BloodHound 4.3.1 + Neo4j 4.4.
**Check the real content with Cypher** (Neo4j Browser): `MATCH (n) RETURN labels(n), count(*)`. If the counts are right, ignore the panel: analysis queries work.

---

## Firefox tabs crash on Kali

**Cause:** a partial `apt` upgrade replaced system libraries (`libc6`) while Firefox was running, made worse by low VM memory.
**Fix:** use a separately installed Firefox (`/opt/firefox/firefox --no-remote -P Lab --safe-mode`), or reboot Kali and give it more RAM (≥ 6 GB with Neo4j + BloodHound).

[⬅ README](../README.md)
