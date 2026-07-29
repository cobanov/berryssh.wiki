# Reaching remote servers

On your own network the handset connects straight to `192.168.x.x:22` and there
is nothing to set up. This page is about everything else: a server in a
datacentre, a machine on a VPN the phone cannot join, a home network with no
open ports.

## Why this is hard

Two constraints, and neither can be worked around from the device.

**The handset cannot run a VPN.** Not Tailscale, not WireGuard, not anything.
Being a VPN means capturing the whole device's traffic, which needs a
TUN-equivalent hook, and on BlackBerry OS 7 that lives behind RIM's own VPN
framework — the signed-API territory berryssh cannot enter, because the signing
authority no longer exists. This is not a porting problem. The interface is
closed.

**Many networks have no raw TCP entrance.** If you are behind Cloudflare
Tunnel, ngrok, most PaaS ingresses, or a corporate proxy, the only thing that
reaches you from outside is HTTP.

## The answer: a bridge

A small program that speaks HTTP on one side and TCP on the other. The handset
opens a WebSocket to it — a WebSocket is a TCP stream wearing an HTTP handshake,
so it crosses HTTP-only infrastructure — and the bridge unwraps the frames and
connects onward to SSH.

If the bridge is on a VPN, it reaches everything on that VPN. **The phone never
joins; the bridge does.** That is the whole trick.

```
  handset                internet                 your network
┌──────────┐                                  ┌───────────────────┐
│ berryssh │──ws://──▶  ingress / proxy  ──────▶│  (public host)    │
└──────────┘   HTTP                            └─────────┬─────────┘
                                                  LAN    │
                                                         ▼
                                                 ┌───────────────┐
                                                 │   wsbridge    │ ◀── VPN member
                                                 └───────┬───────┘
                                              tcp:22     │
                                    ┌──────────────┬─────┴──────┐
                                    ▼              ▼            ▼
                                 server-a      server-b     server-c
```

## Is this safe?

The honest version, because you are about to put a path to `sshd` on the public
internet.

**The outer layer is not encrypted.** `ws://` is plaintext. This is not the
weakness it looks like: SSH already provides confidentiality, integrity, server
authentication via the host key, and client authentication via a key. The
bridge carries ciphertext it cannot read, and a bridge that was swapped or
tampered with is refused by the handset rather than trusted. TLS underneath
would buy metadata privacy — an observer sees *that* you connected and to which
name — not session security.

It is plaintext because the device has no TLS 1.2 stack and its trust store
predates every currently issued CA. That is also why Tailscale Funnel cannot be
used here: it listens only on 443/8443/10000 and only over TLS, [raw TCP over
Funnel is still an open request](https://github.com/tailscale/tailscale/issues/14240),
and its certificates come from Let's Encrypt, whose root is from 2015.

**Three independent layers protect it.** Each one holds if the others fail:

| | What it does |
| --- | --- |
| VPN policy | Bounds what the bridge can reach *at all*, enforced outside the bridge |
| Bridge key | Nothing is disclosed — not even the list of machines — before it is proved |
| SSH | Who is logging in, and whether the server is real |

The first is the one that actually bounds the damage, and it is the one people
skip. A bridge running attacker code should still reach nothing but port 22 on
machines you deliberately listed. Set it up.

## Installing the bridge

`tools/wsbridge.py` is standard library only — no dependencies, runs anywhere
Python 3 does.

### 1. Choose a host

**Not the machine that faces the internet.** Put the bridge on an internal
node and have your public reverse proxy reach it over the LAN. Then a
compromise of the public box yields no VPN identity at all. Splitting them
costs one config line.

```sh
mkdir -p /opt/wsbridge
curl -fsSL -o /opt/wsbridge/wsbridge.py \
  https://raw.githubusercontent.com/cobanov/berryssh/main/tools/wsbridge.py
```

### 2. Put it on your VPN, with a restricted identity

This is the layer worth the effort. On **Tailscale**, give it a tag rather than
your own user identity, and grant that tag only what it needs:

```json
{
  "tagOwners": { "tag:ssh-bridge":     ["autogroup:admin"],
                 "tag:phone-reachable": ["autogroup:admin"] },
  "grants": [
    { "src": ["tag:ssh-bridge"],
      "dst": ["tag:phone-reachable"],
      "ip":  ["tcp:22"] }
  ]
}
```

Tag the machines the handset should reach with `tag:phone-reachable`, then join
with a tagged, **non-reusable** auth key (create it in the admin console with
Tags enabled):

```sh
tailscale up --auth-key=tskey-... --advertise-tags=tag:ssh-bridge
```

On **WireGuard** or **OpenVPN**, the equivalent is firewall rules on the
bridge host restricting outbound traffic to those addresses on port 22. On a
plain LAN with no VPN at all, skip this step and understand that you are then
relying on the two remaining layers.

### 3. Generate a key

Do not invent one by hand:

```sh
head -c 24 /dev/urandom | base64
```

The bridge refuses to start with a key shorter than 16 characters. There is no
way to run it without one — a bridge with no key is the thing this design
exists not to be, and leaving a field out should not be a way to get one.

### 4. Configure it

```json
{
  "listen": 8022,
  "bind": "127.0.0.1",
  "psk": "the base64 string you just generated",
  "targets": {
    "web":  ["100.64.0.3", 22],
    "db":   ["100.64.0.7", 22],
    "home": ["192.168.1.50", 22]
  }
}
```

```sh
chmod 600 /opt/wsbridge/config.json
```

The names are what the handset will show. **The addresses are never sent to
it.** `bind` on loopback means only the reverse proxy in front can reach it.

`targets` is an allowlist and nothing outside it is ever dialled, whatever is
asked for. Keep it to machines you actually use from the phone.

### 5. Run it

```ini
# /etc/systemd/system/wsbridge.service
[Unit]
Description=WebSocket to TCP bridge for berryssh
After=network-online.target

[Service]
ExecStart=/usr/bin/python3 /opt/wsbridge/wsbridge.py /opt/wsbridge/config.json
Restart=always
RestartSec=2
DynamicUser=yes
NoNewPrivileges=yes
PrivateTmp=yes
ProtectSystem=strict
ProtectHome=yes

[Install]
WantedBy=multi-user.target
```

```sh
systemctl daemon-reload && systemctl enable --now wsbridge
```

### 6. Expose it over HTTP

Whatever terminates your public hostname needs to pass WebSockets through.

**Caddy** — nothing extra required:

```
ssh.example.com:80 {
	reverse_proxy 192.168.1.10:8022
}
```

**nginx** — the upgrade headers are not automatic:

```nginx
server {
    listen 80;
    server_name ssh.example.com;
    location / {
        proxy_pass http://192.168.1.10:8022;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 86400s;
    }
}
```

That last line matters: an idle SSH session with a default 60-second read
timeout gets cut every minute.

**The hostname must not redirect HTTP to HTTPS**, for the reason in
[Installing](Installing). If you use Cloudflare, turn off "Always Use HTTPS"
for that hostname.

### 7. Check it

```sh
curl -s -o /dev/null -w '%{http_code}\n' \
  -H 'Connection: Upgrade' -H 'Upgrade: websocket' \
  -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' \
  -H 'Sec-WebSocket-Version: 13' \
  http://ssh.example.com/
```

`101` means the bridge answered and is waiting to be authenticated. It will say
nothing further and will close, which is correct — `curl` does not have the
key.

## Setting it up on the handset

| Field | Value |
| --- | --- |
| **Host** | `ssh.example.com` — the bridge, not the server |
| **Port** | `80` |
| **WebSocket path** | `/` |
| **Bridge key** | the string from `config.json` |
| **Bridge target** | open it, and it asks the bridge |

Opening **Bridge target** connects, authenticates, and shows the names the
bridge offers. Pick one. **No address is ever typed into the phone.** If the
bridge cannot be reached the field falls back to a text box, so knowing the
name is enough when the bridge is briefly down.

Then **User**, and a password or key as usual — those are for the server at the
far end, not for the bridge.

## What the handshake looks like

For anyone auditing it. After the WebSocket is established and before anything
is dialled:

```
S->C   BERRYSSH1 <base64 nonce, 32 bytes>
C->S   AUTH <base64 HMAC-SHA256(key, "berryssh-bridge-v1" || nonce)>
S->C   OK <name> <name> ...
C->S   OPEN <name>
S->C   READY
       ... the SSH stream, both directions, from here ...
```

- The catalogue arrives with the `OK`, so nobody has to know an address. A
  probe without the key never sees it.
- The destination is named *after* authenticating, not in the URL, so there are
  no paths to enumerate.
- The nonce is fresh per connection, so a tag captured off the wire cannot be
  replayed, and the key itself never crosses it.
- The label is mixed into the signed message so a tag cannot be lifted into
  another protocol that signs a nonce with the same key.
- The bridge compares in constant time and delays every failure equally.

Leaving **Bridge key** empty skips this entirely, which lets berryssh work with
any generic WebSocket-to-TCP proxy. `wsbridge.py` itself always requires one.

## Host keys through a bridge

Each target gets its own host key record, stored as `web via ssh.example.com`.
Without that, every machine behind one bridge would share a single record and
the second one you connected to would be reported as a host key that had
changed. That warning must never cry wolf, so it is keyed on the target.
