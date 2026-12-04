---
title: "Pivoting, Tunneling and Port Forwarding"
date: 2026-12-03
description: "Here I cover a topic I found really interesting and that has a lot to do with networking: Pivoting, Tunneling & Port Forwarding"
tags: ["pivoting", "tunneling", "port forwarding"]
---

## Tools

| Tool | Use |
|---|---|
| `ssh` | Local, remote and dynamic (SOCKS) port forwarding |
| `proxychains` | Makes ordinary tools go through a SOCKS/HTTP proxy |
| `ligolo-ng` | Tunnel over a TUN interface: routes into the internal network as if it were a VPN |
| `chisel` | Tunnel/SOCKS over HTTP, useful when there is no SSH on the pivot |
| `socat` / `ncat` | Simple port relays, no SSH required |
| `sshuttle` | Creates a "VPN" over SSH, without dropping a binary on the pivot |

## Introduction

First, why use these techniques? Well, on a pentest we rarely get access to the machine we actually want right away. It is usually a process of going from machine to machine (lateral movement) until we get there. Let's say we compromised machine X and want to reach machine Z, but we notice that this host sits in another network segment and is therefore not directly reachable for us. That is where these techniques come in: using machine X as a bridge.

### The scenario used in this article

Every example uses the same topology:

```
  Attacker                 Pivot (Web Server)               Internal network
 10.50.0.5   ───────►   10.50.0.20 | 10.200.0.5   ───────►   10.200.0.0/24
 (Kali)                  (two interfaces)                 (e.g. 10.200.0.10 → DC/AD)
```

- The attacker reaches the pivot, but **not** the `10.200.0.0/24` network.
- The pivot has one interface in each network, so it reaches both.

## About the terms

### Pivoting

It is a concept similar to *lateral movement*, but here the movement crosses into a **different network segment**. For example, going from host A, an exposed Web Server, to host B, on the internal network where the AD lives. That is why it is a bit more complex than ordinary lateral movement.

### Tunneling

It is encapsulating one protocol inside another, for example TCP inside SSH or TCP inside HTTP. The main goal is to **reach services you would not otherwise reach** and to get past firewall rules (e.g. only port 22 or 443 allowed). Stealth comes along as a bonus, since the traffic looks like a legitimate protocol.

### Port Forwarding

Redirecting a specific port: whatever arrives on port X here goes to `host:port Y` over there. It is a **one-to-one** relationship.

### Proxy (SOCKS)

It forwards connections to **any destination the client asks for**. It is a **one-to-many** relationship: with a single proxy you reach the whole network.

## Enumeration

Let's say you just compromised the exposed Web Server and suspect there are networks and services that are not exposed. The first step is to find out what the pivot can see.

**Interfaces and routes.** They show which networks the pivot is on:

```bash
# Linux
ip a
ip route

# Windows
ipconfig /all
route print
```

**Hosts the pivot already knows about.** These commands generate no traffic at all:

```bash
arp -a              # ARP table (Linux and Windows)
cat /etc/hosts      # Linux
type C:\Windows\System32\drivers\etc\hosts   # Windows
ss -tunap           # active connections (Linux)
netstat -ano        # active connections (Windows)
```

**Ping sweep.**

The goal here is to send a ping to every address in an IP range, one by one, to find out which hosts are up and answering.

```bash
# Linux (Bash)
for i in {1..254}; do ping -c 1 -W 1 10.200.0.$i | grep "bytes from" & done; wait
```

```cmd
:: Windows (cmd)
for /L %i in (1,1,254) do @ping -n 1 -w 100 10.200.0.%i | find "TTL="
```

> ⚠️ It is important to warn you that Windows hosts block ICMP by default. So the lack of a reply does **not** mean the host does not exist!

**Port scanning without nmap**, using only Bash:

```bash
for p in 22 80 135 139 443 445 3389 5985; do
  timeout 1 bash -c "echo > /dev/tcp/10.200.0.10/$p" 2>/dev/null && echo "port $p open"
done
```

## Proxying with proxychains

When you create a SOCKS proxy (via SSH, Chisel, Metasploit...), you need to make your tools use that proxy. The most widely used option for this is **proxychains**.

Edit the configuration file. On current Kali versions it is `/etc/proxychains4.conf`; on older versions, `/etc/proxychains.conf`.

```ini
# Pick ONE of the modes:
dynamic_chain     # skips proxies that are down
#strict_chain     # uses all of them, in order; if one dies, everything dies

proxy_dns         # resolves DNS through the proxy as well

[ProxyList]
# socks4 127.0.0.1 9050    <- comment out this default line (it belongs to Tor)
socks5 127.0.0.1 1080
```

The port in `[ProxyList]` has to be **the same** one you use in the tunnel (`-D 1080`, Chisel etc.).

After that, just put `proxychains` in front of the command:

```bash
proxychains curl http://10.200.0.10
proxychains nmap -sT -Pn -p 22,80,445,3389 10.200.0.10
```

> ⚠️ **Nmap through a proxy needs `-sT -Pn`.** A SOCKS proxy only relays complete TCP connections. That is why the following do **not** work through proxychains:
> - SYN scan (`-sS`)
> - discovery ping (ICMP)
> - UDP
>
> Use `-sT` (connect scan) and `-Pn` (skips discovery). It is also slow, so keep the port list short.

You can also create a SOCKS profile in **FoxyProxy**, which is quite useful for reaching internal web applications from the browser. Being a browser extension, it is more situational.

## SSH: the swiss army knife

SSH is the central tool of the techniques covered here. Two flags show up in every example:

- `-N`: does not run any remote command, it just keeps the tunnel up.
- `-f`: sends SSH to the background after authenticating.

### Local port forwarding (-L)

Opens a port **on your machine** that leads to a `host:port` reachable by the pivot.

Syntax: `-L local_port:destination_host:destination_port`

```bash
ssh -L 8000:10.200.0.10:80 user@10.50.0.20 -fN
```

Now `http://127.0.0.1:8000` on your machine → `10.200.0.10:80`.

### Dynamic port forwarding (-D)

Creates a **SOCKS proxy** on your machine. With it, proxychains can reach the whole internal network via `127.0.0.1:1080`:

```bash
ssh -D 1080 user@10.50.0.20 -fN
```

### Remote / reverse port forwarding (-R)

Useful when **you cannot connect to the pivot**, but the pivot can connect to you (e.g. the firewall blocks inbound connections). The pivot is the one initiating the connection, and the port is opened **on your machine**. For that, your `sshd` needs to be running (`sudo systemctl start ssh`).

On the pivot machine:

```bash
ssh -R 8000:10.200.0.10:80 kali@10.50.0.5 -i key -fN
```

On the attacker: `127.0.0.1:8000` → `10.200.0.10:80`.

As of OpenSSH 7.6 there is also **reverse SOCKS**: just pass the port alone.

```bash
ssh -R 1080 kali@10.50.0.5 -i key -fN
```

Now proxychains' `socks5 127.0.0.1 1080` works on the attacker, just like `-D`.

> ⚠️ **Careful with `-R`:** you are leaving a key that grants access to **your** machine inside a compromised machine. Good practices:
> - Generate a throwaway key just for this (`ssh-keygen -t ed25519 -f key`).
> - Preferably, use a dedicated user with no shell.
> - Restrict the key in the attacker's `~/.ssh/authorized_keys` (OpenSSH 7.8+):
>
> ```
> restrict,port-forwarding,permitlisten="8000",command="/bin/false" ssh-ed25519 AAAA...
> ```

### Hopping through several pivots (-J)

If the internal network has another network behind it, `ProxyJump` chains the hops:

```bash
ssh -J user@10.50.0.20 user@10.200.0.30 -D 1080 -fN
```

## Tool recommendation: ligolo-ng

ligolo-ng gets rid of the most annoying part: configuring proxychains and setting up tunnels port by port. It creates a **TUN interface** on your machine, and you add routes to the internal network. In practice, your machine starts routing there as if it were on a VPN.

Because it is **routing** and not SOCKS, you do not need proxychains, and `nmap` works without the limitations mentioned above. ICMP also goes through, since the agent answers pings on behalf of the hosts. SYN scan can still give odd results, so `-sT` remains the safer choice.

Main workflow (v0.6+ syntax):

**1. On the attacking machine, start the proxy:**

```bash
sudo ./proxy -selfcert
```

By default it listens on `0.0.0.0:11601`.

**2. On the pivot, run the agent:**

```bash
# Linux
./agent -connect 10.50.0.5:11601 -ignore-cert
```

```cmd
:: Windows
agent.exe -connect 10.50.0.5:11601 -ignore-cert
```

**3. In the proxy console (on your attacking machine), set up the tunnel:**

```
ligolo-ng » session                                          # pick the connected agent
[Agent : user@pivot] » ifconfig                              # shows the networks the pivot can see
[Agent : user@pivot] » interface_create --name ligolo
[Agent : user@pivot] » route_add --name ligolo --route 10.200.0.0/24
[Agent : user@pivot] » tunnel_start --tun ligolo
```

> 💡 On older versions (before v0.6), the interface and the route were created manually on Linux, and the tunnel was started with `start`:
> ```bash
> sudo ip tuntap add user kali mode tun ligolo
> sudo ip link set ligolo up
> sudo ip route add 10.200.0.0/24 dev ligolo
> ```

**4. Now just use your tools normally, with no proxychains:**

```bash
nmap -sT -Pn -sV 10.200.0.10
evil-winrm -i 10.200.0.10 -u admin -p 'password'
```

### Extra ligolo-ng tips

**Reaching services on the pivot's own localhost.** ligolo-ng reserves the special IP `240.0.0.1`, which points to the agent's `127.0.0.1`:

```
[Agent : user@pivot] » route_add --name ligolo --route 240.0.0.1/32
```

Now `nmap 240.0.0.1` scans the services that only listen on localhost on the pivot.

**Receiving reverse shells and serving files to the internal network.** The internal hosts cannot reach you, but they can reach the pivot. `listener_add` opens a port **on the pivot** that forwards to your machine:

```
[Agent : user@pivot] » listener_add --addr 0.0.0.0:4444 --to 127.0.0.1:4444 --tcp
```

An internal host that connects to `10.200.0.5:4444` lands on your `nc -lvnp 4444`. The same applies to a `python3 -m http.server` on your machine, when you need to transfer files.

**Double pivot.** Create a listener on the first pivot that forwards to the proxy's port 11601:

```
[Agent : user@pivot] » listener_add --addr 0.0.0.0:11601 --to 127.0.0.1:11601 --tcp
```

Run the agent on the second pivot pointing at the first one (`-connect 10.200.0.5:11601`). It shows up as a new `session`, with its own interface and routes.

## Alternatives to ligolo-ng

ligolo-ng makes life a lot easier, but in real environments (and in some CTFs) you will run into situations where you cannot (or should not) drop binaries, for instance with an antivirus getting in the way. Sometimes the pivot does not even have SSH. That is why it is important to know how to do all of this in a more raw fashion. Some alternatives, from the one that asks the least of the pivot to the one that asks the most:

### Chisel (reverse SOCKS over HTTP)

```bash
# Attacker
./chisel server -p 8080 --reverse

# Pivot
./chisel client 10.50.0.5:8080 R:socks
```

This opens a SOCKS5 on `127.0.0.1:1080` on the attacker, ready for proxychains.

### socat / ncat (port relay on the pivot)

```bash
# socat: whatever arrives on the pivot's port 8000 goes to 10.200.0.10:80
socat TCP-LISTEN:8000,fork,reuseaddr TCP:10.200.0.10:80

# ncat: same idea
ncat -l -k -p 8000 --sh-exec "ncat 10.200.0.10 80"
```

On the attacker: `http://10.50.0.20:8000` → `10.200.0.10:80`.

### Native Windows: netsh portproxy

No binary needs to be dropped, but it does require administrator privileges:

```cmd
netsh interface portproxy add v4tov4 listenaddress=0.0.0.0 listenport=8000 connectaddress=10.200.0.10 connectport=80
netsh interface portproxy show all
```

Remember to allow the port in the Windows firewall, if needed, and to **remove the rule at the end** (`netsh interface portproxy delete v4tov4 listenaddress=0.0.0.0 listenport=8000`).

### Windows without an SSH client: plink.exe

It is the Windows equivalent of `ssh -R`:

```cmd
plink.exe -ssh -i key.ppk -R 8000:10.200.0.10:80 kali@10.50.0.5 -N
```

### sshuttle ("VPN" over SSH)

If the pivot has SSH and Python, `sshuttle` gives you an experience similar to ligolo-ng's, without dropping any binary:

```bash
sshuttle -r user@10.50.0.20 10.200.0.0/24
```

## Conclusion

Here is a small cheatsheet of when to use each technique depending on the situation:

| Situation | Technique |
|---|---|
| I need **one specific service** on the internal network | `ssh -L`, socat, netsh portproxy |
| I need the **whole network** and I can use SSH | `ssh -D` + proxychains, or sshuttle |
| The pivot **does not accept inbound connections** | `ssh -R`, reverse Chisel, ligolo-ng agent |
| I can drop binaries and I want comfort | ligolo-ng |
| I cannot drop anything (AV, policy) | plain SSH, netsh, socat (if already present) |

ligolo-ng is the most comfortable option, but understanding SSH and proxychains is what saves you when the environment does not cooperate and, of course, makes you a more mature professional.

> Every technique in this article should only be used in environments where you have **explicit authorization**: labs, CTFs and pentests with a defined scope.

## References

- [ligolo-ng (GitHub)](https://github.com/nicocha30/ligolo-ng)
- [Chisel (GitHub)](https://github.com/jpillora/chisel)
- [proxychains-ng (GitHub)](https://github.com/rofl0r/proxychains-ng)
- [sshuttle (GitHub)](https://github.com/sshuttle/sshuttle)
- `man ssh` and `man sshd` (sections on `-L`, `-R`, `-D`, `-J`)
