# Homelab DNS & Network

[English](README.md) | [Español](README.es.md)

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED.svg)](https://docker.com)
[![AdGuard Home](https://img.shields.io/badge/AdGuard%20Home-DNS%20filtering-67B279.svg)](https://adguard.com/en/adguard-home/overview.html)
[![Tailscale](https://img.shields.io/badge/Tailscale-Mesh%20VPN-242424.svg)](https://tailscale.com)
[![Cloudflare Tunnel](https://img.shields.io/badge/Cloudflare-Tunnel-F38020.svg)](https://www.cloudflare.com/products/tunnel/)

**How a self-hosted homelab resolves names, filters ads and trackers, and reaches its services without opening inbound ports.** This repository documents the configuration and the decisions behind it. It does not contain upstream source code.

---

## What is this?

The network layer of a single-server homelab (Ubuntu 24.04, Docker Compose):

- **AdGuard Home** is the LAN DNS resolver: filtering, custom rules, rewrites for internal names, DNSSEC and encrypted upstreams.
- **Cloudflare Tunnel (`cloudflared`)** publishes selected web services with outbound-only connections. No port forwarding.
- **Tailscale** gives remote access to the host over a WireGuard mesh, with the host acting as an exit node and accepting Tailscale SSH.
- **docker-socket-proxy** gives other containers a read-only slice of the Docker API instead of the raw socket.
- **ufw and DOCKER-USER rules** define who can reach what, including which Docker networks may not reach the LAN.

Why: one place to see and change the DNS and access policy, reproducible with Compose, and no inbound exposure of the home network.

---

## Architecture

### DNS flow (LAN)

```mermaid
flowchart LR
    LAN["LAN clients"] -->|"UDP/TCP 53"| AG["AdGuard Home"]
    AG --> RULES{"Rules and filters<br/>6 list subscriptions<br/>16 custom rules"}
    RULES -->|"blocked"| BLK["Blocked response"]
    RULES -->|"rewrite"| LOC["Internal names<br/>split-DNS"]
    RULES -->|"allowed"| CACHE["Cache 16 MB<br/>DNSSEC validation"]
    CACHE -->|"DoH, load balanced"| UP1["dns.google"]
    CACHE -->|"DoH, load balanced"| UP2["dns.cloudflare.com"]
```

### Access flow (LAN, Tailscale, Internet)

```mermaid
flowchart TB
    subgraph Internet
        USER["Remote user"] -->|"HTTPS"| EDGE["Cloudflare edge"]
    end

    subgraph Host["Ubuntu host"]
        FW["ufw<br/>default deny incoming"]
        CFD["cloudflared<br/>outbound tunnel only"]
        TS["tailscaled<br/>exit node + Tailscale SSH"]
        AGUI["AdGuard admin UI + DNS"]
        SVC["Web services<br/>Docker networks"]
        CHAIN["DOCKER-USER<br/>egress policy"]
    end

    EDGE -. "tunnel opened by the host" .- CFD
    CFD --> SVC
    TAILNET["Tailnet device"] -->|"WireGuard"| TS
    LANDEV["LAN device"] -->|"allowed subnet only"| FW --> AGUI
    SVC --> CHAIN
    CHAIN -->|"LAN, Tailscale and private ranges: dropped"| X["✗"]
```

Note: Tailscale DNS push (CorpDNS) is off, so tailnet devices keep their own resolver unless set manually.

---

## Stack

| Component | Image | Role |
|-----------|-------|------|
| AdGuard Home | `adguard/adguardhome` | DNS filtering, rewrites, DoH upstreams, query log (30 days) |
| cloudflared | `cloudflare/cloudflared` | Outbound tunnel to Cloudflare, ingress to internal services |
| Tailscale | `tailscale/tailscale` | Mesh VPN, exit node, Tailscale SSH |
| docker-socket-proxy | `tecnativa/docker-socket-proxy` | Filtered, read-only Docker API for consumers |
| ufw / iptables | host | Inbound policy and the `DOCKER-USER` egress chain |

---

## Features

- **Filtering:** six HaGeZi and community blocklists (threat intelligence, multi-category ads and trackers, abused TLDs, encrypted DNS/VPN/Tor/proxy bypass, adult content). Parental filter enabled.
- **Split-DNS:** rewrites map internal service names to LAN addresses, so internal names resolve locally without being published.
- **Encrypted upstream:** two DNS-over-HTTPS upstreams in load-balanced mode, bootstrap resolvers defined, DNSSEC validation on.
- **Rate limiting and cache:** 50 queries/s per client, 16 MB cache.
- **Tunnel-based publishing:** web services are reachable through Cloudflare without a forwarded port on the router.
- **Remote access:** Tailscale for admin and SSH; exit node advertised for trusted devices.
- **Least-privilege Docker API:** the socket is mounted read-only behind a proxy that allows only inspection calls (containers, images, networks, events, stats, info). Writes, exec, start, stop and restarts are denied.

---

## Security decisions

| Area | Decision | Why |
|------|----------|-----|
| Inbound ports | None opened on the router. Public web access goes through `cloudflared`. | The tunnel is outbound-only; no exposed IP to scan. |
| Host firewall | `ufw` default deny incoming. Allow lists per LAN subnet for DNS and admin ports. HTTPS inbound only from Cloudflare's published IP ranges. | Admin UIs are reachable from the LAN and nowhere else. |
| Docker egress | `DOCKER-USER` drops traffic from agent Docker subnets to LAN, Tailscale (CGNAT) and private ranges. | A compromised agent container cannot pivot into the home network. |
| Docker API | Socket proxy with a read-only allowlist, reachable only on its Docker network and not published to the host. | Limits what a compromised consumer can do with the Docker API. |
| AdGuard admin | Two admin users, 5 failed attempts then a 15-minute block. Admin UI on LAN only. | Brute-force protection on the only write interface. |
| DNS exposure | DNS served to the LAN. No resolver is published to the Internet. | Avoids an open resolver. |
| Encrypted DNS | Upstream queries are DoH. The local DoT/DoH listener is not enabled. | Upstream privacy without operating a public TLS endpoint. |
| Tailscale | ShieldsUp off, Tailscale SSH on, CorpDNS off. | Remote admin path without changing DNS for every tailnet device. |
| Tunnel credentials | Stored in bind-mounted runtime directories, excluded from git. | Secrets never enter the repository. |

### Known limitations

- The encrypted DNS listener (DoT on 853) is defined in the config but TLS is not enabled, so clients cannot use this resolver over DoT/DoH.
- The AdGuard admin UI is served over HTTP on the LAN; the TLS section of the AdGuard config is disabled.
- The socket proxy's consumers and the list of published hostnames are not documented here.

---

## Docker Compose

- [`docker-compose.example.yml`](docker-compose.example.yml) is a sanitized version of the services above.
- [`.env.example`](.env.example) lists the variables, with placeholders only.

```bash
cp .env.example .env        # fill in real values, never commit .env
docker compose -f docker-compose.example.yml --env-file .env up -d
```

---

## Screenshots

AdGuard Home login page (the admin UI is LAN-only):

![AdGuard Home login page](docs/screenshots/adguard-login.png)

Dashboard, filters and rewrites screenshots are pending.

---

## Origin / configuration on this server

- AdGuard Home container created: **2026-10-20** (`docker inspect`, `Created` field).
- cloudflared and Tailscale containers created: **2026-10-22**.
- Runtime state lives in bind-mounted directories per service; all containers use `restart: unless-stopped`.

---

## Documentation notice

This repository documents configuration and decisions. It does not include upstream code.

Upstream projects keep their own licenses: AdGuard Home (GPL-3.0), cloudflared (Apache-2.0), Tailscale client (BSD-3-Clause), docker-socket-proxy (MIT). Blocklists are maintained by their authors. This documentation is licensed under AGPL-3.0 (see [LICENSE](LICENSE)).

All IPs, domains, hostnames, ports, accounts and credentials are replaced with placeholders such as `example.com`, `<SERVER_IP>` or `<TOKEN>`.
