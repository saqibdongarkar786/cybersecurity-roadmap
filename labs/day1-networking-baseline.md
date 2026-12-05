# Lab 01: Local Networking CLI Baseline

**Date:** December 5, 2026  
**Environment:** Windows 11 (PowerShell)  

## Objective
Verify local network interface configuration, test external ICMP connectivity, check DNS resolution, and map outbound router hops.

## Commands & Findings

### 1. Interface Configuration (`ipconfig`)
* **IPv4 Address:** `10.250.232.25`
* **Subnet Mask:** `255.255.255.0`
* **Default Gateway:** `10.250.232.214`
* **Observation:** Active Wi-Fi adapter is assigned a private RFC 1918 `10.x.x.x` address along with ISP-assigned IPv6 and `fe80::` link-local addresses.

### 2. Connectivity Test (`ping -n 4 8.8.8.8`)
* **Result:** 4 sent, 4 received, `0% loss`
* **Latency:** Min `89ms`, Max `130ms`, Avg `101ms`
* **TTL:** `112`
* **Observation:** Stable end-to-end ICMP reachability to Google Public DNS.

### 3. DNS Resolution (`nslookup google.com`)
* **Local DNS Resolver:** `10.250.232.214`
* **Resolved IPs (Non-authoritative):** `142.250.207.78` (IPv4), `2404:6800:4007:833::200e` (IPv6)
* **Observation:** Local gateway forwards DNS queries and returns cached A and AAAA records.

### 4. Route Tracing (`tracert -d -h 10 8.8.8.8`)
* **Hop 1:** `10.250.232.214` (`1 ms`) — Local gateway
* **Hops 2–4 & 7–9:** `* * * Request timed out` — Routers dropping ICMP probes while forwarding traffic
* **Hops 5–6:** `192.168.227.194`, `192.168.239.6` — ISP internal/CGNAT hops
* **Hop 10:** `72.14.217.252` — Google edge/backbone router

## Key Takeaway
Timeouts (`* * *`) in `tracert` do not indicate broken routing when later hops respond; intermediate ISP routers routinely filter ICMP replies.