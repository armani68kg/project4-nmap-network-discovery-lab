# Project 4 Write-up: Network Discovery and Port Scanning with Nmap

**Date:** December 2026
**Lab:** Two Kali Linux VMs on Oracle VirtualBox, Nmap 7.99, Wireshark
**Short version:** see the [README](README.md). This document is the full step-by-step report.

---

## 1. Introduction

Before anything on a network can be secured or attacked, someone has to know what is on it. Nmap is the standard tool for answering three basic questions: *which hosts are alive, which ports are open on them, and what is running behind those ports?*

The goals of this project were to:

1. Discover the live hosts on a subnet.
2. Find the open ports on one target and identify the services, versions and operating system behind them.
3. Run Nmap scripts to gather more detail.
4. Compare a SYN scan and a connect scan in Wireshark, building on the TCP handshake studied in Project 3.
5. Look at the scans from the **target's side** by reading its logs, the way a defender would.

All scanning was done against my own lab machines.

## 2. Background

### 2.1 Port states

| State | Meaning |
|---|---|
| open | A service is listening and answered |
| closed | The host answered with a TCP reset, so nothing is listening |
| filtered | No answer at all, usually because a firewall dropped the probe |

### 2.2 Host discovery
On the same subnet, Nmap finds hosts with **ARP requests** (the protocol from Project 2). Across routers it falls back to ICMP and TCP probes.

### 2.3 Scan types

| Scan | How it works on an open port |
|---|---|
| **SYN scan** (`-sS`) | Sends SYN, receives SYN-ACK, then sends **RST** instead of the final ACK. The connection is never established ("half-open"). Needs root. |
| **Connect scan** (`-sT`) | Asks the operating system to `connect()`, so the **full three-way handshake** completes. Needs no special privileges. |

### 2.4 Version and OS detection
Version detection (`-sV`) sends probes and matches the responses and banners against a signature database. OS detection (`-O`) sends specially crafted packets and compares how the target's TCP/IP stack behaves with a fingerprint database. Both produce **estimates**.

### 2.5 The Nmap Scripting Engine (NSE)
NSE runs small scripts that gather extra information (page titles, headers, SSH algorithms) or test for specific issues.

## 3. Lab Design

| Item | Details |
|---|---|
| Scanner | Kali Linux, `10.0.0.3`, MAC `08:00:27:5a:87:bc` |
| Target | Kali Linux (clone), `10.0.0.5`, MAC `08:00:27:2b:8c:92` |
| Network | VirtualBox NAT Network `10.0.0.0/24`, gateway `10.0.0.1` |
| Services on the target | OpenSSH (22), Apache (80), a Python web server (8080) |

The target was given something to find by starting those three services:

```
sudo systemctl start ssh apache2
python3 server.py
```

![Lab setup with both VMs](screenshots/01-lab-setup-two-vms.jpg)

## 4. Procedure and Results

### Step 1: Host discovery

```
nmap -sn 10.0.0.0/24 -oN discovery.txt
```

Result: 256 addresses scanned, **4 hosts up**, in about 3 seconds.

| Host | MAC / vendor | Role |
|---|---|---|
| `10.0.0.1` | `52:54:00:12:35:00` (QEMU virtual NIC) | NAT gateway |
| `10.0.0.2` | `08:00:27:2D:F6:82` (VirtualBox) | VirtualBox DHCP server |
| `10.0.0.5` | `08:00:27:2B:8C:92` (VirtualBox) | Target |
| `10.0.0.3` | none | The scanner itself |

In Wireshark the sweep appeared as a burst of "Who has 10.0.0.x?" ARP requests, with replies only from the live hosts. That is why MAC addresses appear in Nmap's output: the discovery itself is ARP.

![Ping sweep and the ARP burst](screenshots/03-ping-sweep-and-arp-burst.jpg)

### Step 2: Port scanning

```
nmap 10.0.0.5
nmap -p- 10.0.0.5
nmap -p 22,80,8080 10.0.0.5
```

| Scan | Result | Time |
|---|---|---|
| Top 1000 ports | 3 open, 997 closed | 0.74 s |
| All 65,535 ports | 3 open, 65,532 closed | 28.24 s |
| Ports 22, 80, 8080 | all open | 0.63 s |

Open: **22 (ssh), 80 (http), 8080** (labelled `http-proxy`, which is only a guess from the port number). Every other port reported `closed (reset)`.

![Port scan results](screenshots/04-port-scan-results.jpg)

### Step 3: Service, version and OS detection

```
nmap -sV 10.0.0.5
sudo nmap -O 10.0.0.5
sudo nmap -A -oN nmap-A.txt 10.0.0.5
nmap -sV -oA project4-scan 10.0.0.5
```

| Port | Version identified |
|---|---|
| 22/tcp | OpenSSH 10.3p1 Debian 4 (protocol 2.0) |
| 80/tcp | Apache httpd 2.4.68 (Debian) |
| 8080/tcp | BaseHTTPServer 0.6 (Python 3.13.12) |

The OS results were less clear. `-O` reported *"No exact OS matches"*, and `-A` guessed *Linux 4.15 - 5.19 (97%)* with several lower-confidence alternatives (older Linux, Chromecast/Roku, Android). The SSH login banner captured in Project 3 shows the real kernel is Linux 6.19. So Nmap got the **family** right and the **version** wrong, most likely because its database is older than this kernel. The network distance was 1 hop, so the target is on the same subnet.

![Version, OS and aggressive scans](screenshots/05-version-os-aggressive-scans.jpg)

### Step 4: Scripts

```
nmap --script default -p 22,80,8080 10.0.0.5
nmap --script http-title -p 80,8080 10.0.0.5
nmap --script ssh-hostkey -p 22 10.0.0.5
nmap --script ssh2-enum-algos -p 22 10.0.0.5
ssh-keyscan -t ed25519 10.0.0.5
```

- Port 80 returned the title *Apache2 Debian Default Page: It works*, an untouched default install, and the header `Apache/2.4.68 (Debian)`.
- Port 8080 returned *"Site doesn't have a title"* and the header `BaseHTTP/0.6 Python/3.13.12`.
- `ssh2-enum-algos` listed what the SSH server offers: 10 key-exchange methods (including the post-quantum hybrid `mlkem768x25519-sha256`), 4 host key types, 6 ciphers, 10 MACs and 2 compression options. This matches the Key Exchange Init message captured in Wireshark in Project 3.
- `ssh-hostkey` printed no key lines, but `ssh-keyscan` returned the server's ed25519 key from the same service. I did not find out why the Nmap script printed nothing.

![SSH algorithms and keyscan](screenshots/08-ssh-keyscan-and-enum-algos.jpg)

### Step 5: SYN scan vs connect scan in Wireshark

```
sudo nmap -sS -n --reason -p 22,80,8080,9999 10.0.0.5
nmap -sT -n --reason -p 22,80,8080,9999 10.0.0.5
```

Captured with the display filter `ip.addr == 10.0.0.5 && tcp`. Port 9999 was deliberately closed as a comparison.

| | SYN scan | Connect scan |
|---|---|---|
| Packets displayed | 11 | 14 |
| Open port | SYN, SYN-ACK, **RST** | SYN, SYN-ACK, **ACK**, reset to close |
| Closed port | SYN, RST-ACK | SYN, RST-ACK |
| Handshake completed | No | Yes |
| SYN size / window | 58 bytes / **1024** | 74 bytes / **64240** |
| TCP header | 24 bytes (MSS only) | 40 bytes (MSS, SACK, timestamps, window scale) |
| Source port | **One port (35029) for every probe** | A different port per probe |

The SYN scan's traits (tiny window, minimal options, one reused source port, four probes within a millisecond, randomised port order) distinguish it from ordinary client traffic. The connect scan's SYN packets look like a normal client's, because the operating system builds them. Compare both with the `curl` handshake from Project 3.

![SYN scan probe, port 8080](screenshots/12-syn-scan-port-8080.jpg)

![Connect scan capture](screenshots/13-connect-scan.jpg)

### Step 6: What the target recorded

```
sudo journalctl -u ssh --since "30 minutes ago" | tail -20
```

The target's SSH log held repeated entries such as *"Unable to negotiate ... no matching key exchange method found"*, *"Protocol major versions differ: 2 vs. 1"* and *"Connection closed ... [preauth]"*. Nmap's SSH probes offered only old algorithms, which the modern server refused, and none got as far as a login.

The Python web server log showed Nmap's HTTP probes as ordinary requests: `OPTIONS`, `PROPFIND`, `POST /`, `GET /robots.txt`, `GET /.git/HEAD`, `GET /HNAP1/`, and marker URLs such as `/NmapUpperCheck<number>`. A `ConnectionResetError` for port 37294, the source port the connect scan used for 8080, showed that a completed handshake lets the application notice the connection.

![Target SSH log](screenshots/14-target-ssh-log.jpg)

![Target Python server log](screenshots/15-target-python-server-log.jpg)

## 5. Analysis

- **ARP is the engine of local discovery.** Nmap's sweep reused the protocol from Project 2.
- **A SYN scan never completes the handshake**, whereas a connect scan does. That is the difference between the two on the wire, and why the connect scan is more likely to be noticed by an application.
- **Scanner output is evidence, not proof.** The OS guess was wrong in its version range. `http-open-proxy` reported *"Proxy might be redirecting requests"* for port 8080, but the server log shows it answered `GET http://www.google.com` with its own page and refused `CONNECT`. It is not a proxy. This was a **false positive**.
- **Banners and default pages disclose information.** Exact versions of OpenSSH, Apache and Python were visible to anyone who asked.
- **Logs show the defender's view.** Scans are noisy at the application layer when they use scripts and version probes.

## 6. Security Implications

- Every open port is attack surface. An attacker can use the same scans, then search the identified versions for known vulnerabilities.
- Defences include a host firewall, closing unused services, patching, minimising banners, and segmenting the network.
- **Detection ideas** for a SIEM or IDS (relevant to a future Wazuh lab):
  - Many ports probed from one source within milliseconds
  - SYN packets with a 1024-byte window and a reused source port
  - Repeated SSH `[preauth]` failures and failed key-exchange negotiations from one address
  - Web requests for unusual paths, including `/NmapUpperCheck...`, and `/.git/HEAD`

## 7. Problems Encountered and Fixes

| Problem | Cause | Fix |
|---|---|---|
| `failed to determine route to 10.0.0.x`, 0 hosts scanned | Scanner VM had lost its IPv4 address and route after the DHCP lease lapsed | Added the address and default route with `ip addr add` and `ip route add`; a permanent address can be set with `nmcli` |
| Output hard to read in phone photos | Small screen text | Use PrtSc window screenshots and zoom Wireshark's font |
| `ssh-hostkey` returned nothing | Not determined | Used `ssh-keyscan` as a working alternative |
| Misleading scanner results | Database age and heuristics | Cross-checked with banners, packet captures and target logs |

## 8. Limitations

- One virtual target on one small subnet.
- I did not search the target's application logs for the SYN scan's source port, so I make no claim about whether a SYN scan leaves an application-level trace.
- No firewall was configured, so there is no `filtered` example from this lab.

## 9. What I Learned

- How Nmap's scan types differ at the packet level, and how to see that in Wireshark.
- That scanners can be wrong, and that results should be verified with a second source.
- How to read an incident from the target's side, using `journalctl` and application logs.
- That discovery, version information and defaults all feed an attacker's picture of a system, so reducing exposure matters.

## 10. Conclusion

Nmap mapped the lab quickly: it found the four live hosts through ARP, three open services with exact versions, and extra detail through scripts. The SYN and connect scans differed exactly as theory predicts, with the SYN scan leaving the handshake incomplete and both showing recognisable fingerprints. The target's logs captured the scripted probes, and checking them exposed one false positive and confirmed that an OS guess was only a guess.

## 11. Next Steps

The next project in the series is password security testing with John the Ripper, followed by Linux security and hardening. The detection ideas from this project connect to the planned Wazuh and SOC lab.
