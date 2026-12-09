# Jellyfin RFFMPEG Swarm

This project creates a scalable, distributed Jellyfin media server using Docker Swarm. It solves the common challenge of CPU-intensive video transcoding by offloading the work from the main Jellyfin server to a cluster of dedicated worker nodes.

## Why I built this

Imagine you record every soccer game your son plays. Now imagine their grandparents can't make every game. Now imagine everyone on the team (and their grandparents) wants to be able to watch those recordings.

You will realize the number of transcoded streams you may need is more than one mini-pc will handle - but the good news is you already have multiple mini-pcs.

## Overview

The architecture is composed of two primary services that communicate over a Docker overlay network:

-   **`jellyfin-server`**: The main Jellyfin instance. It does not perform transcodes itself but instead delegates them to available workers via SSH using `rffmpeg`. This service also runs an integrated **NFS server** to share the `/transcodes` and `/cache` directories, ensuring all nodes have access to the same temporary files. Workers are discovered automatically within seconds by hostname convention plus an SSH health probe (see "Worker Discovery" below). **Logs for `rffmpeg` are automatically viewable in the Jellyfin Dashboard under the "Logs" section.**
-   **`transcode-worker`**: The workhorses of the cluster. These are scalable containers that run no Jellyfin of their own, only sshd and FFmpeg, and listen for transcoding jobs from the server. You can add or remove workers on-the-fly to match your expected transcoding load.

## Host Setup Guide

The following steps must be performed on **all nodes** in your Docker Swarm cluster to ensure they are properly configured.

### 1. OS and Hardware
-   **Operating System**: A recent Ubuntu release. Debian works, but the automated
    script installs Intel drivers from Intel's Ubuntu apt repository - on Debian, follow
    the [manual guide](docs/how-to/manual-node-setup.md), which covers the difference.
-   **CPU**: An Intel CPU that supports Quick Sync Video (QSV).
-   **Storage**: A high-performance NVMe SSD is strongly recommended for the `/transcodes` and `/cache` directories. For best results, choose a drive with **TLC (Triple-Level Cell) NAND** and a **DRAM cache**. Video transcoding generates intense, sustained read/write I/O. Drives with a DRAM cache and higher-endurance NAND (like TLC) can handle these demanding workloads without performance degradation, preventing bottlenecks that cause stuttering or playback failure. Consumer-grade SATA SSDs or DRAM-less/QLC-based drives may not offer sufficient performance for multiple simultaneous transcodes.

### 2. Configure Node (Required)
You must configure **all nodes** in your Swarm cluster (both managers and workers) to support the necessary kernel modules, NFS directories, and OpenCL drivers.

You can choose between an **Automated** or **Manual** setup.

#### Option A: Automated Setup (Recommended)
We provide a script that handles all dependencies, kernel modules, OpenCL drivers (Current & Legacy), and AppArmor configuration.

1.  **Download and Run**:
    ```bash
    wget https://raw.githubusercontent.com/mels0n/jellyfin-rffmpeg-swarm/main/setup-node.sh
    chmod +x setup-node.sh
    sudo ./setup-node.sh
    ```
2.  **Reboot if asked**: the script prompts before disabling AppArmor and tells you at
    the end whether a reboot is needed. It is needed only when it had to change the
    kernel boot parameters.

#### Option B: Manual Setup
If you prefer to configure the host manually or need to troubleshoot specific steps, please refer to the detailed guide:

[**📄 Manual Node Setup Guide**](docs/how-to/manual-node-setup.md)

### 3. Configure Docker Swarm
-   Install Docker and initialize your Swarm cluster if you haven't already.
-   Deploy the `device-mapping-manager` on each node. This utility ensures that GPU devices (`/dev/dri`) are correctly mapped to containers across the Swarm.
    ```bash
    docker run -d --restart always --name device-manager --privileged \
      --cgroupns=host --pid=host --userns=host \
      -v /sys:/host/sys -v /var/run/docker.sock:/var/run/docker.sock \
      -v /var/run/dbus/system_bus_socket:/var/run/dbus/system_bus_socket \
      ghcr.io/mels0n/device-mapping-manager:master
    ```

## Production Deployment

Follow these steps on your Docker Swarm manager node.

### Image Tags

Both images are published to GHCR automatically. **The Jellyfin version is not configured
anywhere in this repo** - CI resolves the newest stable `jellyfin/jellyfin` release from Docker
Hub at build time, and uses GHCR to tell what has already been built.

| Branch | Tags | Used by |
| --- | --- | --- |
| `main` | `:<jellyfin-version>` and `:latest` | `docker-compose.yml` |
| `dev` | `:<jellyfin-version>-dev` and `:dev` | `docker-compose.dev.yml` |

What triggers a build:

-   **A new Jellyfin release.** Checked daily. If the newest stable release upstream has no
    matching tag in GHCR yet, both images are built and published for it.
-   **A code change.** Pushing a change under `jellyfin-rffmpeg-server/` or `rffmpeg-worker/`
    rebuilds that image against the current Jellyfin release.
-   **Manually.** Run the *Docker Build and Publish* workflow from the Actions tab. It takes an
    optional `version` (to build a specific release, including a pre-release such as `12.2-rc1`)
    and a `force` toggle to rebuild something already published.

The compose files track the moving tags (`:latest` / `:dev`), so a `docker service update
--force` picks up a new build. Pin a `:<version>` or a digest instead if you want to control
exactly when a node moves - which is the safer choice for production, since new Jellyfin
releases are published here without review. Pin the server and worker to the same Jellyfin
version and move both pins together: the worker runs the FFmpeg the server's release ships,
and a server on a newer release can send options an older worker rejects.

### 1. Prepare Deployment Files
Create a directory for your stack and download the compose file.
```bash
mkdir -p ~/jellyfin-swarm && cd ~/jellyfin-swarm
wget https://raw.githubusercontent.com/mels0n/jellyfin-rffmpeg-swarm/main/docker-compose.yml
```

### 2. Generate and Store SSH Keys
Generate an SSH key pair and store it securely as Docker secrets. These keys are used for communication between the server and workers.
```bash
ssh-keygen -t rsa -b 4096 -f ./rffmpeg_id_rsa -q -N ""

# Create the secrets in Docker Swarm
docker secret create jellyfin_rffmpeg_id_rsa ./rffmpeg_id_rsa
docker secret create jellyfin_rffmpeg_id_rsa_pub ./rffmpeg_id_rsa.pub

# For security, remove the key files from the host after creating the secrets
rm ./rffmpeg_id_rsa ./rffmpeg_id_rsa.pub
```

### 3. Configure and Deploy
Before deploying, you **must** edit `docker-compose.yml` and update the `volumes` section to point to your external NFS server for `media`, `jellyfin_config`, and `livetv`.

```bash
# Example of editing the file
nano docker-compose.yml

# Deploy the stack
docker stack deploy -c docker-compose.yml jellyfin
```

### 4. Verify and Scale
Check the status of your services to ensure they are running correctly.
```bash
docker stack services jellyfin
```
Once verified, you can access the Jellyfin UI at `http://<YOUR_SWARM_IP>:8096` and scale your workers as needed.
```bash
# Scale to 5 workers
docker service scale jellyfin_transcode-worker=5
```

## File Permissions and Security

### Jellyfin runs as `transcodessh`, not root

Images built from December 2026 onward run Jellyfin, rffmpeg and the worker discovery daemon as the `transcodessh` user (uid `7001`, primary group `users`, gid `100`) with no Linux capabilities and `no_new_privs` set. Only the container's entrypoint stays root, because the embedded NFS server needs `CAP_SYS_ADMIN`. See [ADR-0009](docs/adr/0009-run-jellyfin-unprivileged.md) for the reasoning.

**This is a breaking change for volumes that were written by a root-owned Jellyfin.** These locations must be writable by uid 7001 or by group 100:

| Mount | Used for |
| --- | --- |
| `/config` | Jellyfin's database, settings and logs (including the rffmpeg and post-processing logs) |
| `/cache` | Jellyfin's cache and the shared `/cache/temp` scratch space |
| `/transcodes` | Transcode output shared with the workers |
| `/livetv` | Live TV recordings and the files the post-processor creates next to them |

Fix an existing directory once, on the machine that owns it. Stop the stack first, change the ownership, then deploy the new image. Do not change ownership while the old root container is still running: it keeps creating root-owned files.

```bash
# Option 1: give the directory to the transcodessh user and the users group
chown -R 7001:100 /path/to/dir

# Option 2: keep the current owner and grant the users group write access
chgrp -R 100 /path/to/dir && chmod -R g+rwX /path/to/dir
```

On an NFS volume that squashes ownership, make the export map to a user or group with write access instead. The `/media` mount can stay read-only.

If a directory is not writable the entrypoint logs a warning that names the path and does not stop. A root-owned `rffmpeg` log from today in `/config/log` is the usual culprit when every transcode fails: rffmpeg opens it at startup, so fix its ownership too.

For manual commands inside the server container, use `docker exec -u 7001:100 <container> ...`. `ffmpeg` and `ffprobe` there are `rffmpeg`, and running them as root creates root-owned logs and state that the unprivileged service then cannot write. GPU access needs no host change: the entrypoint adds `transcodessh` to the group that owns `/dev/dri/renderD128` before it drops privileges.

### Restricting the NFS exports

The embedded NFS server exports whatever the `NFS_EXPORT_*` variables list. The example stack file uses a wide-open `no_root_squash` export so that it works on any network. While exports use `no_root_squash`, any NFS client, including a compromised container on the overlay network, can act as root on the exported data. For a real deployment scope each export to the subnet of your overlay network and use `root_squash` (the NFS default), without `insecure`:

```yaml
- NFS_EXPORT_0=/transcodes 192.0.2.0/24(rw,sync,no_subtree_check,root_squash,fsid=1)
- NFS_EXPORT_1=/cache 192.0.2.0/24(rw,sync,no_subtree_check,root_squash,fsid=2)
```

`192.0.2.0/24` is a placeholder from the RFC 5737 documentation range, not a real network. Replace it with the subnet your overlay network actually uses (`docker network inspect <network>` shows it). `root_squash` is safe because everything that writes to these exports, on the server and on the workers, now runs as uid 7001 rather than root. It is `root_squash`, not the subnet, that stops a client from acting as root: the subnet limits who can connect, but it does not exclude the server container itself, which is also a client of its own exports. Workers mount the exports with `nosuid,nodev`. Keep a unique `fsid` on every export.

`NFS_VERSION` accepts `3` or `4.2` (the default). Unset, the server offers NFSv3 and NFSv4 up to 4.2, as before. `4` and `4.1` are not supported: the kernel server only enables versions and cannot cap a minor version, so they log a warning and serve 4.2. `NFS_VERSION=3` turns NFSv4 off entirely, so the workers mount over NFSv3. That keeps the NFSv4.1 session code, where kernel NFS server bugs have appeared, out of reach of the network. Check which version your workers use with `mount | grep /transcodes` inside a worker (`vers=`) before and after. `NFS_DISABLE_VERSION_3=1` does the opposite and serves NFSv4 only. The two cannot be combined.

### SSH between server and worker

The worker's `sshd` accepts public keys only, and only for `transcodessh`: passwords, keyboard-interactive logins and root logins are off, and TCP, agent, X11, stream-local and tunnel forwarding are disabled (`rffmpeg-worker/sshd_config.d/10-rffmpeg.conf`). Every key from the `rffmpeg_id_rsa_pub` secret is installed with the `restrict,pty` options, which disables forwarding and agent use for that key while still allowing the terminal that rffmpeg requests. Lines that already carry their own options are left as written.

## Development Environment

The "development" environment runs a separate, isolated Jellyfin instance from the `:dev` image tags, built from the `dev` branch. Use it to try a change to this project before it reaches production, or to test a specific Jellyfin release: run the *Docker Build and Publish* workflow manually against the `dev` branch with the `version` input set (for example `12.2-rc1`). Production is unaffected - it only ever tracks the newest stable release.

This repository includes a `docker-compose.dev.yml` file for deploying this test environment.

### 1. Deploy the Dev Stack
1.  Download the `docker-compose.dev.yml` file.
2.  **Important**: Edit the `volumes` section to point to separate `_dev` paths on your NFS server to avoid data conflicts with production.
3.  Deploy the stack with a unique name (e.g., `jellyfin-dev`).

```bash
wget https://raw.githubusercontent.com/mels0n/jellyfin-rffmpeg-swarm/main/docker-compose.dev.yml
docker stack deploy -c docker-compose.dev.yml jellyfin-dev
```

### 2. Development SSH Keys
The development stack requires its own set of SSH keys to maintain isolation.
```bash
# Generate a new key pair specifically for development
ssh-keygen -t rsa -b 4096 -f ./rffmpeg_id_rsa_dev -q -N ""

# Create the development secrets in Docker Swarm
docker secret create jellyfin_rffmpeg_id_rsa_dev ./rffmpeg_id_rsa_dev
docker secret create jellyfin_rffmpeg_id_rsa_pub_dev ./rffmpeg_id_rsa_dev.pub
```

## DVR and Live TV Features

This project is pre-configured to enhance Jellyfin's DVR functionality with automated commercial processing.

### Recording Path

The default recording path is automatically set to `/livetv`. You **must** configure the `livetv` volume in `docker-compose.yml` to point to a persistent storage location for your DVR recordings. On your NAS, ensure the exported directory has write permissions for the `users` group (GID 100) to allow the server to save recordings and post-processing files.

### Automated Commercial Processing

The `jellyfin-server` is configured to automatically run a post-processing script on recordings. This script uses `comskip` to detect commercials and has two modes:

-   **`comchap` (Default)**: This non-destructive mode adds chapter markers to the video file, allowing you to skip commercial breaks easily.
-   **`comcut` (Optional)**: This destructive mode creates a new version of the recording with commercials physically removed, then replaces the original file.

You can change this behavior from the Jellyfin dashboard by navigating to **Dashboard -> Live TV -> DVR Settings** and editing the **Post-processor command line arguments** field.
-   To enable commercial cutting, change the value to: `"{path}" comcut`
-   To use the default chapter mode, use: `"{path}" comchap`
-   **Verbose Logging**: To get more detailed logs for troubleshooting, you can add the `--verbose` flag, e.g., `"{path}" comchap --verbose`. 

Logs for all post-processing jobs are stored in `/config/log/` and are viewable directly in the **Jellyfin Dashboard** under the "Logs" section: `post-processing_<date>.log` is the daily job log, and each recording's full `comskip` log (with its EDL appended) is kept as `comskip_<date>_<recording>.log`. Jellyfin's log retention deletes them along with its own logs.

Comskip runs with `logo_max_percentage_of_screen=0.03` so that a full-width score ticker is never mistaken for the network logo; a ticker that stays on screen through the ads would otherwise hide every commercial break.

### One Folder per Recording

Jellyfin records every non-series program of the same name into one shared folder, so repeated live events (for example every "Live: U.S. Open Cup Soccer") appear as a single item with one poster, and a later recording's artwork overwrites an earlier one's. After processing, the script moves each finished recording and its `.nfo` into a folder of its own, named after the recording file and its channel (for example `Live  U.S. Open Cup Soccer 2026_10_21_19_00_00 [hdhr_208]`), so every recording is its own item. It gives that folder the poster, landscape, fanart and logo of the recording's own guide program, read from the server itself with no API key or extra setting (see [ADR-0007](docs/adr/0007-recording-artwork-from-jellyfins-own-state.md)). If the guide no longer has the program, Jellyfin's frame grab is used; artwork is never taken from the shared folder, and that folder is removed once no recording is left in it. A processed recording never replaces an existing file of the same name; it is saved as `<name> - 1.mkv` instead. The displayed title still comes from the `.nfo`. Series recordings (`Season` folders) are left in Jellyfin's layout.

## Default Hardware Acceleration

This project automatically configures Jellyfin for Intel Quick Sync Video (QSV) hardware acceleration to provide excellent transcoding performance out-of-the-box.

The default settings are conservative to ensure broad compatibility with most Intel CPUs that support QSV (approximately 7th generation and newer).

### Improving Performance on Newer Hardware

If your server and worker nodes have newer Intel CPUs (e.g., 9th generation or newer), you can often achieve better performance or efficiency by enabling more advanced transcoding features.

You can customize these settings in the Jellyfin dashboard under **Dashboard -> Playback -> Transcoding**. For example, on supported hardware, you may want to enable:

-   **Intel Low-Power HEVC hardware encoder**

Always test changes to ensure stability with your specific hardware.

## Architecture Deep Dive: The Embedded NFS Server

A key feature of this project is the NFS server running *inside* the `jellyfin-server` container. This is a deliberate design choice to solve a critical problem in distributed transcoding.

-   **Why it's necessary**: When a worker transcodes a file, it writes temporary chunks and the final output to a specific path (e.g., `/transcodes/xyz.ts`). The main Jellyfin server must then be able to read from that *exact same path* to serve the file to the client. By having the server export `/transcodes` and `/cache`, we guarantee that both the server and all workers share a consistent, writable view of these directories.
-   **Performance**: For optimal performance, the `/transcodes` and `/cache` directories on the host running the `jellyfin-server` should be located on a fast, local NVMe SSD. This changes the I/O pattern for transcoded data from a costly "read from NAS, write to NAS, read from NAS" cycle to a much more efficient "read from NAS, write to local SSD, read from local SSD" workflow. This significantly reduces I/O load on your primary storage array.
-   **Elevated Privileges**: Mounting an NFS share from within a container requires elevated privileges. This is why the `transcode-worker` service needs `cap_add: [SYS_ADMIN]` in the compose file. This allows it to run `mount -a` and connect to the server's exports.
-   **The `fsid` Option**: The NFS exports in the `docker-compose.yml` file include an `fsid` (File System ID) option (e.g., `fsid=1`). This is required by NFSv4 to uniquely identify each exported directory, especially when the underlying host directories (`/config`, `/transcodes`, `/cache`) might reside on different physical disks or partitions. Without unique `fsid`s, the NFS server would fail to start.
-   **Troubleshooting**: If workers fail to start, check their logs for `mount` errors. This usually indicates a problem with network connectivity to the server container or a lack of `SYS_ADMIN` capability.

## Worker Discovery

The `jellyfin-server` container runs a small discovery daemon that keeps the rffmpeg host list in sync with the actual state of the Swarm:

1. Every 30 seconds it walks the slot-stable worker hostnames (`jellyfin-transcode-1`, `-2`, ... - the prefix is derived from the server's own hostname, so a `jellyfin-server-dev` instance looks for `jellyfin-transcode-dev-*` workers). The walk has no upper bound, so it works at any replica count, and it only stops after two consecutive slots that are both unreachable and unknown - a crashed slot mid-fleet does not end the walk.
2. Each hostname is probed over SSH (the same transport rffmpeg uses to dispatch jobs). A worker that is still starting up, or whose SSH daemon has died, fails the probe and is not registered. Swarm DNS only resolves a slot hostname while that slot's task is running, and keeps resolving it to the replacement task after a container is replaced, so hostname registrations stay valid with no re-discovery.
3. Healthy workers are added with `rffmpeg add`; workers that fail the probe on 2 consecutive passes are removed.

This means new workers accept jobs within seconds of `docker service scale`, and a restarted `jellyfin-server` re-registers all workers almost immediately. Nothing needs to be configured: discovery derives everything from the hostname convention in the compose file, regardless of what the worker *service* is named. Hosts you add manually with `rffmpeg add` are never touched by the daemon. Note that the server's nightly `rffmpeg clear` job still resets the full host list at midnight; discovered workers are re-added within seconds, but manually-added hosts must be re-added by hand after a clear or container restart.

You can tune the behavior with environment variables on the `jellyfin-server` service: `DISCOVERY_INTERVAL` (seconds between passes, default `30`), `REMOVE_AFTER_MISSES` (consecutive failed passes before removal, default `2`), and `MAX_CONSECUTIVE_GAPS` (consecutive unknown dead slots that end the walk, default `2`).

## Working on This Project

### Layout

| Path | What |
| --- | --- |
| `jellyfin-rffmpeg-server/` | Server image: Jellyfin + rffmpeg + the embedded NFS server + the discovery daemon |
| `rffmpeg-worker/` | Worker image: `sshd` + `jellyfin-ffmpeg` + Intel drivers |
| `setup-node.sh` | Host preparation, run once per Swarm node |
| `docker-compose.yml` / `.dev.yml` | Production and dev stack files |
| `tests/` | Test harness for the discovery daemon |
| `docs/` | How-to, reference and decision records |

### Build an image locally

```bash
docker build -t swarm-server:local ./jellyfin-rffmpeg-server
docker build -t swarm-worker:local ./rffmpeg-worker
```

No arguments are needed: `JELLYFIN_VERSION` defaults to `latest`. Pass
`--build-arg JELLYFIN_VERSION=12.1` to build against a specific release, as CI does.

### Tests

```bash
bash tests/test-discovery.sh
```

The harness stubs `ssh` and `rffmpeg` on `PATH`, so it needs neither Docker nor a network.
**It currently fails**: it still stubs the `getent` DNS lookup that the discovery daemon
stopped performing when discovery moved to the hostname convention
([ADR-0003](docs/adr/0003-worker-discovery-by-hostname-convention.md)), so every
"worker discovered" assertion fails against a daemon that no longer calls it. The daemon
itself is fine; the harness needs updating to drive the slot walk through the `ssh` stub.
Nothing runs it in CI, which is why it went unnoticed.

### Where secrets live

Nothing secret is committed to this repository or baked into either image.

-   **SSH keys** for server-to-worker dispatch are Docker Swarm secrets
    (`jellyfin_rffmpeg_id_rsa` / `jellyfin_rffmpeg_id_rsa_pub`, plus `_dev` variants for
    the dev stack), created with `docker secret create` and mounted at runtime. Delete the
    key files from the host once the secrets exist.
-   **CI** authenticates to GHCR with the workflow's built-in `GITHUB_TOKEN`. The
    repository has no configured secrets and needs none.

### Documentation

-   [How-to: manual node setup](docs/how-to/manual-node-setup.md)
-   [Reference: environment variables](docs/reference/environment-variables.md)
-   [Architecture decision records](docs/adr/README.md) - why the non-obvious choices were
    made, including the ones a contributor would otherwise helpfully reintroduce

## Credits

This project builds on and uses work from the following upstream projects — thank you to the original authors:

-   [**rffmpeg**](https://github.com/joshuaboniface/rffmpeg) (Joshua Boniface) — Provides the remote-ffmpeg tooling used to distribute transcoding jobs.
-   [**docker-nfs-server**](https://github.com/obeone/docker-nfs-server) (obeone) — The NFS server logic and parts of the `entrypoint.sh` are adapted from this project.
-   [**Jellyfin**](https://github.com/jellyfin/jellyfin) — The upstream open-source media server.
-   [**device-mapping-manager**](https://github.com/allfro/device-mapping-manager) (allfro) — Allows GPU devices to be mapped correctly within the Swarm.
-   [**Comskip**](https://github.com/erikkaashoek/Comskip) (Erik Kaashoek) — The core commercial detection engine.
-   [**comchap**](https://github.com/BrettSheleski/comchap) (Brett Sheleski) — The scripts used for DVR post-processing.

The `jellyfin-server/entrypoint.sh` file includes an attribution header pointing to the NFS server project from which parts of the script were adapted. This repository is independently developed and maintained by the project owner and is not affiliated with the original authors. Please refer to the linked upstream repositories for their full documentation, source, and license terms.
