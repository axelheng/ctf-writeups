# HTB Academy — Footprinting Hard: NIXHARD

> **Scope:** Authorized HTB training lab.  
> **Target:** `10.129.202.20` (`NIXHARD`)  
> **Objective:** “Enumerate the server carefully and find the username `HTB` and its password. Then, submit HTB's password as the answer.”  
> **Evidence limitation:** The output of `SELECT * FROM users;` was not shared. This write-up does **not** invent the final `HTB` password or claim it was verified.  
> **Redaction:** Recovered credentials and SSH private-key material are omitted.

## 1. Executive summary

This lab demonstrated credential chaining across several services:

```text
TCP/UDP discovery
    └─ SNMP (UDP 161) → discoverable community string
         └─ Host Resources MIB → Tom's recovery-script arguments
              └─ IMAPS (TCP 993) → Tom's mailbox
                   └─ INBOX message → SSH private key
                        └─ SSH (TCP 22) → shell as tom
                             └─ Local MySQL (127.0.0.1:3306)
                                  └─ Password-based MySQL login as tom
                                       └─ users database → users table
```

The pivotal mistake was initially trying MySQL **without** the already-recovered password, then pursuing unrelated leads. The successful MySQL connection used `mysql -u tom -p` and the credential previously exposed through SNMP.

## 2. Initial TCP enumeration

```bash
nmap -sS -p- -T4 --min-rate 3000 -Pn 10.129.202.20
nmap -Pn -sV -sC -p 22,110,143,993,995 10.129.202.20
```

| TCP port | Service | Finding |
|---|---|---|
| 22 | SSH | OpenSSH 8.2p1 Ubuntu 4ubuntu0.3 |
| 110 | POP3 | Dovecot; STARTTLS supported |
| 143 | IMAP | Dovecot; STARTTLS supported |
| 993 | IMAPS | Dovecot over TLS |
| 995 | POP3S | Dovecot over TLS |

The certificate identified the host as `NIXHARD`. The certificate was self-signed; this is a trust issue, not proof of an authentication bypass.

### SSH enumeration

```bash
nmap -Pn -p 22 -sV --script=ssh-auth-methods,ssh2-enum-algos,ssh-hostkey 10.129.202.20
```

The server advertised `publickey` and `password` authentication. Modern SSH ciphers and key exchanges were available, alongside legacy `ssh-rsa` and HMAC-SHA1 options. None of these findings by itself established an exploitable vulnerability.

### TLS enumeration

```bash
nmap -Pn -sV -p 993,995 --script=ssl-enum-ciphers,ssl-cert 10.129.202.20
```

TLS 1.2 and 1.3 were supported, with AES-GCM and ChaCha20-Poly1305 available. Some legacy TLS 1.2 CBC suites were enabled. Nmap rated the enumerated suites `A`; that is not a blanket security guarantee.

## 3. UDP discovery: the breakthrough

```bash
sudo nmap -sU -Pn --top-ports 20 --reason 10.129.202.20
```

Key result:

```text
161/udp open snmp
68/udp  open|filtered dhcpc
```

`open` on UDP 161 reflected an SNMP response; `open|filtered` on UDP 68 was inconclusive. A full TCP scan does **not** include UDP services.

## 4. SNMP enumeration

### Community discovery

On Kali, SecLists was installed under `/usr/share/seclists`, not the `/opt/useful/seclists` path from some tutorials.

```bash
onesixtyone -c /usr/share/seclists/Discovery/SNMP/snmp.txt 10.129.202.20
```

Result: community string **`backup`** was accepted, and the host reported Linux `NIXHARD`, kernel `5.4.0-90-generic`.

### System MIB

```bash
snmpwalk -v2c -c backup -On 10.129.202.20 1.3.6.1.2.1.1
```

| Object | Finding |
|---|---|
| `sysDescr` | Linux NIXHARD, 5.4.0-90-generic |
| `sysContact` | `Admin <tech@inlanefreight.htb>` |
| `sysName` | `NIXHARD` |
| `sysLocation` | `Inlanefreight` |

### Host Resources MIB: recovery-operation disclosure

```bash
snmpwalk -v2c -c backup -On 10.129.202.20 1.3.6.1.2.1.25.1
```

The walk exposed entries under the **Host Resources MIB's `hrSystemInitialLoad`** area (`1.3.6.1.2.1.25.1.7`), including:

```text
/opt/tom-recovery.sh
tom [REDACTED_CREDENTIAL]
```

The output also included `chpasswd` errors indicating an attempted password change failed. That failure did not prove the disclosed credential was invalid: it later authenticated to IMAP and MySQL.

Inspection of the script after SSH access showed:

```bash
#!/bin/bash
echo $1:$2 | chpasswd
```

`$1` and `$2` are positional arguments, apparently username and password. The script attempts to **set** a password; it does not retrieve one from `/etc/shadow` or a backup database. Its arguments were exposed by SNMP management metadata.

### Why the OID worked

An OID is a hierarchical address for a management object. `snmpwalk` traverses accessible descendants automatically; it is not necessary to know the exact leaf OID beforehand.

```text
1.3.6.1.2.1       mib-2
├── 1             system
├── 2             interfaces
└── 25            host resources
    └── 1         hrSystem
        └── 7     hrSystemInitialLoad
```

The initial `braa` walk stopped with `The oids in walk are not increasing!`, apparently after a repeated OID. A narrower Net-SNMP `snmpwalk` completed successfully. This is not, on its own, evidence of an exploitable flaw.

## 5. IMAP: from SNMP credential to mailbox

### Connect and enumerate

```bash
openssl s_client -connect 10.129.202.20:993 -crlf -quiet
```

Example IMAP commands (replace placeholders with authorized credentials):

```text
a1 CAPABILITY
a2 ID NIL
a3 LOGIN "tom" "<REDACTED_PASSWORD>"
a4 LIST "" "*"
a5 STATUS "INBOX" (MESSAGES UNSEEN)
a6 EXAMINE INBOX
a7 FETCH 1 (UID FLAGS)
a8 LOGOUT
```

The server identified itself as Dovecot and supported `AUTH=PLAIN`. The IMAPS connection was encrypted with TLS; SASL PLAIN does not mean the credential was sent in cleartext over the network.

Mailbox inventory:

| Mailbox | Messages | Unread |
|---|---:|---:|
| INBOX | 1 | 0 |
| Notes | 0 | 0 |
| Meetings | 0 | 0 |
| Important | 0 | 0 |

`EXAMINE INBOX` selected the mailbox in **read-only** mode. `FETCH 1 (UID FLAGS)` returned `UID 1 FLAGS (\\Seen)`, meaning message 1 was marked as read; it did not retrieve its body.

The INBOX message had subject `KEY` and contained Tom's OpenSSH private key. The key material is intentionally not reproduced here.

### Maildir interpretation after SSH access

Tom's mail storage used `/home/tom/Maildir`:

```text
Maildir/
├── cur/                existing messages
├── new/                newly delivered messages
├── tmp/                temporary delivery files
├── .Important/
├── .Meetings/
├── .Notes/
├── dovecot-uidlist
└── dovecot.index.*
```

Entries such as `3 V1636509062 N1 G...` in `dovecot-uidlist` are format/version, UIDVALIDITY, next UID, and mailbox GUID metadata — **not usernames, passwords, or password hashes**.

## 6. SSH foothold and local findings

Tom's recovered SSH key allowed a successful SSH session. For an authorized key, the general syntax is:

```bash
chmod 600 /path/to/id_rsa
ssh -i /path/to/id_rsa tom@TARGET
```

Confirmed identity:

```text
uid=1002(tom) gid=1002(tom) groups=1002(tom),119(mysql)
```

`sudo -l` denied sudo privileges, and `/root` was inaccessible. `/etc/passwd` listed interactive users `ubuntu`, `cry0l1t3`, and `tom`; it did **not** list `HTB`. This does not rule out a MySQL or application-level account named `HTB`.

The SMTP envelope recipient `bob@inlanefreight.htb` differed from the message header recipient `tom@inlanefreight.htb`. This can occur with aliases, forwarding, or other routing; an SSH password prompt for `bob` did not prove that a Linux account existed. `getent passwd bob` returned no account.

## 7. MySQL: the actual next step

Tom belonged to the Linux `mysql` group. This alone did not grant MySQL login rights or access to the data directory (`/var/lib/mysql` was mode `0700`, owned by `mysql`).

```bash
ps aux | grep -E '[m]ysqld|[m]ariadbd'
mysql --version
ss -lnt | grep 3306
ls -l /run/mysqld/
```

Findings:

- MySQL **8.0.27** running as the `mysql` service account.
- SQL protocol bound to `127.0.0.1:3306`.
- MySQL X Protocol bound to `127.0.0.1:33060`.
- Unix sockets existed under `/run/mysqld/`.

The loopback binding explains why external scanning of `10.129.202.20` did not reveal MySQL.

### The failed attempt

```bash
mysql --protocol=SOCKET -u tom
```

This did not supply Tom's known password. Treating its failure as a reason to abandon MySQL was the largest reasoning mistake.

### The successful attempt

```bash
mysql -u tom -p
```

Entering the previously recovered credential led to the MySQL monitor.

### Database enumeration

```sql
SHOW DATABASES;
USE users;
SHOW TABLES;
SELECT * FROM users;
```

The `SHOW DATABASES` output included:

```text
information_schema
mysql
performance_schema
sys
users
```

The `users` database contained a table named `users`. The transcript ends immediately after `SELECT * FROM users;`; the resulting rows were **not provided**. Therefore, the `HTB` account's password is not documented or claimed as verified here.

## 8. SNMP OID cheat sheet

| OID prefix | Category | Typical information |
|---|---|---|
| `1.3.6.1.2.1.1` | System | Hostname, description, uptime, contact |
| `1.3.6.1.2.1.2` | Interfaces | Interface inventory and counters |
| `1.3.6.1.2.1.4` | IP | IP statistics and configuration |
| `1.3.6.1.2.1.6` | TCP | TCP statistics |
| `1.3.6.1.2.1.7` | UDP | UDP statistics |
| `1.3.6.1.2.1.25.1` | Host system | Boot, uptime, initial-load information |
| `1.3.6.1.2.1.25.2` | Storage | Disks, memory, storage inventory |
| `1.3.6.1.2.1.25.3` | Devices | Device and processor inventory |
| `1.3.6.1.2.1.25.4` | Running software | Process inventory, potentially sensitive arguments |
| `1.3.6.1.2.1.25.5` | Software performance | Process resource statistics |
| `1.3.6.1.2.1.25.6` | Installed software | Software inventory |
| `1.3.6.1.4.1.2021` | UCD-SNMP | Net-SNMP system metrics |
| `1.3.6.1.4.1.8072` | NET-SNMP | Implementation-specific objects |

Helpful local MIB tools:

```bash
snmptranslate -On SNMPv2-MIB::sysName.0
snmptranslate -Td SNMPv2-MIB::sysName
snmptranslate -Tp -IR hrSystem
```

References: [RFC 1213 (MIB-II)](https://www.rfc-editor.org/rfc/rfc1213) and [RFC 2790 (Host Resources MIB)](https://www.rfc-editor.org/rfc/rfc2790).

## 9. Quick command cheat sheet

| Purpose | Command |
|---|---|
| Full TCP scan | `nmap -sS -p- -Pn TARGET` |
| Service detection | `nmap -Pn -sV -sC -p PORTS TARGET` |
| Common UDP ports | `sudo nmap -sU -Pn --top-ports 20 TARGET` |
| SSH NSE | `nmap -Pn -p 22 --script=ssh-auth-methods,ssh2-enum-algos,ssh-hostkey TARGET` |
| TLS ciphers | `nmap -Pn -p 993,995 --script=ssl-enum-ciphers,ssl-cert TARGET` |
| SNMP system walk | `snmpwalk -v2c -c COMMUNITY -On TARGET 1.3.6.1.2.1.1` |
| SNMP host system walk | `snmpwalk -v2c -c COMMUNITY -On TARGET 1.3.6.1.2.1.25.1` |
| IMAPS connection | `openssl s_client -connect TARGET:993 -crlf -quiet` |
| SSH key login | `ssh -i /path/to/id_rsa USER@TARGET` |
| Identity and groups | `id; groups` |
| Local listeners | `ss -lnt` |
| MySQL login with password prompt | `mysql -u USER -p` |
| MySQL inventory | `SHOW DATABASES;`, `USE DB;`, `SHOW TABLES;` |

### IMAP vs POP3 command reminders

| Task | IMAP (993) | POP3 (995) |
|---|---|---|
| Capabilities | `a1 CAPABILITY` | `CAPA` |
| Login | `a2 LOGIN "USER" "PASS"` | `USER USER`, then `PASS PASS` |
| Mailbox listing | `a3 LIST "" "*"` | No equivalent mailbox listing |
| Mailbox counts | `a4 STATUS "INBOX" (MESSAGES UNSEEN)` | `STAT` after authentication |
| Open mailbox | `a5 EXAMINE INBOX` | POP3 has a single maildrop model |
| Exit | `a6 LOGOUT` | `QUIT` |

IMAP commands need tags (`a1`, `a2`, etc.). `EXAMINE` selects a mailbox read-only; `SELECT` selects it read-write when permitted.

## 10. What went wrong and how to avoid it

| Mistake | Why it failed or misled | Better approach |
|---|---|---|
| Nmap reported host down | Host-discovery probes did not get a response | Use `-Pn` when reachability is established |
| `--script ssh-auth-methods, ssh2-enum-algos` | Spaces caused extra words to be parsed as targets | `--script=ssh-auth-methods,ssh2-enum-algos` |
| POP3 commands used on IMAP (and vice versa) | Different protocols and command grammars | Identify protocol; use IMAP tags and correct arguments |
| `STATUS` before IMAP login | New connections start unauthenticated | Authenticate first, then query mailboxes |
| `a1 LIST` and `a2 STATUS INBOX` | Missing mandatory arguments | `LIST "" "*"`; `STATUS "INBOX" (MESSAGES UNSEEN)` |
| `SELECT INBOX` | Missing IMAP tag | `a6 EXAMINE INBOX` or `a6 SELECT INBOX` |
| Wrong SecLists path | Tutorial path did not match Kali | Check `/usr/share/seclists` with `find` or `ls` |
| `locate` failed | `plocate` database absent | `sudo updatedb` or use `find` |
| APT 503 on default mirror | Repository endpoint unavailable | Switch to a working official Kali mirror |
| Mirror HTTPS verification failed | TLS trust issue | Diagnose certificates or use signed HTTP APT mirror; never disable APT signature verification |
| `braa` non-increasing OIDs | Walk stopped after repeated OID | Retry narrower subtree with `snmpwalk` |
| `ssh bob@TARGET id_rsa` | `id_rsa` interpreted as a remote command | Use `ssh -i /path/to/id_rsa USER@TARGET` |
| Bob SSH password prompt interpreted as valid user | SSH may prompt for nonexistent accounts | Verify account evidence; don't infer existence from prompts |
| Dovecot GUIDs mistaken for passwords | Mailbox metadata resembles opaque secrets | Learn `dovecot-uidlist` fields |
| Focus on `/var/backups` and generic services | Filename/role assumptions replaced direct evidence | Revisit confirmed credential and service findings |
| MySQL attempted without `-p` | Known password was never tested | Distinguish passwordless failure from password-authentication failure |

### APT mirror troubleshooting notes

This Kali image used `/etc/apt/sources.list.d/kali.sources` (Deb822 format), **not** `/etc/apt/sources.list`.

```bash
ls -lah /etc/apt/sources.list.d/
cat /etc/apt/sources.list.d/kali.sources
sudo cp /etc/apt/sources.list.d/kali.sources /etc/apt/sources.list.d/kali.sources.bak
```

The lab installation succeeded after selecting a working mirror and running `sudo apt update && sudo apt install seclists`. Keep the `Signed-By` archive-keyring setting intact. Prefer a correctly verified HTTPS mirror when available.

## 11. Key lessons

1. **Enumerate TCP and UDP:** SNMP was invisible to the full TCP scan.
2. **Understand protocol syntax:** IMAP states, tags, and arguments matter.
3. **Use MIB documentation:** OID subtrees are standardized; `snmpwalk` handles traversal.
4. **Recognize credential disclosure:** SNMP configuration arguments can contain secrets.
5. **Treat credentials as reusable evidence, not assumptions:** Check known, authorized accounts against relevant services, but avoid indiscriminate credential spraying.
6. **Look for loopback-only services after foothold:** MySQL was bound to `127.0.0.1`.
7. **Different identity stores exist:** A MySQL or application user need not appear in `/etc/passwd`.
8. **Investigate failed commands precisely:** No-password MySQL login failure is not proof that a known password fails.
9. **Avoid rabbit holes:** Favor evidence that directly advances the stated lab objective.
10. **Document uncertainty:** Don't claim the `HTB` password was obtained until the final query result is actually observed.

## 12. Security implications and defensive recommendations

- Restrict SNMP management access to trusted hosts and use SNMPv3 authentication/encryption where feasible.
- Never store passwords in command-line arguments or management operation definitions.
- Rotate exposed passwords and private keys; avoid emailing unprotected private keys.
- Use distinct credentials across services and minimize database privileges.
- Protect local account backups and ensure management interfaces expose only necessary information.
- Treat a self-signed TLS certificate as a trust-validation concern, not as proof of a service exploit.

## 13. Final reflection

The lab's central theme was **credential chaining**: SNMP management information exposed Tom's credential, IMAP exposed his SSH private key, SSH provided local access, and the same recovered password authenticated to a localhost-only MySQL service.

The biggest improvement for future labs is to maintain a short evidence ledger: *service → finding → credential → verified access → next hypothesis*. Before launching another enumeration tool, revisit the findings already confirmed.

**Final verification pending in this transcript:** Inspect the result of `SELECT * FROM users;` and record only the requested `HTB` account outcome, without sharing unrelated credentials.
