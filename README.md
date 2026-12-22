# daocloud-skills

A generated CLI and AI skill package for DaoCloud Enterprise (DCE). It wraps the DCE REST API into a `dce` command-line tool and bundles a companion skill for AI agents.

## Overview

- **`dce`** — a CLI generated from DCE OpenAPI specs across supported modules. Supports API discovery, search, and execution with built-in auth management.
- **`skills/dce`** — an AI agent skill that teaches agents how to use `dce` safely.

Currently supported products:

| Source key | CLI module | Description |
|---|---|---|
| `ghippo` | `global-management` | Global Management — users, groups, workspaces, roles, audit |
| `kpanda` | `container-management` | Container Management — clusters, namespaces, workloads, storage |
| `insight` | `insight` | Insight — observability, metrics, alerting, and related operations |
| `gmagpie` | `operations-management` | Operations Management — cost allocation, operational reports, and alarm reports |
| `baize` | `ai-lab` | AI Lab — notebooks, jobs, datasets, models, inference, queues, and GPU resources |
| `hydra` | `llm-studio` | LLM Studio — model catalog, inference serving, API keys, token usage, and workspace AI dashboards |
| `amamba` | `workbench` | Application Workbench — applications, pipelines, GitOps, and deployment |
| `leopard` | `billing-center` | Billing Center — products, pricing, orders, bills, and transactions |
| `crane` | `business-cockpit` | Business Cockpit — business operations KPIs, revenue metrics, and cost analytics |
| `elasticsearch` | `elasticsearch` | Elasticsearch — search cluster lifecycle and instance management |
| `kafka` | `kafka` | Kafka — event-streaming cluster lifecycle and instance management |
| `kant` | `kant-management` | Kant — cloud-edge units, nodes, devices, applications, and workloads |
| `minio` | `minio` | MinIO — object-storage cluster lifecycle and instance management |
| `mongodb` | `mongodb` | MongoDB — document-database cluster lifecycle and instance management |
| `mysql` | `mysql` | MySQL — relational-database cluster lifecycle and instance management |
| `postgresql` | `postgresql` | PostgreSQL — relational-database cluster lifecycle and instance management |
| `rabbitmq` | `rabbitmq` | RabbitMQ — message-broker cluster lifecycle and instance management |
| `redis` | `redis` | Redis — in-memory data-store cluster lifecycle and instance management |
| `rocketmq` | `rocketmq` | RocketMQ — messaging cluster lifecycle and instance management |
| `seaweedfs` | `seaweedfs` | SeaweedFS — distributed-storage cluster lifecycle and instance management |
| `virtnest` | `virtual-machines` | Virtual Machines — VM lifecycle, disks, snapshots, templates, and migration |
| `skoala` | `microservice-engine` | Microservice Engine — gateways, registries, Nacos, Sentinel, and mesh operations |

## Prerequisites

- Go 1.26+
- Git (for spec sync)
- Docker with [buildx](https://docs.docker.com/buildx/working-with-buildx/) (for container image builds)

## Quick Start

Quick Start is for contributors building from source. If you only want to use the CLI, skip to [Install/Update the CLI](#installupdate-the-cli).

```bash
# Sync OpenAPI specs and regenerate code
make bootstrap

# Build dce
make build

# Install dce and symlink skill for local development
make dev
```

The `make dev` target installs `dce` to `/usr/local/bin` and symlinks `skills/dce` into `~/.agents/skills/dce`. After `make dev`, you can jump straight to [Usage](#usage); you do **not** need to run "Install the Skill" or "Install the CLI" below.

## Install the Skills

Only needed if you want to install this repository's skills into an AI agent environment **without** running `make dev`. This installs the skills only (it does **not** install the `dce` CLI binary).

Install all skills globally (`--skill '*'` selects every skill in the repo):

```bash
npx skills add daocloud/daocloud-skills --skill '*' -g
```

For non-interactive installs, add confirmation flags:

```bash
npx -y skills add daocloud/daocloud-skills --skill '*' -g -y
```

The `-g` flag installs the skills into the selected agent's user-level skills directory, so they are available across projects. Omit `-g` if you want to install them only for the current project.

This installs the skills only. They help an AI agent operate DCE, but do not install the `dce` CLI. Install the CLI separately before running DCE operations.

`--skill '*'` installs **all** skills in the repo. To install only specific ones, pass their names instead, e.g. `--skill dce` (run the `--list` command below to see the available names).

### Install for a Specific Agent

The CLI auto-detects installed agents and installs to them. Use `--agent` to target specific AI coding agents instead. Common client targets include:

**Claude Code**

```bash
npx skills add daocloud/daocloud-skills --skill '*' -g --agent claude-code
```

**Codex**

```bash
npx skills add daocloud/daocloud-skills --skill '*' -g --agent codex
```

**Cursor**

```bash
npx skills add daocloud/daocloud-skills --skill '*' -g --agent cursor
```

Use `--agent` more than once to install into multiple agents at once:

```bash
npx skills add daocloud/daocloud-skills --skill '*' -g \
  --agent claude-code \
  --agent codex \
  --agent cursor
```

This installs from the repository's default branch. To inspect the available skills (and their names, for `--skill`) before installing:

```bash
npx skills add daocloud/daocloud-skills --list
```

After installation, open a new agent session and ask it to use the `dce` skill for DCE operations, for example:

```text
Use the dce skill to list DCE clusters.
```

### Update the Skill

Update the installed skill globally or for the current project. To update all skills from this repository, use the source-filtered command:

```bash
npx skills update dce -g -y # global dce skill
npx skills update dce -p -y # project dce skill
npx skills update --source daocloud/daocloud-skills -g -y # all global skills from this repo
```

To install or switch the `dce` skill to a specific release, replace `<tag>` with the repository tag:

```bash
npx skills add daocloud/daocloud-skills@<tag> --skill dce -g -y
```

Omit `-g` for a project install. Without a tag, the skill tracks the repository's default branch. A pinned skill stays on its tag when you run `skills update`; use `skills add` with a newer tag to upgrade it.

Restart the agent session to load the updated skill.

### Uninstall a Skill

Use `remove` with the skill name and agent target:

```bash
npx skills remove -g dce --agent codex
```

## Install/Update the CLI

The recommended way is via npm:

```bash
npm install -g @daocloud-cli/dce@latest
```

To install or update to a specific release, use its npm version without the leading `v` from the GitHub tag:

```bash
npm install -g @daocloud-cli/dce@0.2.0-rc.16
```

Or run on demand without a global install:

```bash
npx @daocloud-cli/dce --help
```

The npm package downloads the matching prebuilt binary from GitHub Releases on install and verifies it against `checksums.txt`. Supported platforms: `darwin`/`linux`/`windows` on `amd64`/`arm64`, Node.js >= 16.

Alternatively, install or update from a prebuilt GitHub Release archive:

Choose the tag from [GitHub Releases](https://github.com/DaoCloud/daocloud-skills/releases) (the current example is `v0.2.0-rc.16`).

```bash
VERSION=v0.2.0-rc.16
OS=darwin
ARCH=amd64
PKG="dce-${VERSION}-${OS}-${ARCH}"

curl -fL "https://github.com/DaoCloud/daocloud-skills/releases/download/${VERSION}/${PKG}.tar.gz" -o dce.tar.gz
tar -xzf dce.tar.gz
sudo install -m 0755 "${PKG}/dce" /usr/local/bin/dce
```

Use `OS=darwin` for macOS and `OS=linux` for Linux. Use `ARCH=arm64` for Apple Silicon or ARM64 Linux, and `ARCH=amd64` for Intel macOS or x86_64 Linux.

On Windows, use PowerShell to download and extract the ZIP archive:

```powershell
$VERSION = "v0.2.0-rc.16"
$PKG = "dce-${VERSION}-windows-amd64"
Invoke-WebRequest "https://github.com/DaoCloud/daocloud-skills/releases/download/${VERSION}/${PKG}.zip" -OutFile dce.zip
Expand-Archive dce.zip -DestinationPath . -Force
& ".\${PKG}\dce.exe" --help
```

The npm installation works in Windows PowerShell as well:

```powershell
npm install -g @daocloud-cli/dce@latest
dce --help
```

Verify the CLI is available:

```bash
dce --help
```

For source builds from this repository:

```bash
make build
sudo cp bin/dce /usr/local/bin/dce
```

For local development, use `make dev` to build the CLI, copy it to `/usr/local/bin/dce`, and symlink the local skill directory:

```bash
make dev
```

## Usage

```bash
# Log in to a DCE instance
dce auth login --hostname https://<dce-host>

# For a self-signed or untrusted certificate
dce --insecure auth login --hostname https://<dce-host>

# Browse available commands
dce commands --json

# Search for a command by intent
dce search "list clusters" --json

# Inspect a command before executing
dce commands show container-management cluster list-clusters --json

# Execute a command
dce container-management cluster list-clusters -o json
```

`--insecure` skips TLS certificate verification and saves that setting for the host. Use it only when needed; it is incompatible with Cloudflare Access and OAuth PKCE.

### Store credentials in `hosts.yml`

CLI versions without keyring support save credentials to `hosts.yml` automatically. Otherwise, force file storage when logging in:

```bash
LATHE_CREDENTIAL_STORAGE=file dce auth login --hostname https://<dce-host>
```

Enter the token when prompted. To move an existing keyring credential, log in again with the same setting. The default path is `~/.config/dce/hosts.yml`; set `DCE_CONFIG_DIR` to use another directory, or `XDG_CONFIG_HOME` to change the base path.

The file contains the token in plaintext and has `0600` permissions; keep it private. On supported builds, `dce auth status -o json` shows the storage in `hosts[].credential_storage`.

## Container Image

The image bundles the `dce` binary and the `skills/dce` directory under `/app/`, intended for use as a Kubernetes init container to distribute the tooling into a shared volume.

```bash
# Build multi-arch image locally
make image

# Build and push to registry
make image-push IMAGE_REPO=registry.example.com/dce IMAGE_TAG=v1.0.0
```

Default values: `IMAGE_REPO=daocloud/dce`, `IMAGE_TAG=latest`.

### Init Container Example

```yaml
initContainers:
  - name: install-dce
    image: daocloud/dce:latest
    command:
      - sh
      - -c
      - |
        cp /app/dce /target/bin/dce
        cp -r /app/skills/dce /target/.agents/skills/dce
    volumeMounts:
      - name: tools
        mountPath: /target

volumes:
  - name: tools
    emptyDir: {}
```

After the init container completes, the shared volume contains:

- `/target/bin/dce` — CLI binary
- `/target/.agents/skills/dce/` — AI agent skill

## Development

### Project Structure

```
.
├── cli.yaml                  # CLI name and auth config
├── specs/sources.yaml        # OpenAPI source definitions (pinned commits)
├── internal/
│   ├── generated/            # Generated Go command modules (do not edit)
│   └── overlay/              # Per-source field overrides for codegen
├── skills/dce/            # AI agent skill (SKILL.md + references)
├── docs/                     # Developer guides
├── cmd/dce/main.go        # CLI entrypoint
└── doc.go                    # Embeds cli.yaml for use by main
```

### Make Targets

| Target | Description |
|---|---|
| `make bootstrap` | Sync every configured OpenAPI source + regenerate all CLI code and skill references |
| `make specsync` | Fetch OpenAPI files at the pins in `specs/sources.yaml` |
| `make codegen` | Regenerate Go code and skill references from specs |
| `make sync-one SOURCE=<name>` | Sync and regenerate a single source (e.g. `ghippo`) |
| `make build` | Build `bin/dce` |
| `make image` | Build multi-arch image locally (`linux/amd64`, `linux/arm64`) |
| `make image-push` | Build and push multi-arch image to registry |
| `make dev` | Build, install, and symlink skill for local debugging |
| `make dev-clean` | Remove installed binary and skill symlink |
| `make clean` | Remove `.cache` and `bin` |

### Code Generation Workflow

The build pipeline takes these steps:

1. **`specsync`** clones the pinned commit of `daocloud-api-docs` and extracts the OpenAPI JSON files into `.cache/specs-sync/`.
2. **`codegen`** reads each spec, applies the overlay from `internal/overlay/<source>.yaml`, and emits:
   - Go cobra subcommands under `internal/generated/<source>/`
   - A command index at `skills/dce/references/modules/<source>.md`
   - An updated `internal/generated/modules_gen.go` that mounts all modules
3. **`go build`** compiles everything into a single static binary `bin/dce`.

Overlay files are the only place where human-maintained configuration lives — everything else is generated and should not be edited by hand.

### Regenerate All Configured Modules

Run `make bootstrap` to sync every OpenAPI source pinned in [`specs/sources.yaml`](specs/sources.yaml) and regenerate CLI code and skill references. It does not build or install the CLI; run:

```bash
make bootstrap
make build
```

Use `make dev` to build and install the CLI and link the local skill for development.

### Add a New Product

Follow the [Adding a new product guide](docs/add-new-product.md) to onboard a new DCE product.

### Update One Pinned Spec

Update the source's `pinned_tag` (and file paths, if needed) in `specs/sources.yaml`, then run:

```bash
make sync-one SOURCE=<name>
```

This syncs and regenerates only the selected source.
