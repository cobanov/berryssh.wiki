# Building from source

No BlackBerry SDK is involved. Dependencies are fetched, not vendored.

```sh
git clone https://github.com/cobanov/berryssh
cd berryssh
lib/fetch.sh          # MIDP/CLDC API stubs and ProGuard, from Maven Central
./build.sh            # -> out/berryssh.jad + out/berryssh.jar
```

You need Docker (or OrbStack) and a host JDK. The container is only there to
provide JDK 8.

## Why a container

CLDC 1.1 wants class file version 47. A modern host JDK cannot emit anything
that old — `-target 1.3` was removed. So compilation runs in
`eclipse-temurin:8-jdk` at `-source 1.3 -target 1.3` against the CLDC and MIDP
stubs as the bootclasspath.

Using the real stubs as the bootclasspath is the point: it means the compiler
rejects anything the device does not have. `java.util.Random.nextBytes` does
not exist in CLDC, for instance, and you will not find that out from memory.

## The preverification trap

A MIDlet jar that is merely compiled installs and then fails on the device:

```
907 Invalid JAR — missing stack map in startApp at label 43
```

CLDC's verifier requires `StackMap` attributes computed ahead of time. Modern
`javac` emits `StackMapTable` — the Java 6+ format — or nothing at this target,
so a preverification pass is mandatory. `build.sh` uses ProGuard's
`-microedition` mode, which produces them without needing a native preverifier
binary.

If you build by hand, do not skip this. The failure happens on the device, long
after the build said it succeeded.

## Language constraints

Everything under `ssh/src` is written for `-source 1.3`:

- No generics
- No enhanced `for`
- No `StringBuilder` — `StringBuffer` instead
- No autoboxing
- No `BigInteger`, no `java.security`, no `javax.crypto`
- No `BufferedInputStream`

The compiler enforces the API side. The syntax side it also enforces, but the
habit is worth having before you find out.

## Tests

```sh
spike2/run.sh
```

Compiles the client under CLDC constraints, then runs the vectors on the host
JVM. Compiling proves it will run on the device; executing proves it is
correct. Neither half needs hardware.

### Against a real server

```sh
docker start bbssh                # or any OpenSSH you can reach
tools/rekey-server.sh             # a server that rekeys every 64 KB
tools/ws-test-bridge.sh           # the bridge, in another shell
spike2/against-server.sh          # defaults to the project's container
```

Each of the two extra servers covers something a shared container cannot: a
rekey inside seconds instead of an hour, an authorised key, and an
authenticating bridge to reach SSH through.

When either is absent its tests print `SKIP` rather than passing quietly. A
test that stops running without saying so is worse than one that fails.

## Font atlases

Only needed if the character set changes:

```sh
tools/make_atlas.sh
```

Generates the three atlases from DejaVu Sans Mono. They are committed, so a
normal build does not run this.

## Publishing a build

```sh
# bump VERSION in build.sh first — the device refuses an install
# whose version equals the one already there, and says nothing about why
./build.sh
gh release create vX.Y.Z out/berryssh.jar out/berryssh.jad
```

See [Installing](Installing) for the MIME types any host must get right.
