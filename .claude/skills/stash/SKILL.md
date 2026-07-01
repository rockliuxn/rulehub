---
name: stash
description: >
  Expert assistant for Stash — the iOS/macOS network proxy tool based on Clash Premium. Use this skill whenever the user asks about Stash configuration, proxy setup, rules writing, proxy groups, HTTP engine (MitM/rewrite/script), DNS configuration, override files, proxy protocols (Shadowsocks, VMess, Trojan, VLESS, Hysteria, WireGuard, Tailscale, etc.), or any issue related to Stash on iOS/macOS. Trigger this skill even for casual questions like "how do I block ads in Stash", "set up a rule for China IPs", "write a proxy group for auto-select", or "what's the difference between DOMAIN and DOMAIN-SUFFIX".
---

# Stash Skill

Stash is a powerful network proxy tool for iOS and macOS, fully compatible with Clash/Clash Premium configuration format. All config files use **YAML format**.

## Table of Contents

1. [Quick Start](#1-quick-start)
2. [Configuration Structure](#2-configuration-structure)
3. [Proxy Types](#3-proxy-types) → see `references/proxy-types.md`
4. [Proxy Groups](#4-proxy-groups)
5. [Rules & Rule Types](#5-rules--rule-types) → see `references/rules.md`
6. [HTTP Engine (MitM, Rewrite, Script)](#6-http-engine)
7. [DNS Configuration](#7-dns-configuration)
8. [Override Files](#8-override-files)
9. [Common Patterns & Tips](#9-common-patterns--tips)

---

## 1. Quick Start

**Import Remote Configuration (subscription link):**
1. Open Stash → Settings → Configuration File
2. Choose "Download from URL"
3. Enter subscription address → tap Download
4. Select the config → tap Start on the home screen

**Import Local Configuration:**
1. Open `.yaml` config via AirDrop / iCloud / OneDrive → choose "Open with Stash"
2. Select the config → tap Start on the home screen

---

## 2. Configuration Structure

A Stash config is one main YAML file + optional override files.

```yaml
mode: rule          # rule | global | direct
log-level: info     # silent | info | warning | error | debug

http:               # HTTP engine (MitM, rewrite, script)

hosts:              # Static DNS host mapping

dns:                # DNS server settings

proxies:            # List of proxy servers

proxy-groups:       # Proxy groups (select, url-test, fallback, load-balance; relay is deprecated)

proxy-providers:    # Remote proxy lists

rule-providers:     # Remote rule sets

rules:              # Routing rules (top-to-bottom)

script:             # Script shortcuts for SCRIPT rules

cron:               # Scheduled tasks

script-providers:   # Remote JavaScript scripts
```

Each field has sensible defaults — only specify what you need to change.

---

## 3. Proxy Types

Stash supports: SS, SSR, SOCKS5, HTTP, VMess, Snell, Trojan, Hysteria, Hysteria2, VLESS, TUIC, Juicity, WireGuard, Tailscale, SSH, DIRECT.

→ See **`references/proxy-types.md`** for full YAML syntax and parameters for every proxy type.

---

## 4. Proxy Groups

Proxy groups let you combine multiple proxies with different selection strategies.

### `select` — Manual selection
```yaml
- name: Proxy
  type: select
  proxies:
    - ss1
    - vmess
    - DIRECT
```

### `url-test` — Auto-select lowest latency
Periodically health-checks members and picks the fastest; unhealthy proxies are skipped.
```yaml
- name: auto
  type: url-test
  proxies:
    - ss1
    - ss2
  interval: 300       # seconds between retests (default 600; negative = never test)
  tolerance: 50       # ms tolerance before switching (optional)
  lazy: true          # skip auto-tests while the group is unused (saves battery)
```

### `fallback` — Follow user order, use first healthy proxy
Tries members top-to-bottom and selects the first available one; unhealthy proxies are skipped.
```yaml
- name: fallback-auto
  type: fallback
  proxies:
    - ss1
    - ss2
    - vmess
```

### `load-balance` — Distribute connections across members
```yaml
- name: load-balance
  type: load-balance
  strategy: consistent-hashing  # or round-robin
  proxies:
    - ss1
    - ss2
```
> Prefer `consistent-hashing` — it keeps the same destination on the same IP, avoiding the server security policies that frequent IP changes can trigger.

### `relay` — Traffic chain (⚠️ deprecated)
The `relay` group only forwards TCP (or UDP-over-TCP), and its members are latency-tested in isolation rather than along the real chain. **It is no longer recommended — use [Dialer Proxy](#dialer-proxy) instead**, which relays both TCP and UDP and tests the true chain.
```yaml
- name: relay
  type: relay
  benchmark-url: http://www.apple.com   # separate test URL (HTTP recommended)
  benchmark-timeout: 5                   # latency-test timeout in seconds
  # Traffic: Stash → http → vmess → ss1 → ss2 → Internet
  proxies:
    - http
    - vmess
    - ss1
    - ss2
# On members that can't be reached directly, set benchmark-disabled: true to skip their isolated test.
```

### SSID-based policy (for select groups)
```yaml
- name: ssid-group
  type: select
  proxies:
    - ss1
    - DIRECT
  ssid-policy:
    office: ss1        # When Wi-Fi SSID = "office"
    home: DIRECT
    cellular: ss1      # On mobile data
    default: DIRECT
```

### Adding icons to groups
```yaml
- name: Proxy
  type: select
  icon: https://example.com/icon.png
  proxies: [ss1, vmess]
```

### Using Proxy Providers in groups
```yaml
- name: UseProvider
  type: select
  use:
    - provider1       # reference a proxy-provider by name
  proxies:
    - DIRECT
```

### Combining proxies flexibly (`include-all` + `filter`)
```yaml
- name: my-hongkong-group
  type: select
  include-all: true        # pull in ALL proxies AND all proxy-providers at once
  filter: 'HK|Hong Kong'   # keep only members whose name matches this regex
```
A group containing no proxies is treated as `DIRECT`.

### Dialer Proxy (multi-hop chains) {#dialer-proxy}
`dialer-proxy` makes a proxy connect to its server *through* another proxy (or group) first — the modern replacement for `relay`. It relays both TCP and UDP, and latency tests run on the real chain.
```yaml
proxies:
  - name: ss1
    type: ss
    server: 1.2.3.4
    port: 8388
    cipher: aes-128-gcm
    password: example

  - name: wg-warp           # WireGuard tunneled over ss1
    type: wireguard
    server: 162.159.195.5
    port: 2408
    private-key: <private-key>
    public-key: <public-key>
    ip: 172.16.0.2
    dns: [1.1.1.1]
    dialer-proxy: ss1       # name of another proxy OR a strategy group
```
Chain multiple hops by setting `dialer-proxy` layer by layer (`ss-up` → `trojan-mid` → `vmess-end`). Notes: `dialer-proxy` works only on real proxies under `proxies` (not inside `proxy-groups`); it's mutually exclusive with `interface-name`; loops and missing targets make the proxy unavailable.

---

## 5. Rules & Rule Types

Rules match connections top-to-bottom. Each rule format: `TYPE,VALUE,OUTBOUND[,OPTIONS]`

Built-in outbounds: `DIRECT`, `REJECT`, `REJECT-DROP`

### Domain Rules
| Rule | Description | Example |
|------|-------------|---------|
| `DOMAIN` | Exact match | `DOMAIN,google.com,Proxy` |
| `DOMAIN-SUFFIX` | Suffix match (incl. subdomains) | `DOMAIN-SUFFIX,google.com,Proxy` |
| `DOMAIN-KEYWORD` | Keyword match | `DOMAIN-KEYWORD,google,Proxy` |
| `DOMAIN-WILDCARD` | Wildcard (`*`, `?`) | `DOMAIN-WILDCARD,*.google.com,Proxy` |
| `DOMAIN-REGEX` | Regex match | `DOMAIN-REGEX,^.*\.google\.com$,Proxy` |

### IP Rules
| Rule | Description | Example |
|------|-------------|---------|
| `GEOIP` | Country code (MaxMind) | `GEOIP,CN,DIRECT,no-resolve` |
| `IP-CIDR` | IPv4 CIDR range | `IP-CIDR,192.168.0.0/16,DIRECT,no-resolve` |
| `IP-CIDR6` | IPv6 CIDR range | `IP-CIDR6,::1/128,DIRECT` |
| `IP-ASN` | Autonomous System Number | `IP-ASN,714,Proxy` |
| `DST-PORT` | Destination port | `DST-PORT,443,Proxy` |

> Add `no-resolve` to IP rules to skip DNS lookup.

### Protocol Rules
```yaml
- NETWORK,udp,REJECT          # tcp or udp
- PROTOCOL,QUIC,REJECT        # TCP/UDP/HTTP/TLS/QUIC/STUN
```

### Logical Rules (combine conditions)
```yaml
# AND — all conditions must match
- AND,((NETWORK,udp),(DST-PORT,443)),REJECT   # Block QUIC

# OR — any condition matches
- OR,((DOMAIN,a.com),(DOMAIN,b.com)),Proxy

# NOT — negate a condition
- NOT,((GEOIP,CN)),Proxy

# Nested logic
- AND,((NOT,((GEOIP,CN,no-resolve))),(DOMAIN-SUFFIX,example.com)),Proxy
```

### Rule Sets (bulk rules from remote URL)
```yaml
rule-providers:
  reject-list:
    behavior: domain          # domain | ipcidr | classical
    url: https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/reject.txt
    interval: 86400           # refresh every 24h

rules:
  - RULE-SET,reject-list,REJECT
```

Behaviors:
- `domain` / `domain-text` — efficient domain matching
- `ipcidr` / `ipcidr-text` — CIDR matching
- `classical` — mixed rules (less efficient)

### GEOSITE (domain list community)
```yaml
- GEOSITE,twitter,Proxy    # Match all Twitter-related domains
- GEOSITE,cn,DIRECT        # Match Chinese domains
```
> Note: GEOSITE data is downloaded from GitHub on first use.

### SCRIPT rule (Python expression)
```yaml
script:
  shortcuts:
    quic: network == 'udp' and dst_port == 443

rules:
  - SCRIPT,quic,REJECT,no-track
```

### MATCH (catch-all, always last)
```yaml
- MATCH,Proxy
```

### `no-track` option
Hides matched connections from logs to reduce clutter:
```yaml
- SCRIPT,quic,REJECT,no-track
```

→ See **`references/rules.md`** for advanced rule patterns and SCRIPT expressions.

---

## 6. HTTP Engine

The HTTP engine enables advanced HTTP(S) processing: MitM, header rewriting, script injection.

```yaml
http:
  force-http-engine:          # Force HTTP engine on these host:port patterns
    - '*:80'
    - '*:4480'

  ca: ''                      # PKCS#12 CA cert (base64)
  ca-passphrase: ''

  mitm:                       # Domains for Man-in-the-Middle decryption
    - '*.google.com'
    - 'weather-data.apple.com'
    - '-exclude.example.com'  # Exclude with - prefix

  url-rewrite:                # Rewrite URLs
    - ^http://g\.cn http://www.google.com header   # Modify Host header
    - ^https://old\.url https://new.url 302        # Redirect
    - ^https?://ad\.example - reject               # Block request

  script:                     # JavaScript response/request modification
    - match: https://api.example.com/.*
      name: my-script         # References script-providers key
      type: response          # request | response
      require-body: true
      timeout: 10
```

### Script Providers
```yaml
script-providers:
  my-script:
    url: https://raw.githubusercontent.com/user/repo/main/script.js
    interval: 86400
```

### Scheduled Tasks
```yaml
cron:
  script:
    - name: my-script
      cron: '0 * * * *'      # Every hour (cron expression)
      timeout: 10
```

---

## 7. DNS Configuration

Stash queries all `nameserver` entries concurrently and uses the fastest response. Supported protocols: `system`, plain UDP (`8.8.8.8` or `udp://`), `tcp://`, DoT (`tls://`/`dot://...:853`), DoH (`https://`/`doh://`), DoH3 (`http3://`/`doh3://`), and DoQ (`quic://`/`doq://...:853`).

```yaml
dns:
  default-nameserver:          # Bootstrap DNS — resolves the hostnames of DoH/DoT servers; IPs only
    - 223.5.5.5
    - 114.114.114.114

  nameserver:                  # Main resolvers. Sent directly, never through a proxy.
    - https://doh.pub/dns-query        # 2 servers is plenty; more raises power use
    - quic://dns.adguard.com:853
    - system                   # iOS/macOS system DNS

  skip-cert-verify: true       # Skip TLS cert verify for DoH/DoT (compatibility)

  follow-rule: false           # See "DNS following rules" below

  nameserver-policy:           # Per-domain DNS (exact / wildcard / geosite)
    'www.baidu.com': 114.114.114.114
    '+.internal.corp.com': system
    'geosite:cn':
      - 223.5.5.5
      - 119.29.29.29
```

A policy value can be a single server or a list (queried in parallel, first success wins). When a domain matches several policies, precedence is **exact domain > wildcard domain > geosite**; among matching geosite policies, the first in config order wins.

Stash caches DNS results with an LRU cache and silently refreshes expired entries in the background, so lookups stay fast.

### DNS following rules (`follow-rule`)
By default Stash sends DNS directly, bypassing proxy rules. Setting `follow-rule: true` routes DNS queries through your rules instead. Rarely needed — it can break CDN geo-optimization and add latency. **Only** enable it when either the DNS server address **or** the DNS-forwarding proxy address is a plain IP (not a hostname), otherwise recursive-resolution deadlocks can occur.

---

## 8. Override Files

Override files (`.stoverride`, YAML) modify fields of a managed or subscribed config **without editing the original**. Multiple overrides can be enabled at once and apply top-to-bottom. Best practice: one override file per feature, for easy toggling and sharing.

```yaml
# adblock.stoverride
name: 'My Ad Block'        # display name (cosmetic)
desc: 'Reject ad domains'  # display description (cosmetic)

rules:
  - DOMAIN,work.internal,DIRECT
```

### Merge rules (important — overrides do NOT blindly replace)
- **Scalars** (string/number/bool) with the same key → directly overwritten.
- **Dictionaries** with the same key → merged recursively by key.
- **Arrays** with the same key → the override's array is **prepended** to the original array (inserted at the front), *not* replaced.
- Add the line comment `#!replace` after a key to force full replacement instead of merge.

```yaml
# Force-replace arrays instead of prepending:
dns:
  nameserver: #!replace          # wipes the original list entirely
    - https://1.0.0.1/dns-query
    - https://[2606:4700:4700::1111]/dns-query
```

Example merge — original `k3: [1,2,3]` with override `k3: [0]` yields `k3: [0,1,2,3]`; but `k4: #!replace` with `[1]` yields just `k4: [1]`. Modifying individual elements inside an array is not currently supported.

---

## 9. Common Patterns & Tips

**Block QUIC (improve HTTP engine capture):**
```yaml
script:
  shortcuts:
    quic: network == 'udp' and dst_port == 443
rules:
  - SCRIPT,quic,REJECT,no-track
```

**China split-tunneling:**
```yaml
rules:
  - GEOSITE,cn,DIRECT
  - GEOIP,CN,DIRECT,no-resolve
  - MATCH,Proxy
```

**Ad blocking with remote rule set:**
```yaml
rule-providers:
  reject:
    behavior: domain-text
    url: https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/reject.txt
    interval: 86400
rules:
  - RULE-SET,reject,REJECT
```

**Proxy provider (auto-updating remote proxy list):**
Declare under `proxy-providers`, then reference from a group via `use:`. Direct `proxies:` can't auto-update in the background — providers can.
```yaml
proxy-providers:
  provider1:
    url: https://example.com/proxies.yaml
    interval: 3600
    filter: 'HK|JP'           # optional: keep only matching node names (regex)
    path: ./providers/p1.yaml # optional: local cache path (read first, then refreshed)
    headers:
      Authorization: Bearer token

proxy-groups:
  - name: auto
    type: url-test
    interval: 300
    use:
      - provider1
    # Shortcut: reference a remote set inline without naming it
    use-url:
      - https://example.com/another.yaml
```
A provider with only `path` (no `url`) acts as a static local provider. An empty provider resolves to `DIRECT`.

**iOS limitation:** `PROCESS-NAME` and `PROCESS-PATH` rules are **not supported** on iOS/tvOS due to Network Extension restrictions.

**Memory tip:** Avoid oversized rule sets on iOS 14 (15 MB limit) or iOS 15+ (50 MB limit) to prevent Stash being killed by the OS.
