# Project 4: Network Discovery and Port Scanning with Nmap

![Kali Linux](https://img.shields.io/badge/Kali-Linux-blue) ![Nmap](https://img.shields.io/badge/Tool-Nmap_7.99-4682B4) ![Wireshark](https://img.shields.io/badge/Tool-Wireshark-1679A7) ![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Objective
Use Nmap to discover live hosts on a network, find open ports, identify the services, versions and operating system behind them, and run Nmap scripts. Then compare how a **SYN scan** and a **connect scan** look on the wire in Wireshark, and what the **target machine itself logs** when it is scanned.

> **Full step-by-step report:** see [WRITEUP.md](WRITEUP.md).

## Lab Environment

| Item | Details |
|---|---|
| Hypervisor | Oracle VirtualBox, NAT Network `10.0.0.0/24` |
| Scanner | Kali Linux, `10.0.0.3`, MAC `08:00:27:5a:87:bc` |
| Target | Kali Linux (clone), `10.0.0.5`, MAC `08:00:27:2b:8c:92` |
| Tools | Nmap 7.99, Wireshark, `ssh-keyscan`, `journalctl` |
| Services started on the target | OpenSSH (port 22), Apache (port 80), a small Python web server (port 8080) |

> All scans were run only against my own lab machines. Never scan systems you do not own or have written permission to test.

---

## 1. Host Discovery

```
nmap -sn 10.0.0.0/24 -oN discovery.txt
```

| Host | MAC address / vendor | Role |
|---|---|---|
| `10.0.0.1` | `52:54:00:12:35:00` (QEMU virtual NIC) | NAT gateway |
| `10.0.0.2` | `08:00:27:2D:F6:82` (VirtualBox virtual NIC) | VirtualBox DHCP server |
| `10.0.0.5` | `08:00:27:2B:8C:92` (VirtualBox virtual NIC) | Target VM |
| `10.0.0.3` | none shown | The scanner itself |

**Findings**
- 256 addresses scanned, **4 hosts up**, in about 3 seconds.
- On the local subnet Nmap discovers hosts with **ARP requests**, which is why MAC addresses and vendors are listed. In Wireshark the sweep appears as a burst of "Who has 10.0.0.x?" requests with replies only from the four live hosts. This is the same protocol analysed in Project 2.
- After the sweep, Wireshark also shows DNS queries from the scanner to the router, consistent with Nmap's default reverse-DNS lookups for live hosts (`-n` turns them off).

![Starting the lab: the scanner VM (right) re-adds its address and route, while the target VM (left, "Clone") starts SSH, Apache and the Python server. The host desktop is blacked out.](screenshots/01-lab-setup-two-vms.jpg)
*Starting the lab: the scanner VM (right) re-adds its address and route, while the target VM (left, "Clone") starts SSH, Apache and the Python server. The host desktop is blacked out.*

![Preparing the project: the `~/project4` working folder, and Wireshark started from the terminal.](screenshots/02-project-folder-and-wireshark.jpg)
*Preparing the project: the `~/project4` working folder, and Wireshark started from the terminal.*

![Host discovery: `nmap -sn 10.0.0.0/24` finds 4 hosts in about 3 seconds, while Wireshark shows the burst of ARP requests that Nmap sent.](screenshots/03-ping-sweep-and-arp-burst.jpg)
*Host discovery: `nmap -sn 10.0.0.0/24` finds 4 hosts in about 3 seconds, while Wireshark shows the burst of ARP requests that Nmap sent.*

---

## 2. Port Scanning

| Command | Result | Time |
|---|---|---|
| `nmap 10.0.0.5` | 3 open, 997 closed (top 1000 ports) | 0.74 s |
| `nmap -p- 10.0.0.5` | 3 open, 65,532 closed (all ports) | 28.24 s |
| `nmap -p 22,80,8080 10.0.0.5` | all 3 open | 0.63 s |

| Port | State | Service (as labelled by Nmap) |
|---|---|---|
| 22/tcp | open | ssh |
| 80/tcp | open | http |
| 8080/tcp | open | http-proxy (a guess based on the port number) |

**Findings**
- Every other port reported `closed (reset)`: the host answered with a TCP reset, so it is reachable and nothing is listening there. A firewall silently dropping packets would show as `filtered` instead.
- Scanning all 65,535 ports took about 38 times longer than the default scan, which shows the trade-off between coverage and speed.

![Port scans of the target: `nmap 10.0.0.5` (top 1000 ports), `nmap -p- 10.0.0.5` (all 65,535 ports) and `nmap -p 22,80,8080 10.0.0.5`.](screenshots/04-port-scan-results.jpg)
*Port scans of the target: `nmap 10.0.0.5` (top 1000 ports), `nmap -p- 10.0.0.5` (all 65,535 ports) and `nmap -p 22,80,8080 10.0.0.5`.*

---

## 3. Service, Version and OS Detection

```
nmap -sV 10.0.0.5
sudo nmap -O 10.0.0.5
sudo nmap -A -oN nmap-A.txt 10.0.0.5
nmap -sV -oA project4-scan 10.0.0.5
```

| Port | Service | Version identified |
|---|---|---|
| 22/tcp | ssh | OpenSSH 10.3p1 Debian 4 (protocol 2.0) |
| 80/tcp | http | Apache httpd 2.4.68 (Debian) |
| 8080/tcp | http | BaseHTTPServer 0.6 (Python 3.13.12) |

**Findings**
- `-sV` also reported `Service Info: OS: Linux`.
- **OS detection was imperfect.** `-O` returned *"No exact OS matches"* along with its raw TCP/IP fingerprint. `-A` returned aggressive guesses of *Linux 4.15 - 5.19 (97%)*, then Linux 2.6.32 - 3.10, Chromecast/Roku and Android at 93%. The SSH login banner shown in Project 3 identifies the real kernel as Linux 6.19, newer than any guess. Nmap got the **family** (Linux) right but the **version** wrong, probably because its fingerprint database lags behind new kernels. Percentages are likelihoods, not facts.
- Network distance was **1 hop** (about 2 ms), so the target is on the same subnet.
- `-oA` saved the results as `.nmap`, `.gnmap` and `.xml` files.

![Service and version detection (`-sV`), OS detection (`-O`) and the start of the aggressive scan (`-A`).](screenshots/05-version-os-aggressive-scans.jpg)
*Service and version detection (`-sV`), OS detection (`-O`) and the start of the aggressive scan (`-A`).*

![`nmap -sV -oA project4-scan` saving all output formats, followed by the default scripts and `http-title` runs.](screenshots/06-version-scan-saved-and-scripts.jpg)
*`nmap -sV -oA project4-scan` saving all output formats, followed by the default scripts and `http-title` runs.*

---

## 4. Nmap Scripting Engine (NSE)

```
nmap --script default -p 22,80,8080 10.0.0.5
nmap --script http-title -p 80,8080 10.0.0.5
nmap --script ssh-hostkey -p 22 10.0.0.5
nmap --script ssh2-enum-algos -p 22 10.0.0.5
ssh-keyscan -t ed25519 10.0.0.5
```

| Port | Script output |
|---|---|
| 80 | `http-title`: Apache2 Debian Default Page: It works. `http-server-header`: Apache/2.4.68 (Debian) |
| 8080 | `http-title`: Site doesn't have a title (text/html). `http-server-header`: BaseHTTP/0.6 Python/3.13.12 |
| 8080 | `http-open-proxy`: Proxy might be redirecting requests (see the verification note below) |

**SSH algorithms offered by the server** (`ssh2-enum-algos`):

| Category | Offered |
|---|---|
| Key exchange (10) | `mlkem768x25519-sha256`, `sntrup761x25519-sha512`, `curve25519-sha256`, `ecdh-sha2-nistp256/384/521` and extension flags |
| Host key types (4) | `rsa-sha2-512`, `rsa-sha2-256`, `ecdsa-sha2-nistp256`, `ssh-ed25519` |
| Ciphers (6) | `chacha20-poly1305`, `aes128-gcm`, `aes256-gcm`, `aes128/192/256-ctr` |
| MACs (10) | `umac-64/128-etm`, `hmac-sha2-256/512-etm`, `hmac-sha1-etm` and the non-etm variants |
| Compression (2) | `none`, `zlib@openssh.com` |

**Findings**
- The default page and version headers show an unconfigured Apache and expose exact software versions.
- The algorithm list matches the Key Exchange Init message captured in Wireshark in Project 3, so Nmap and the packet capture agree.
- The server still offers older `hmac-sha1` options, which hardening guides commonly recommend removing (a topic for the Linux security project).
- The `ssh-hostkey` script printed no key lines. `ssh-keyscan` retrieved the ed25519 key from the same server, so the key exists. I did not determine why the Nmap script returned nothing.

![Script results: `http-title` for ports 80 and 8080, and the `ssh-hostkey` run that printed no key lines.](screenshots/07-http-title-and-ssh-hostkey-scripts.jpg)
*Script results: `http-title` for ports 80 and 8080, and the `ssh-hostkey` run that printed no key lines.*

![`ssh-keyscan` retrieves the server's ed25519 key and banner, and `ssh2-enum-algos` lists the algorithms the SSH server offers.](screenshots/08-ssh-keyscan-and-enum-algos.jpg)
*`ssh-keyscan` retrieves the server's ed25519 key and banner, and `ssh2-enum-algos` lists the algorithms the SSH server offers.*

![End of the SSH algorithm list, then `sudo nmap -A -oN nmap-A.txt 10.0.0.5` with its OS guesses and one-hop traceroute.](screenshots/09-ssh-algorithms-and-aggressive-scan.jpg)
*End of the SSH algorithm list, then `sudo nmap -A -oN nmap-A.txt 10.0.0.5` with its OS guesses and one-hop traceroute.*

---

## 5. SYN Scan vs Connect Scan on the Wire

Both scans targeted ports 22, 80, 8080 and 9999 (9999 is closed), captured with the filter `ip.addr == 10.0.0.5 && tcp`:

```
sudo nmap -sS -n --reason -p 22,80,8080,9999 10.0.0.5
nmap -sT -n --reason -p 22,80,8080,9999 10.0.0.5
```

| | SYN scan (`-sS`) | Connect scan (`-sT`) |
|---|---|---|
| Packets displayed for the 4 ports | 11 | 14 |
| Open port | SYN, SYN-ACK, **RST** | SYN, SYN-ACK, **ACK**, then a reset to close |
| Closed port (9999) | SYN, RST-ACK | SYN, RST-ACK |
| Handshake completed | **No** (half-open) | **Yes** |
| Packets built by | Nmap (raw packets) | The operating system |
| SYN packet size | 58 bytes | 74 bytes |
| TCP window in the SYN | **1024** | **64240** |
| TCP header | 24 bytes (MSS only) | 40 bytes (MSS, SACK, timestamps, window scale) |
| Source port | **Same port (35029) for every probe** | Different for each probe (37336, 37294, 38486, 33482) |
| Raw sequence number | Same for every probe | Different |
| Needs root | Yes | No |

**Findings**
- In the SYN scan the target's open ports answered with SYN-ACK, and Nmap replied with a reset instead of the final ACK. Wireshark marks these streams `Conversation completeness: Incomplete`, unlike the complete `curl` stream in Project 3.
- Nmap sent probes in a randomised port order (22, 8080, 80, 9999), all within about one millisecond.
- The connect scan's SYN packets look like a normal client's (compare the `curl` SYN in Project 3). The SYN scan's tiny window, minimal options and single reused source port are distinctive traits an IDS can recognise.
- The connect scan closed its connections with a reset (RST, ACK) rather than the polite FIN exchange that `curl` used.

![SYN scan capture (filter `ip.addr == 10.0.0.5 && tcp`): the SYN probe to port 22 expanded (window 1024, 24-byte header, MSS option only).](screenshots/10-syn-scan-port-22.jpg)
*SYN scan capture (filter `ip.addr == 10.0.0.5 && tcp`): the SYN probe to port 22 expanded (window 1024, 24-byte header, MSS option only).*

![SYN scan capture: the probe to port 80, using the same source port and sequence number as the other probes.](screenshots/11-syn-scan-port-80.jpg)
*SYN scan capture: the probe to port 80, using the same source port and sequence number as the other probes.*

![SYN scan capture: the probe to port 8080. Open ports answer SYN-ACK and are then reset; the closed port 9999 answers RST, ACK.](screenshots/12-syn-scan-port-8080.jpg)
*SYN scan capture: the probe to port 8080. Open ports answer SYN-ACK and are then reset; the closed port 9999 answers RST, ACK.*

![Connect scan capture (`nmap -sT`): larger SYN packets from the operating system, a different source port per probe, and the full handshake on open ports.](screenshots/13-connect-scan.jpg)
*Connect scan capture (`nmap -sT`): larger SYN packets from the operating system, a different source port per probe, and the full handshake on open ports.*

---

## 6. What the Target Logged

To see the scans from the defender's side, I checked the target's logs.

```
sudo journalctl -u ssh --since "30 minutes ago" | tail -20
```

**SSH log (`sshd`)**
- Several lines of `Unable to negotiate with 10.0.0.3 ... no matching key exchange method found. Their offer: diffie-hellman-group1-sha1, diffie-hellman-group14-sha1, ...`: Nmap's SSH probes offered only old algorithms, which the OpenSSH 10 server rejects.
- `Protocol major versions differ: 2 vs. 1`, `banner exchange ... could not read protocol version` and `Connection closed by 10.0.0.3 ... [preauth]`.
- Every entry is tagged `[preauth]`: nobody got as far as logging in.

**Python web server log (port 8080)**
- Nmap's HTTP probes appear as ordinary requests: `OPTIONS`, `PROPFIND`, `POST /`, `GET /robots.txt`, `GET /.git/HEAD`, `GET /HNAP1/`, plus marker URLs such as `/NmapUpperCheck<number>` and `/Nmap/folder/check<number>`.
- Many requests were answered `501 Unsupported method`, because the demo server implements only GET and POST.
- The log also shows `CONNECT www.google.com:80` refused with 501 while `GET http://www.google.com` received a normal 200 page. The server is **not** an open proxy: it returns its own form to any request. The `http-open-proxy` message was therefore a **false positive**.
- The end of the log shows `ConnectionResetError: Connection reset by peer` for a connection from `10.0.0.3`, port 37294. That is the source port the connect scan used for its port 8080 probe, showing that a completed handshake makes the application see the connection.

![Target side, `journalctl -u ssh`: failed key-exchange negotiations and early disconnects from 10.0.0.3, all marked preauth.](screenshots/14-target-ssh-log.jpg)
*Target side, `journalctl -u ssh`: failed key-exchange negotiations and early disconnects from 10.0.0.3, all marked preauth.*

![Target side, Python server log: Nmap's HTTP probes, including `OPTIONS`, `PROPFIND`, `/robots.txt` and the `NmapUpperCheck` marker URLs.](screenshots/15-target-python-server-log.jpg)
*Target side, Python server log: Nmap's HTTP probes, including `OPTIONS`, `PROPFIND`, `/robots.txt` and the `NmapUpperCheck` marker URLs.*

![Target side: the end of the Python server log, with a `ConnectionResetError` traceback for a connection from 10.0.0.3.](screenshots/16-target-connection-reset.jpg)
*Target side: the end of the Python server log, with a `ConnectionResetError` traceback for a connection from 10.0.0.3.*

---

## Analysis

1. **How does Nmap find hosts on the local subnet?** With ARP requests, which is why MAC addresses are shown. Across routers it would use ICMP and TCP probes instead.
2. **Why is a SYN scan called half-open?** It never sends the final ACK of the three-way handshake, so the connection is never established. Applications usually do not see it, but network monitoring still can.
3. **Closed vs filtered:** `closed` means the host answered with a reset. `filtered` means no answer at all, typically a firewall dropping packets.
4. **How reliable is the output?** Not completely. OS detection guessed the wrong kernel version, `http-open-proxy` was a false positive, and one script printed nothing. Scanner output is a lead to verify, not proof.
5. **What does a version banner give an attacker?** The exact software and version, which can be searched for known vulnerabilities.

## Security Takeaways

- Every open port is attack surface. Turn off services that are not needed and keep the rest patched.
- Version banners and default pages leak information. Consider hiding or minimising them.
- **Detection ideas** (for a SIEM or IDS such as Wazuh):
  - Many ports hit from one source within milliseconds
  - SYN packets with a window of 1024 and a single reused source port
  - Repeated SSH `[preauth]` failures and failed key-exchange negotiations from one address
  - Web requests for odd paths or marker URLs such as `/NmapUpperCheck...`
- Defences: host firewall rules, network segmentation, rate limiting, patching, and alerting on scan patterns.

## Limitations and Verification Notes
- All results come from a small, virtual lab with one target.
- The SYN scan's source port (35029) was not looked for in the target's application logs, so I make no claim about whether a SYN scan leaves any application trace.
- The cause of the empty `ssh-hostkey` output was not investigated.

## Troubleshooting Notes
- **`setup_target: failed to determine route to 10.0.0.x` and "0 hosts scanned":** the scanner VM had lost its IPv4 address and route after the DHCP lease lapsed. Fixed with `ip addr add` and `ip route add`. A static address can be made permanent with `nmcli`.
- **Root needed:** SYN scans and OS detection require `sudo`.

## Files

**Scan output** (in [`scan-output/`](scan-output/)): `discovery.txt`, `project4-scan.nmap`, `project4-scan.gnmap`, `project4-scan.xml`, `nmap-A.txt`

**Wireshark captures** (in [`captures/`](captures/)):

| File | Contents |
|---|---|
| `nmap-discovery.pcapng` | ARP burst from the ping sweep |
| `nmap-syn-scan.pcapng` | SYN scan of ports 22, 80, 8080 and 9999 |
| `nmap-connect-scan.pcapng` | Connect scan of the same ports |

## Conclusion
Nmap quickly mapped the lab: it found the live hosts through ARP, identified three open services with their exact versions, and ran scripts that revealed headers and SSH algorithms. Comparing the scan types showed that a SYN scan never completes the handshake while a connect scan does, and that both leave recognisable fingerprints on the network. The target's own logs recorded the scripted probes, and checking them exposed one false positive. Together this shows both sides of scanning: what an attacker learns, and what a defender can see.

## Skills Demonstrated
Nmap host discovery, port scanning, service/version and OS detection, NSE scripts, scan output formats, Wireshark packet analysis of scan traffic, Linux log analysis (`journalctl`, application logs), verifying scanner results, and security reporting.

