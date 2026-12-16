# cayo

Isolated workspaces for AI agents, and for any other work you don't fully trust: each one a container in a VM of its own, seeing only what you give it and reaching the network only through an allow-list.

```
cayo vm start trusted                               # the VM for trusted and public guests
cayo new trusted shop                               # a workspace for the "shop" project
cayo exec trusted shop                              # a shell in it: clone, code, run the agent
cayo allow trusted shop api.anthropic.com           # let it reach one more host
cayo verify trusted shop https://api.anthropic.com  # check its isolation
```

A *cayo* is a small island. **Status: early.** It runs on macOS with [colima](https://github.com/abiosoft/colima); Linux hosts should work the same way but are not checked yet. Nothing in a guest is special: it runs the editor, the agent and the project; you drive it from your terminal with `cayo exec`. It started as the reference deployment of [penyero](../penyero/README.md), a broker that mediates agents' access to production, and stands on its own: penyero is optional.

## Why

AI coding agents work best with broad autonomy, and that autonomy is the risk. An agent that reads text an attacker wrote (an issue, a web page, a dependency) may follow instructions in it; no filter reliably prevents that. So cayo assumes the agent *will* eventually act on hostile input, and limits what that can reach:

- **The whole workspace is untrusted, not just the agent.** Your editor's language servers, tests, dev servers, installs and build scripts all run project code, which the agent may have written. They all live in the guest; you do your coding inside it too. The host never runs anything a guest can write, except reviewed code at a pinned commit (when you deploy it).
- **The guest is the unit of trust.** Processes inside one guest aren't isolated from each other, so isolation is per guest, never per session: one guest per trust domain, which is the projects that may see each other's code and credentials anyway, at one trust level.
- **Secrets stay out.** Nothing from your home is mounted into a guest except a read-only directory you choose (your dotfiles, without secrets) and its exchange directory.
- **The network denies by default.** A guest reaches only the hosts on its allow-list, through a proxy, and never your host or local network.
- **Guests live in VMs that only see what cayo gives them.** An escape from a container lands in its VM, which sees the exchange directories and, read-only, your dotfiles: not your home.

### Trust profiles

The framing is Meta's *Agents Rule of Two*, with Simon Willison's *lethal trifecta*: [A] processing untrustworthy input, [B] reaching sensitive systems or private data, [C] sending data out. An agent with A and the ability to change sensitive state can do damage on its own; with A, private data and egress together, it can leak. A guest's **profile** fixes how much of each it gets:

| Profile | Meant for | VM | Gets | Egress |
|---|---|---|---|---|
| `trusted` | your own projects and vetted sources | `cayo-vm-trusted` | your dotfiles, read-only | proxy, allow-list |
| `public` | open-source work: public issues, PRs, the web | `cayo-vm-trusted` | your dotfiles, read-only (and you put no credentials in it) | proxy, allow-list |
| `hostile-web` | content that may target automated readers | `cayo-vm-hostile` | nothing of yours | proxy, any public address; never the host or local network |
| `hostile-sample` | samples, exploits, CTF material | `cayo-vm-hostile` | nothing of yours | none at all |

Hostile guests run in a VM of their own, so even an escape from one never meets a trusted guest. They are meant to be disposable: created for the task, removed after.

What cayo doesn't do: decide which credentials a guest may hold (keep write credentials out of guests that read untrusted input; [penyero](../penyero/README.md) mediates privileged actions with human approval), protect production from malicious code that passes your review, or stop an escape from the VM itself (keep colima, Lima and macOS patched).

## Install

Requirements: macOS with [colima](https://github.com/abiosoft/colima) and the Docker CLI (`brew install colima docker`; `docker-compose`, as a CLI plugin, for dev services), and Python 3.9 or later, which macOS has.

```sh
git clone https://github.com/nandilugio/morrocoy ~/.local/share/morrocoy
ln -s ~/.local/share/morrocoy/cayo/bin/cayo ~/.local/bin/
cayo vm start trusted
```

`cayo new` creates what it needs under `~/.cayo` (a guest's allow-list starts empty, so its proxy refuses everything until you allow hosts, unless `~/.cayo/egress/default.txt` gives new guests a starting list); the rest of the configuration is optional.

Install from a checkout you trust and don't let guests write to: the host runs these scripts with your privileges. If you develop cayo itself inside a guest, install from a clean clone at a reviewed commit, never from the guest's working copy.

## Configuration

The checkout holds the tool; `~/.cayo` holds yours. `examples/` has a template for each file.

```
~/.cayo/
├── config              settings: a shell file of CAYO_* variables (examples/config)
├── guest-init          run once in each new guest (examples/guest-init)
├── image/Dockerfile    your layer on the guest image, for every profile (examples/image.Dockerfile)
├── image/<profile>/Dockerfile   one profile's own layer
├── egress/<guest>.txt  each guest's allow-list (examples/allow-list.txt)
├── egress/default.txt  the hosts every new guest's list starts with, if you want any
└── overrides/          compose overrides per project (examples/override.yml)
~/cayo-exchange/<vm>/<guest>/   exchange directories: guest-written, so kept out of ~/.cayo
                                (CAYO_EXCHANGE: somewhere else)
```

- **`config`**: `CAYO_DOTFILES` (a directory mounted read-only into `trusted` and `public` guests; default `~/.cayo/dotfiles`; may be a link to your dotfiles checkout; when it doesn't exist or is set empty, guests get none and `cayo new` says so; it must be an absolute path), `CAYO_DOTFILES_MOUNT` (where guests see it; default `/home/cayo/.dotfiles`), `CAYO_EXCHANGE` (where the exchange directories are; default `~/cayo-exchange`; each VM mounts its part of it), `CAYO_VM_TRUSTED_MOUNTS` (more host paths for `cayo-vm-trusted`, read-only, space-separated), `CAYO_VM_TRUSTED_CPUS`, `CAYO_VM_TRUSTED_MEMORY`, `CAYO_VM_HOSTILE_CPUS` and `CAYO_VM_HOSTILE_MEMORY` (each VM's size, memory in GiB; defaults 4 and 8, 2 and 2), any `CAYO_INIT_*` variables for `guest-init`, and `CAYO_NO_PROXY` (hosts a guest reaches directly: its HTTP dev services; per project, so usually in the environment of `cayo new`). Settings come from this file: of the environment, cayo reads only `CAYO_NO_PROXY` and the `CAYO_INIT_*` variables, which win over the file's when both give one, `CAYO_DIR` (another directory in place of `~/.cayo`) and `CAYO_VM_PREFIX` (what the VMs' names begin with, in place of `cayo-vm-`: the tests use both, to run in a configuration and in VMs of their own).
- **`guest-init`**: `cayo new` sends it to the new guest's shell, so it runs inside the guest as its user, with nothing on its input (a command in it that asks a question gets no answer), with `CAYO_PROFILE`, `CAYO_NAME` and every `CAYO_INIT_*` variable (from `config` or the environment: `CAYO_INIT_GIT_EMAIL=you@example.com cayo new trusted shop`). Use it to link your dotfiles into place, set a git identity, install a shell framework. It never runs in hostile guests, which get nothing of yours, and `cayo recreate` doesn't run it again: the guest keeps its home. `cayo reinit <profile> <name>` runs it again in an existing guest, after it failed or changed; so write it to be safe to repeat, and give again any variable that was in the environment of `cayo new`.
- **`image/Dockerfile`** and **`image/<profile>/Dockerfile`**: your layers on the guest image (Image, below): the tools you want in every guest, and what one profile needs on top (or instead). Only what installs outside the home belongs in an image.
- **What to keep private.** The allow-lists, the overrides and the guest names all name your projects and the hosts you trust, so keep them local (they are in `~/.cayo`, not in the checkout). The rest (`config`, `guest-init`, `image/`) can live in a public dotfiles repository, as long as it holds no secrets.

## Commands

```
cayo ls                                     the VMs, and the guests in each, with their state
                                            and forwarded ports
cayo new    <profile> <name>                create the guest <name>, of that profile
cayo rm     <profile> <name>                remove it, after asking: its network, sidecars,
                                            home volume and allow-list
cayo recreate <profile> <name>              recreate it from the current images, keeping its
                                            home volume and forwarded ports
cayo reinit <profile> <name>                run ~/.cayo/guest-init in it again
cayo stop   <profile> <name>                stop it, with its sidecars; start brings it back
cayo start  <profile> <name>
cayo exec   <profile> <name> [cmd...]       run a command in it (default: a login shell)
cayo port   <profile> <name> <port>[:<guest-port>]
                                            forward 127.0.0.1:<port> on the host to the guest
cayo unport <profile> <name> <port>         stop forwarding that host port
cayo reload <profile> <name>                reload its proxy, after editing its allow-list
cayo denied <profile> <name>                the hosts its proxy refused, most frequent first
cayo allow  <profile> <name> <host>...      add hosts to its allow-list, and reload
cayo disallow <profile> <name> <host>...    take hosts off it, and reload
cayo verify <profile> <name> [allowed-url]  check it against the checklist (Verification)
cayo verify                                 check every running guest, in short
cayo build                                  rebuild the guest and sidecar images in each
                                            running VM, on an updated base
cayo vm start|stop|delete <vm>              create or start a VM (trusted, hostile) with its
                                            mounts; stop it; delete it with all its data
```

Guest names are lower-case letters and digits, with single `.` or `_` between them, 40 characters at most: no `-`, since cayo names a guest's network, volume and sidecars by appending to the container's name, `cayo-guest-<name>`, and no capitals, since its allow-list and exchange directory are files on the host, where `Shop` and `shop` may be one name. A name is one guest in its VM, whatever its profile: `shop` can't be both a `trusted` and a `public` guest.

A guest keeps the profile it was created with (a label on its container and on its home volume), and every command names it again. One that names another is refused, `cayo exec public shop` on a `trusted` guest for one, so a script or a broker set up for one profile never reaches a guest of another.

`cayo new` takes over what is already there under a guest's name, and says so: a home volume and a network (what a `cayo recreate` that failed halfway leaves, so `cayo new` is how to bring that guest back), an allow-list, files in its exchange directory.

`cayo rm` asks first: the home volume is the only copy of whatever in the guest was never fetched or pushed. The guest's allow-list goes with it, so a later guest of the same name starts from the default; its exchange directory is removed only if empty, and its network only if no other container (a dev service) is still on it.

## How it works

```
host                                          colima VM cayo-vm-trusted (trusted, public guests)
┌─────────────────────────────────────────┐   ┌──────────────────────────────────┐
│ terminal + tmux                         │   │ guest shop (cayo-guest-shop)     │
│   panes: cayo exec … (docker exec -it)  │──▶│   editor + LSP, agent, tests,    │
│ your secrets and credentials            │   │   dev servers                    │
│ ~/.cayo (config, allow-lists)           │   │   repos in a volume              │
│ clean clones (review, push, deploy)     │   │   dotfiles mounted read-only     │
│ docker CLI, colima (runtime control)    │   ├──────────────────────────────────┤
│ browser                                 │   │ egress proxy, port forwarders    │
│                                         │   │ dev services (project compose)   │
└─────────────────────────────────────────┘   └──────────────────────────────────┘
                                              colima VM cayo-vm-hostile (hostile-* guests)
```

### VMs

[colima](https://github.com/abiosoft/colima) runs Docker Engine in a [Lima](https://lima-vm.io) VM; both are open source. cayo gives guests two VMs of its own, `cayo-vm-trusted` and `cayo-vm-hostile` (`trusted` and `hostile` to `cayo vm`, as a guest `shop` is the container `cayo-guest-shop`), and holds their one definition: `cayo vm start` runs `colima start` with each VM's full list of mounts. `cayo-vm-trusted` mounts its exchange root (`~/cayo-exchange/cayo-vm-trusted`, writable), the dotfiles' real path and `CAYO_VM_TRUSTED_MOUNTS`; `cayo-vm-hostile` mounts only its own exchange root. Any other command whose VM isn't running stops and names the command that starts it.

- **Why VMs of its own.** A general-purpose runtime's VM usually sees your whole home (Docker Desktop shares `/Users` by default), and restricting it is a machine-wide setting other tools depend on. cayo's VMs see exactly their mounts, at the same paths, and nothing else. With colima's defaults on macOS (the `vz` VM type, virtiofs mounts), **the host enforces read-only**: checked on colima 0.10.3, root inside the VM could neither write to a read-only mount, nor after remounting it read-write (Lima 2.3.1, macOS 27), nor after mounting the share again by its tag (Lima 2.2.1).
- **Your default Docker context stays yours.** `cayo vm start` passes `--activate=false`, which the VM's profile remembers; the commands select a VM explicitly (`docker --context colima-cayo-vm-trusted`).
- **Changing mounts or sizes**: edit `config`, then `cayo vm stop trusted` and `cayo vm start trusted`. A running VM keeps the mounts and the size it started with.
- **Lifecycle.** VMs don't start by themselves after a reboot: `cayo vm start <vm>`, which brings the guests in it back as they were, except the ones you stopped with `cayo stop` (Docker's `unless-stopped` policy). A VM's configuration is in `~/.colima/<vm>/`, its Docker data (images, and every guest's home volume: repos, the agent's login) in a sparse disk under `~/.colima/_lima/_disks/`, the downloaded VM image in `~/Library/Caches/colima` (on macOS). `cayo vm stop` frees the VM's memory and keeps everything; `cayo vm delete` removes it after two confirmations, with `--data`: a plain `colima delete` keeps the data disk, and a VM created later with the same name gets it back, guests' volumes included. `cayo-vm-hostile` is meant to be disposable: start it for a hostile task, delete it when its guests are gone.
- **Never** give a guest the runtime's control socket, `privileged: true`, host networking, or the host PID namespace: any of these hands it its VM, and everything the VM mounts.

### Guests

`cayo new` picks the VM from the profile, creates the home volume and the exchange directory, for a guest with a network an internal network and its proxy, and runs the container with no capabilities, no privilege escalation, and nothing but `sleep` until something execs into it. Then it checks the new guest (Verification), and only then runs your `guest-init` in it. A guest keeps running when you leave it; `cayo stop` stops it with its sidecars, `cayo start` brings them back, and nothing on disk changes either way.

```
/home/cayo/                     the home volume: persists across container recreation
├── src/                        repos, cloned from inside
├── .dotfiles/                  CAYO_DOTFILES, read-only (trusted, public; CAYO_DOTFILES_MOUNT)
└── exchange/                   ~/cayo-exchange/<vm>/<guest> on the host, writable
```

- **Repos live in the home volume**, not on the host. The volume survives the container, so a guest can be recreated from a new image without losing anything; it lives inside the VM, so it is fast; and the host can't accidentally run git or an editor against the repos (it reaches them through the `ext::` remote, below).
- **The dotfiles are read-only**, and a change on the host reaches every guest at once. They must never contain secrets, and file modes don't help: a guest reads every file in a mount, whatever its permissions. Hostile guests get none.
- **The exchange directory** is the one writable host path, for screenshots, CSVs and similar, per guest under its VM's exchange root (the hostile VM can't see the others'). On the host, treat its contents like untrusted downloads: a guest can create symlinks there that point at host paths, and a host tool that follows one reads or overwrites the host file. Don't write into it over existing names, and check with `ls -l` before opening what's there.
- **Proxy variables** are set in both spellings, since tools disagree on which they read (curl ignores an uppercase `HTTP_PROXY`). `CAYO_NO_PROXY`, at `cayo new`, adds the hosts the guest reaches directly: its HTTP dev services, which would otherwise be sent to the proxy and refused. A hostile guest gets none of them: they name your services.
- **Ports, when a guest needs them.** Docker publishes no ports for a container that is only on an internal network, so `cayo port` starts a small forwarder per port, on the bridge and attached to the guest's network: `cayo port trusted shop 8000` makes the guest's port 8000 reachable at `127.0.0.1:8000`, `cayo port trusted shop 18000:5173` maps another host port. `cayo ls` shows a guest's forwarded ports, and `cayo unport trusted shop 8000` removes one. The forwarder is socat, in the same image as the proxy (Egress). A clash within a VM is refused; one between the two VMs, or with a host process, goes unnoticed, and the host port leads to whichever claimed it first. Dev servers must listen on `0.0.0.0` inside the guest (Django's, for one, defaults to `127.0.0.1`). Forwarded ports are reachable from other containers in the VM through the host, so they shouldn't expose anything that trusts its callers.
- **Updating.** `cayo build` rebuilds on a freshly pulled Debian base (security updates come with every rebuild): the guests' base, your layers and the sidecars' image, and drops unused images. Guests keep the image they were created from until `cayo recreate`, which replaces the guest's containers, keeps its home volume, its network (dev services on it stay attached), its forwarded ports and the hosts it reaches directly (`CAYO_NO_PROXY`: the ones it was created with, unless the environment of `cayo recreate` gives the variable again; a changed value in `config` is for new guests), checks the new guest, and ends whatever runs in the guest at that moment.

### Egress

**The network denies, the proxy allows.**

- The guest is on an `--internal` Docker network, which has no route out: non-HTTP TCP, UDP and external DNS have nowhere to go. The guest resolves only local names, so its own lookups go nowhere. That is Docker's doing and has not been the same in every version, so the test suite watches it: it captures DNS on all the VM's interfaces while a guest looks up a name, and nothing may be sent. The proxy resolves the rest, and in `allowlist` mode only names on the list: a host off it is refused before Squid looks it up, since a lookup of `<secret>.attacker.example` would itself carry data out (the test suite checks that no query leaves the proxy for such a host).
- A proxy sidecar is on that network and the bridge, and is the guest's only way out. Honouring the proxy variables is voluntary, but a process that ignores them has no route at all.
- Sidecars pass on only what their program accepts. A container on two networks could also be used as a router by a neighbour that sends packets straight at it; sidecars run with packet forwarding off and without raw sockets, and `cayo verify` checks the first.
- The proxy never connects to private, loopback or link-local addresses, which keeps the host, other containers and the local network out of reach, including through an allowed name that resolves to a private address.
- Only the web's ports: plain HTTP to port 80 and HTTPS to port 443. A request to any other port is refused, whatever the host: the proxy would otherwise deliver what a guest wrote to a mail or database port. A project's dev services aren't affected (they are on the guest's network, not behind the proxy), nor are forwarded ports.
- Two modes: `allowlist` (`trusted`, `public`) allows only listed hostnames; `public` (`hostile-web`) allows any public address. `hostile-sample` has no network.
- No TLS interception: the proxy sees hostnames, not contents.

The proxy is Squid, from Debian's package: cayo builds the sidecars' image itself (`egress/Dockerfile`, Squid and socat on the same Debian base as the guests), so what sits between a guest and the network comes from the one source the guests already trust, not from a third party's image. cayo copies its configuration (`egress/` in the checkout) and the guest's allow-list (`~/.cayo/egress/cayo-guest-<name>.txt`: one hostname per line, a leading dot for subdomains too, `#` for comments) into it when it starts it, and again on `cayo reload`, so no VM mounts them and nothing in a guest or a VM can change them. A new guest's list is a copy of `~/.cayo/egress/default.txt` if you keep one (the hosts your `guest-init` needs, say), or else empty: Squid warns about the empty ACL and refuses everything.

Allowing a host, with the guest running:

1. `cayo denied trusted shop` lists the hosts its proxy refused (`cayo verify`'s own probes show up there too).
2. Decide: the exact name rather than a whole domain, and whether the host stores data for any account (below).
3. `cayo allow trusted shop api.example.com` adds it and reloads the proxy; nothing restarts. Editing the file and running `cayo reload` does the same, but `cayo allow` also checks each entry is a hostname: Squid reads every word on a line as a separate name. Squid refuses a list in which one entry covers another (`.github.com` next to `api.github.com`): `cayo allow` and `cayo reload` then show its complaint, and the proxy keeps the list it had.

`cayo disallow trusted shop api.example.com` takes a host off again: the proxy refuses it from the next connection on, while one that is already open stays until it closes.

Start lists as empty as the work allows. A host that stores data for whoever authenticates (a code host, a package registry, a model API used with someone else's key) can carry data out, and in `trusted` the list also decides what strangers' text the agent reads. Prefer exact names: `github.com` rather than `.github.com`, which would also allow `gist.github.com`; `pypi.org` without the dot excludes `upload.pypi.org`, and pip downloads from `files.pythonhosted.org`.

### Image

Three layers, each built `FROM` the one below; a guest runs the most specific one that exists:

| Image | From | Holds |
|---|---|---|
| `cayo-image-base` | the checkout's `Dockerfile` | Debian stable, a non-root user `cayo` (shell: bash), and only what cayo needs: `ca-certificates` and `curl` (HTTPS through the proxy, `cayo verify`'s probes), `git` (the review flow fetches from the guest) |
| `cayo-image-local` | `~/.cayo/image/Dockerfile` | your tools for every guest: a shell (and `usermod -s` to make it the one `cayo exec` opens), search tools, a toolchain, an editor (`examples/image.Dockerfile`) |
| `cayo-image-<profile>` | `~/.cayo/image/<profile>/Dockerfile` | one profile's own, `FROM cayo-image-local`, or `FROM cayo-image-base` when it should carry none of your tools: a browser for `hostile-web`, say |

`cayo build` builds all of them in each running VM, in the VM's Docker Engine, outside any guest and its proxy, so their downloads never need a guest's allow-list.

Docker copies the image's home into a guest's volume only once, when the volume is created, so whatever installs under the home never updates from the image. Tools that install system-wide belong in a layer; tools that install into the home (editor plugins, language toolchains, the agent and its self-updater) are installed from inside the guest, through its proxy. There is no sudo in guests; installing system packages means rebuilding from the host.

### Terminal

A window per guest with the editor, the agent and a shell is three `tmux split-window "cayo exec <profile> <name> …"` lines. `cayo exec` allocates a terminal inside the guest (`docker exec -it`) when both its input and its output are one; your pane only relays bytes, so no terminal device is shared with the guest. With the output piped or captured it allocates none, so `sha=$(cayo exec trusted shop git -C shop-app rev-parse HEAD)` gets clean bytes. It starts in `~/src`: a guest that removes that directory makes `cayo exec` fail until it is back (`docker --context colima-cayo-vm-trusted exec cayo-guest-shop mkdir /home/cayo/src`). The terminal's `TERM` needs its terminfo in the image; `cayo new` sets `xterm-256color`. `cayo exec` passes your terminal's `COLORTERM` along, so programs in the guest use 24-bit colour where your terminal has it.

**Guests stay out of your clipboard, and that part is your terminal's job.** Everything a guest prints reaches your terminal, and one escape sequence (OSC 52) asks a terminal to set the system clipboard or to send it back. A guest that can set it swaps what you are about to paste: into a host shell, an ssh session, an approval prompt. One that can read it gets whatever you copied last, a password included. cayo doesn't filter the stream, so what stands between a guest and the clipboard is your configuration, which `cayo exec` can't see. The requirement: **something between the guest and the clipboard drops OSC 52, in both directions.** Either of these meets it:

- **tmux, with `set -s set-clipboard external`** (its default) or `off`. tmux then ignores the sequence from programs in its panes, writes and reads alike, while its own copy mode still copies to the clipboard. `on` does not meet it: a pane's write goes through to the terminal, and a pane can read tmux's newest buffer, since `get-clipboard` defaults to `buffer` (checked on tmux 3.8). The option belongs to the tmux server, so it holds for every pane, hostile guests' included.
- **Without tmux, a terminal that refuses both**: in Ghostty, `clipboard-read = deny` and `clipboard-write = deny`. Its defaults (`ask`, `allow`) don't meet it.

Set the terminal's read to deny in any case: it is the second lock if the tmux option ever changes. To copy from a guest, use your terminal's or tmux's own selection (tmux copy mode works over a guest's pane like any other); in the other direction, your terminal's paste. An editor in a guest yanks into its own registers only.

### Editor, agent and browser

- The editor, its plugins and every language server run in the guest.
- The agent runs in the guest, logged in there, its state in the home volume. That login is a credential in the guest: for `public` and hostile guests, prefer an API key from a separate account with a spending limit. Anything configured inside the guest (the agent's permissions, its instructions) is convenience, not a security control: the boundary is the guest.
- Browser automation (Playwright and similar) runs in the guest too. Chromium's own sandbox may not start with all capabilities dropped; Playwright then needs `--no-sandbox`, leaving the guest as the boundary **(verify)**.
- To drive the agent's browser by hand (logging into a test account, say), keep the browser in the guest: one on the host driven from the guest would execute guest commands on the host (`file://` URLs, downloads to host paths) and bypass egress. Run it headed under Xvfb with noVNC on a forwarded port, and drive it from the host browser **(verify)**; or try Chromium's remote debugging port through a forwarder first **(verify)**. What you type into it becomes a credential in the guest: use an account whose rights are restricted server-side.
- Per-path tool state (`mise trust`, `direnv allow`, an agent's per-project memory) starts fresh in the guest. Clone fresh rather than migrating checkouts.

### Git: clone, review, push, deploy

**In the guest:** a `trusted` guest clones with a **read-only** upstream token (HTTPS, in the guest's git credential store); a `public` guest clones public repos anonymously. Fetch and pull work; push is refused by the server.

**On the host:** a clean clone per repo, with the guest as a remote through git's `ext::` transport:

```sh
git clone git@git.example.com:org/shop-app.git ~/src-clean/shop-app
cd ~/src-clean/shop-app
git remote add cayo 'ext::cayo exec trusted shop %S /home/cayo/src/shop-app'
git config protocol.ext.allow user
git config transfer.fsckObjects true
git config remote.cayo.tagOpt --no-tags
```

- `protocol.ext.allow user` allows `ext::` only for commands you run; git keeps it blocked for URLs coming from fetched content, such as submodules.
- `git fetch cayo <branch>` runs `git-upload-pack` inside the guest. On the host, git only receives pack data, inert until checked out; `transfer.fsckObjects` makes it check every object before storing it.
- `tagOpt --no-tags`: a fetch otherwise also stores the remote's tags, as tags of the clean clone. A guest could plant `v2.0` on a commit nobody reviewed, and git keeps a tag it already has when upstream's real one arrives later (checked on git 2.56). Branches don't have this problem: they land under `cayo/`.
- If git-lfs is installed on the host with its filters enabled, a checkout contacts the URLs in the repo's `.lfsconfig`, which the guest wrote: read that file in review like any other, or check out with `GIT_LFS_SKIP_SMUDGE=1`.

**Two-pass review.** First a comprehension pass in the guest, with your full editor: comfortable, but not authoritative, since the tooling there is agent-controlled (diff drivers, pagers and plugins can render something other than the commit). Then an authoritative pass in the clean clone, in a tool that doesn't run project code (`git log -p` with `delta` and `less`, Sublime Merge): quick, because the change is already understood.

```sh
git fetch cayo feature-x
git log -p origin/develop..cayo/feature-x                  # note the commit you reviewed up to
git push origin <reviewed-sha>:refs/heads/feature-x        # the commit, not the branch: a later
                                                           #   fetch moves cayo/feature-x
git worktree add ../shop-app-deploy <reviewed-sha>         # deploys run from here
```

Deploying runs guest-written code with your privileges; the guarantee is that what runs is exactly what you reviewed.

### Dev services and dev servers

- Run each project's compose from its clean clone at a reviewed commit, so review covers its mounts, privileges and build contexts, in the guest's VM and on the guest's network only, with an override (`examples/override.yml`) that also drops published ports and raw sockets:

  ```sh
  docker --context colima-cayo-vm-trusted compose -f docker-compose.yml -f ~/.cayo/overrides/shop-app.yml up -d
  ```

  Checked with Compose 5.5: a service defined with two networks and a published port came up on the guest's network only, with none published. Create the guest first: it creates the network, and `cayo recreate` keeps it, so the services stay attached. Files the compose file bind-mounts from the clean clone must be visible in the VM: add the clean clones to `CAYO_VM_TRUSTED_MOUNTS`.
- **Why only the guest's network.** The guest can take over what it reaches (with a dev database's superuser, `COPY ... TO PROGRAM` runs a program in the service's container). A service that also had a normal network would give the guest a route around its proxy. Services still reach each other by name; one that needs the internet at run time gives its guest that route, which is never acceptable for `public`.
- The guest reaches services by name (`psql -h app-postgres`); HTTP services also go in `CAYO_NO_PROXY`. Services that call back into a dev server must be on the guest's network too, and point at the guest by name.
- **The browser is the one host program that runs guest-written code**: the dev server's pages, through a forwarded port. That is what a browser's sandbox is for, and a dev server is at worst a malicious website. Use a separate browser profile without extensions, keep the browser updated, and make sure local services don't trust loopback callers: a page can send requests to any local port.

### Host exposure

- **Host loopback.** In colima's VMs, containers on a normal network reach the host at `192.168.5.2` (`host.lima.internal`, also `host.docker.internal`), including services that listen only on the host's `127.0.0.1`. Guests and their dev services are never on a normal network, and the proxies refuse private addresses, but the proxies and forwarders are. Anything you run on localhost is reachable from those, and from pages the browser renders from a guest: audit with `lsof -nP -iTCP -sTCP:LISTEN`.
- **What colima forwards to the host.** Ports the VM listens on are forwarded to the host: those on the VM's `127.0.0.1` to the host's loopback, those on `0.0.0.0` to all the host's interfaces. Nothing cayo starts listens on `0.0.0.0`, and guests can't publish ports; a guest that escaped into its VM could, and would also have the VM's unfiltered outbound network. One quirk: colima listens on TCP port 53 on all the host's interfaces, for the VM's DNS forwarder; it accepts connections and resets them.
- **Tracked secrets in repos** reach the guest with the clone: rotate and remove them.
- **A global gitignore** must reach guests through the dotfiles, or files ignored only by the host's global ignore become committable.

## Verification

`cayo new` and `cayo recreate` run these checks on the guest they made, `cayo new` before your `guest-init` runs in it, showing only what fails: creation is when a wrong shape would come in, from a bug in cayo or a change in Docker or colima. Nothing a guest does can change what they check, so they aren't repeated at every `cayo exec`; run them yourself after upgrading colima or Docker: `cayo verify`, with no arguments, checks every running guest the same short way.

`cayo verify <profile> <name> [allowed-url]` checks the container's shape from the host (`docker inspect`), then pipes a script into the guest's shell and reads what it prints, so nothing from the guest runs on the host. In the guest, the script runs the system's tools only (a fixed `PATH`) and `curl` without its configuration file: both could otherwise come from the home, which is the guest's to write. It exits non-zero if any check fails.

| Profile | Checks |
|---|---|
| all | not privileged; all capabilities dropped; `no-new-privileges`; own PID namespace; no runtime socket mounted or present; exactly the expected mounts; its sidecars don't forward packets; the checks inside the guest ran to the end (a process in the guest can stop them, which fails the guest, not passes it) |
| `trusted`, `public` | dotfiles (when mounted) present, read-only, not writable; the proxy refuses a host off the allow-list with its own 403; `allowed-url`, if given, gets through the proxy (whatever the site answers) |
| `trusted`, `public`, `hostile-web` | only on its internal network; no default route; external names don't resolve; the proxy refuses the host and a private address; no route to the host or the internet around the proxy; other guests' containers don't resolve |
| `hostile-web` | the public internet works through the proxy |
| `hostile-sample` | no network, no routes, no connection to the internet |

The test suite runs them for every profile across both VMs, and checks that they can fail: for an `allowed-url` off the list, and for a guest attached to a network with a route out. The rest is manual:

- What each of your VMs sees of the host: `colima ssh -p cayo-vm-trusted -- mount | grep virtiofs` lists exactly the mounts you configured, writable only the exchange root. (The tests check this in VMs of their own, with their own mounts.)
- `git push` to upstream from a guest is refused by the server.
- An HTTP dev service in `CAYO_NO_PROXY` answers by name; a port forwarded with `cayo port` answers on the host.
- Dev-service containers have no route out: `docker --context colima-cayo-vm-trusted compose exec` into one and try an external address and `192.168.5.2`.
- Loopback listeners on the host are known and acceptable.
- Guests can't reach the clipboard (Terminal): in tmux, `tmux show -s set-clipboard` says `external` or `off`; then, in a guest, `printf '\033]52;c;%s\a' "$(printf probe | base64)"` leaves your clipboard as it was.

## Tests

`test/run` exercises every command in two VMs of its own, `cayo-test-vm-trusted` and `cayo-test-vm-hostile`, with a configuration, dotfiles and exchange directories of its own in a temporary directory. Nothing of yours is involved: not `~/.cayo`, not your VMs or guests, not your dotfiles. (`CAYO_DIR` and `CAYO_VM_PREFIX` are what make that possible.) It needs colima, Docker, the network, and host port 18731 free.

- **The VMs** are small (1 CPU, 1 GB each) and are kept, stopped, between runs. Each run boots them, removes every container, volume and network it finds in them, and rebuilds their images from the checkout, so a run starts from nothing an earlier one left but Docker's build cache. The first run creates them: about three minutes in all, against two for later runs. `test/run clean` deletes them.
- **Before anything else** it runs `test/unit`, which checks the rules that need no Docker (names, hosts, ports, editing an allow-list, the settings and what the environment may give) in well under a second, and [shellcheck](https://www.shellcheck.net) on itself, if installed.
- **It watches the wire**, since some of what cayo promises can't be seen from inside a guest: that a guest's own DNS lookups send nothing; that no packet of a guest's bound for elsewhere appears on any of the VM's interfaces, TCP or UDP; and that a neighbour on a guest's network which routes its packets at the proxy gets them to the proxy and no further. For those it builds a small image in the test VM (`selftest-capture`, Debian with tcpdump) and runs it for a few seconds with host networking and the right to capture: more than anything cayo itself runs.
- **It acts as root in the VMs**, where an escape from a container would land: the only writable mount is the exchange root, and a write to the dotfiles is refused, also after remounting them read-write, because the host enforces it.

What it doesn't cover, and is checked by hand: `cayo vm delete`, and the manual items of Verification.

## Other platforms

On a Linux host, colima runs its VMs with QEMU, which should keep this shape **(verify)**. cayo itself is one Python file that uses the standard library only (Python 3.9 or later); `~/.cayo/config` stays a shell file, which `sh` evaluates for it. Without a VM, containers share the host's kernel and a container escape is a host compromise; cayo doesn't support that.

## License

[MIT](../LICENSE).
