# Stash Proxy Types Reference

All proxies share these base fields:
- `name` (required, unique)
- `type` (required)
- `server` — domain or IP
- `port`

Common optional TLS fields:
- `tls: true` — enable TLS
- `skip-cert-verify: true` — skip cert validation
- `sni` — Server Name Indication (defaults to `server` if empty)
- `alpn` — ALPN list
- `server-cert-fingerprint` — SHA256 hex fingerprint

Benchmark fields (per proxy):
- `benchmark-url` — default: `http://www.apple.com/`
- `benchmark-timeout` — seconds, default 5
- `benchmark-disabled: true` — disable benchmarking

Port hopping (QUIC-based protocols):
- `ports` — e.g., `"443,8443,5000-6000"`
- `hop-interval` — seconds, default 30

UDP nameserver (overrides DNS for UDP forwarding):
- `udp-nameserver: ['8.8.4.4', '8.8.8.8:53']`

---

## Shadowsocks (ss)

```yaml
name: ss1
type: ss
server: server
port: 443
cipher: chacha20-ietf-poly1305
password: 'password'
udp: true
```

Supported ciphers: `aes-128-gcm`, `aes-256-gcm`, `chacha20-ietf-poly1305`, `xchacha20-ietf-poly1305`, `2022-blake3-aes-128-gcm`, `2022-blake3-aes-256-gcm`, and more.

### obfs plugin
```yaml
plugin: obfs
plugin-opts:
  mode: tls      # http or tls
  host: bing.com
```

### v2ray-plugin (WebSocket)
```yaml
plugin: v2ray-plugin
plugin-opts:
  mode: websocket
  tls: true
  skip-cert-verify: true
  host: bing.com
  path: '/'
  headers:
    key: value
```

### shadow-tls plugin (v2/v3)
```yaml
plugin: shadow-tls
plugin-opts:
  password: singalongsong
  host: weather-data.apple.com
  skip-cert-verify: false
  version: 3
```

---

## ShadowsocksR (ssr)

```yaml
name: ssr
type: ssr
server: server
port: 443
cipher: chacha20-ietf
password: 'password'
obfs: tls1.2_ticket_auth
protocol: auth_sha1_v4
obfs-param: domain.tld
protocol-param: '#'
```

---

## SOCKS5

```yaml
name: socks
type: socks5
server: server
port: 443
# username: username
# password: password
# tls: true
# skip-cert-verify: true
# udp: true
```

---

## HTTP

```yaml
name: http
type: http
server: server
port: 443
tls: true
skip-cert-verify: true
# username: username
# password: password
# headers:
#   key: value
```

---

## VMess

```yaml
name: vmess
type: vmess
server: server
port: 443
uuid: d0529668-8835-11ec-a8a3-0242ac120002
cipher: auto     # auto | aes-128-gcm | chacha20-poly1305 | none
alterId: 0
tls: true
skip-cert-verify: true
servername: example.com
network: ws      # ws | h2 | http | grpc
ws-opts:
  path: /path
  headers:
    Host: v2ray.com
  max-early-data: 2048
  early-data-header-name: Sec-WebSocket-Protocol
```

H2 transport:
```yaml
network: h2
tls: true
h2-opts:
  host:
    - http.example.com
  path: /
```

gRPC transport:
```yaml
network: grpc
grpc-opts:
  grpc-service-name: 'example'
```

---

## Snell

```yaml
name: snell
type: snell
server: server
port: 443
psk: yourpsk
version: 3
udp: true          # requires v3+ server
# obfs-opts:
#   mode: http     # or tls
#   host: bing.com
```

---

## Trojan

```yaml
name: trojan
type: trojan
server: server
port: 443
password: yourpassword
sni: example.com
alpn:
  - h2
  - http/1.1
skip-cert-verify: true
# udp: true
# network: ws     # or grpc
```

---

## Hysteria (v1)

⚠️ Incompatible with Hysteria2.

```yaml
name: hysteria
type: hysteria
server: server
port: 443
up-speed: 100      # Mbps upload
down-speed: 100    # Mbps download
auth-str: your-password
protocol: ''       # udp | wechat-video
obfs: ''
sni: example.com
alpn:
  - hysteria
skip-cert-verify: true
```

---

## Hysteria2

⚠️ Incompatible with Hysteria v1.

```yaml
name: hysteria2
type: hysteria2
server: server
port: 443
auth: your-password
fast-open: true
sni: example.com
skip-cert-verify: true
up-speed: 100      # optional, Mbps
down-speed: 100    # optional, Mbps
```

Port hopping:
```yaml
ports: '443,8443,5000-6000'
hop-interval: 30
```

---

## VLESS

```yaml
name: vless
type: vless
server: server
port: 443
uuid: d0529668-8835-11ec-a8a3-0242ac120002
# flow: xtls-rprx-vision    # xtls-rprx-origin | xtls-rprx-direct | xtls-rprx-splice | xtls-rprx-vision
tls: true
skip-cert-verify: true
# client-fingerprint: chrome
# network: ws
# reality-opts:
#   public-key:
#   short-id:
```

---

## TUIC

TUIC v5 (recommended):
```yaml
name: tuic-v5
type: tuic
server: server
port: 443
version: 5
uuid: d0529668-8835-11ec-a8a3-0242ac120002
password: your_password
skip-cert-verify: true
alpn:
  - h3
```

TUIC v4:
```yaml
name: tuic-v4
type: tuic
server: server
port: 443
version: 4
token: 'your_token'
skip-cert-verify: true
alpn:
  - h3
```

> ALPN must be `h3` (server needs `--alpn h3`).

---

## Juicity

```yaml
name: juicity
type: juicity
server: server
port: 443
uuid: d0529668-8835-11ec-a8a3-0242ac120002
password: your_password
skip-cert-verify: true
alpn:
  - h3
```

---

## WireGuard

```yaml
name: wireguard
type: wireguard
server: server
port: 51820
ip: 10.8.4.8
# ipv6: fe80::e6bf:faff:fea0:9fae
private-key: <client-private-key>
public-key: <peer-public-key>
# preshared-key:
dns: [1.0.0.1, 223.6.6.6]
# mtu: 1420
# reserved: [0, 0, 0]
# keepalive: 45
```

> Note: WireGuard requires L3→L4 conversion in userspace, so throughput is lower than native proxy protocols on mobile.

---

## Tailscale

Auto onboarding with auth-key:
```yaml
name: ts-main
type: tailscale
auth-key: tskey-auth-xxxxxxxxxxxxxxxx
hostname: ts-main
control-url: https://controlplane.tailscale.com
ephemeral: false
exit-node: exit-gateway.example.ts.net   # optional
```

Interactive authentication (omit auth-key):
```yaml
name: ts-main
type: tailscale
hostname: ts-main
# Open node menu → Tailscale Authentication → Start Authentication
```

Route traffic to Tailscale network:
```yaml
rules:
  - DOMAIN,app.example.ts.net,ts-main
  - IP-CIDR,100.64.0.0/10,ts-main,no-resolve
```

> Enable "Expiry disabled" on the Machines page in Tailscale admin console to prevent node expiry.

---

## SSH

```yaml
name: ssh
type: ssh
server: server
port: 22
user: root
password: password
# private-key: |
#   -----BEGIN RSA PRIVATE KEY-----
#   ...
#   -----END RSA PRIVATE KEY-----
# private-key-passphrase: your-passphrase
```

> SSH does not support UDP forwarding.

---

## DIRECT with Specified Interface

Force traffic through a specific network interface (e.g., VPN tunnel):
```yaml
name: my-corp-vpn
type: direct
interface-name: utun3
```

```yaml
rules:
  - IP-CIDR,10.4.8.0/24,my-corp-vpn
```
