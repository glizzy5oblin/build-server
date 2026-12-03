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
<tr>
<td valign="top">
<b>Windows programs too</b><br>
The same Linux workers build Windows <code>.exe</code> and <code>.dll</code>
files with MinGW-w64, clang-cl, Microsoft's own cl.exe under Wine, Rust and
Go, make installers and MSI packages, and run the results under Wine.
</td>
<td valign="top">
<b>arm64, and a Mac as a worker</b><br>
An Apple silicon Mac runs a worker in a Linux VM. It builds arm64 Linux
programs natively, and takes ordinary x86-64 builds through Rosetta when no
other worker has started them within 30 seconds.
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

For Windows builds, also build the Windows image on top of it, on each host
whose workers should take them, then restart those workers:

```sh
make image-windows
sudo systemctl restart 'lan-build-worker@*.service'
```

`deployment/windows-image/Dockerfile` defines it (`lan-build-windows:latest`,
about 13 GB). It downloads Microsoft's C runtime, Windows SDK and compiler
under [Microsoft's license](https://go.microsoft.com/fwlink/?LinkId=2086102),
so it stays on the worker hosts and is never pushed to a registry. Run it again
after `make image`, so it sits on the new image. A worker takes Windows builds
when the image is in its docker at start, and the submit page refuses them
until one does.

An arm64 worker host, such as the Mac's VM, also runs `make image-arm64` for
Linux arm64 builds. It builds the same Dockerfile for arm64. See
[Linux arm64 builds](#linux-arm64-builds).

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

Or from the CLI ([install buildctl](#buildctl) first):

```sh
buildctl login                        # paste a token from Account → API tokens
buildctl submit examples/python-hello-world.zip
buildctl status <job-id>
```

For your own project, `buildctl init` writes the `.buildserver.yml`:

```sh
buildctl init myproject               # detect the toolchain, write the file
buildctl init myproject -i            # or answer a question about each setting
buildctl submit myproject --wait
```

The dashboard's Build file page makes one from a form, too.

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
  plus summary, artifacts, download-all and cancel. Its owner can delete a
  finished build, and an admin can also stop one at once or remove its files
- **Submit**: drag-and-drop upload with a progress bar, a toolchain picker,
  and a `.buildserver.yml` example. The archive goes up in pieces of at most
  8 MiB, so it works behind a proxy that caps request size (such as Cloudflare's
  100 MB) and resumes from the last piece if the connection drops
- **Build file**: a form that writes a project's `.buildserver.yml`, with the
  file beside it, checked by the server's parser as you type, starter commands
  for each toolchain and platform, and Copy and Download
- **Workers**: each host's heartbeat, CPU/memory/disk, current build and
  24-hour results
- **Toolchains**: registered toolchains and their images
- **Access** (admins): approve device requests, add users, revoke devices,
  and set each user's storage limit and how many builds they may run at once
- **System** (admins): free disk space and what uses it, by area and by user,
  the queue and each worker, pausing the queue or one host, closing the
  server to new builds, and a notice shown on every page
- **Maintenance** (admins): database backups to make, download and delete,
  the nightly retention with what it would remove, and a cleanup of chosen
  old builds, previewed before anything is removed
- **Audit log** (admins): who approved, revoked, deleted, paused or changed
  what, and when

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

### Maintenance

Admins look after the server from **System** in the sidebar. Every night
(after 04:00 by default) the API backs up the database and removes the
upload, log and artifacts of builds that finished over 30 days ago. Each
project's newest successful build keeps its files, and every build keeps its
record. The Maintenance tab shows what the next run would remove, and can run
it now or clean up a chosen set of builds after a preview.

A backup is a copy of the database: users, tokens, builds and the audit log,
not the stored files. Backups are in `database/backups/` under the storage
folder, readable only by the service user. From a shell on arch-server:

```sh
api="sudo -u buildapi /home/user/lan-build-server/venv/bin/lan-build-api"
$api backup                       # back up now
$api list-backups
$api run-retention --dry-run      # what the nightly retention would remove
sudo systemctl stop lan-build-api lan-build-web
$api restore-backup <name>        # what the restore would undo; changes nothing
$api restore-backup <name> --yes  # the database as it was is backed up first
sudo systemctl start lan-build-api lan-build-web
```

A restore puts users, tokens, settings, pauses and the audit log back to the
time of the backup, but builds stay as they are now:

- a build that finished since keeps its result and artifacts;
- one queued or running now carries on;
- one deleted since stays deleted;
- one submitted since is kept, unless its owner's account was made after the
  backup: then its record goes, and the next cleanup clears its files.

Run `restore-backup <name>` without `--yes` first. It lists the builds it
keeps and everything that goes back, such as users, settings, tokens made
since (which stop working) and tokens revoked since (which work again). If
the database can't be read at all, builds come from the backup too, and the
ones it has as unfinished end as failed, interrupted by the restore.

To undo a restore, restore the `pre-restore` backup it made first. To try a
restore without losing anything, restore a backup made just now:

```sh
sudo systemctl stop lan-build-api lan-build-web
$api backup                       # prints the new backup's name
$api restore-backup <that name> --yes
sudo systemctl start lan-build-api lan-build-web
```

### Updating

`make push-deploy` pushes the deploy branch, then on each host pulls it,
reinstalls the package if `pyproject.toml` changed, and runs
`lan-build-restart`. Put the server's address in `.deploy.mk` first
(`DEPLOY_SERVER = <host>`). The API and dashboard restart at once. Workers
restart when they're idle:

- an idle worker restarts on the new code within seconds;
- a busy one takes no new build, finishes the one it has, then restarts.

The deploy doesn't wait for them. System in the dashboard shows the code each
worker runs, and marks one still on older code.

A host that can't pull from GitHub, such as the Mac's VM, goes in
`DEPLOY_PUSH_HOSTS` in `.deploy.mk` (`DEPLOY_PUSH_HOSTS = lan-build-mac`).
The deploy pushes the branch to a bare repository on that host, then updates
its checkout in the same way (`deployment/mac/README.md`).

Each host needs `sudo sh deployment/install-deploy-access.sh` once, and again
whenever `deployment/lan-build-restart` changes. It installs that helper and a
sudoers rule that lets the deploying account run only it. To restart a worker
at once instead, run `sudo systemctl restart lan-build-worker@1`: its build
goes back to the queue and starts over.

Pausing the queue (or one worker host) lets running builds finish and starts
no new ones; queued builds wait. Closing the server to new builds refuses
submissions from everyone but admins, with the reason you give.

## buildctl

Install it on Linux or macOS:

```sh
curl -fsSL https://github.com/glizzy5oblin/build-server/releases/latest/download/install.sh | sh
```

or on Windows, in PowerShell:

```powershell
irm https://github.com/glizzy5oblin/build-server/releases/latest/download/install.ps1 | iex
```

That's a standalone program, no Python needed, for Windows x64, macOS on Apple
silicon and Linux x86-64 or arm64 (glibc 2.35+), or elsewhere `buildctl.pyz`,
which runs on any Python 3.10+. Each is also on the
[releases page](https://github.com/glizzy5oblin/build-server/releases/latest).
Run the line again to update. Then make an API token under Account → API tokens
and run `buildctl login`.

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
                [--package PKG]... [--cache] [--artifact PATH]...
                [--cpus N] [--memory SIZE] [--worker LABEL]...
                [-i|--interactive]       #   ask about each setting, then write
                [--force] [--dry-run]    #   replace an existing file / just print it
buildctl submit <path> [--target T]      # submit a project (directory, zip or tar.gz)
                   [--version V]         #   pick a toolchain/version
                   [--platform P]        #   linux | windows | linux-arm64
                   [--configuration C]   #   named build configuration
                   [--worker LABEL]      #   run on a host with this label or name (repeatable)
                   [--wait]              #   block until the build finishes, showing progress
                   [--follow]            #   wait, printing the log as it's written
buildctl status <job-id>                 # current state; a failed build's last log lines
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
`.gitignore` style (`!build/` keeps the top-level folder the built-in list leaves out), and
`directory:` narrows it to one folder
([client/buildctl/README.md](client/buildctl/README.md)).

**Server address** resolution order: `--server` flag →
`BUILDCTL_SERVER_URL` environment variable → `~/.buildctl/config.json` (which
`buildctl --server <url> login` writes) → `https://build.hexc0de.online`. On the
LAN, `buildctl --server http://arch-server.local:8080 login` uses the API's
local address (mDNS) instead.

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
host takes the builds only it can run before small ones. Windows and Linux
arm64 builds have their own queues (`builds-windows-2g` ...,
`builds-linux-arm64-2g` ...). Only workers that have the platform's image
listen on them.

An admin can label worker hosts on the System page (say `fast` and `x86` on
arch-desktop, `apple` on the Mac), and a build picks hosts by label with
`workers: [fast]` in `.buildserver.yml`, `buildctl submit --worker fast` or
the dashboard's Workers field. A host's name is a label too. An admin can
also limit the hosts a user's builds may run on, on the user's page under
Access. A build picked down to some hosts gets a job on each one's own queue
(`builds-6g@arch-desktop`); the first to start it wins, and the others' jobs
are dropped. [docs/build-file.md](docs/build-file.md#workers) has the rules.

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

### Windows builds

```yaml
platform: windows
commands:
  - cargo build --release --target x86_64-pc-windows-msvc
  - cp target/x86_64-pc-windows-msvc/release/hello.exe /output/
  - wine /output/hello.exe
```

A build with `platform: windows` (or `buildctl submit --platform windows`)
runs on the same Linux workers and in the same sandbox, in the Windows image:

- MinGW-w64 GCC for x64 and x86 (`x86_64-w64-mingw32-gcc`)
- clang-cl and lld-link with Microsoft's C runtime and Windows SDK, for x64
  and Arm64
- Microsoft's cl.exe, link.exe and the rest, run under Wine
  (`export PATH=/opt/msvc/bin/x64:$PATH`)
- Rust's Windows targets, and Go's
- CMake toolchain files for each compiler in `/opt/windows/cmake`
- NSIS, wixl (MSI) and osslsigncode
- Wine, to run 64-bit Windows programs as tests

[docs/build-file.md](docs/build-file.md#platform) has the details, and
`examples/c-windows-hello-world` and `examples/rust-windows-hello-world` are
ready to submit. A build that needs Windows itself (MSBuild, Visual Studio
solutions, PowerShell) doesn't work yet.

### Linux arm64 builds

```yaml
platform: linux-arm64
commands:
  - cargo build --release
  - cp target/release/hello /output/
```

A build with `platform: linux-arm64` runs natively on an arm64 worker host, in
`lan-build-arm64`. That image is the build image built for arm64 with
`make image-arm64`, so it has the same toolchains. Its programs are arm64
Linux programs, for a Raspberry Pi, an arm64 server or a Linux VM on a Mac.

The Mac's worker (`deployment/mac/README.md`) runs in a Linux VM. It takes
Linux arm64 builds and ordinary Linux builds. The ordinary builds stay
x86-64 and run under Rosetta, which is slower, so the Mac takes one only
once it has waited 30 seconds in the queue with no other worker starting it.
While arch-desktop's workers are on and free, they get those builds first;
while they're off or busy, the Mac runs them after the wait. A build only
the Mac may run (`buildctl submit --worker macbook`) starts at once. A build
that should never run on the Mac names its hosts: `workers: [x86]` once
arch-desktop has that label.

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
    subgraph mac ["macbook · Linux VM on a Mac"]
        m["lan-build-worker@1"] --> mc["rootless Docker<br/>x86-64 via Rosetta · arm64"]
    end
    q -->|job ID| w
    q -->|job ID| m
    w -->|state · logs · artifacts| api
    m -->|state · logs · artifacts| api
```

Three machines share one queue and database:

| | arch-server (always on) | arch-desktop (part-time) | macbook (always on) |
|---|---|---|---|
| Role | API, dashboard, queue, database, storage | 2 workers, when on | 1 worker, in a VM on a Mac |
| Specs | 4 CPUs, 3.7 GiB | 16 CPUs, 31 GiB | 8 CPUs, 6.5 GiB (M1) |
| Builds for | none: it runs no worker | Linux, Windows | Linux (under Rosetta, after 30 s in the queue), Linux arm64 |
| Takes builds that need up to | — | 14 GiB each, two at once | 6 GiB, one at a time |

arch-server only takes builds and hands them out, so a build never competes
with the API and dashboard for its memory. To run a worker there anyway:
`make image`, write `/etc/lan-build-server/worker-1.env`, then
`sudo systemctl enable --now lan-build-worker@1`.

Builds wait in the queue while no worker that takes them is on. A Linux build
that fits in 6 GiB can also run on the Mac while arch-desktop is off.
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
| `LAN_BUILD_RETENTION_DAYS` | 30 | days a finished build keeps its upload, log and artifacts (each project's newest successful build keeps them); 0 keeps them all |
| `LAN_BUILD_MAINTENANCE_HOUR` | 4 | hour (local time) of the nightly backup and retention; -1 turns them off |
| `LAN_BUILD_BACKUP_KEEP` | 14 | nightly database backups kept |
| `LAN_BUILD_DEFAULT_QUOTA` | 0 | storage each user's builds may hold, such as `20g`, unless an admin sets theirs; 0 is no limit |
| `LAN_BUILD_DEFAULT_BUILD_LIMIT` | 0 | builds each user may run at once, on any workers, unless an admin sets theirs; the rest wait. 0 is no limit |

Worker env files (`worker-<n>.env`) additionally set `DOCKER_HOST` (must
point at buildrunner's rootless socket, not the default) and the worker's
host identity and token, and can set `LAN_BUILD_WORKER_MEMORY` (such as `14g`)
for the memory the worker gives builds instead of the host's RAM less 1 GiB.
`LAN_BUILD_WORKER_OVERFLOW_AFTER` (default 30) is how many seconds a build
waits in the queue before a worker that would run it under emulation, like
the Mac's for x86-64 Linux, takes it; 0 takes it at once.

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
| Builds fail on missing image | `docker images` on the host, and build it with `make image` (`make image-windows` for Windows builds, `make image-arm64` for Linux arm64 builds) |
| Submit refused: "No worker builds for platform windows yet" (or `linux-arm64`) | No worker has said it has that platform's image: `make image-windows` on a worker host (`make image-arm64` on an arm64 one), then restart its workers. The System page lists what each host builds for |
| Submit refused: "No worker host has the label …" or "Your builds may run only on …" | The `workers:` labels (or `--worker`) match no host, or none of the hosts an admin let this user use. The message lists the labels and hosts there are; the System page sets labels, and the user's page under Access sets their hosts |
| The Mac's worker is offline | Is the Mac on and logged in? `limactl list` on the Mac shows the VM; `launchctl kickstart gui/$(id -u)/io.lima-vm.autostart.lan-build` starts it (`deployment/mac/README.md`) |
| `lan-build-api` says it can't write the database | Run it as the service user, `sudo -u buildapi …`; it prints the exact command |
| Builds wait in QUEUED with workers online | Is the queue or that host paused? System in the dashboard says |
| A worker shows "Old code" on System after a deploy | It restarts when its build ends. With no build running, the deploy didn't reach that host: `make push-deploy` prints a line for each host it deployed |
| Build stays queued: "Waiting: at most N of the owner's builds run at once" | The owner has their limit of builds running; it starts when one ends. An admin can raise the limit on the user's page (Access → Users) |
| Submit refused: "storage limit" or "isn't accepting builds" | The user is at their storage limit (their page under Access), or an admin closed the server to new builds (System) |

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
