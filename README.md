# Technical Note: Tailscale Exit Node + Team VPN Forwarding

## Goal
Enable iOS devices to access ream VPN-gated resources (internal services on private networks) remotely via a macOS machine that is connected to both Tailscale and team OpenVPN.

### Desired Traffic Flow
```
iOS (anywhere) → Tailscale → Mac (exit node) → OpenVPN tunnel → Team resources
```

---

## Environment

### macOS (Exit Node)
- macOS 15.x
- Tailscale installed
- OpenVPN via Tunnelblick
- Team DNS servers on internal network

### iOS (Client)
- iPhone with Tailscale
- iSH terminal for testing

### Team Network
- Internal resources on private IP ranges (10.x, 172.x)
- DNS resolution required for internal hostnames

---

## What We Tried

### 1. Basic Exit Node Setup
**Configuration:**
- Enabled exit node on Mac via Tailscale app and CLI
- Approved exit node in Tailscale admin console
- Selected Mac as exit node on iOS

**Result:** 
- ✅ Internet traffic routed through Mac (verified via whatismyip.com)
- ❌ Traffic to internal addresses not reaching team network

### 2. Subnet Route Advertisement
**Configuration:**
```bash
sudo sysctl -w net.inet.ip.forwarding=1
/Applications/Tailscale.app/Contents/MacOS/Tailscale set --advertise-routes=<team-subnets>
```
Approved routes in Tailscale admin console.

**Result:**
- ✅ Routes advertised and approved
- ❌ iOS could ping internal IPs but couldn't establish TCP connections

### 3. Split DNS Configuration
**Configuration:**
- Added Split DNS entries in Tailscale admin for team domains
- Pointed to team DNS servers
- Enabled "Use with exit node" option

**Result:**
- ❌ DNS queries from iOS timed out
- Team DNS servers only respond to queries from VPN subnet

### 4. DNS Proxy via dnsmasq
**Configuration:**
```bash
brew install dnsmasq
# /opt/homebrew/etc/dnsmasq.conf:
server=/team.domain/<team-dns-ip>
listen-address=<mac-tailscale-ip>
bind-interfaces
```
Updated Tailscale Split DNS to point to Mac's Tailscale IP.

**Result:**
- ✅ DNS resolution worked from iOS
- `nslookup` returned correct internal IPs

### 5. pf NAT Rules for Traffic Forwarding
**Configuration:**
```bash
sudo tee /etc/pf.anchors/tailscale-nat << 'EOF'
nat on <vpn-interface> from <local-subnet> to any -> (<vpn-interface>)
nat on <vpn-interface> from 100.64.0.0/10 to any -> (<vpn-interface>)
pass in on <tailscale-interface> all
pass out on <vpn-interface> all
EOF
sudo pfctl -a com.apple/tailscale-nat -f /etc/pf.anchors/tailscale-nat
sudo pfctl -e
```

**Result:**
- ❌ Rules loaded but traffic from iOS never appeared on VPN interface
- tcpdump showed iOS traffic arriving at Mac but not being forwarded to VPN

### 6. HTTP Proxy via tinyproxy
**Configuration:**
```bash
brew install tinyproxy
# /opt/homebrew/etc/tinyproxy/tinyproxy.conf:
Port 8888
Listen <mac-tailscale-ip>
Allow 100.0.0.0/8
```

**Result:**
- ✅ Proxy worked when tested from Mac
- ✅ `curl -x <mac-tailscale-ip>:8888 https://internal-site` succeeded from Mac
- ⚠️ Would work from iOS but requires manual proxy configuration or third-party apps

---

## Root Cause Analysis

### The Core Problem
**Tailscale on macOS uses userspace networking**, not kernel-level routing.

When iOS traffic arrives via Tailscale:
1. Tailscale daemon receives packets in userspace
2. For exit node internet traffic, Tailscale handles forwarding internally
3. For subnet routes to VPN-gated networks, packets would need to be injected into kernel routing
4. macOS Tailscale does NOT inject these packets into kernel routing tables
5. Therefore, pf NAT rules never see the traffic — it never reaches the kernel

### Evidence
- `tcpdump -i any` showed iOS packets arriving
- `tcpdump -i <vpn-interface>` showed NO iOS packets on VPN interface
- `tcpdump -i <tailscale-interface>` showed NO iOS packets
- Tailscale handles traffic in userspace, bypassing kernel entirely

### What Worked (and Why)
| Feature | Worked? | Reason |
|---------|---------|--------|
| Exit node for internet | ✅ | Tailscale handles internally |
| DNS via dnsmasq | ✅ | Application-level proxy |
| HTTP proxy via tinyproxy | ✅ | Application-level proxy |
| Subnet routing to VPN | ❌ | Requires kernel routing |
| pf NAT rules | ❌ | Traffic never reaches kernel |

---

## Linux Solution Proposal

Linux Tailscale uses **kernel-level WireGuard** and standard **iptables**, making this setup straightforward.

### Option A: Raspberry Pi (Recommended)
- Low power, always-on
- Dedicated device, no interference with daily work
- ~$50-70 for Pi 4/5

### Option B: Linux VM on Mac
- UTM (free) or Parallels
- Uses Mac resources
- Must be running for access

### Option C: Cloud VPS
- Always available
- Requires VPN client that works headless
- Monthly cost (~$5-10)

---

## Detailed Linux Setup Steps

### Prerequisites
- Linux system (Ubuntu 22.04+ recommended)
- Root access
- Team VPN credentials/certificates

### Step 1: Install Tailscale
```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

### Step 2: Install OpenVPN
```bash
sudo apt update
sudo apt install openvpn
```

### Step 3: Configure OpenVPN
```bash
# Copy your team VPN config
sudo cp team-vpn.ovpn /etc/openvpn/client/team.conf

# Enable auto-start
sudo systemctl enable openvpn-client@team
sudo systemctl start openvpn-client@team

# Verify connection
ip addr show tun0
```

### Step 4: Enable IP Forwarding
```bash
# Temporary
sudo sysctl -w net.ipv4.ip_forward=1

# Permanent
echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

### Step 5: Configure iptables NAT
```bash
# Get VPN interface name (usually tun0)
VPN_IFACE=$(ip route | grep "<team-network-prefix>" | awk '{print $3}')

# Add masquerade rule
sudo iptables -t nat -A POSTROUTING -o $VPN_IFACE -j MASQUERADE

# Allow forwarding
sudo iptables -A FORWARD -i tailscale0 -o $VPN_IFACE -j ACCEPT
sudo iptables -A FORWARD -i $VPN_IFACE -o tailscale0 -m state --state RELATED,ESTABLISHED -j ACCEPT

# Save rules
sudo apt install iptables-persistent
sudo netfilter-persistent save
```

### Step 6: Start Tailscale with Subnet Routes
```bash
sudo tailscale up \
  --advertise-routes=<team-subnets> \
  --advertise-exit-node \
  --accept-dns=false
```

### Step 7: Approve in Tailscale Admin Console
1. Go to https://login.tailscale.com/admin/machines
2. Find your Linux machine
3. Click "..." → "Edit route settings"
4. Approve all subnet routes
5. Enable "Use as exit node"

### Step 8: Configure DNS (Option A: dnsmasq)
```bash
sudo apt install dnsmasq

# Configure
sudo tee /etc/dnsmasq.d/team.conf << 'EOF'
server=/team.domain/<team-dns-ip>
listen-address=127.0.0.1
EOF

sudo systemctl restart dnsmasq
```

Then in Tailscale admin → DNS → Add Split DNS:
- Domain: `team.domain`
- Nameserver: Linux machine's Tailscale IP
- Enable "Use with exit node"

### Step 8: Configure DNS (Option B: systemd-resolved forwarding)
```bash
# Create drop-in for conditional forwarding
sudo mkdir -p /etc/systemd/resolved.conf.d/
sudo tee /etc/systemd/resolved.conf.d/team.conf << 'EOF'
[Resolve]
DNS=<team-dns-ip>
Domains=~team.domain
EOF

sudo systemctl restart systemd-resolved
```

### Step 9: Test from iOS
1. Enable Tailscale on iOS
2. Select Linux machine as exit node
3. Verify DNS: `nslookup internal-host.team.domain`
4. Verify connectivity: Open internal site in Safari

---

## Verification Commands (Linux)

```bash
# Check VPN is connected
ip addr show tun0

# Check routes
ip route | grep tun0

# Check Tailscale status
tailscale status

# Check iptables rules
sudo iptables -t nat -L -n -v

# Monitor traffic
sudo tcpdump -i tun0 host <target-ip>

# Check forwarding is enabled
cat /proc/sys/net/ipv4/ip_forward
```

---

## Troubleshooting

### Traffic not forwarding
```bash
# Check if packets arrive on tailscale interface
sudo tcpdump -i tailscale0

# Check if packets leave on VPN interface
sudo tcpdump -i tun0

# Verify iptables MASQUERADE counter increases
sudo iptables -t nat -L -n -v | grep MASQUERADE
```

### DNS not resolving
```bash
# Test from Linux directly
dig @<team-dns-ip> internal-host.team.domain

# Check dnsmasq logs
sudo journalctl -u dnsmasq -f
```

### VPN disconnects
```bash
# Check OpenVPN logs
sudo journalctl -u openvpn-client@team -f

# Ensure keepalive is configured in .ovpn
# Add if missing:
# keepalive 10 60
```

---

## Maintenance

### Auto-reconnect Scripts
```bash
# /usr/local/bin/check-vpn.sh
#!/bin/bash
if ! ping -c 1 <team-gateway-ip> &> /dev/null; then
    systemctl restart openvpn-client@team
fi
```

```bash
# Crontab entry
*/5 * * * * /usr/local/bin/check-vpn.sh
```

### Startup Order
Ensure services start in correct order:
1. Network
2. OpenVPN
3. Tailscale

```bash
# /etc/systemd/system/tailscale-after-vpn.service
[Unit]
Description=Tailscale after VPN
After=openvpn-client@team.service
Wants=openvpn-client@team.service

[Service]
Type=oneshot
ExecStart=/usr/bin/tailscale up --advertise-routes=<team-subnets> --advertise-exit-node
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

---

## Summary

| Approach | macOS | Linux |
|----------|-------|-------|
| Kernel routing | ❌ Userspace only | ✅ Full support |
| iptables/pf NAT | ❌ Traffic bypasses | ✅ Works normally |
| Tailscale subnet routing | ⚠️ Partial | ✅ Full support |
| Exit node + VPN forwarding | ❌ Not possible | ✅ Straightforward |

**Recommendation:** Use a dedicated Linux device (Raspberry Pi or VM) for reliable Tailscale + team VPN integration.
