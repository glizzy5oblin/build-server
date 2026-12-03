# The build file: `.buildserver.yml`

A project's `.buildserver.yml` tells the build server what to build and how:
the commands to run, the configurations to pick from, what to keep as
artifacts, and what the build's container gets. This page describes every key.
The [README](../README.md#the-build-file) has the short version.

- [Where it goes](#where-it-goes)
- [A minimal file](#a-minimal-file)
- [Every key at a glance](#every-key-at-a-glance)
- [Keys](#keys): [`version`](#version) · [`project`](#project) ·
  [`toolchain`](#toolchain) · [`platform`](#platform) · [`workers`](#workers) ·
  [`commands`](#commands) · [`configurations`](#configurations-and-default_configuration) ·
  [`artifacts`](#artifacts) · [`directory`](#directory) ·
  [`network`](#network) · [`resources`](#resources) · [`packages`](#packages)
- [The build environment](#the-build-environment)
- [When a mistake is caught](#when-a-mistake-is-caught)
- [Other spellings](#other-spellings)
- [Writing one with `buildctl init`](#writing-one-with-buildctl-init)
- [Writing one on the dashboard](#writing-one-on-the-dashboard)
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
platform: linux               # linux (the default), windows or linux-arm64
workers: [fast]               # run on a worker host with these labels
directory: engine             # run in /workspace/engine; upload only it
network: download             # off (the default) or download
packages:                     # Debian packages added to the build image
  - libsdl2-dev
cache: true                   # keep ccache, cargo, npm and other caches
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
| [`platform`](#platform) | no | `linux`, `windows` or `linux-arm64` | `linux` |
| [`workers`](#workers) | no | a list of labels, or one | any host |
| [`commands`](#commands) | no | a list of shell commands, or one | nothing runs |
| [`configurations`](#configurations-and-default_configuration) | no | name → a list of commands, or one | none |
| [`default_configuration`](#configurations-and-default_configuration) | no | a name from `configurations` | none |
| [`artifacts`](#artifacts) | no | a list of paths or globs, or one | none |
| [`directory`](#directory) | no | a relative folder path | the project folder |
| [`network`](#network) | no | `off` or `download` | `off` |
| [`resources.cpus`](#resources) | no | a number from 0.01 to 1024 | `2` |
| [`resources.memory`](#resources) | no | a size with a unit, 64m to 1t | `1536m` |
| [`packages`](#packages) | no | a list of Debian package names, or one string of them | none |
| [`cache`](#cache) | no | `true` or `false` | `false` |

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
toolchain says (or a Windows build in the Windows image on top of it; see
[`platform`](#platform)), so this key doesn't pick a compiler. The image is Debian stable
with gcc, g++, make, Python, Go, Ruby, Java and Haskell, the current stable
Rust with clippy and rustfmt, Node.js 22 with npm, and git and git-lfs. A
`version` is accepted but not acted on yet. A tool the image lacks goes under
[`packages`](#packages).

### `platform`

What the build makes programs for: `linux` (the default, x86-64), `windows`
or `linux-arm64`. A submit can set it instead (`buildctl submit --platform
windows`, or Platform on the dashboard's Submit page), and that wins over the
file.

A Windows build runs on the same Linux workers, in the same sandbox, but in the
Windows image (`lan-build-windows:latest`): the shared build image plus the
tools that make Windows programs on Linux. It is refused at submit until a
worker has that image (`make image-windows`).

```yaml
platform: windows
commands:
  - x86_64-w64-mingw32-gcc -O2 -static -o /output/hello.exe hello.c
  - wine /output/hello.exe
```

| Tool | Makes | How |
|---|---|---|
| MinGW-w64 GCC | GNU-ABI `.exe` and `.dll` files for x64 and x86 | `x86_64-w64-mingw32-gcc` and `-g++`, `i686-w64-mingw32-gcc` and `-g++`, `-windres`. Add `-static`, or the program needs MinGW's runtime DLLs beside it |
| clang-cl | MSVC-ABI programs for x64 and Arm64, against Microsoft's C runtime and Windows SDK | `clang-cl /O2 hello.c /Fe/output/hello.exe`, and `--target=aarch64-pc-windows-msvc` for Arm. Also `lld-link`, `llvm-lib`, `llvm-rc` |
| cl.exe | Microsoft's own compiler (MSVC 14.52), run under Wine | `export PATH=/opt/msvc/bin/x64:$PATH` (or `arm64`), then `cl`, `link`, `lib`, `rc`, `mt` and `nmake` |
| Rust | `x86_64-pc-windows-msvc`, `aarch64-pc-windows-msvc` and `x86_64-pc-windows-gnu` | `cargo build --release --target x86_64-pc-windows-msvc`. The linkers, and the C compilers build scripts use, are set already |
| Go | any Windows target | `GOOS=windows GOARCH=amd64 go build` |
| CMake and Ninja | any of the C and C++ compilers above | `cmake -G Ninja -DCMAKE_TOOLCHAIN_FILE=/opt/windows/cmake/<name>.cmake`, where `<name>` is `mingw-x64`, `mingw-x86`, `clang-cl-x64`, `clang-cl-arm64`, `msvc-x64` or `msvc-arm64` |
| Packaging | installers, MSI packages and signatures | `makensis` (NSIS), `wixl` (MSI from WiX source) and `osslsigncode` (Authenticode) |
| Wine | runs 64-bit Windows programs, for tests | `wine /output/hello.exe` |

Things to know:

- Wine runs x64 programs only, not 32-bit or Arm64 ones. They build, but a
  test that runs them won't. The `mingw-x86` CMake file has no test emulator
  for that reason.
- The first time a build runs Wine (or cl.exe, which runs under it), Wine sets
  itself up in `HOME`. That takes a few seconds and about 770 MB of disk, and
  prints a few lines to the log, which are harmless.
- The Windows SDK's headers have mixed-case names (`Windows.h`, `WinSock2.h`)
  and Linux file names are case-sensitive. The image links both spellings for
  the SDK's own headers, but a project's own `#include` lines must match its
  files' case.
- With cl.exe and clang-cl, a program links Microsoft's C runtime into itself
  (`/MT`) unless it's built with `/MD`, which is CMake's default for them. A
  program built with `/MD` needs the Visual C++ Redistributable installed on
  the PC that runs it. To link it in under CMake, set
  `CMAKE_MSVC_RUNTIME_LIBRARY` to `MultiThreaded$<$<CONFIG:Debug>:Debug>`.
- The MinGW CMake files link GCC's runtime into every program and DLL
  (`-static`).
- A build that needs Windows itself, such as MSBuild, a Visual Studio
  solution or PowerShell, doesn't work here yet. Nor does .NET.
- Microsoft's compiler, C runtime and SDK are used under
  [Microsoft's license](https://go.microsoft.com/fwlink/?LinkId=2086102).

A `linux-arm64` build runs natively on an arm64 worker host, such as the Mac's
VM, in `lan-build-arm64:latest`. That image is the build image built for arm64
(`make image-arm64`), with the same tools, so a Linux build file usually
works unchanged. What it makes runs on arm64 Linux. The build is refused at
submit until a worker has that image.

```yaml
platform: linux-arm64
commands:
  - cargo build --release
  - cp target/release/hello /output/
```

A `linux` build always makes x86-64 programs. The Mac's worker takes those
builds too, and runs the x86-64 image under Rosetta, which is slower. It
takes one only once it has waited 30 seconds in the queue with no other
worker starting it, so while arch-desktop's workers are free, `linux`
builds run there. A build whose hosts are only the Mac starts at once. To
keep a `linux` build off the Mac entirely, pick hosts with
[`workers`](#workers).

### `workers`

Labels that pick the worker hosts the build may run on. It runs on any one
host that has every label listed. An admin gives each host its labels, on
the dashboard's System page; a host's own name works as a label too. The
dashboard's submit page lists the labels and hosts there are.

```yaml
workers: [fast]               # any host labelled fast
workers: [x86, fast]          # a host with both labels
workers: arch-desktop         # that host
```

A label is lowercase letters, digits, `.`, `_` and `-`, starting with a
letter or digit. Upper case is read as lower case. A submit can set the
labels instead (`buildctl submit --worker fast`, or the Workers field on the
dashboard), and replaces the file's.

The build is refused at submit if no host has the labels, or none of those
that do builds its [`platform`](#platform) or has the memory it asks for.
The build then waits for one of those hosts, even while another is idle.
Without `workers:` a build runs on any host.

An admin can also limit the hosts a user's builds may run on. Then every
build of theirs runs on one of those hosts, and `workers:` picks among them;
labels that only other hosts have are refused at submit.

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

- **One at a time, stopping at the first failure.** The first command that
  exits non-zero ends the build, which fails with that exit code, and the
  commands after it don't run.
- **In one shell.** A `cd`, an `export` or a variable carries on to the
  commands after it.
- **As shell syntax.** Pipes, redirection, globs, `$VAR`, `$(…)` and here
  documents work. It is `sh` (Debian's dash), not bash, so bash features such
  as `[[ ]]` and arrays are missing.
- **From `/workspace`**, the project as uploaded, or from
  `/workspace/<directory>` with [`directory`](#directory).
- **Within a time limit**, one hour unless the server's admin set another.
  The build file can't change it. A build past it is stopped and marked
  TIMED_OUT.

Each command stands on its own. A `;`, `||`, `&`, line break or `#` comment in
one command can't change how the others run, so `make check || true` covers
only `make check`, never a failure before it.

A command's exit status is the one `sh` gives it. In a `;` list
(`cd sub; make`) that is the last command's. A multi-line block runs like a
script: a failing line doesn't stop it, and its status is the last line's.
To stop at the first failing line, start the block with `set -e`, which then
holds for the rest of the build too:

```yaml
commands:
  - |
    set -e
    ./autogen.sh
    ./configure
  - make
```

A ` # note` after an unquoted command is a YAML comment, which YAML removes.
YAML also needs quotes around a command that starts with a character such as
`*`, `&`, `!`, `{`, `[`, `|`, `>`, `@`, `` ` `` or `%`, or that holds `: `.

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

`network: off`, `network: "off"` and leaving the key out all mean no
network. (YAML reads a bare `off` as false, which counts as `off` too.) A
bare `on`, `yes` or `true` is refused, because `download` is the profile with
network access.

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

### `cache`

```yaml
cache: true
```

Keeps what the build's tools download or compile on the worker host, so the
next build of the project starts with it instead of from nothing. It's off
unless the file says `cache: true`.

- Each user's project has its own cache on each worker host: no one else's
  builds can read or change it. Two of your projects don't share one either.
  The project is the file's `project:`, so a build given another name
  (`buildctl submit --name`) still uses the project's cache. Builds that run
  on another host start that host's cache over.
- It's mounted at `/cache`, and these variables point the tools at it:

  | Tool | Variable | Folder |
  |---|---|---|
  | ccache (gcc, g++, cc, c++, clang) | `CCACHE_DIR` | `/cache/ccache` |
  | Cargo (registry and git checkouts) | `CARGO_HOME` | `/cache/cargo` |
  | npm, pnpm, Yarn | `npm_config_cache`, `npm_config_store_dir`, `YARN_CACHE_FOLDER` | `/cache/npm`, `/cache/pnpm`, `/cache/yarn` |
  | pip | `PIP_CACHE_DIR` | `/cache/pip` |
  | Go | `GOMODCACHE`, `GOCACHE` | `/cache/go/mod`, `/cache/go/build` |
  | Gradle | `GRADLE_USER_HOME` | `/cache/gradle` |
  | Maven | `MAVEN_OPTS=-Dmaven.repo.local=…` | `/cache/maven` |
  | NuGet | `NUGET_PACKAGES` | `/cache/nuget` |

- `/usr/lib/ccache` is put first on `PATH` before the commands run, so `gcc`,
  `cc`, `make` and anything else that calls them compile through ccache.
  A compiler from [`packages`](#packages) (`clang-19`, say) gets a link there
  too. A build that sets `CC` itself can write `CC="ccache clang-19"`. ccache
  keeps at most 5 GB per project and drops its oldest entries past that. A
  large project can raise it with `export CCACHE_MAXSIZE=12G` in its first
  command: one build of the Linux kernel with a distribution's config needs
  more than 5 GB. `ccache -s` at the end of the commands logs the hit rate.
- Rust's `target/` folder and other build output stay in `/workspace`, which
  starts fresh every time. To reuse compiled crates, point Cargo at the cache
  with `CARGO_TARGET_DIR=/cache/target`.
- All caches on a host share 20 GB (the server's `LAN_BUILD_CACHE_BYTES`).
  After a build, the least recently used caches are removed until the rest
  fit. A cache a build is using is never removed. Anything in `/cache` may be
  gone by the next build, so a build must still work without it.
- Don't keep anything secret in it, such as a token a tool writes to its
  config: the next build of the project, from any branch, can read it.

## The build environment

What the commands can count on:

| | |
|---|---|
| Image | The shared build image (see [`toolchain`](#toolchain)), or for [`platform: windows`](#platform) the Windows image, or for `platform: linux-arm64` the arm64 build image, or a package layer on top of any of them |
| `/workspace` | The project as uploaded, writable. The commands start here, or in [`directory`](#directory) |
| `/output` | Empty and writable. Everything in it becomes an artifact, whether the build succeeds or fails (but not after a timeout) |
| `/tmp` | Writable, in memory (it counts against `resources.memory`), and programs can run from it |
| `/home/build` | `HOME`: empty, writable, on disk, and owned by the user the build runs as. Tool caches (Cargo, Go, npm) go here unless the build has [`cache`](#cache) |
| `/cache` | With [`cache: true`](#cache), the project's toolchain caches. Not there otherwise |
| Everything else | Read-only |
| User | root, but with every capability dropped and no way to gain any. It can't change a file's owner, mount anything or run `apt-get`. `TAR_OPTIONS=--no-same-owner` is set, so `tar` unpacks as it does for an ordinary user |
| Limits | `resources.cpus` and `resources.memory`, at most 512 processes, one hour by default |
| Network | As [`network`](#network) says |

Apart from [package layers](#packages) and [`/cache`](#cache), nothing
carries over from one build to the next. Each one starts from a fresh copy of
the upload, an empty `/output`, an empty `/tmp` and an empty `HOME`, so tool
caches are rebuilt every time unless the build has `cache: true`.

## When a mistake is caught

| When | What | Result |
|---|---|---|
| At submit | YAML that doesn't parse, a missing `project` or `toolchain`, a bad value, an unknown configuration, more memory than any worker gives, a platform no worker builds for, `workers:` labels no host you may use has | Refused. `buildctl` prints why, and so does the dashboard |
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

With `--platform windows` it writes Windows commands: MinGW-w64 GCC for C and
C++ (or CMake with the `mingw-x64` toolchain file when there is a
`CMakeLists.txt`), `GOOS=windows` for Go, and the `x86_64-pc-windows-msvc`
target for Rust.

```sh
buildctl init                                  # ./.buildserver.yml, toolchain detected
buildctl init myproj --dry-run                 # print it instead of writing it
buildctl init myproj --toolchain c --command make --command 'cp app /output/'
buildctl init flipcord --directory public      # build flipcord/public only
buildctl init mytool --platform windows        # .exe files, built on Linux
buildctl init mytool --platform linux-arm64    # arm64 Linux programs
```

Its options are `--toolchain`, `--command` (repeatable), `--name`,
`--directory`, `--network off|download` and `--platform`, and for the keys it
leaves out unless asked: `--package` (repeatable), `--cache`, `--artifact`
(repeatable), `--cpus`, `--memory` and `--worker` (repeatable). Each is checked
the way the server checks it, so a bad value is refused before anything is
written. It won't replace an existing file without `--force`.

```sh
buildctl init mytool --package cmake --package libssl-dev --cache
buildctl init mytool --artifact 'target/release/*.so' --memory 6g --worker mac
```

`buildctl init -i` (`--interactive`) asks about each setting instead, in turn:
name, folder, toolchain, platform, commands, network, packages, cache,
artifacts, CPUs, memory and workers. Each question offers what plain
`buildctl init` would write, or the option given on the command line, so
Enter keeps it, `-` clears it, and Ctrl-D stops without writing. It shows the
commands it plans and asks whether to use them; answer no to type your own,
one per line, ending a line with `\` to go on with the same command on the
next one and an empty line to finish. A wrong answer is explained and asked
again. At the end it shows the file and asks before writing it; with
`--dry-run` it prints the file instead.

## Writing one on the dashboard

The dashboard's **Build file** page makes the same file from a form, for a
project on a machine without `buildctl`. It shows the file beside the form and
checks it with the server's own parser as you type, so it says at once when a
value would be refused and why. **Starter commands** fills in commands that suit a
typical project in that language on that platform, and the network they need;
check them against your project. Configurations, artifacts, the folder
to build and the resource limits are in the sections below. **Copy** puts the
file on the clipboard and **Download** saves it; a browser may drop the leading
dot from the name, so save or rename it as `.buildserver.yml`. The page also
works without JavaScript: **Check the file** shows the file and any mistake.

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

A Windows program, built three ways (`--configuration clang-cl` or `msvc` to
pick another compiler):

```yaml
version: 1
project: c-windows-hello-world
toolchain: c
platform: windows
default_configuration: mingw
configurations:
  mingw:
    - x86_64-w64-mingw32-gcc -O2 -Wall -o /output/hello.exe hello.c
    - wine /output/hello.exe
  clang-cl:
    - clang-cl /nologo /O2 /W3 hello.c /Fe/output/hello.exe
    - clang-cl /nologo /O2 /W3 --target=aarch64-pc-windows-msvc hello.c /Fe/output/hello-arm64.exe
    - wine /output/hello.exe
  msvc:
    - export PATH=/opt/msvc/bin/x64:$PATH
    - cl /nologo /O2 /W3 hello.c /Fe:/output/hello.exe
    - wine /output/hello.exe
```

Rust for Windows, with an NSIS installer:

```yaml
version: 1
project: rust-windows-hello-world
toolchain: rust
platform: windows
commands:
  - cargo build --release --target x86_64-pc-windows-msvc
  - cp target/x86_64-pc-windows-msvc/release/hello.exe /output/
  - makensis -V2 installer.nsi
  - wine /output/hello.exe
```
