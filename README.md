<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.png">
    <img alt="LAN Build Server: submit a project from the terminal or the browser, and a worker builds it in a locked-down container and hands back the logs and the artifacts." src="docs/assets/banner-dark.png" width="100%">
  </picture>
</p>

<p align="center">
  <a href="#for-developers"><img alt="Python 3.11+" src="https://img.shields.io/badge/python-3.11%2B-4f8ef7?style=flat-square&logo=python&logoColor=white&labelColor=161a23"></a>
  <a href="docs/backend.md"><img alt="FastAPI: API and dashboard" src="https://img.shields.io/badge/FastAPI-API%20%2B%20dashboard-43c486?style=flat-square&logo=fastapi&logoColor=white&labelColor=161a23"></a>
  <a href="#how-it-works"><img alt="SQLite in WAL mode" src="https://img.shields.io/badge/SQLite-WAL-4fb6f2?style=flat-square&logo=sqlite&logoColor=white&labelColor=161a23"></a>
  <a href="#how-it-works"><img alt="Queue: Valkey and RQ" src="https://img.shields.io/badge/queue-Valkey%20%2B%20RQ-f2606f?style=flat-square&labelColor=161a23"></a>
  <a href="#features"><img alt="Builds in rootless Docker" src="https://img.shields.io/badge/builds-rootless%20Docker-4f8ef7?style=flat-square&logo=docker&logoColor=white&labelColor=161a23"></a>
  <a href="#quick-setup"><img alt="Hosts: Arch Linux and systemd" src="https://img.shields.io/badge/hosts-Arch%20Linux%20%C2%B7%20systemd-4fb6f2?style=flat-square&logo=archlinux&logoColor=white&labelColor=161a23"></a>
  <a href="#for-developers"><img alt="Tests: pytest" src="https://img.shields.io/badge/tests-pytest-e8ad40?style=flat-square&logo=pytest&logoColor=white&labelColor=161a23"></a>
  <a href="#how-it-works"><img alt="Self-hosted, no cloud needed" src="https://img.shields.io/badge/self--hosted-no%20cloud%20needed-8a93a6?style=flat-square&labelColor=161a23"></a>
</p>

<p align="center">
  <a href="#quick-setup"><b>Quick setup</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#the-dashboard">Dashboard</a> ·
  <a href="#buildctl">buildctl</a> ·
  <a href="#the-build-file">Build file</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#configuration">Configuration</a> ·
  <a href="#troubleshooting">Troubleshooting</a>
</p>

A private, self-hosted build server for your network. Hand it a project, as a
directory, zip or tarball, from the `buildctl` CLI or the web dashboard. A
worker builds it in a restricted, rootless Docker container and keeps the log,
the exit code and whatever the build wrote to `/output`.

No cloud account, no registry, no monthly bill. Just your LAN.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/overview-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/overview-light.png">
  <img alt="The dashboard overview: running and queued builds, the last 24 hours, recent builds and worker hosts." src="docs/screenshots/overview-dark.png" width="100%">
</picture>

## Features

<table>
<tr>
<td width="50%" valign="top">
<b>Builds that can't touch the host</b><br>
Every build runs in rootless Docker with all capabilities dropped, a
read-only root filesystem, none of the host's files but its own workspace,
CPU, memory and process limits, and no network unless its build file asks to
download.
</td>
<td width="50%" valign="top">
<b>Routed by memory</b><br>
A build says how much memory it needs and waits for a worker with room for it,
so big builds go to the big machine. A build no worker could run is refused
when you submit it, not after an hour in the queue.
</td>
</tr>
<tr>
<td valign="top">
<b>Logs as they happen</b><br>
The log streams while the build runs, with line numbers, errors and warnings
picked out, search, follow and wrap toggles, and a raw download.
</td>
<td valign="top">
<b>Artifacts and history</b><br>
Whatever the build writes to <code>/output</code> becomes a download. Builds
are kept for 30 days, and each project always keeps its newest successful
build.
</td>
</tr>
<tr>
<td valign="top">
<b>Browser or terminal</b><br>
Drag and drop an archive, rebuild, cancel and download from the dashboard, or
script it all with <code>buildctl</code>, which can also write the build file
for you.
</td>
<td valign="top">
<b>Accounts and devices</b><br>
People sign in with a password or an API token. Admins approve new accounts
and devices by a short code, set roles, and can revoke any device.
</td>
</tr>
</table>

## Quick setup

**1. Prepare each host** (needs sudo):

```sh
sudo sh setup-phase1.sh   # packages, accounts, storage, lingering (idempotent)
make firewall             # nftables table blocking container traffic
make dropin               # pin rootless Docker data-root
```

The script ends with what's left to do on that host. The API host also needs
Valkey, and the script lists the steps for it. `make firewall` on the API host
also limits the API, dashboard and Valkey ports to loopback, the LAN and the
tailnet (`deployment/lan-build-firewall-api.nft`).

Then give Valkey passwords, with its own user for the API and for each worker
host: `sudo sh deployment/valkey-auth.sh worker` on each worker host, then the
`server` command it prints on the API host (the script's header has the steps).

**2. Start the services.** On arch-server, the API and the dashboard:

```sh
make install-services
sudo systemctl enable --now lan-build-api.service lan-build-web.service
```

On arch-desktop, the workers. Each one reads its own env file, so first copy
`deployment/worker-1.env.example` to `/etc/lan-build-server/worker-1.env` and
`worker-2.env` and fill them in, then:

```sh
make install-services
sudo systemctl enable --now lan-build-worker@1.service lan-build-worker@2.service
```

**3. Build the build image** on every host that runs workers. Run it again to
update the toolchains:

```sh
make image
```

`deployment/build-image/Dockerfile` defines it: Debian stable with gcc, g++,
make, Python, Go, Ruby, Java and Haskell, the current stable Rust with clippy
and rustfmt, Node.js 22 with npm, and git and git-lfs. A build can't install
anything itself (its root filesystem is read-only); a project that needs more
Debian packages lists them in its `.buildserver.yml` (see
[Packages](#packages)), and a tool nearly every build needs goes in the
Dockerfile. A build runs as root inside the container but without root's
capabilities, so it can't change a file's owner; the worker sets
`TAR_OPTIONS=--no-same-owner` so that tar unpacks the way it does for an
ordinary user and doesn't fail on that.

**4. Create the first admin and register the toolchains.** On arch-server, as
the user the services run as:

```sh
api="sudo -u buildapi /home/user/lan-build-server/venv/bin/lan-build-api"
$api create-admin <name>          # prints an API token for buildctl, once
$api set-password <name>          # so you can sign in to the dashboard
$api add-toolchain python --language python --platform linux
# …repeat add-toolchain for the languages you build (for the submit page)
```

**5. Open the dashboard** and submit your first project:

```
http://arch-server.local:8081/
```

(Old `:8080` links still work: the API sends browsers to the dashboard.)

Or from the CLI:

```sh
buildctl login                        # paste a token from Account → API tokens
buildctl submit examples/python-hello-world.zip
buildctl status <job-id>
```

For your own project, `buildctl init` writes the `.buildserver.yml`:

```sh
buildctl init myproject               # detect the toolchain, write the file
buildctl submit myproject --wait
```

## The dashboard

The dashboard is the main interface. It runs as its own service,
`lan-build-web.service`, on port 8081, apart from the API on 8080. It reads
the same database and log files, so pages load in milliseconds, and it never
calls the API, so worker traffic, artifact transfers, big uploads or an API
restart can't slow it down or take it offline. systemd also gives it a bigger
CPU and I/O share than the rest. Pages keep themselves current while the tab is
visible: the overview every 3 seconds, a running build's log every second.

<table>
<tr>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/build-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/build-light.png">
  <img alt="A running kernel build with its live log, a warning highlighted." src="docs/screenshots/build-dark.png">
</picture>
<p align="center"><b>Live logs</b><br><sub>A kernel build streaming, with its warning picked out</sub></p>
</td>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/builds-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/builds-light.png">
  <img alt="The builds list with search, state filters and a worker filter." src="docs/screenshots/builds-dark.png">
</picture>
<p align="center"><b>Every build</b><br><sub>Search, and filter by state or worker</sub></p>
</td>
</tr>
<tr>
<td valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/submit-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/submit-light.png">
  <img alt="The new build page: a drop zone for the archive, a project name and a configuration." src="docs/screenshots/submit-dark.png">
</picture>
<p align="center"><b>New build</b><br><sub>Drop an archive, pick a configuration</sub></p>
</td>
<td valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/workers-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/workers-light.png">
  <img alt="The workers page: a host's heartbeat, CPU, memory, disk and current builds." src="docs/screenshots/workers-dark.png">
</picture>
<p align="center"><b>Workers</b><br><sub>Heartbeat, load, and what each host is building</sub></p>
</td>
</tr>
<tr>
<td valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/requests-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/requests-light.png">
  <img alt="Access requests: an account request and a device request, each with a code to approve." src="docs/screenshots/requests-dark.png">
</picture>
<p align="center"><b>Access requests</b><br><sub>Approve accounts and devices by code</sub></p>
</td>
<td valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/users-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/users-light.png">
  <img alt="The users page: roles, how each person signs in, devices and recent activity." src="docs/screenshots/users-dark.png">
</picture>
<p align="center"><b>Users</b><br><sub>Roles, passwords, tokens and sign-ins</sub></p>
</td>
</tr>
</table>

<details>
<summary><b>Every page</b></summary>
<br>

- **Overview**: running builds with live timers, the queue in the order
  workers will take it, the last 24 hours (success rate, failures), recent
  builds and worker hosts
- **Builds**: every build, with search, state filters (active, succeeded,
  failed, cancelled) and a worker filter
- **Build page**: the log streams while the build runs (line numbers,
  errors and warnings highlighted, follow and wrap toggles, raw `.txt`),
  plus summary, artifacts, download-all and cancel
- **Submit**: drag-and-drop upload with a progress bar, a toolchain picker,
  and a `.buildserver.yml` example. The archive goes up in pieces of at most
  8 MiB, so it works behind a proxy that caps request size (such as Cloudflare's
  100 MB) and resumes from the last piece if the connection drops
- **Workers**: each host's heartbeat, CPU/memory/disk, current build and
  24-hour results
- **Toolchains**: registered toolchains and their images
- **Access** (admins): approve device requests, add users, revoke devices

Cancelling a queued build cancels it at once. Cancelling a running build
asks its worker, which stops the container within a few seconds.

Themes: system, light or dark, with five accent colours, under the theme
button in the sidebar. The layout works on phones.

</details>

### Accounts and access

Ask for an account on the sign-in page with a username and password; once an
admin approves it, sign in with them, and the account page shows your API
token for buildctl once. A browser can also be approved by code, or signed in
with a token. To give an admin a password from a shell:

```sh
sudo -u buildapi /home/user/lan-build-server/venv/bin/lan-build-api set-password <admin>
```

## buildctl

```sh
buildctl login [--token T|-]             # store a token made on the dashboard
buildctl whoami                          # who the stored token signs in as
buildctl enroll                          # request enrollment, show code, wait
buildctl init [dir]                      # write dir/.buildserver.yml (default: .)
                [--toolchain T]          #   instead of detecting it
                [--command CMD]...       #   instead of the generated commands
                [--name N]               #   project name (default: dir name)
                [--directory DIR]        #   build only dir/DIR (writes directory:)
                [--network off|download] [--platform P]
                [--force] [--dry-run]    #   replace an existing file / just print it
buildctl submit <path> [--target T]      # submit a project (directory, zip or tar.gz)
                   [--version V]         #   pick a toolchain/version
                   [--platform P]        #   linux | windows
                   [--configuration C]   #   named build configuration
                   [--wait]              #   block until the build finishes
buildctl status <job-id>                 # current state of a build
buildctl logs <job-id> [--follow]        # logs; --follow streams new output
buildctl list                            # your recent builds
buildctl cancel <job-id>                 # cancel a build (stops it if running)
buildctl artifacts <job-id>              # list artifacts
                    [--download <file>]  #   save them all as one zip
                    [--extract <dir>]    #   unpack them into a local directory
```

`buildctl init` works offline. It picks the toolchain from manifest files
(`Cargo.toml`, `go.mod`, `package.json`, `pom.xml`, `*.cabal`, `Gemfile`,
`pyproject.toml`, ...) or, failing that, from the most common source file
type. Its commands fit the default build image: compiled languages build into
`/output`, so the program becomes the build's artifact, Node projects install
their packages with npm and then run the build script or the entry file, and
Python and Ruby run the entry file. It sets `network: download` when the build
must fetch Go modules, crates or npm packages, and warns when the project needs
a tool the image lacks (pip, cmake, Maven, Gradle, cabal). `buildctl submit` on a
directory without a `.buildserver.yml` warns that the build will run nothing.
A `.buildignore` there lists more paths to leave out of the upload, in
`.gitignore` style (`!build/` keeps folders the built-in list leaves out), and
`directory:` narrows it to one folder
([client/buildctl/README.md](client/buildctl/README.md)).

**Server address** resolution order: `--server` flag →
`BUILDCTL_SERVER_URL` environment variable → `~/.buildctl/config.json` →
`arch-server.local` (mDNS, works on the LAN). Away from the LAN, point it at
arch-server's Tailscale address instead.

## The build file

A project's `.buildserver.yml` says what to build and how. The worker reads it
from the upload, and `buildctl init <dir>` writes one for you:

```yaml
version: 1
project: ray-tracer
toolchain: rust
network: download            # fetch crates; builds are offline by default
commands:                    # run in order from /workspace, the project root
  - cargo build --release
  - cp target/release/ray-tracer /output/
configurations:              # buildctl submit --configuration debug
  debug:
    - cargo build
    - cp target/debug/ray-tracer /output/
resources:
  cpus: 4
  memory: 6g
```

Files a build writes to `/output` are collected as its artifacts, and so are
the files `artifacts:` lists. A configuration's commands run instead of
`commands:`.

[docs/build-file.md](docs/build-file.md) is the full reference: every key
and its default, how the commands run, what the build's container provides,
and when a mistake is caught.

`examples/` holds one hello-world project per language (Python, Node, Rust,
Go, C, Ruby, Java, Haskell), each showing a different option of this file:
configurations, resources, network, packages, directory and artifacts. Each
also comes as a flat, submit-ready zip:

```sh
buildctl submit examples/python-hello-world.zip
```

See `examples/README.md` for the layout and submission flow.

### Artifacts

```yaml
artifacts:
  - target/release/ray-tracer
  - dist                     # a folder: every file in it
  - "build/**/*.so"          # ** is any number of folders
```

Files the build leaves in the workspace, to keep as artifacts as well as
what's in `/output`, so a build can leave its files where its tools put them.
The paths are relative to the folder the commands run in (`/workspace`, or
`/workspace/<directory>`), with `/` between folders; absolute paths and `..`
are refused at submit. `*`, `?` and `[…]` match within a name and `**` any
number of folders. Quote a pattern that starts with `*`, which YAML would
otherwise read as an alias.

The worker collects them when the build ends, as it does `/output`, failed or
not. Each keeps its path from that folder as its name (`dist/app.tar.gz`).
Symlinks, and anything reached through one, are skipped. When `/output` has a
file by the same name, that one is kept. At most 1,000 files come from these
paths. A path that matches nothing gets a line in the build log; it doesn't
fail the build. Files in `/tmp` are gone by then.

### Directory

```yaml
directory: public
```

The folder next to `.buildserver.yml` that the build uses: the commands run
in it (`/workspace/public`) and `buildctl submit` uploads only it and the
`.buildserver.yml`, at their paths, so `/workspace` holds both. A definition
can then sit above the source it builds, beside a private repo that must not
be uploaded. The path is relative with `/` between folders; one outside the
project (`..`) is refused at submit, and the worker fails the build if the
upload has no such folder or it is a symlink. An archive submitted as it is
(a zip, or from the dashboard) goes up whole, and the commands still run in
that folder. Write the key on one line (`directory: public`), as buildctl
reads it without a YAML parser.

### Resources and routing

```yaml
resources:
  cpus: 4        # default 2
  memory: 6g     # default 1536m
```

These are the build container's limits. `memory` needs a unit: `k`, `m`,
`g` or `t`, which are powers of 1024 as they are for docker (`6g`, `1536m`,
`1.5GiB` and `6 GB` all work). Other keys under `resources` are refused, so a
misspelt one can't leave a build on the defaults.

The API reads `.buildserver.yml` from the upload when a build is submitted:
a definition error or an unknown configuration is refused straight away, and
so is a build that needs more memory than any worker takes. Otherwise the
build goes on the queue for its memory, rounded up to a tier: whole GiB up
to 16 GiB (`builds-2g` ... `builds-16g`), 4 GiB steps up to 64 GiB, and
coarser above. Each worker listens on every tier its memory for builds holds,
largest first, so a build only reaches a worker with room for it, and a big
host takes the builds only it can run before small ones.

A worker gives builds its host's RAM less 1 GiB, or `LAN_BUILD_WORKER_MEMORY`
from its env file. Each worker on a host gives builds that much, so two
workers on one host can run two large builds at once. The dashboard's
workers page shows what each host takes. CPUs aren't routed: `cpus` must not
be more than the CPU count of any host that takes the build's memory.

### Packages

```yaml
packages:
  - libwebkit2gtk-4.1-dev
  - libgtk-3-dev
  - patchelf
```

Debian packages the build needs beyond the build image. The worker installs
them with `apt-get install --no-install-recommends` in an image on top of the
build image, a package layer tagged `lan-build-deps:<hash>`, and runs the
build from it. The hash covers the package names and the build image, so the
first build with a set installs it (its apt output is in the build log) and
later builds on that host start straight away. Two workers on one host wait
for each other rather than install the same set twice. `make image` starts
every set over on the new image.

Packages are installed with network access even when the build has
`network: off`; the build itself still runs with its own setting. Names must be
Debian package names (`libgtk-3-dev`, `g++`): no versions, architectures or
apt options, at most 100. Installing has 20 minutes, and a package that doesn't
exist or won't install fails the build before it starts.

A worker removes layers no build has used for 7 days. It also deletes
dangling images, such as build images `make image` has replaced, and build
cache unused for 7 days.

## How it works

```mermaid
flowchart LR
    you(["you<br/>buildctl · browser"]) -->|upload| api
    subgraph server ["arch-server · always on"]
        api["API :8080<br/>dashboard :8081"]
        api --- db[("SQLite + storage<br/>builds · logs · artifacts")]
        api -->|job ID| q[["Valkey queue<br/>one per memory tier"]]
    end
    subgraph desktop ["arch-desktop · when on"]
        w["lan-build-worker@1<br/>lan-build-worker@2"] --> c["rootless Docker<br/>no caps · read-only · offline"]
    end
    q -->|job ID| w
    w -->|state · logs · artifacts| api
```

Two machines share one queue and database:

| | arch-server (always on) | arch-desktop (part-time) |
|---|---|---|
| Role | API, dashboard, queue, database, storage | 2 workers, when on |
| Specs | 4 CPUs, 3.7 GiB | 16 CPUs, 31 GiB |
| Takes builds that need up to | none: it runs no worker | 14 GiB each, two at once |

arch-server only takes builds and hands them out, so a build never competes
with the API and dashboard for its memory. To run a worker there anyway:
`make image`, write `/etc/lan-build-server/worker-1.env`, then
`sudo systemctl enable --now lan-build-worker@1`.

Builds wait in the queue while arch-desktop is off and start when it's back.
Shutting it down mid-build is safe. A worker told to stop (a restart, a
deploy, a shutdown) stops its build within seconds and hands it back to run
again from the start. If a worker dies without a word (a crash, a power cut),
the API takes its build back once the worker has been silent for about 3 minutes.
A build is run again at most twice; the third stop fails it, and a build
stopped while its artifacts are being collected fails at once.

Workers pull job IDs from the queue, fetch details over an authenticated
worker API, build inside a restricted container, and report state, logs
and artifacts back through that API. Only the API writes the database and
stored files; workers have no direct database access. They also heartbeat
every 30s (host name, CPU, memory, disk, and the memory they give builds),
which is what powers the dashboard's workers page and the submit check on
build memory.

## Configuration

The backend reads `.env` (never committed): copy `.env.example` and edit.
Key settings:

| Setting | Default | Purpose |
|---|---|---|
| `LAN_BUILD_API_PORT` | 8080 | API listen port |
| `LAN_BUILD_WEB_PORT` | 8081 | dashboard listen port (the API redirects browsers there) |
| `LAN_BUILD_WEB_URL` | unset | dashboard URL to redirect to instead, e.g. behind a proxy |
| `LAN_BUILD_STORAGE_DIR` | `/var/lib/lan-build-server` | uploads/artifacts/logs/database |
| `LAN_BUILD_QUEUE_URL` | `redis://127.0.0.1:6379/0` | Valkey connection, as `redis://user:password@host:6379/0` with the host's own user (`deployment/valkey-auth.sh`) |
| `LAN_BUILD_MAX_UPLOAD_BYTES` | 2 GiB | upload size limit |
| `LAN_BUILD_BUILD_TIMEOUT_SECONDS` | 3600 | per-build timeout (set it on the API and every worker) |
| `LAN_BUILD_MAX_EXTRACT_BYTES` | 8 GiB | what an upload may unpack to on a worker |
| `LAN_BUILD_MAX_EXTRACT_FILES` | 250000 | files an upload may hold (a Linux kernel tree has ~96k) |
| `LAN_BUILD_STALE_BUILD_SECONDS` | 180 | how long a worker may go silent before the API takes its build back |

Worker env files (`worker-<n>.env`) additionally set `DOCKER_HOST` (must
point at buildrunner's rootless socket, not the default) and the worker's
host identity and token, and can set `LAN_BUILD_WORKER_MEMORY` (such as `14g`)
for the memory the worker gives builds instead of the host's RAM less 1 GiB.

## Troubleshooting

| Symptom | Check |
|---|---|
| `buildctl` can't connect | Is the API up? `journalctl -u lan-build-api.service -f`. Is the server URL right? |
| Dashboard won't load | `journalctl -u lan-build-web.service -f`; on `:8080` a "Dashboard unavailable" page means the service is stopped |
| Build stuck in QUEUED | Is a worker that takes its memory online? The build page shows its limits and the workers page what each host takes; check `journalctl -u lan-build-worker@1.service -f` and whether the desktop is on |
| Build back in QUEUED, or "Interrupted" on its page | Its worker stopped mid-build and the build was queued to run again; the log says why (`[server]` lines) |
| Build failed | `buildctl logs <job-id>`: the failure reason is recorded on the job |
| Artifacts missing | Worker-side paths are worker-host paths; check worker logs and artifact upload |
| Firewall blocks something | `sudo nft list table inet lan-build-server` |
| Workers log `NOAUTH` or `WRONGPASS` | The worker host's Valkey user or password doesn't match the API host's `/etc/valkey/users.acl`: run `deployment/valkey-auth.sh` again (worker, then server) |
| Builds fail on missing image | `docker images` on the host, and build it with `make image` |
| `lan-build-api` says it can't write the database | Run it as the service user, `sudo -u buildapi …`; it prints the exact command |

Logs, per service:

```sh
journalctl -u lan-build-api.service -f
journalctl -u lan-build-web.service -f
journalctl -u lan-build-worker@1.service -f
sudo -u buildrunner env XDG_RUNTIME_DIR=/run/user/947 journalctl --user -u docker -f
```

## For developers

```sh
pip install -e '.[dev]'        # backend + test deps
pip install -e client/buildctl # CLI
make test                      # no host services needed
make check                     # tests + CLI smoke check
```

`server/` is the FastAPI backend (API routers, SQLite/migrations, RQ
queue, worker lifecycle, toolchain registry). `web/` is the Jinja2
dashboard (see `web/README.md`). `docs/backend.md` has design notes;
`ACTIONPLAN.md` tracks the full phased plan.

The README's screenshots come from a demo database, not a live server, and
`docs/assets/social-preview.png` is the repository's social preview image.

<p align="right"><a href="#features">Back to top ↑</a></p>
