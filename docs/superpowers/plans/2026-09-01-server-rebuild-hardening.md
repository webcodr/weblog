# Server Rebuild and Container Hardening Plan

> **For agentic workers:** Implement and verify this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. Prepare Tasks 1 to 4 and merge them to `main` while deploys are frozen (Task 0). The operator performs the rebuild and server operations; an agent must not execute destructive remote steps without approval.

**Shell convention:** All workstation commands run in **fish**, including local Git and validation commands. Fences marked `bash` are server-side script contents or commands run in a Bash session on the Debian host. GitHub Actions `run:` blocks use the runner's Bash shell. Replace `HOST` and `OLD_USER` before running commands.

**Goal:** Rebuild the production host from scratch on Debian 13 (Trixie) with a simple, least-privilege layout: a non-root read-only resource-limited Caddy container, fixed host paths outside `$HOME`, a restricted deploy identity, and automatic security updates.

**Architecture:** The existing Hetzner VM (2 vCPU, 2 GB RAM) is reinstalled in place via Hetzner "Rebuild" so it keeps its IPv4/IPv6 addresses and Cloud Firewall attachment. Three Unix identities: `root` (console/rescue only), `ops` (admin, key-only, `NOPASSWD` sudo, owns `/opt/weblog`), and `deploy` (dash shell, forced SSH command only, owns `/srv/weblog/site`). Caddy runs in Docker CE as dedicated unprivileged UID/GID `10001:10001` (matching no host login user) on a read-only root filesystem, with `/var/lib/weblog/caddy/{data,config}` for ACME state. GitHub Actions rsyncs a release into `/srv/weblog/site/releases/` through `rrsync -wo -munge` and calls `weblog-release` to activate or roll back.

**Tech Stack:** Debian 13 Trixie, Docker CE + Compose v2 plugin, Caddy 2.11 (alpine image, digest pinned), OpenSSH 10.6+ from `trixie-backports` (hybrid PQ key exchange and ML-DSA-44/Ed25519 keys), `rrsync`, `unattended-upgrades`, Hetzner Cloud Firewall.

---

## Decisions

- **Debian 13 over Ubuntu 24.04.** Smaller surface and full public security coverage in `main`; Hetzner provides a Debian 13 image directly.
- **Simplified rootful Docker (no `userns-remap`, default `userland-proxy`).** Dropping `userns-remap` avoids disabling Docker 29's containerd image store and `subuid` volume math. Running Caddy as dedicated UID/GID `10001:10001` with `read_only: true`, `cap_drop: ALL`, `cap_add: NET_BIND_SERVICE`, `no-new-privileges: true`, and memory/CPU/PID limits keeps it non-root and isolated from `ops` (`1000`) and `deploy` (`1001`) while keeping Dependabot image-digest PRs and local `docker compose` parity.
- **Fixed absolute bind mounts for Caddy state.** `/var/lib/weblog/caddy/{data,config}` (owned by `10001:10001`) eliminates the old `./../../caddy_data` path-drift risk. The paths have no defaults, so Compose refuses to start without `.env` instead of creating empty directories. This also avoids the `docker compose create` copy-up and `docker volume inspect` gymnastics of named volumes.
- **Docker pinned to its installed major version.** `unattended-upgrades` installs minor and patch releases only. `live-restore` covers patch upgrades, not major ones, so majors are a deliberate step after reading the release notes.
- **Hetzner Cloud Firewall as the single firewall layer.** Inbound TCP 22, TCP 80, TCP 443, UDP 443, and ICMPv4/v6 are enforced before packets reach the VM. Dropping host `nftables` avoids `iptables-nft` conflicts with Docker.
- **Forced SSH command for deploys.** `weblog-deploy-shell` restricts the `deploy` key to `rrsync -wo -munge` inside `/srv/weblog/site/releases` and four `weblog-release` subcommands (`prepare`, `activate`, `rollback`, `current`). Symlinks are munged on upload and rejected on activation/restore, and `/rsyncd-munged` does not exist in the container.
- **OpenSSH from `trixie-backports`.** The admin key is `ssh-mldsa44-ed25519`, which needs OpenSSH 10.6; Debian 13 ships 10.0. Only the `openssh` source package is pinned to backports, and `unattended-upgrades` is told to update it. The trade-off is that backports are not covered by the Debian security team, so fixes can arrive later than in stable.
- **No P-256 or Ed25519-only keys where there is a choice.** NIST deprecated curves below 384 bits on 2026-12-30 and disallows them after 2027 ([timeline](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition)). These are US federal rules, followed here as good practice. The CI deploy key, the host key pinned in CI and the TLS certificates use P-384 as an interim step, because the `ubuntu-24.04` runner (OpenSSH 9.6) and public CAs cannot use ML-DSA yet. NIST deprecates P-384 after 2028.
- **In-place rebuild with snapshot rollback.** A Hetzner snapshot taken right before rebuilding provides a ~2-minute rollback path, and keeping the IPs avoids any DNS change. Freezing `deploy_production.yml` in Task 0 lets all prep changes merge directly to `main` before the outage—no dual-branch juggling or detached HEAD.

## File Structure

- Modify `docker-compose.yml`: UID `10001:10001`, read-only rootfs, tmpfs, resource limits, log rotation, env-driven bind mounts, loopback healthcheck.
- Modify `Caddyfile`: add container-loopback HTTP health endpoint on `127.0.0.1:8080`.
- Create `.env.example`: documents `WEBLOG_SITE_DIR`, `CADDY_DATA_DIR`, `CADDY_CONFIG_DIR`.
- Modify `.gitignore`: add `.env` and `.caddy/`.
- Create `server/weblog-release`: server-side release management (`prepare`, `activate`, `rollback`, `current`).
- Create `server/weblog-deploy-shell`: SSH forced-command dispatcher for `deploy`.
- Create `server/daemon.json`: minimal Docker daemon config.
- Create `server/bootstrap.sh`: idempotent host provisioning script.
- Modify `.github/workflows/deploy_production.yml`: restricted deploy protocol.
- Modify `AGENTS.md`: document the rebuilt host layout.

---

### Task 0: Freeze deploys and back up current state (before the outage)

Run from your workstation in fish against the current host. Keep backup storage private; if remote `sudo` requires a password, arrange temporary access before starting rather than expecting `rsync` to prompt on a TTY.

- [ ] **Step 1: Freeze deploys**

```fish
gh workflow disable deploy_production.yml
gh workflow view deploy_production.yml # expect: State: disabled_manually
```

Stays disabled until Task 7 Step 2.

- [ ] **Step 2: Back up Caddy's ACME storage and the current release**

```fish
mkdir -p -m 700 ~/weblog-migration
chmod 700 ~/weblog-migration
rsync -az --delete --rsync-path="sudo rsync" OLD_USER@HOST:~/caddy_data/ ~/weblog-migration/caddy_data/
chmod -R go-rwx ~/weblog-migration/caddy_data

set -l rel (ssh OLD_USER@HOST 'readlink ~/projects/weblog/site/current')
if string match -rq '^releases/[0-9]{14}-[0-9a-f]{40}$' -- "$rel"
    rsync -az --delete "OLD_USER@HOST:~/projects/weblog/site/$rel/" ~/weblog-migration/release/
    and string replace 'releases/' '' -- "$rel" > ~/weblog-migration/release-name
else
    printf 'Unexpected current target: %s\n' "$rel" >&2
end
```

Treat `~/weblog-migration/caddy_data` like a private key and delete it after migration.

- [ ] **Step 3: Check for anything else on the host**

```fish
ssh OLD_USER@HOST 'ls ~ /opt /srv /etc/cron.d 2>/dev/null; crontab -l 2>/dev/null; docker ps -a'
```

Anything beyond the weblog stack must be backed up now or consciously abandoned.

- [ ] **Step 4: Check the SSH keys on the workstation**

```fish
ssh -V                                    # expect: OpenSSH 10.6 or newer
ssh-keygen -lf ~/.ssh/id_mldsa44_ed25519.pub # expect: (MLDSA44-ED25519)
```

This key becomes the `ops` login. It cannot be used for the first `root` login: a fresh Debian 13 image runs OpenSSH 10.0, which does not know the key type. That login needs a classical key (Ed25519, ECDSA or RSA), see Task 5 Step 1.

---

### Task 1: Harden `docker-compose.yml` and `Caddyfile`

**Files:**
- Modify: `docker-compose.yml`
- Modify: `Caddyfile`
- Create: `.env.example`
- Modify: `.gitignore`

- [ ] **Step 1: Update `docker-compose.yml`**

Keep the `image:` line from the current `docker-compose.yml` if Dependabot has bumped it since this plan was written.

```yaml
services:
  caddy:
    image: caddy:2.11.9-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0
    restart: unless-stopped
    user: "10001:10001"
    read_only: true
    tmpfs:
      - /tmp:size=64m,mode=1777
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE
    security_opt:
      - no-new-privileges:true
    pids_limit: 256
    mem_limit: 384m
    memswap_limit: 384m
    cpus: 1.5
    logging:
      driver: json-file
      options:
        max-size: "20m"
        max-file: "5"
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"
    environment:
      XDG_DATA_HOME: /data
      XDG_CONFIG_HOME: /config
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - ${WEBLOG_SITE_DIR:?set it in .env}:/srv:ro
      - ${CADDY_DATA_DIR:?set it in .env}:/data
      - ${CADDY_CONFIG_DIR:?set it in .env}:/config
    networks:
      - caddy
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://127.0.0.1:8080/"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
      start_interval: 2s

networks:
  caddy:
    enable_ipv6: true
```

Notes:
- `cap_add: NET_BIND_SERVICE` must stay even though Caddy runs as UID `10001`: the official image sets `cap_net_bind_service=+ep` on `/usr/bin/caddy`, and the kernel refuses to exec it (`operation not permitted`) if that capability is absent from the bounding set. With `no-new-privileges` and a non-root user, binding 80/443 works via Docker's `net.ipv4.ip_unprivileged_port_start=0`.
- The TLS policy in `Caddyfile` (`curves` and `key_type p384`) is already on `main` and needs no change here.
- UID/GID `10001:10001` does not overlap with `ops` (`1000`) or `deploy` (`1001`).

- [ ] **Step 2: Append loopback health listener to `Caddyfile`**

```caddyfile
http://127.0.0.1:8080 {
	bind 127.0.0.1
	root * /srv/current
	file_server
}
```

Port 8080 is never published by Compose or opened in the Cloud Firewall.

- [ ] **Step 3: Add `.env.example` and update `.gitignore`**

`.env.example`:
```
WEBLOG_SITE_DIR=/srv/weblog/site
CADDY_DATA_DIR=/var/lib/weblog/caddy/data
CADDY_CONFIG_DIR=/var/lib/weblog/caddy/config
```

Add `.env` and `.caddy/` to `.gitignore`.

Compose needs a `.env` everywhere, including locally. To run the stack on the workstation, point it at local directories and make the state directories writable for UID `10001`:

```fish
printf '%s\n' WEBLOG_SITE_DIR=./site CADDY_DATA_DIR=./.caddy/data CADDY_CONFIG_DIR=./.caddy/config > .env
mkdir -p .caddy/data .caddy/config
sudo chown -R 10001:10001 .caddy
```

- [ ] **Step 4: Validate**

```fish
docker compose --env-file .env.example config   # expect: exit 0, the three production paths
docker compose --env-file /dev/null config      # expect: error "set it in .env"
```

---

### Task 2: Server-side deploy scripts

**Files:**
- Create: `server/weblog-release`
- Create: `server/weblog-deploy-shell`

- [ ] **Step 1: Write `server/weblog-release`**

```bash
#!/usr/bin/env bash
# weblog-release: manage releases in /srv/weblog/site
# Usage:
#   weblog-release prepare  <tmp-name>
#   weblog-release activate <tmp-name> <release-name>
#   weblog-release rollback <release-name>
#   weblog-release current
set -euo pipefail

SITE_DIR=/srv/weblog/site
KEEP=5
RELEASE_RE='^[0-9]{14}-[0-9a-f]{40}$'
TMP_RE='^\.[0-9]{14}-[0-9a-f]{40}\.[0-9]+\.tmp$'

die() { echo "weblog-release: $*" >&2; exit 1; }
check() { [[ "$2" =~ $1 ]] || die "invalid name: $2"; }

[ "$(id -un)" = "deploy" ] || die "must run as deploy"

cd "$SITE_DIR"
exec 9>.release.lock
flock -x 9
mkdir -p releases

validate_release() {
  local target=$1 links unreadable
  test -d "releases/$target" && test ! -L "releases/$target" || die "not a release directory"
  links=$(find "releases/$target" -type l -print -quit) || die "cannot inspect release"
  [ -z "$links" ] || die "release contains symlinks"
  unreadable=$(find "releases/$target" \( -type d ! -perm -0005 -o -type f ! -perm -0004 \) -print -quit) || die "cannot inspect release permissions"
  [ -z "$unreadable" ] || die "release contains non-world-readable paths"
  test -f "releases/$target/index.html" || die "releases/$target has no index.html"
}

flip() {
  local target=$1
  validate_release "$target"
  ln -sfn "releases/$target" current-new
  mv -Tf current-new current
  [ "$(readlink current)" = "releases/$target" ] || die "symlink flip failed"
}

prune_old() {
  local keep_a=$1 keep_b=${2:-} candidates count=0 name
  candidates=$(find releases -mindepth 1 -maxdepth 1 -type d -printf '%T@ %f\n' | sort -rn)
  while read -r _ name; do
    [[ "$name" =~ $RELEASE_RE ]] || continue
    count=$((count + 1))
    if [ "$count" -le "$KEEP" ] || [ "$name" = "$keep_a" ] || [ "$name" = "$keep_b" ]; then
      continue
    fi
    rm -rf -- "releases/$name"
  done <<< "$candidates"
}

case "${1:-}" in
  prepare)
    [ "$#" -eq 2 ] || die "usage: prepare <tmp-name>"
    check "$TMP_RE" "$2"
    find releases -mindepth 1 -maxdepth 1 -name '.*.tmp' -exec rm -rf {} +
    mkdir -p "releases/$2"
    ;;
  activate)
    [ "$#" -eq 3 ] || die "usage: activate <tmp-name> <release-name>"
    check "$TMP_RE" "$2"
    check "$RELEASE_RE" "$3"
    validate_release "$2"
    prev=$(readlink current 2>/dev/null || true)
    prev_name=${prev#releases/}
    if [ -e "releases/$3" ] || [ -L "releases/$3" ]; then
      validate_release "$3"
      rm -rf "releases/$2"
    else
      mv "releases/$2" "releases/$3"
    fi
    touch "releases/$3"
    flip "$3"
    # The release is already live here: a cleanup error must not fail the deploy.
    prune_old "$3" "$prev_name" || echo "weblog-release: prune failed" >&2
    echo "activated $3"
    ;;
  rollback)
    [ "$#" -eq 2 ] || die "usage: rollback <release-name>"
    check "$RELEASE_RE" "$2"
    flip "$2"
    echo "rolled back to $2"
    ;;
  current)
    [ "$#" -eq 1 ] || die "usage: current"
    if [ -L current ]; then
      readlink current
    elif [ -e current ]; then
      die "current is not a symlink"
    fi
    ;;
  *)
    die "unknown command: ${1:-}"
    ;;
esac
```

- [ ] **Step 2: Write `server/weblog-deploy-shell`**

```bash
#!/usr/bin/env bash
set -euo pipefail
set -f
cmd="${SSH_ORIGINAL_COMMAND:-}"
case "$cmd" in
  "rsync --server "*)
    exec /usr/bin/rrsync -wo -munge /srv/weblog/site/releases
    ;;
  "weblog-release "*)
    # shellcheck disable=SC2086
    exec /usr/local/bin/weblog-release ${cmd#weblog-release }
    ;;
  *)
    echo "command not permitted" >&2
    exit 126
    ;;
esac
```

---

### Task 3: Update `.github/workflows/deploy_production.yml`

**Files:**
- Modify: `.github/workflows/deploy_production.yml`

- [ ] **Step 1: Switch release env vars to bare names**

```yaml
      - name: Compute release names
        run: |
          TIMESTAMP=$(date -u +%Y%m%d%H%M%S)
          echo "RELEASE=${TIMESTAMP}-${{ github.sha }}" >> "$GITHUB_ENV"
          echo "TEMP_RELEASE=.${TIMESTAMP}-${{ github.sha }}.${{ github.run_id }}.tmp" >> "$GITHUB_ENV"
```

- [ ] **Step 2: Replace the remote deploy and rollback steps**

```yaml
      - name: Prepare remote release directory
        env:
          SSH_HOST: ${{ secrets.SSH_HOST }}
          SSH_USERNAME: ${{ secrets.SSH_USERNAME }}
        run: |
          ssh -i ~/.ssh/deploy_key "${SSH_USERNAME}@${SSH_HOST}" "weblog-release prepare $TEMP_RELEASE"

      - name: Upload built site
        env:
          SSH_HOST: ${{ secrets.SSH_HOST }}
          SSH_USERNAME: ${{ secrets.SSH_USERNAME }}
        run: |
          rsync -az --delete -e "ssh -i ~/.ssh/deploy_key" public/ "${SSH_USERNAME}@${SSH_HOST}:${TEMP_RELEASE}/"

      - name: Activate release
        id: activate
        env:
          SSH_HOST: ${{ secrets.SSH_HOST }}
          SSH_USERNAME: ${{ secrets.SSH_USERNAME }}
        run: |
          REMOTE="${SSH_USERNAME}@${SSH_HOST}"
          PREVIOUS=$(ssh -i ~/.ssh/deploy_key "$REMOTE" "weblog-release current")
          if [[ "$PREVIOUS" =~ ^releases/[0-9]{14}-[0-9a-f]{40}$ ]]; then
            echo "PREVIOUS_RELEASE=${PREVIOUS#releases/}" >> "$GITHUB_ENV"
          fi
          ssh -i ~/.ssh/deploy_key "$REMOTE" "weblog-release activate $TEMP_RELEASE $RELEASE"

      - name: Smoke test production
        id: smoke
        run: |
          curl -fsS --connect-timeout 10 --max-time 30 https://webcodr.io/ >/dev/null
          curl -fsS --connect-timeout 10 --max-time 30 https://webcodr.dev/ >/dev/null

      - name: Roll back to previous release
        if: ${{ failure() && (steps.activate.outcome == 'failure' || steps.smoke.outcome == 'failure') && env.PREVIOUS_RELEASE != '' }}
        env:
          SSH_HOST: ${{ secrets.SSH_HOST }}
          SSH_USERNAME: ${{ secrets.SSH_USERNAME }}
        run: |
          ssh -i ~/.ssh/deploy_key "${SSH_USERNAME}@${SSH_HOST}" "weblog-release rollback $PREVIOUS_RELEASE"
          curl -fsS --connect-timeout 10 --max-time 30 https://webcodr.io/ >/dev/null
          curl -fsS --connect-timeout 10 --max-time 30 https://webcodr.dev/ >/dev/null
```

Rollback also covers a failed `activate` step, because the SSH connection can drop after `current` was switched. If the switch never happened, rolling back to the previous release changes nothing.

Keep `permissions: {}`, pinned actions, `concurrency`, SSH key setup (`umask 077`), `known_hosts`, and key cleanup unchanged.

---

### Task 4: Server provisioning files and merge prep to `main`

**Files:**
- Create: `server/daemon.json`
- Create: `server/bootstrap.sh`

- [ ] **Step 1: Write `server/daemon.json`**

```json
{
  "live-restore": true,
  "no-new-privileges": true,
  "icc": false,
  "log-driver": "json-file",
  "log-opts": { "max-size": "20m", "max-file": "5" }
}
```

- [ ] **Step 2: Write `server/bootstrap.sh`**

```bash
#!/usr/bin/env bash
set -euo pipefail

SCRIPT_DIR=$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)
OPS_KEY_FILE=${1:?usage: bootstrap.sh <ops-public-key-file>}
test -s "$OPS_KEY_FILE"
# shellcheck disable=SC1091
CODENAME=$(. /etc/os-release && echo "$VERSION_CODENAME")

export DEBIAN_FRONTEND=noninteractive
APT_OPTS=(-y -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold)

apt-get update
apt-get "${APT_OPTS[@]}" full-upgrade
# python3 is required by rrsync.
apt-get "${APT_OPTS[@]}" install ca-certificates curl gnupg git rsync python3 unattended-upgrades sudo util-linux

# --- OpenSSH from backports ---
# ssh-mldsa44-ed25519 keys need OpenSSH 10.6; Debian 13 ships 10.0.
# Skip the source if the image already has it: apt rejects conflicting Signed-By values.
if ! apt-cache policy | grep "n=${CODENAME}-backports" >/dev/null; then
  cat > /etc/apt/sources.list.d/weblog-backports.sources <<EOF
Types: deb
URIs: http://deb.debian.org/debian
Suites: ${CODENAME}-backports
Components: main
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
EOF
fi
# Only openssh follows backports; everything else stays on stable.
cat > /etc/apt/preferences.d/openssh-backports <<EOF
Package: src:openssh
Pin: release n=${CODENAME}-backports
Pin-Priority: 990
EOF
apt-get update
apt-get "${APT_OPTS[@]}" install openssh-server openssh-client openssh-sftp-server
# Fails here, before any login change, if this OpenSSH cannot read the ops key.
ssh-keygen -l -f "$OPS_KEY_FILE"
OPS_KEY=$(cat "$OPS_KEY_FILE")

# --- Docker CE ---
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian ${CODENAME} stable" > /etc/apt/sources.list.d/docker.list
apt-get update
apt-get "${APT_OPTS[@]}" install docker-ce docker-ce-cli containerd.io docker-compose-plugin
# Hold Docker to the installed major version (e.g. "5:29"). To upgrade a major,
# edit this pin after checking the release notes.
DOCKER_MAJOR=$(dpkg-query -W -f='${Version}' docker-ce)
DOCKER_MAJOR=${DOCKER_MAJOR%%.*}
cat > /etc/apt/preferences.d/docker-major <<EOF
Package: docker-ce docker-ce-cli docker-ce-rootless-extras
Pin: version ${DOCKER_MAJOR}.*
Pin-Priority: 990
EOF
install -D -m 0644 "$SCRIPT_DIR/daemon.json" /etc/docker/daemon.json
dockerd --validate --config-file=/etc/docker/daemon.json
systemctl enable docker
systemctl restart docker

# --- users and directories ---
id ops >/dev/null 2>&1 || adduser --disabled-password --comment "" ops
usermod -aG sudo,docker ops
printf 'ops ALL=(ALL:ALL) NOPASSWD: ALL\n' > /etc/sudoers.d/90-weblog-ops
chmod 440 /etc/sudoers.d/90-weblog-ops
visudo -cf /etc/sudoers
install -d -m 700 -o ops -g ops /home/ops/.ssh
printf '%s\n' "$OPS_KEY" > /home/ops/.ssh/authorized_keys
chown ops:ops /home/ops/.ssh/authorized_keys
chmod 600 /home/ops/.ssh/authorized_keys

id deploy >/dev/null 2>&1 || adduser --disabled-password --comment "" --shell /bin/dash deploy
usermod --shell /bin/dash deploy
install -d -m 755 -o deploy -g deploy /srv/weblog /srv/weblog/site /srv/weblog/site/releases
install -d -m 700 -o deploy -g deploy /home/deploy/.ssh

# Dedicated UID/GID 10001:10001 for the Caddy container.
install -d -m 755 /var/lib/weblog /var/lib/weblog/caddy
install -d -m 700 -o 10001 -g 10001 /var/lib/weblog/caddy/data /var/lib/weblog/caddy/config

# --- release tooling ---
install -m 0755 "$SCRIPT_DIR/weblog-release" /usr/local/bin/weblog-release
install -m 0755 "$SCRIPT_DIR/weblog-deploy-shell" /usr/local/bin/weblog-deploy-shell

# --- sshd ---
# OpenSSH 10 prefers hybrid post-quantum KEX by default.
# Debian's own ECDSA host key is P-256, so create separate P-384 and ML-DSA keys.
HOST_KEY_EC=/etc/ssh/ssh_host_ecdsa384_key
HOST_KEY_PQ=/etc/ssh/ssh_host_mldsa44_ed25519_key
[ -f "$HOST_KEY_EC" ] || ssh-keygen -q -t ecdsa -b 384 -N "" -f "$HOST_KEY_EC"
[ -f "$HOST_KEY_PQ" ] || ssh-keygen -q -t mldsa44-ed25519 -N "" -f "$HOST_KEY_PQ"
# HostKey lines replace the defaults. Ed25519 stays because the first root login
# already recorded it; without it, that login's known_hosts entry would not match.
cat > /etc/ssh/sshd_config.d/10-hardening.conf <<'EOF'
HostKey /etc/ssh/ssh_host_mldsa44_ed25519_key
HostKey /etc/ssh/ssh_host_ecdsa384_key
HostKey /etc/ssh/ssh_host_ed25519_key
PermitRootLogin prohibit-password
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AllowUsers root ops deploy
X11Forwarding no
AllowAgentForwarding no
PermitTunnel no
MaxAuthTries 3
LoginGraceTime 20
ClientAliveInterval 300
ClientAliveCountMax 2
EOF
cat > /etc/ssh/sshd_config.d/20-deploy.conf <<'EOF'
Match User deploy
    ForceCommand /usr/local/bin/weblog-deploy-shell
    AllowTcpForwarding no
    AllowAgentForwarding no
    X11Forwarding no
    PermitTunnel no
    PermitTTY no
EOF
sshd -t
systemctl reload ssh

# --- automatic security updates ---
# Keep the package's 50unattended-upgrades unmodified; append Docker and backports here
# (the pin above limits backports to openssh).
cat > /etc/apt/apt.conf.d/52weblog-unattended-upgrades <<'EOF'
Unattended-Upgrade::Origins-Pattern {
    "origin=Docker,codename=${distro_codename}";
    "origin=Debian Backports,codename=${distro_codename}-backports";
};
Unattended-Upgrade::Remove-Unused-Kernel-Packages "true";
Unattended-Upgrade::Remove-Unused-Dependencies "true";
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "04:30";
EOF
cat > /etc/apt/apt.conf.d/20auto-upgrades <<'EOF'
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
APT::Periodic::AutocleanInterval "7";
EOF
systemctl enable --now unattended-upgrades

# --- kernel hardening & QUIC buffers ---
cat > /etc/sysctl.d/90-hardening.conf <<'EOF'
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv6.conf.all.accept_redirects = 0
net.ipv6.conf.default.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0
net.ipv6.conf.all.accept_source_route = 0
net.ipv6.conf.default.accept_source_route = 0
net.ipv4.tcp_syncookies = 1
kernel.kptr_restrict = 2
kernel.dmesg_restrict = 1
kernel.unprivileged_bpf_disabled = 1
EOF
# UDP buffers for HTTP/3 (quic-go warns below ~7.5 MB).
cat > /etc/sysctl.d/91-quic.conf <<'EOF'
net.core.rmem_max = 7500000
net.core.wmem_max = 7500000
EOF
sysctl --system

echo "bootstrap complete"
```

- [ ] **Step 3: Rehearse in a local Debian 13 VM**

Bootstrap, the forced command and the non-root container must run together once before the outage. Use a throwaway Debian 13 VM with systemd (not a container) and root SSH access by a classical key (Ed25519, ECDSA or RSA; the VM starts with OpenSSH 10.0). Replace `VM` with its address. Never copy the production certificates to it.

Bootstrap, then install the stack and a throwaway deploy key:

```fish
ssh root@VM 'mkdir -p /root/weblog-bootstrap/server'
scp -r server/. root@VM:/root/weblog-bootstrap/server/
scp ~/.ssh/id_mldsa44_ed25519.pub root@VM:/tmp/weblog-ops.pub
ssh root@VM 'bash /root/weblog-bootstrap/server/bootstrap.sh /tmp/weblog-ops.pub' # expect: "bootstrap complete"
ssh -o BatchMode=yes -o IdentitiesOnly=yes -i ~/.ssh/id_mldsa44_ed25519 ops@VM 'sudo -n true' # must work with the ML-DSA key alone
ssh ops@VM 'dpkg-query -W openssh-server; sudo -n unattended-upgrade --dry-run --debug 2>&1 | grep -i backports' # expect: 10.6 or newer; only openssh taken from backports

ssh ops@VM 'sudo -n install -d -o ops -g ops /opt/weblog'
scp docker-compose.yml .env.example ops@VM:/opt/weblog/
# local_certs: use Caddy's internal CA, so the VM never requests production certificates.
begin; printf '{\n\tlocal_certs\n}\n\n'; cat Caddyfile; end | ssh ops@VM 'cat > /opt/weblog/Caddyfile'
ssh ops@VM 'cp /opt/weblog/.env.example /opt/weblog/.env'

mkdir -p -m 700 ~/weblog-rehearsal
ssh-keygen -t ecdsa -b 384 -f ~/weblog-rehearsal/key -C "weblog rehearsal" -N ""
printf 'restrict,command="/usr/local/bin/weblog-deploy-shell" %s\n' (cat ~/weblog-rehearsal/key.pub) | ssh ops@VM 'sudo -n install -m 600 -o deploy -g deploy /dev/stdin /home/deploy/.ssh/authorized_keys'
```

Deploy through the restricted key with the same commands as CI:

```fish
hugo
set -g deploy_ssh ssh -o BatchMode=yes -o IdentitiesOnly=yes -i ~/weblog-rehearsal/key
set -g rel (date -u +%Y%m%d%H%M%S)-(git rev-parse HEAD)
$deploy_ssh deploy@VM id                     # expect: "command not permitted", exit 126
$deploy_ssh deploy@VM weblog-release current # expect: empty output, exit 0
$deploy_ssh deploy@VM "weblog-release prepare .$rel.1.tmp"
rsync -az --delete -e "$deploy_ssh" public/ "deploy@VM:.$rel.1.tmp/"
$deploy_ssh deploy@VM "weblog-release activate .$rel.1.tmp $rel" # expect: "activated ..."
```

Check the key and host key with the OpenSSH 9.6 client that the `ubuntu-24.04` runner uses:

```fish
docker run --rm --network host -v ~/weblog-rehearsal/key:/key:ro ubuntu:24.04 sh -c 'apt-get update -qq && apt-get install -qq -y openssh-client >/dev/null 2>&1 && ssh -v -o BatchMode=yes -o StrictHostKeyChecking=accept-new -o HostKeyAlgorithms=ecdsa-sha2-nistp384 -i /key deploy@VM weblog-release current 2>&1' | string match -r 'kex: algorithm:.*|kex: host key algorithm:.*|^releases/.*'
# expect: an sntrup761x25519 key exchange, ecdsa-sha2-nistp384, and the active release
```

Start Caddy, check it, reboot, and check again without starting anything by hand:

```fish
ssh ops@VM 'cd /opt/weblog && docker compose up -d --wait --wait-timeout 120 && docker compose logs --tail 100 caddy' # expect: healthy, no permission errors
ssh ops@VM 'cd /opt/weblog && docker compose exec -T caddy id' # expect: uid=10001 gid=10001
curl -kfsS --resolve webcodr.io:443:VM https://webcodr.io/ -o /dev/null -w '%{http_code}\n' # expect: 200; VM must be an IP address here
ssh ops@VM 'sudo -n systemctl reboot'
# Once back, repeat the curl and check that Caddy is healthy:
ssh ops@VM 'cd /opt/weblog && docker compose ps'
```

Fix any failure and repeat on a fresh VM. Then delete the VM and `~/weblog-rehearsal`. Do not start Task 5 until this passes.

- [ ] **Step 4: Lint, commit, and merge to `main`**

Confirm `deploy_production.yml` is still disabled before pushing/merging:

```fish
mise x shellcheck@0.12.0 -- shellcheck server/bootstrap.sh server/weblog-release server/weblog-deploy-shell
gh workflow view deploy_production.yml # expect: State: disabled_manually
git add docker-compose.yml Caddyfile .env.example .gitignore server/ .github/workflows/deploy_production.yml
git commit -m "ops: harden caddy container, add debian 13 bootstrap and restricted deploy"
git push
```

---

### Task 5: Snapshot, rebuild, and bootstrap (start of outage)

- [ ] **Step 1: Verify Cloud Firewall, provisioning key, refresh backups, snapshot, and rebuild**

In the Hetzner console:
1. Ensure the Cloud Firewall allows inbound TCP 22, TCP 80, TCP 443, UDP 443, and ICMP (IPv4 + IPv6); outbound unrestricted. Do not restrict TCP 22 to your workstation IP alone or GitHub-hosted runners will be blocked.
2. Confirm you still have the private half of the SSH key originally attached when this server was created (Hetzner rebuilds reinject that key). It must be a classical key; `id_mldsa44_ed25519` does not work until `bootstrap.sh` has installed OpenSSH 10.6.
3. Rerun Task 0 Step 2 so backups match what is currently served.
4. Take a **Snapshot** of the server (your ~2-minute rollback path).
5. **Server → Rebuild → Debian 13**. Wait ~2 minutes for it to come up.
6. Remove the stale host key (`ssh-keygen -R HOST`), then `ssh root@HOST` and confirm the new fingerprint against the Hetzner console.

- [ ] **Step 2: Run `bootstrap.sh` and lock down root SSH**

From your workstation in fish:

```fish
ssh root@HOST 'mkdir -p /root/weblog-bootstrap/server'
scp -r server/. root@HOST:/root/weblog-bootstrap/server/
scp ~/.ssh/id_mldsa44_ed25519.pub root@HOST:/tmp/weblog-ops.pub
ssh root@HOST 'bash /root/weblog-bootstrap/server/bootstrap.sh /tmp/weblog-ops.pub'
```

Keep an interactive `root` session open until `ops` passes:

```fish
ssh -o BatchMode=yes -o IdentitiesOnly=yes -i ~/.ssh/id_mldsa44_ed25519 ops@HOST 'sudo -n true'
# Stop here if this fails. Do not disable root login.

printf 'PermitRootLogin no\n' | ssh ops@HOST 'sudo -n tee /etc/ssh/sshd_config.d/00-disable-root-login.conf >/dev/null'
ssh ops@HOST 'sudo -n sshd -t && sudo -n systemctl reload ssh'
ssh -o BatchMode=yes -o ControlMaster=no -o ControlPath=none root@HOST true # expect failure
ssh -o BatchMode=yes ops@HOST 'sudo -n true'
```

---

### Task 6: Install stack, restore state, start Caddy, and verify

- [ ] **Step 1: Clone `/opt/weblog` and configure `.env`**

On the server in Bash as `ops`:

```bash
sudo install -d -o ops -g ops /opt/weblog
git clone https://github.com/webcodr/weblog.git /opt/weblog
cd /opt/weblog
cp .env.example .env
```

Keep default permissions on `/opt/weblog` (`755`/`644`) so Caddy (`10001:10001`) can read `Caddyfile`.

- [ ] **Step 2: Generate and install the dedicated CI deploy key**

From your workstation in fish:

```fish
ssh-keygen -t ecdsa -b 384 -f ~/.ssh/weblog_deploy -C "github-actions weblog deploy" -N ""
set -l deploy_public_key (string collect < ~/.ssh/weblog_deploy.pub)
printf 'restrict,command="/usr/local/bin/weblog-deploy-shell" %s\n' "$deploy_public_key" | ssh ops@HOST 'sudo -n install -m 600 -o deploy -g deploy /dev/stdin /home/deploy/.ssh/authorized_keys'

# Verify confinement (both checks required):
ssh -o BatchMode=yes -o IdentitiesOnly=yes -i ~/.ssh/weblog_deploy deploy@HOST id                     # expect: "command not permitted", exit 126
ssh -o BatchMode=yes -o IdentitiesOnly=yes -i ~/.ssh/weblog_deploy deploy@HOST weblog-release current # expect: empty output, exit 0
```

- [ ] **Step 3: Restore certificates and the last release**

Upload from workstation in fish:

```fish
ssh ops@HOST 'mkdir -p -m 700 /home/ops/weblog-restore && chmod 700 /home/ops/weblog-restore'
rsync -az ~/weblog-migration/caddy_data/ ops@HOST:/home/ops/weblog-restore/caddy_data/
rsync -az ~/weblog-migration/release/ ops@HOST:/home/ops/weblog-restore/release/
scp ~/weblog-migration/release-name ops@HOST:/home/ops/weblog-restore/release-name
```

Restore on the server in Bash as `ops` (check for `restore complete` at the end):

```bash
bash <<'RESTORE'
set -euo pipefail
sudo rsync -a --chown=10001:10001 /home/ops/weblog-restore/caddy_data/ /var/lib/weblog/caddy/data/

REL=$(cat /home/ops/weblog-restore/release-name)
[[ "$REL" =~ ^[0-9]{14}-[0-9a-f]{40}$ ]]
test -z "$(find /home/ops/weblog-restore/release -type l -print -quit)"
sudo install -d -o deploy -g deploy "/srv/weblog/site/releases/$REL"
sudo rsync -a --chown=deploy:deploy --chmod=Du=rwx,Dg=rx,Do=rx,Fu=rw,Fg=r,Fo=r /home/ops/weblog-restore/release/ "/srv/weblog/site/releases/$REL/"
sudo -u deploy weblog-release rollback "$REL"
sudo rm -rf /home/ops/weblog-restore
echo "restore complete"
RESTORE
```

- [ ] **Step 4: Start Caddy and verify locally**

On the server in Bash as `ops`:

```bash
cd /opt/weblog
docker compose up -d --wait --wait-timeout 120
docker compose logs --tail 100 caddy # expect: no permission/autosave/UDP buffer warnings; certs loaded from storage
docker compose exec caddy id         # expect: uid=10001 gid=10001
docker compose exec caddy test ! -e /rsyncd-munged
curl -fsS --connect-timeout 10 --max-time 30 --resolve webcodr.io:443:127.0.0.1 https://webcodr.io/ -o /dev/null -w '%{http_code}\n'
```

- [ ] **Step 5: Verify public TLS (IPv4, IPv6, HTTP/3, post-quantum)**

From your workstation in fish (confirm `curl --version` lists `HTTP3`):

```fish
for family in -4 -6
    for domain in webcodr.io webcodr.dev
        curl $family -fsS --connect-timeout 10 --max-time 30 "https://$domain/" -o /dev/null -w '%{http_code}\n'
        curl $family --http3-only -fsS --connect-timeout 10 --max-time 30 "https://$domain/" -o /dev/null -w '%{http_version} %{http_code}\n'
    end
    for domain in www.webcodr.io www.webcodr.dev
        curl $family -fsSIL --connect-timeout 10 --max-time 30 "https://$domain/"
    end
end

for domain in webcodr.io webcodr.dev
    openssl s_client -connect $domain:443 -servername $domain -groups X25519MLKEM768 </dev/null 2>&1 | string match -r 'Negotiated TLS1.3 group: X25519MLKEM768'
    openssl s_client -connect $domain:443 -servername $domain -groups secp384r1 </dev/null 2>&1 | string match -r 'Server public key is .*' # any match means the P-384 fallback works
end
```

The restored certificates may still show a 256-bit key. `key_type p384` applies to newly issued certificates, so expect 384 bit after the next renewal.

- [ ] **Step 6: Reboot and re-verify (end of outage)**

```fish
ssh ops@HOST 'sudo -n systemctl reboot'
# Once back:
ssh -o ConnectTimeout=10 ops@HOST 'sudo -n true && systemctl is-active docker'
ssh ops@HOST 'cd /opt/weblog && docker compose ps'
ssh ops@HOST 'ip -6 route show default' # expect: via fe80::1, not "proto ra"
```

Wait for Caddy to report healthy, then rerun Step 5. Verify `root` SSH is still refused. If anything fails and cannot be fixed quickly, rebuild from the Hetzner snapshot.

**If you roll back to the snapshot:** `main` already contains the new workflow and compose file, which do not work with the old host. Keep `deploy_production.yml` disabled and do not `git pull` on the old host. Revert the prep commit from Task 4 Step 4 on `main` before re-enabling deploys. If Task 7 Step 1 is already done, also restore the old `production` secrets.

---

### Task 7: Rotate GitHub secrets and run first deploy

- [ ] **Step 1: Update the `production` environment secrets**

- `SSH_USERNAME`: `deploy`
- `SSH_KEY`: private key `~/.ssh/weblog_deploy` from Task 6 Step 2
- `SSH_KNOWN_HOSTS`: output of `ssh-keyscan -t ecdsa HOST` using the exact literal `HOST` value stored in `SSH_HOST`. It must be one `ecdsa-sha2-nistp384` line whose fingerprint (`ssh-keyscan -t ecdsa HOST | ssh-keygen -lf -`) matches `ssh ops@HOST 'ssh-keygen -lf /etc/ssh/ssh_host_ecdsa384_key.pub'`
- `SSH_HOST`: unchanged

Delete `~/weblog-migration/caddy_data` now.

- [ ] **Step 2: Re-enable and run the deploy workflow**

```fish
gh workflow enable deploy_production.yml
gh workflow run deploy_production.yml --ref main
```

Watch the run complete, then verify:

```fish
ssh ops@HOST 'ls -la /srv/weblog/site/releases; readlink /srv/weblog/site/current'
curl -fsSI --connect-timeout 10 --max-time 30 https://webcodr.io/ | string match -ri '^(strict-transport-security|content-security-policy|alt-svc|server):.*'
```

- [ ] **Step 3: Smoke-test manual rollback with the deploy key**

Replace `PREV` and `NEWEST` with two actual retained release names from Step 2:

```fish
ssh -o IdentitiesOnly=yes -i ~/.ssh/weblog_deploy deploy@HOST "weblog-release rollback PREV"
curl -fsS --connect-timeout 10 --max-time 30 https://webcodr.io/ -o /dev/null -w '%{http_code}\n'
ssh -o IdentitiesOnly=yes -i ~/.ssh/weblog_deploy deploy@HOST "weblog-release rollback NEWEST"
curl -fsS --connect-timeout 10 --max-time 30 https://webcodr.io/ -o /dev/null -w '%{http_code}\n'
```

- [ ] **Step 4: Cleanup**

Remove `~/weblog-migration` from your workstation now, and delete the Hetzner snapshot after a few days of normal operation.

---

### Task 8: Update `AGENTS.md`

**Files:**
- Modify: `AGENTS.md`

- [ ] **Step 1: Update the Deployment section**

Document `/opt/weblog` (with `.env` pointing to `/srv/weblog/site` and `/var/lib/weblog/caddy/{data,config}`), key-only `ops` with `NOPASSWD` sudo, `deploy` with `/bin/dash` + `weblog-deploy-shell` (`rrsync -wo -munge` + `weblog-release`), Caddy running as `10001:10001` read-only, and applying infra changes via `git pull --ff-only && docker compose up -d --wait --force-recreate` as `ops` (`--force-recreate` is required: `git pull` replaces `Caddyfile`, and without it the running container keeps the old file). Note that OpenSSH comes from `trixie-backports` (pinned in `/etc/apt/preferences.d/openssh-backports`) because the `ops` key is `ssh-mldsa44-ed25519`, and that Docker major upgrades require editing `/etc/apt/preferences.d/docker-major`. Remove the old `~/projects/weblog/site`, fish remote shell, and path-migration notes.

- [ ] **Step 2: Commit**

```fish
git add AGENTS.md
git commit -m "docs: describe rebuilt production host and restricted deploy path"
```

---

## Post-Rebuild Checklist

- `docker compose exec caddy id` shows `uid=10001 gid=10001` and `docker compose exec caddy touch /x` fails with read-only filesystem.
- `ssh deploy@HOST id` is refused; `ssh deploy@HOST weblog-release current` succeeds.
- `ssh root@HOST` is refused; `ssh ops@HOST 'sudo -n true'` succeeds before and after reboot.
- `ssh -v ops@HOST true 2>&1 | string match '*kex: algorithm:*'` negotiates `mlkem768x25519-sha256` by default.
- `ssh ops@HOST 'dpkg-query -W openssh-server'` shows 10.6 or newer, and `ops` logs in with the ML-DSA key.
- After the first certificate renewal, both domains serve a 384-bit key.
- Container healthcheck is healthy on loopback `:8080` (not published).
- Public HTTPS works over IPv4, IPv6, and `--http3-only` (and negotiates `X25519MLKEM768`) before and after reboot.
- `ip -6 route show default` is static (`via fe80::1`), not `proto ra`, and Caddy logs show no UDP buffer warnings.
- `apt-cache policy docker-ce` shows the major-version pin at priority 990.
- `systemctl status unattended-upgrades` is active and `/var/log/unattended-upgrades/` logs updates over the following week.
- Recommended: external uptime monitor on both apex domains so a failed 04:30 automatic reboot is noticed.

## Deliberately Not Done

- **Docker `userns-remap` / Rootless Docker.** Dedicated non-root UID `10001:10001` + read-only rootfs + `cap_drop: ALL` covers the practical risk without disabling Docker 29's containerd image store or `subuid` volume management.
- **Host `nftables`.** Hetzner Cloud Firewall filters inbound traffic before the VM and avoids Docker `iptables-nft` conflicts.
- **Custom SSH `KexAlgorithms`.** OpenSSH 10 already prefers hybrid post-quantum KEX (`mlkem768x25519-sha256`, `sntrup761x25519-sha512`) by default without risking lockout or runner breakage.
- **ML-DSA for CI and TLS certificates.** The `ubuntu-24.04` runner's OpenSSH 9.6 cannot use ML-DSA keys. Let's Encrypt aims to offer post-quantum Merkle Tree Certificates [from early February 2027](https://letsencrypt.org/2026/12/03/crypto-algorithms), without a firm date. Revisit both once the runner image and Caddy support them.
- **fail2ban / Caddy access logs / custom AppArmor profile.** SSH is key-only with `MaxAuthTries 3`, access logs aren't needed, and Docker's default AppArmor profile is active.
