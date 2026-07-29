# Your first connection

berryssh opens on a list of saved connections. Choose **New** and fill in the
fields.

## The fields

| Field | |
| --- | --- |
| **Name** | What the list shows. Optional — the host is used if you leave it empty. |
| **Host** | Hostname or IP. When you use a bridge, this is the *bridge's* address, not the server's. |
| **Port** | `22` normally; the bridge's HTTP port when you use one. |
| **User** | The account to log in as. |
| **Password** | Optional. See below. |
| **Save password** | Off by default, and it means what it says. |
| **Private key** | Paste an OpenSSH Ed25519 private key. |
| **Terminal size** | `8x14` gives 60 columns, `6x11` and `6x9` give 80. |
| **WebSocket path** | Empty for an ordinary connection. See [Reaching remote servers](Reaching-remote-servers). |
| **Bridge key** | Empty unless your bridge asks for one. |
| **Bridge target** | Which machine behind the bridge. Open it and it asks the bridge for the list. |

Host and User use an input mode that does not capitalise the first letter,
because they are almost never capitalised and correcting it every time was
worse than the alternative.

## Passwords versus keys

A key is tried first when one is set, and the password is used as a fallback —
a key the server has not been given is a failed attempt, not a reason to give
up on a connection you can still make.

**Save password** stores it unencrypted in the device's record store. That
store is private to the application, but it is not encrypted and the phone is a
thing you can lose. Leaving it off means being asked at connect time, which is
one extra screen.

When it is off and no key is set, berryssh asks for the password before
connecting, and does not keep it.

## Private keys

Paste the contents of an `id_ed25519` file — the whole thing, `BEGIN OPENSSH
PRIVATE KEY` line included. Line breaks may be lost in the paste; that is
handled.

**Only Ed25519, and only unencrypted.** RSA is not supported: it needs
`BigInteger`, which CLDC 1.1 does not have. A passphrase-protected key is not
supported either — the key derivation would need primitives this client has no
other use for.

Generate one on the server side and authorise it:

```sh
ssh-keygen -t ed25519 -N '' -f phone_key
cat phone_key.pub >> ~/.ssh/authorized_keys
```

Then paste `phone_key` into the field. The key is checked when you save, not
when you connect, so a key that will not parse is rejected while you are still
looking at it.

## The host key question

The first time you reach a server, berryssh shows its fingerprint and asks. It
is the same SHA-256 base64 form `ssh-keygen -lf` prints, so you can actually
compare it:

```sh
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Compare before accepting. Accepting without comparing means a machine in the
path on this first connection is trusted permanently — and every later
connection to the *real* server then raises a mismatch, so the impostor is the
one that looks legitimate.

**If the key ever changes, berryssh refuses and does not offer a way past.**
That is deliberate. A mismatch is either an attack or an administrative change
you know about, and in both cases the right move is to stop and find out. An
"accept anyway" button would turn the one moment this check exists for into a
button press.

If the server was genuinely rebuilt, delete the saved connection and create it
again.

## In the session

The BlackBerry menu key gives you:

- **Ctrl** — arms the next key as a control character. Ctrl then `c` sends `^C`.
- **Esc**
- **Page up / Page down** — scrollback, 500 lines
- **Keys** — shows the raw code of whatever you press. A diagnostic.
- **Full screen** — toggles. It starts windowed on purpose: full screen takes
  the menu with it, and a session you cannot leave is worse than one with a
  title bar.
- **Reconnect**, **Disconnect**, **Quit**

## Terminal size

The three sizes are bitmap font atlases, not scalable fonts. MIDP exposes only
three system font sizes and the smallest gives a 21×13 terminal on this screen,
which is not usable. `8x14` gives 60×25.

The size is agreed with the server at connect time and renegotiated if the
screen changes shape.
