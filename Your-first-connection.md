# Your first connection

berryssh opens on a list of saved connections. Choose **New**.

## The fields

| Field | |
| --- | --- |
| **Name** | What the list shows. Optional. |
| **Host** | Hostname or IP. With a bridge, the *bridge's* address. |
| **Port** | `22` normally. |
| **User** | The account to log in as. |
| **Password** | Optional — see below. |
| **Save password** | Stores it unencrypted. Off by default. |
| **Private key** | Paste an OpenSSH Ed25519 key. |
| **Terminal size** | `8x14` = 60 columns, `6x11` and `6x9` = 80. |
| **WebSocket path** | Empty unless you use a [bridge](Reaching-remote-servers). |
| **Bridge key** | Empty unless your bridge asks for one. |
| **Bridge target** | Open it and it asks the bridge for the list. |

Leave **Save password** off and berryssh asks at connect time and does not keep
it. The record store is private to the app but not encrypted, and a phone is a
thing you can lose.

## Using a key

**Ed25519 only, and unencrypted.** RSA needs `BigInteger`, which CLDC 1.1 does
not have; passphrase-protected keys need primitives this client has no other
use for.

```sh
ssh-keygen -t ed25519 -N '' -f phone_key
cat phone_key.pub >> ~/.ssh/authorized_keys
```

Paste the whole of `phone_key` into the field, `BEGIN OPENSSH PRIVATE KEY` line
included. Lost line breaks are fine. It is parsed when you save, so a bad key
is rejected while you are still looking at it.

A key is tried first and the password used as a fallback, so having both set is
useful rather than redundant.

## The host key question

On first contact berryssh shows the server's fingerprint. Compare it before
accepting:

```sh
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Same SHA-256 base64 form, so the two are directly comparable.

**If a stored key ever changes, berryssh refuses and offers no way past.** If
you genuinely rebuilt the server, delete the saved connection and create it
again.

<details>
<summary>Why there is no "accept anyway"</summary>

A mismatch is either an attack or an administrative change you know about, and
in both cases the right move is to stop and find out. A button would turn the
one moment this check exists for into a button press.

The same reasoning is why accepting on first contact matters: a machine in the
path on *that* connection gets trusted permanently, and every later connection
to the real server then raises a mismatch — so the impostor ends up looking
like the legitimate one.
</details>

## In the session

Menu key gives you **Ctrl** (arms the next key — Ctrl then `c` sends `^C`),
**Esc**, **Page up/down** for 500 lines of scrollback, **Keys** (shows the raw
code of whatever you press — a diagnostic), **Full screen**, **Reconnect**,
**Disconnect** and **Quit**.

It starts windowed on purpose: full screen takes the menu with it, and a
session you cannot leave is worse than one with a title bar.
