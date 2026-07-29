# Building from source

No BlackBerry SDK. You need Docker (or OrbStack) and a host JDK.

```sh
git clone https://github.com/cobanov/berryssh
cd berryssh
lib/fetch.sh          # API stubs and ProGuard, from Maven Central
./build.sh            # -> out/berryssh.jad + out/berryssh.jar
```

## Tests

```sh
spike2/run.sh
```

Compiles under CLDC constraints, then runs the vectors on the host JVM.
Compiling proves it will *run* on the device; executing proves it is *correct*.
Neither half needs hardware.

Against a real server:

```sh
docker start bbssh                # or any OpenSSH you can reach
tools/rekey-server.sh             # rekeys every 64 KB, in another shell
tools/ws-test-bridge.sh           # the bridge, in another shell
spike2/against-server.sh
```

When either extra server is absent its tests print `SKIP` rather than passing
quietly.

## Publishing

```sh
# bump VERSION in build.sh first, or the device refuses the install
./build.sh
gh release create vX.Y.Z out/berryssh.jar out/berryssh.jad
```

See [Installing](Installing) for the MIME types any host must get right.

## Things that will bite you

**Preverification is mandatory.** A jar that is merely compiled installs and
then fails with `907 Invalid JAR — missing stack map`. CLDC's verifier wants
`StackMap` attributes computed ahead of time, and modern `javac` emits the
Java 6+ format or nothing. `build.sh` handles it with ProGuard's
`-microedition` mode; if you build by hand, do not skip it.

**The container is not optional.** CLDC wants class file version 47 and a
modern JDK cannot emit it — `-target 1.3` was removed. Compilation runs in
`eclipse-temurin:8-jdk` against the CLDC and MIDP stubs as the bootclasspath,
which is also what makes the compiler reject anything the device lacks.

**`-source 1.3` everywhere under `ssh/src`.** No generics, no enhanced `for`,
no `StringBuilder`, no autoboxing. No `BigInteger`, `java.security`,
`javax.crypto` or `BufferedInputStream` either — and note that CLDC's
`java.util.Random` has no `nextBytes`, which is the kind of thing you find out
from the stubs rather than from memory.

**Font atlases** only need regenerating if the character set changes:
`tools/make_atlas.sh`. They are committed.
