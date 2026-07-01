# Stash Rules Reference

Rules are matched top-to-bottom. Format: `TYPE,VALUE,OUTBOUND[,OPTIONS]`

Built-in outbounds: `DIRECT`, `REJECT` (returns error), `REJECT-DROP` (silently drops)

---

## Domain Rules

```yaml
rules:
  - DOMAIN,google.com,Proxy              # Exact match: google.com only
  - DOMAIN-SUFFIX,google.com,Proxy       # Matches google.com AND www.google.com
  - DOMAIN-KEYWORD,google,Proxy          # Matches any domain containing "google"
  - DOMAIN-WILDCARD,*.google.com,Proxy   # Wildcard: * = any chars, ? = one char
  - DOMAIN-REGEX,^.*\.google\.com$,Proxy # Full regex match
```

## IP / Port Rules

```yaml
rules:
  - GEOIP,CN,DIRECT                # Country code (MaxMind GeoIP)
  - GEOIP,CN,DIRECT,no-resolve     # no-resolve = skip DNS lookup
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
  - IP-CIDR6,::1/128,DIRECT
  - IP-ASN,714,Proxy               # Apple's ASN
  - DST-PORT,80,DIRECT
  - NETWORK,udp,REJECT             # tcp or udp
  - PROTOCOL,QUIC,REJECT           # TCP/UDP/HTTP/TLS/QUIC/STUN
```

## GEOSITE

```yaml
rules:
  - GEOSITE,cn,DIRECT              # Chinese domains
  - GEOSITE,twitter,Proxy
  - GEOSITE,google,Proxy
```

Based on https://github.com/v2fly/domain-list-community. Data downloaded from GitHub on first use — ensure GitHub is reachable during initial config load.

## SCRIPT Rules (Python expressions)

```yaml
script:
  shortcuts:
    quic: network == 'udp' and dst_port == 443
    udp-cn: network == 'udp' and geoip(dst_ip if dst_ip != '' else resolve_ip(host)) == 'CN'
    instagram-quic: network == 'udp' and dst_port == 443 and match_geosite('instagram')

rules:
  - SCRIPT,quic,REJECT,no-track
  - SCRIPT,udp-cn,DIRECT
```

Available variables in expressions:
- `network` — `"tcp"` or `"udp"`
- `host` — hostname (may be empty)
- `dst_ip` — destination IP (may be empty)
- `dst_port` — destination port (integer)
- `src_ip` — source IP (gateway mode only)
- `src_port` — source port (gateway mode only)

Available functions:
- `resolve_ip(host)` → IP string
- `in_cidr(ip, cidr)` → bool
- `geoip(ip)` → country code string
- `ipasn(ip)` → ASN integer
- `match_provider(name)` → bool
- `match_geosite(name)` → bool

## Logical Rules

```yaml
# AND — all sub-rules must match
- AND,((NETWORK,udp),(DST-PORT,443)),REJECT           # Block QUIC
- AND,((IP-CIDR,192.168.1.110,no-resolve),(DOMAIN-SUFFIX,example.com)),DIRECT

# OR — at least one sub-rule matches
- OR,((DOMAIN-SUFFIX,a.com),(DOMAIN-SUFFIX,b.com)),Proxy

# NOT — negate
- NOT,((GEOIP,CN,no-resolve)),Proxy

# Nested
- AND,((NOT,((GEOIP,CN,no-resolve))),(DOMAIN-SUFFIX,example.com)),DIRECT
```

## USER-AGENT and URL-REGEX (HTTP Engine required)

```yaml
- USER-AGENT,AppleNews*,PROXY
- URL-REGEX,^https?://www\.amazon\.com/(Amazon-Video|gp\/video)/,Proxy
```

## Rule Sets

```yaml
rule-providers:
  # Domain behavior (efficient)
  reject-list:
    behavior: domain
    url: https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/reject.txt
    interval: 86400

  # Text format (recommended)
  proxy-domains:
    behavior: domain-text
    url: https://cdn.jsdelivr.net/gh/Loyalsoldier/surge-rules@release/proxy.txt
    interval: 86400

  # IP CIDR
  lan-cidr:
    behavior: ipcidr
    url: https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/lancidr.txt
    interval: 86400

  # Classical (mixed, less efficient — avoid if possible)
  apple-direct:
    behavior: classical
    url: https://example.com/apple-direct.yaml
    interval: 3600

rules:
  - RULE-SET,reject-list,REJECT
  - RULE-SET,proxy-domains,Proxy
  - RULE-SET,lan-cidr,DIRECT
```

## `no-track` option

Hides matched connections from Stash's connection log (useful to reduce REJECT spam):
```yaml
- SCRIPT,quic,REJECT,no-track
- RULE-SET,ad-list,REJECT,no-track
```

## MATCH (catch-all)

Always place last:
```yaml
- MATCH,Proxy
```

---

## Common Rule Patterns

### Full China split-tunnel config
```yaml
rules:
  - SCRIPT,quic,REJECT,no-track         # Block QUIC
  - RULE-SET,reject-list,REJECT         # Ad/tracker blocking
  - RULE-SET,proxy-domains,Proxy        # Proxy for foreign sites
  - RULE-SET,apple-direct,DIRECT        # Apple direct
  - GEOSITE,cn,DIRECT                   # Chinese domains
  - GEOIP,CN,DIRECT,no-resolve          # Chinese IPs
  - MATCH,Proxy                         # Everything else → proxy
```

### Block a specific app's traffic
```yaml
# iOS doesn't support PROCESS-NAME — use domain rules instead
- DOMAIN-SUFFIX,ads.example-app.com,REJECT
```

### LAN bypass
```yaml
- IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
- IP-CIDR,10.0.0.0/8,DIRECT,no-resolve
- IP-CIDR,172.16.0.0/12,DIRECT,no-resolve
- IP-CIDR,127.0.0.0/8,DIRECT,no-resolve
```
