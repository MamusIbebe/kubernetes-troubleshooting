# Troubleshooting: Ubuntu Server Installer Can't Reach the Archive Mirror (DNS Failure)

## Summary

During the Ubuntu Server 26.04 ("resolute") installation on a VMware VM (`node1`), the **Ubuntu archive mirror configuration** step failed with:

```
Err:4 http://archive.ubuntu.com/ubuntu resolute InRelease
  Temporary failure resolving 'archive.ubuntu.com'
E: Some index files failed to download. They have been ignored, or old ones used instead.
```

The installer could reach the internet by IP address (`ping 8.8.8.8` worked), but **DNS lookups failed**. There were two causes:

1. The static network configuration on `node1` had **no name server** set.
2. Once a public name server (1.1.1.1 / 8.8.8.8) was added, **DNS traffic to public resolvers was blocked upstream** at the VMware NAT layer on the laptop. ICMP (ping) was still allowed through.

---

## Lab Topology

```
Internet
   │
Laptop (host: Windows + VMware Workstation)
   │   VMware NAT network 192.168.163.0/24
   │   192.168.163.2 = VMware NAT gateway / DNS relay
   │
Gateway VM (Ubuntu)
   ens33 = 192.168.163.150   (NAT side, toward internet)
   ens34 = 10.0.0.199        (host-only side, internal)
   │   Host-only network 10.0.0.0/8
   │
node1 (Ubuntu Server installer)
   ens33 = 10.0.0.1/8, gateway 10.0.0.199
```

`node1` sits on an internal host-only network. All of its internet traffic is routed and NATed through the gateway VM.

---

## Symptoms

| Test (on node1) | Result |
|---|---|
| `ip a` | `ens33` up with `10.0.0.1/8` |
| `ip route` | `default via 10.0.0.199 dev ens33` ✅ |
| `ping -c3 8.8.8.8` | Replies received ✅ |
| `ping -c3 archive.ubuntu.com` | `Temporary failure in name resolution` ❌ |
| `resolvectl query archive.ubuntu.com` | `All attempts to contact name servers or networks failed` ❌ |

**Conclusion:** routing and NAT worked, but name resolution didn't.

---

## Troubleshooting Steps

### 1. Open a shell in the installer

In the installer, go to **[ Help ] → Enter shell**. Type `exit` to return to the installer.

### 2. Check connectivity vs. DNS

```bash
ip a                                   # interface has an IP?
ping -c3 8.8.8.8                       # raw internet connectivity
ping -c3 archive.ubuntu.com            # DNS + connectivity
```

Ping by IP worked and ping by name failed, so the problem was DNS.

### 3. Add a name server (first fix, partially successful)

The interface was configured statically with no DNS server. In the installer:

**Network configuration → ens33 → Edit IPv4 → Manual**

| Field | Value |
|---|---|
| Subnet | `10.0.0.0/8` |
| Address | `10.0.0.1` |
| Gateway | `10.0.0.199` |
| Name servers | `1.1.1.1` (later `8.8.8.8`) |

Verified it was applied:

```bash
resolvectl status ens33     # DNS Servers: 1.1.1.1  ✅
resolvectl query archive.ubuntu.com   # still failed ❌
```

The name server was set correctly, but queries still got no reply.

### 4. Check the gateway VM's forwarding and NAT rules

On the gateway VM (not on node1; check the prompt!):

```bash
sysctl net.ipv4.ip_forward              # = 1 ✅
sudo iptables -L FORWARD -v -n
sudo iptables -t nat -L POSTROUTING -v -n
```

Relevant rules found:

```
FORWARD:
ACCEPT  all  ens34 -> ens33   0.0.0.0/0
ACCEPT  all  ens33 -> ens34   state RELATED,ESTABLISHED

POSTROUTING (nat):
MASQUERADE  all  * -> ens33   0.0.0.0/0
```

Forwarding and NAT were correct, so **the gateway VM was not the problem.**

> ⚠️ Lesson learned: commands were first run in the wrong terminal (`root@ubuntu-server` = node1 installer instead of `gateway1@gateway`). Always check the shell prompt.

### 5. Confirm the gateway itself can resolve names

```bash
resolvectl status
resolvectl query archive.ubuntu.com
```

```
Link 2 (ens33)
    DNS Servers: 192.168.163.2
archive.ubuntu.com: 104.20.28.246
                    172.66.152.176
```

The gateway resolved names fine, but it was using **VMware's DNS relay (192.168.163.2)**, not a public resolver.

### 6. Capture DNS traffic leaving the gateway

```bash
sudo tcpdump -ni ens33 port 53
```

Output (abridged):

```
192.168.163.150.45466 > 8.8.8.8.53: A? api.snapcraft.io.        # UDP query, no reply
192.168.163.150.57212 > 8.8.8.8.53: Flags [S]                    # TCP SYN
8.8.8.8.53 > 192.168.163.150.57212: Flags [R.]                   # TCP reset ~1 ms later
```

**Findings:**

- UDP DNS queries to 8.8.8.8 got **no response**.
- TCP DNS connections were **reset within ~1 ms**. Real replies from 8.8.8.8 took 40–150 ms (see the ping times), so the reset was coming from something local, **not from Google**.
- That points to the **VMware NAT service or the laptop's network/firewall** blocking outbound DNS to public resolvers, while still allowing ICMP.

---

## Root Cause

1. **Missing DNS configuration** on node1's static IPv4 setup.
2. **Upstream blocking of public DNS (port 53)** at the laptop / VMware NAT layer. Ping to 8.8.8.8 worked because ICMP was allowed, which made the problem look like a VM configuration issue when it wasn't.

---

## Resolution

1. Configured a name server on node1's ens33 interface in the installer (Network configuration → Edit IPv4 → Name servers).
2. Tested public DNS directly on the **laptop (VMware host)**:
   ```cmd
   nslookup archive.ubuntu.com 8.8.8.8
   ```
3. Fixed the blocking on the host side so DNS to 8.8.8.8 could pass through VMware NAT. Options:
   - Restart the **VMware NAT Service** (`services.msc`), or reset via *Edit → Virtual Network Editor → Restore Defaults*.
   - Disable the VPN or the "DNS protection" feature in antivirus/firewall software on the laptop.
   - Switch the gateway VM's internet-facing adapter from **NAT** to **Bridged**.
4. Verified from node1:
   ```bash
   resolvectl query archive.ubuntu.com   # resolves ✅
   ```
5. Selected **[ Try again now ]** on the mirror screen. The mirror test passed and the installation continued.

> **Workaround (if public DNS can't be unblocked):** use VMware's DNS relay `192.168.163.2` as node1's name server. It forwards to whatever DNS the laptop uses.

---

## Quick Diagnostic Checklist

| Check | Command | Where |
|---|---|---|
| Interface has IP | `ip a` | node1 |
| Default route correct | `ip route` | node1 |
| Internet by IP | `ping -c3 8.8.8.8` | node1 |
| DNS server set | `resolvectl status ens33` | node1 |
| DNS resolves | `resolvectl query archive.ubuntu.com` | node1 |
| Forwarding enabled | `sysctl net.ipv4.ip_forward` | gateway |
| NAT / forward rules | `sudo iptables -t nat -L -v -n` / `sudo iptables -L FORWARD -v -n` | gateway |
| Watch DNS traffic | `sudo tcpdump -ni ens33 port 53` | gateway |
| Public DNS reachable | `nslookup archive.ubuntu.com 8.8.8.8` | laptop |

## Follow-up / Cleanup

- The gateway's **ens34** interface also had `8.8.8.8` set as a DNS server. Keep it consistent with the working resolver in `/etc/netplan/`.
- Remove the unused `MASQUERADE ... -o eth0` rule on the gateway (no `eth0` interface exists).
- Save the gateway's firewall rules so they survive reboot:
  ```bash
  sudo netfilter-persistent save
  ```

## Key Takeaways

- **Ping working ≠ DNS working.** ICMP and DNS (UDP/TCP 53) can be filtered differently.
- Work through the layers: **interface → route → raw IP → DNS config → gateway → upstream.**
- `tcpdump` on the gateway shows exactly where packets stop.
- A TCP reset that arrives much faster than normal round-trip time means something nearby is rejecting the traffic.
