# The build file: `.buildserver.yml`

A project's `.buildserver.yml` tells the build server what to build and how:
the commands to run, the configurations to pick from, what to keep as
artifacts, and what the build's container gets. This page describes every key.
The [README](../README.md#the-build-file) has the short version.

- [Where it goes](#where-it-goes)
- [A minimal file](#a-minimal-file)
- [Every key at a glance](#every-key-at-a-glance)
- [Keys](#keys): [`version`](#version) · [`project`](#project) ·
  [`toolchain`](#toolchain) · [`platform`](#platform) ·
  [`commands`](#commands) · [`configurations`](#configurations-and-default_configuration) ·
  [`artifacts`](#artifacts) · [`directory`](#directory) ·
  [`network`](#network) · [`resources`](#resources) · [`packages`](#packages)
- [The build environment](#the-build-environment)
- [When a mistake is caught](#when-a-mistake-is-caught)
- [Other spellings](#other-spellings)
- [Writing one with `buildctl init`](#writing-one-with-buildctl-init)
- [Complete examples](#complete-examples)

## Where it goes

The file goes in the project's top folder, the one you submit. In an archive
(zip or tar.gz) it must be at the root: `.buildserver.yml`, not
`myproject/.buildserver.yml`. `buildctl submit <dir>` packs it that way.

The file is read twice:

- **At submit.** The API reads it from the upload. It refuses a file that
  doesn't parse, an unknown configuration, or more memory than any worker
  gives, so a bad build never reaches the queue. The memory also picks the
  queue the build goes on.
- **On the worker**, before the build starts, for the commands, network,
  packages, directory and artifact paths.

It must be UTF-8 YAML of at most 1 MiB, with a mapping at the top. An upload
without one still runs, but it runs nothing: the build succeeds with no
artifacts. `buildctl submit` warns about that before it uploads.

## A minimal file

```yaml
version: 1
project: hello
toolchain: c
commands:
  - gcc -O2 -Wall -o /output/hello hello.c
```

`project`, `toolchain` and something to run are all a build needs. Anything
the commands write to `/output` comes back as an artifact.

## Every key at a glance

```yaml
version: 1                    # the file format; 1 is the only one
project: ray-tracer           # the name builds are listed under
toolchain: rust               # or {name: rust, version: "1.83"}
platform: linux               # linux (the default) or windows
directory: engine             # run in /workspace/engine; upload only it
network: download             # off (the default) or download
packages:                     # Debian packages added to the build image
  - libsdl2-dev
commands:                     # run in order; the first failure stops the build
  - cargo build --release
  - cp target/release/ray-tracer /output/
configurations:               # named alternatives to commands:
  debug:
    - cargo build
    - cp target/debug/ray-tracer /output/
# default_configuration: debug  # run debug when the submit names none
artifacts:                    # workspace files to keep, as well as /output
  - "target/release/*.so"
resources:
  cpus: 4                     # default 2
  memory: 6g                  # default 1536m
```

| Key | Required | Value | Default |
|---|---|---|---|
| [`version`](#version) | no | the number `1` | `1` |
| [`project`](#project) | yes | a name, or `{name: …}` | |
| [`toolchain`](#toolchain) | yes | a name, or `{name: …, version: …}` | |
| [`platform`](#platform) | no | `linux` or `windows` | `linux` |
| [`commands`](#commands) | no | a list of shell commands, or one | nothing runs |
| [`configurations`](#configurations-and-default_configuration) | no | name → a list of commands, or one | none |
| [`default_configuration`](#configurations-and-default_configuration) | no | a name from `configurations` | none |
| [`artifacts`](#artifacts) | no | a list of paths or globs, or one | none |
| [`directory`](#directory) | no | a relative folder path | the project folder |
| [`network`](#network) | no | `off` or `download` | `off` |
| [`resources.cpus`](#resources) | no | a number from 0.01 to 1024 | `2` |
| [`resources.memory`](#resources) | no | a size with a unit, 64m to 1t | `1536m` |
| [`packages`](#packages) | no | a list of Debian package names, or one string of them | none |

Other top-level keys are ignored, so a misspelt key such as `comands:` is not
an error. It just leaves its setting at the default. If a build runs nothing
or behaves as if a key weren't there, check the spelling. Keys under
`resources:` are the exception: those are checked.

## Keys

### `version`

The file format. `1` is the only one so far, and a file without the key is
read as version 1. Write it as a number: `version: "1"` is refused.

### `project`

The name the build is listed under, on the dashboard and in `buildctl list`.
`project: ray-tracer` and `project: {name: ray-tracer}` mean the same.
Required.

A name sent with the upload (the API's `project_name` field) wins over this
one. An upload with neither is named after its archive.

### `toolchain`

The language the project is built with. Required. `buildctl init` writes
`c`, `go`, `haskell`, `java`, `node`, `python`, `ruby` or `rust`, but any name
is accepted. The mapping form also takes a version:

```yaml
toolchain:
  name: python
  version: "3.13"
```

Every build currently runs in the same shared build image, whatever its
toolchain says, so this key doesn't pick a compiler. The image is Debian stable
with gcc, g++, make, Python, Go, Ruby, Java and Haskell, the current stable
Rust with clippy and rustfmt, Node.js 22 with npm, and git and git-lfs. A
`version` is accepted but not acted on yet. A tool the image lacks goes under
[`packages`](#packages).

### `platform`

`linux` (the default) or `windows`. There are no Windows workers or
toolchains yet, so leave it out.

### `commands`

The build's shell commands, run in order. `commands: make` is the same as a
list of one. With neither commands nor a configuration, nothing runs and the
build succeeds.

```yaml
commands:
  - ./configure --prefix=/usr
  - make -j"$(nproc)"
  - make DESTDIR=/output install
```

How they run:

- **In one `sh`, joined with `&&`.** The worker runs
  `sh -c 'cmd1 && cmd2 && …'`. The first command that exits non-zero stops
  the build, and the build fails with that exit code.
- **In one shell.** A `cd`, an `export` or a variable carries on to the
  commands after it.
- **As shell syntax.** Pipes, redirection, globs, `$VAR` and `$(…)` work. It
  is `sh` (Debian's dash), not bash, so bash features such as `[[ ]]` and
  arrays are missing.
- **From `/workspace`**, the project as uploaded, or from
  `/workspace/<directory>` with [`directory`](#directory).
- **Within a time limit**, one hour unless the server's admin set another.
  The build file can't change it. A build past it is stopped and marked
  TIMED_OUT.

Because the commands are joined into one line, a command with its own `;`,
`||`, `&`, line break or `#` comment changes what the rest of the line means:

| You write | The worker runs | What happens |
|---|---|---|
| `make` then `make check \|\| true` | `make && make check \|\| true && …` | when `make` fails, `true` rescues it and the build carries on |
| `cd sub; make` | `… && cd sub; make && …` | `make` and everything after it run even when an earlier command failed |
| `"make  # build it"` (quoted) | `make  # build it && …` | everything after the `#` is a shell comment, so no later command runs, and the build succeeds |
| a `\|` block of several lines | `… && line1↵line2 && …` | a line break acts as `;`, as in the second row |

Wrap such a command in braces, which keep it in the same shell:
`{ make check || true; }`. Move anything longer into a script in the
project, such as `sh ci/build.sh`, rather than a multi-line block. A
` # note` after an unquoted command is a YAML comment, which YAML removes, so
it's safe; inside quotes it becomes part of the command. YAML also needs quotes
around a command that starts with a character such as `*`, `&`, `!`, `{`,
`[`, `|`, `>`, `@`, `` ` `` or `%`, or that holds `: `.

When a configuration is in effect, `commands:` doesn't run.

### `configurations` and `default_configuration`

Named sets of commands that run instead of `commands:`. Each one is a list of
commands or a single string, and runs the same way as `commands:`.

```yaml
commands:
  - make release
configurations:
  debug: make debug
  test:
    - make
    - make check
```

Which commands run:

1. The configuration named at submit: `buildctl submit --configuration debug`,
   the configuration picker on the dashboard's Submit page, or the API's
   `configuration` field. A name the file doesn't define is refused at submit.
2. Otherwise `default_configuration`, if the file sets it. It must name one of
   the `configurations`.
3. Otherwise `commands:`.

With `default_configuration` set, `commands:` never runs, so such a file needs
no `commands:`. No name selects `commands:`, so to offer both, make each one a
configuration. A rebuild uses the configuration of the build it repeats.

### `artifacts`

```yaml
artifacts:
  - target/release/ray-tracer
  - dist                     # a folder: every file in it
  - "build/**/*.so"          # ** is any number of folders
```

Files the build leaves in the workspace, to keep as artifacts as well as
whatever is in `/output`, so a build can leave its files where its tools put
them. A single path can be given as a string.

- The paths are relative to the folder the commands run in (`/workspace`, or
  `/workspace/<directory>`), with `/` between folders. Absolute paths and `..`
  are refused at submit.
- `*`, `?` and `[…]` match within a name, and `**` matches any number of
  folders. `**` must be a whole folder name (`build/**/*.so`, not
  `build/a**`). Quote a pattern that starts with `*`, which YAML would
  otherwise read as an alias.
- At most 100 entries. Duplicates are dropped.

The worker collects them when the build ends, as it does `/output`, whether the
build failed or not. A build that times out or is cancelled keeps nothing.
Each file keeps its path from that folder as its name
(`dist/app.tar.gz`). Symlinks, and anything reached through one, are skipped.
When `/output` has a file with the same name, that one is kept. At most 1,000
files come from these paths. A path that matches nothing gets a line in the
build log but doesn't fail the build. Files in `/tmp` are gone by then, so
anything to keep must be in the workspace or `/output`.

### `directory`

```yaml
directory: public
```

The folder next to `.buildserver.yml` that the build uses. The commands run in
it (`/workspace/public`), and `buildctl submit` uploads only it and the
`.buildserver.yml`, at their paths, so `/workspace` holds both. A definition
can then sit above the source it builds, next to a folder that must not be
uploaded:

```
flipcord/
  .buildserver.yml     # directory: public
  public/              # uploaded and built
  private/             # stays on your machine
```

- The path is relative, with `/` between folders (`apps/web`). A path outside
  the project (`..`) or an absolute path is refused at submit.
- The worker fails the build if the upload has no such folder, or if it is a
  symlink.
- An archive submitted as it is (a zip, or from the dashboard) goes up whole,
  and the commands still run in that folder.
- Write the key on one line, at the top level, plain or quoted
  (`directory: public` or `directory: "apps/web"`). buildctl reads it without
  a YAML parser and refuses any other form.

`buildctl init <project> --directory public` detects the toolchain from that
folder and writes the key.

### `network`

```yaml
network: download
```

- **`off`**, the default: the container has no network at all, not even DNS.
- **`download`**: internet access, to fetch Go modules, crates, npm packages
  and the like. The worker hosts' firewall still blocks the LAN, the private
  address ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), the
  Tailscale network, the host's own services, link-local and multicast. A build
  can reach the internet, but not the build server, your other machines or
  anything else on its host.

To turn the network off, leave the key out. If you do write it, quote it:
`network: "off"`. YAML reads a bare `off` as false, and the build is refused
with `Unsupported network profile: False`. `buildctl init` writes it quoted.

The network for installing [`packages`](#packages) is separate. Packages are
always installed with network access, and the build itself still runs with its
own setting.

### `resources`

```yaml
resources:
  cpus: 4        # default 2
  memory: 6g     # default 1536m
```

The build container's limits.

- **`cpus`**: a number of CPUs, from 0.01 to 1024. Fractions such as `1.5`
  work.
- **`memory`**: a size with a unit, from 64m to 1t. The units `k`, `m`, `g`
  and `t` are powers of 1024, as they are for docker, so `6g`, `1536m`,
  `1.5GiB` and `6 GB` all work. A bare number such as `4096` is refused,
  because it could mean bytes or MiB.
- Any other key under `resources:` is refused, so a misspelt one can't leave a
  build on the defaults.

Memory routes the build. At submit, the API refuses a build that needs more
memory than any worker gives. Otherwise it puts the build on the queue for its
memory, rounded up to a tier: whole GiB up to 16 GiB, then 4 GiB steps up to
64 GiB, and coarser above. Each worker takes builds from every tier that fits
in the memory it gives builds, largest first. So a build only reaches a worker
with room for it, and a big host runs the builds only it can take before small
ones. A worker gives builds its host's RAM less 1 GiB, unless its admin set
another amount.

CPUs aren't routed. Don't ask for more CPUs than any worker host that takes
the build's memory has.

The process limit (512) and the time limit are set by the server, not here.

### `packages`

```yaml
packages:
  - libwebkit2gtk-4.1-dev
  - libgtk-3-dev
  - patchelf
```

Debian packages the build needs beyond the build image. A build can't install
anything itself, because its root filesystem is read-only and it has no root
capabilities, so this is how a project gets extra libraries and tools. One
string of space-separated names works too: `packages: libgtk-3-dev patchelf`.

- The worker installs them with `apt-get install --no-install-recommends` into
  a package layer, an image on top of the build image tagged
  `lan-build-deps:<hash>`, and runs the build from it.
- The hash covers the package names and the build image. The first build with
  a set installs it, and its apt output is in the build log. Later builds on
  that host with the same set start straight away. Two workers on one host
  wait for each other rather than install the same set twice. Updating the
  build image starts every set over.
- Packages are installed with network access even when the build has
  `network: off`.
- Names only, as Debian spells them: lowercase letters, digits, `+`, `-` and
  `.`, at least two characters (`libgtk-3-dev`, `g++`). No versions
  (`foo=1.2`), architectures (`foo:amd64`) or apt options. The list is sorted
  and duplicates are dropped. At most 100 names, of at most 128 characters
  each.
- Installing has 20 minutes. A package that doesn't exist or won't install
  fails the build before its commands run.

## The build environment

What the commands can count on:

| | |
|---|---|
| Image | The shared build image (see [`toolchain`](#toolchain)), or a package layer on top of it |
| `/workspace` | The project as uploaded, writable. The commands start here, or in [`directory`](#directory) |
| `/output` | Empty and writable. Everything in it becomes an artifact, whether the build succeeds or fails (but not after a timeout) |
| `/tmp` | Writable, in memory (it counts against `resources.memory`), and programs can run from it. `HOME=/tmp`, so tool caches (cargo, Go, npm) go here |
| Everything else | Read-only |
| User | root, but with every capability dropped and no way to gain any. It can't change a file's owner, mount anything or run `apt-get`. `TAR_OPTIONS=--no-same-owner` is set, so `tar` unpacks as it does for an ordinary user |
| Limits | `resources.cpus` and `resources.memory`, at most 512 processes, one hour by default |
| Network | As [`network`](#network) says |

Apart from [package layers](#packages), nothing carries over from one build
to the next. Each one starts from a fresh copy of the upload, an empty
`/output` and an empty `/tmp`, so tool caches are rebuilt every time.

## When a mistake is caught

| When | What | Result |
|---|---|---|
| At submit | YAML that doesn't parse, a missing `project` or `toolchain`, a bad value, an unknown configuration, more memory than any worker gives | Refused. `buildctl` prints why, and so does the dashboard |
| Before the commands | A `directory:` the upload doesn't have, or that is a symlink. A package that won't install | The build fails, with the reason in its log |
| During the build | A command exits non-zero | The build fails with that exit code |
| | The time limit passes | TIMED_OUT |
| After the build | An `artifacts:` path matches nothing | A line in the build log, and the build is unaffected |

## Other spellings

Older files may use other names for some keys, and the server still reads them:
`build:` for `commands:`, `artifact_paths:` for `artifacts:`,
`resource_limits:` for `resources:`, and `language:` for `name:` under
`toolchain:`. Prefer the names on this page. When a file has both, the one on
this page wins.

## Writing one with `buildctl init`

`buildctl init [dir]` writes a `.buildserver.yml` for a project. It needs no
server or token. It picks the toolchain from manifest files (`Cargo.toml`,
`go.mod`, `package.json`, `pom.xml`, `*.cabal`, `Gemfile`, `pyproject.toml`,
...) or, failing that, from the most common source file type. It writes
commands that fit the build image: compiled languages build into `/output`,
Node projects install their packages with npm and then run the build script or
the entry file, and Python and Ruby run the entry file. It sets
`network: download` when the build must fetch modules, crates or npm packages,
and warns when the project needs a tool the image lacks.

```sh
buildctl init                                  # ./.buildserver.yml, toolchain detected
buildctl init myproj --dry-run                 # print it instead of writing it
buildctl init myproj --toolchain c --command make --command 'cp app /output/'
buildctl init flipcord --directory public      # build flipcord/public only
```

Its options are `--toolchain`, `--command` (repeatable), `--name`,
`--directory`, `--network off|download` and `--platform`. It won't replace an
existing file without `--force`.

## Complete examples

The smallest useful file:

```yaml
version: 1
project: ruby-hello-world
toolchain: ruby
commands:
  - ruby hello.rb
```

A C program with a debug build to pick at submit
(`buildctl submit . --configuration debug`):

```yaml
version: 1
project: c-hello-world
toolchain: c
commands:
  - gcc -O2 -Wall -o /output/hello hello.c
  - /output/hello
configurations:
  debug:
    - gcc -O0 -g -Wall -o /output/hello-debug hello.c
    - /output/hello-debug
```

Java with no `commands:`, where `jar` runs unless the submit names `run`:

```yaml
version: 1
project: java-hello-world
toolchain: java
default_configuration: jar
configurations:
  jar:
    - javac -d /tmp/classes HelloWorld.java
    - jar --create --file /output/hello.jar --main-class HelloWorld -C /tmp/classes .
    - java -jar /output/hello.jar
  run:
    - javac -d /tmp/classes HelloWorld.java
    - java -cp /tmp/classes HelloWorld
```

A Node package that fetches its dependencies from npm:

```yaml
version: 1
project: node-hello-world
toolchain: node
network: download
commands:
  - npm install --no-audit --no-fund
  - node hello.js
  - npm pack --pack-destination /output
```

A Python program that needs a Debian package:

```yaml
version: 1
project: python-hello-world
toolchain: python
packages:
  - python3-yaml
commands:
  - python3 hello.py
  - python3 -m zipapp . -m hello:main -o /output/hello.pyz
```

A Go module in a subfolder, uploaded without the rest of the project:

```yaml
version: 1
project: go-hello-world
toolchain: go
directory: hello
commands:
  - go build -o /output/hello .
  - /output/hello
```

Haskell, keeping a binary the compiler leaves in the workspace:

```yaml
version: 1
project: haskell-hello-world
toolchain: haskell
commands:
  - ghc -O2 -outputdir /tmp/ghc -o hello Main.hs
  - ./hello
artifacts:
  - hello
```

A bigger Rust build with more CPUs and memory:

```yaml
version: 1
project: ray-tracer
toolchain: rust
network: download
commands:
  - cargo build --release
  - cp target/release/ray-tracer /output/
resources:
  cpus: 4
  memory: 6g
```
