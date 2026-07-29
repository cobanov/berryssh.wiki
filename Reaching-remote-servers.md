# Reaching remote servers

On your own network the handset dials `192.168.x.x:22` directly and there is
nothing to set up. This page is for everything else — a VPS, a machine on a VPN
the phone cannot join, a home network with no open ports.

You need a **bridge**: a small program that speaks HTTP on one side and TCP on
the other. The handset opens a WebSocket to it (a WebSocket crosses HTTP-only
infrastructure), and the bridge connects onward to SSH.

If the bridge is on your VPN, it reaches everything on that VPN. **The phone
never joins; the bridge does.**

```
 handset            internet              your network
┌────────┐                            ┌──────────────────┐
│berryssh│──ws://──▶ proxy/ingress ───▶│   public host    │
└────────┘   HTTP                     └────────┬─────────┘
                                        LAN    ▼
                                        ┌────────────┐
                                        │  wsbridge  │ ◀── VPN member
                                        └─────┬──────┘
                                     tcp:22   │
                              ┌───────────────┼───────────┐
                              ▼               ▼           ▼
                          server-a        server-b    server-c
```

`tools/wsbridge.py` is standard library only. No dependencies.

---

## Setup

### 1. Install it on an internal host

Not the machine that faces the internet — see the note at the bottom.

```sh
mkdir -p /opt/wsbridge
curl -fsSL -o /opt/wsbridge/wsbridge.py \
  https://raw.githubusercontent.com/cobanov/berryssh/main/tools/wsbridge.py
```

### 2. Put it on your VPN with a restricted identity

**Tailscale** — tag it, and grant the tag only port 22 to the machines you
choose:

```json
{
  "tagOwners": { "tag:ssh-bridge":      ["autogroup:admin"],
                 "tag:phone-reachable": ["autogroup:admin"] },
  "grants": [
    { "src": ["tag:ssh-bridge"],
      "dst": ["tag:phone-reachable"],
      "ip":  ["tcp:22"] }
  ]
}
```

Tag the target machines `tag:phone-reachable`, then join with a tagged,
non-reusable auth key:

```sh
tailscale up --auth-key=tskey-... --advertise-tags=tag:ssh-bridge
```

**WireGuard / OpenVPN** — the equivalent is outbound firewall rules on the
bridge host, restricting it to those addresses on port 22.

**No VPN** — skip this. You are then relying on the two remaining layers.

### 3. Generate a key

```sh
head -c 24 /dev/urandom | base64
```

The bridge refuses to start without one of at least 16 characters.

### 4. Write the config

`/opt/wsbridge/config.json`:

```json
{
  "listen": 8022,
  "bind": "127.0.0.1",
  "psk": "the base64 string from step 3",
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

The names are what the handset shows. The addresses are never sent to it.
Nothing outside `targets` is ever dialled.

### 5. Run it

`/etc/systemd/system/wsbridge.service`:

```ini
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

**Caddy** — nothing extra needed:

```
ssh.example.com:80 {
	reverse_proxy 192.168.1.10:8022
}
```

**nginx** — the upgrade headers are not automatic, and the timeout matters or
an idle session dies every minute:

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

The hostname **must not redirect HTTP to HTTPS** — see [Installing](Installing).

### 7. Check it

```sh
curl -s -o /dev/null -w '%{http_code}\n' \
  -H 'Connection: Upgrade' -H 'Upgrade: websocket' \
  -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' \
  -H 'Sec-WebSocket-Version: 13' \
  http://ssh.example.com/
```

`101` = alive. It then goes quiet and closes, which is correct — `curl` does
not have the key.

### 8. On the handset

| Field | Value |
| --- | --- |
| **Host** | `ssh.example.com` — the bridge |
| **Port** | `80` |
| **WebSocket path** | `/` |
| **Bridge key** | the string from step 3 |
| **Bridge target** | open it; it asks the bridge and lists the names |

Then **User** and a password or key — those are for the server at the far end,
not the bridge. No address is ever typed into the phone.

---

## Is this safe?

You are putting a path to `sshd` on the public internet, so: three layers, each
holding if the others fail.

| | |
| --- | --- |
| **VPN policy** | Bounds what the bridge can reach at all — enforced outside the bridge |
| **Bridge key** | Nothing is disclosed, not even the list of machines, before it is proved |
| **SSH** | Who is logging in, and whether the server is real |

The first is the one that actually bounds the damage and the one people skip.
Do step 2.

**The outer layer is not encrypted.** `ws://` is plaintext, because the device
has no TLS 1.2 stack and its trust store predates every current CA. This is
less bad than it sounds: SSH already provides confidentiality, integrity,
server authentication and client authentication, so the bridge carries
ciphertext it cannot read and a tampered bridge is refused by the handset. What
does leak is metadata — that you connected, and which name you asked for.

<details>
<summary>Why not Tailscale Funnel</summary>

Funnel would remove most of the plumbing above, and cannot be used: it listens
only on 443/8443/10000 and only over TLS, [raw TCP over Funnel is still an open
request](https://github.com/tailscale/tailscale/issues/14240), and its
certificates come from Let's Encrypt, whose root is from 2015 while the
handset's trust store stopped being updated in 2013.
</details>

<details>
<summary>Why the bridge should not run on the public host</summary>

If the internet-facing box is also a VPN member, compromising it hands over a
VPN identity. Keeping the bridge internal and proxying to it over the LAN means
a compromise there yields nothing but a proxy. It costs one config line.
</details>

<details>
<summary>The handshake, for anyone auditing it</summary>

After the WebSocket is established and before anything is dialled:

```
S->C   BERRYSSH1 <base64 nonce, 32 bytes>
C->S   AUTH <base64 HMAC-SHA256(key, "berryssh-bridge-v1" || nonce)>
S->C   OK <name> <name> ...
C->S   OPEN <name>
S->C   READY
       ... the SSH stream, both directions, from here ...
```

- The catalogue arrives with the `OK`, so nobody needs to know an address; a
  probe without the key never sees it.
- The destination is named after authenticating, not in the URL, so there are
  no paths to enumerate.
- The nonce is fresh per connection, so a captured tag cannot be replayed, and
  the key never crosses the wire.
- The label is mixed into the signed message so a tag cannot be lifted into
  another protocol signing a nonce with the same key.
- The bridge compares in constant time and delays every failure equally.

Leaving **Bridge key** empty skips this, which lets berryssh work with any
generic WebSocket-to-TCP proxy. `wsbridge.py` itself always requires one.
</details>

<details>
<summary>Host keys through a bridge</summary>

Each target gets its own record, stored as `web via ssh.example.com`. Otherwise
every machine behind one bridge would share a record and the second one you
connected to would be reported as a host key that had changed — a warning that
must never cry wolf.
</details>

Problems: [Troubleshooting](Troubleshooting).
