# Remote Antigravity CLI Architecture Guide

> Running Antigravity CLI on a powerful remote VM while keeping all code on your local Kali Linux machine.

---

## 1. Architecture Overview

**The Problem:** Your Kali laptop lacks resources for Antigravity CLI, but your code must stay local.

**The Core Tension:** Antigravity CLI performs thousands of filesystem operations per session (reads, writes, greps, directory walks). Any solution that routes every `stat()` and `read()` call over the network will be painfully slow. This fundamentally shapes the architecture.

> [!IMPORTANT]
> **I'm challenging your assumption.** You asked to "expose your local filesystem to the VM." That's the wrong direction. The correct architecture is: **sync files TO the VM, let Antigravity CLI work at local disk speed, and sync changes BACK.** Your local machine stays the source of truth via conflict resolution policy, not filesystem mounting.

### The Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        TAILSCALE TAILNET                            │
│                   (WireGuard encrypted mesh VPN)                    │
│                                                                     │
│  ┌───────────────────────┐          ┌────────────────────────────┐  │
│  │   KALI LINUX (Local)  │          │      REMOTE VM (Cloud)     │  │
│  │                       │          │                            │  │
│  │  ┌─────────────────┐  │  Mutagen │  ┌──────────────────────┐  │  │
│  │  │ ~/projects/     │  │◄────────►│  │ ~/projects/          │  │  │
│  │  │  ├── repo-a/    │  │  sync    │  │  ├── repo-a/         │  │  │
│  │  │  ├── repo-b/    │  │ (bidirec │  │  ├── repo-b/         │  │  │
│  │  │  └── repo-c/    │  │  tional) │  │  └── repo-c/         │  │  │
│  │  └─────────────────┘  │          │  └──────────────────────┘  │  │
│  │                       │          │            │                │  │
│  │  Source of Truth ✓    │          │            ▼                │  │
│  │  Git repos live here  │          │  ┌──────────────────────┐  │  │
│  │  Local testing here   │          │  │  Antigravity CLI     │  │  │
│  │                       │          │  │  (full CPU/RAM)      │  │  │
│  │  Mutagen Agent ───────┼──────────┼──│  Mutagen Agent       │  │  │
│  │  Tailscale ───────────┼──────────┼──│  Tailscale           │  │  │
│  │  SSH Server ──────────┼──────────┼──│  SSH Client          │  │  │
│  └───────────────────────┘          │  └──────────────────────┘  │  │
│                                     └────────────────────────────┘  │
│                                                                     │
│  100.x.y.z (Kali)              100.a.b.c (VM)                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Data Flow

```mermaid
sequenceDiagram
    participant K as Kali (Local)
    participant T as Tailscale VPN
    participant V as VM (Remote)
    participant A as Antigravity CLI

    Note over K,V: Initial Setup
    K->>T: Join tailnet (100.x.y.z)
    V->>T: Join tailnet (100.a.b.c)

    Note over K,V: Mutagen Sync Session
    K->>V: mutagen sync create (Alpha=Kali, Beta=VM)
    K-->>V: Initial file sync (one-time)

    Note over K,V: Daily Workflow
    A->>V: Read/write files at local disk speed
    V-->>K: Mutagen auto-syncs changes back (~100ms)
    K->>K: Test/debug locally with synced changes

    Note over K,V: Conflict Resolution
    K->>V: Both sides modify same file?
    V->>K: Alpha (Kali) wins automatically
```

---

## 2. Solution Comparison

### Top 3 Practical Solutions

| Criteria | 🥇 Tailscale + Mutagen | 🥈 Tailscale + SSHFS | 🥉 Reverse SSH + SSHFS |
|:---|:---|:---|:---|
| **Setup Complexity** | Medium (2 tools) | Low (1 tool + FUSE) | High (tunnels + FUSE) |
| **File I/O Speed** | ⚡ **Local disk speed** | 🐌 Network-bound | 🐌 Network-bound |
| **Antigravity CLI perf** | ⚡ **Excellent** | ❌ Very poor | ❌ Very poor |
| **grep/search speed** | ⚡ **Instant** | ❌ 10-100× slower | ❌ 10-100× slower |
| **Connection resilience** | ✅ Queues changes offline | ❌ Mount goes stale | ❌ Tunnel dies, mount breaks |
| **Multi-repo support** | ✅ One session per repo or wildcard | ✅ Single mount point | ✅ Single mount point |
| **Security** | ✅ WireGuard + SSH keys | ✅ WireGuard + FUSE | ⚠️ Exposed SSH port |
| **NAT traversal** | ✅ Automatic | ✅ Automatic | ⚠️ Manual port forwarding |
| **Source of truth** | ✅ Alpha-wins policy | ✅ Files only on local | ✅ Files only on local |
| **Reboot persistence** | ✅ systemd service | ⚠️ Needs fstab/autofs | ⚠️ Needs autossh + fstab |
| **Bandwidth usage** | ✅ Delta sync only | ❌ Full reads every time | ❌ Full reads every time |
| **Offline work** | ✅ Both sides work independently | ❌ No access if disconnected | ❌ No access if disconnected |

### Why SSHFS Fails for Antigravity CLI

> [!CAUTION]
> **Do NOT use SSHFS for Antigravity CLI.** Here's why:
>
> Antigravity CLI performs operations like `grep -r`, `find`, `cat`, directory traversals, and rapid file writes. Each operation generates dozens to hundreds of SFTP round-trips. With even 20ms latency (excellent for internet), a recursive grep over 1,000 files takes:
>
> - **Local disk:** ~50ms
> - **SSHFS:** ~20,000ms (20 seconds)
> - **Mutagen (synced):** ~50ms (local disk speed)
>
> This makes SSHFS unusable for any tool that does heavy filesystem work.

### Detailed Breakdown

#### 🥇 Tailscale + Mutagen (Recommended)

**How it works:**
1. Tailscale creates a WireGuard-encrypted mesh VPN between your machines
2. Mutagen runs agents on both machines that watch for file changes
3. Changes are synced bidirectionally with delta compression
4. Antigravity CLI on the VM reads/writes files at local disk speed
5. Your local Kali machine receives changes within ~100-500ms

**Pros:**
- Antigravity CLI operates at full native performance
- Survives network interruptions (queues changes)
- Delta sync = minimal bandwidth
- `two-way-resolved` mode = Kali always wins conflicts
- Works through any NAT/firewall without port forwarding
- Both machines can work independently during brief disconnections

**Cons:**
- Files exist in two places (but Kali is authoritative)
- Initial sync of large repos takes time (one-time cost)
- Need to configure ignore patterns for `node_modules`, build artifacts, etc.
- Small delay (~100-500ms) before file changes appear on the other side

#### 🥈 Tailscale + SSHFS

**How it works:**
1. Tailscale provides the VPN
2. SSHFS mounts the Kali filesystem as a FUSE mount on the VM
3. Every file operation on the VM is transparently forwarded to Kali

**Pros:**
- Simpler conceptual model (one copy of files)
- True source-of-truth (files never leave Kali)
- No sync configuration needed

**Cons:**
- **Devastating performance for Antigravity CLI**
- Every `ls`, `grep`, `cat` is a network round-trip
- Mount goes stale if connection drops (requires remounting)
- No offline capability
- FUSE overhead adds CPU cost on top of latency

#### 🥉 Reverse SSH Tunnel + SSHFS

**How it works:**
1. Kali opens a reverse SSH tunnel to the VM (surviving NAT)
2. VM mounts Kali's filesystem over this tunnel via SSHFS
3. Same FUSE-based remote filesystem as option 2

**Pros:**
- No third-party VPN service needed
- Works without Tailscale

**Cons:**
- All the SSHFS performance problems from option 2
- Tunnel management is fragile (needs autossh)
- Requires a public IP or port forwarding on the VM
- More complex to secure and maintain
- Must manage SSH keys manually

---

## 3. Recommendation

> [!TIP]
> **Use Tailscale + Mutagen.** This is what I would deploy in production.

### Why This Wins

1. **Performance:** Antigravity CLI works at local disk speed. No network round-trips per file operation.
2. **Reliability:** Mutagen queues changes during network interruptions and reconciles when reconnected. No stale mounts.
3. **Security:** Tailscale's WireGuard encryption + Mutagen's SSH transport = zero exposed ports, zero plaintext traffic.
4. **Source of Truth:** `two-way-resolved` mode ensures Kali always wins conflicts. You can also use `one-way-safe` if you want even stronger guarantees.
5. **Multi-repo:** One Mutagen session per repo, or one session for the entire projects directory.
6. **Simplicity:** Two tools, each doing one thing well. Both have excellent systemd integration.

---

## 4. Architecture Diagram

```mermaid
graph TB
    subgraph KALI["🐉 KALI LINUX (Your Laptop)"]
        direction TB
        K_FILES["📁 ~/projects/<br/>├── repo-a/<br/>├── repo-b/<br/>└── repo-c/"]
        K_GIT["🔀 Git Repos"]
        K_TEST["🧪 Local Testing<br/>& Debugging"]
        K_MUTAGEN["🔄 Mutagen Agent"]
        K_TAILSCALE["🔒 Tailscale<br/>100.x.y.z"]
        K_SSHD["🔑 SSH Server"]

        K_FILES --- K_GIT
        K_FILES --- K_TEST
        K_FILES --- K_MUTAGEN
        K_MUTAGEN --- K_TAILSCALE
        K_SSHD --- K_TAILSCALE
    end

    subgraph VPN["🌐 TAILSCALE MESH VPN"]
        direction LR
        WG["WireGuard Tunnel<br/>Encrypted • NAT Traversal<br/>No Open Ports"]
    end

    subgraph VM["☁️ REMOTE VM (Cloud)"]
        direction TB
        V_TAILSCALE["🔒 Tailscale<br/>100.a.b.c"]
        V_MUTAGEN["🔄 Mutagen Agent"]
        V_FILES["📁 ~/projects/<br/>(synced copy)"]
        V_ANTI["🤖 Antigravity CLI<br/>Full CPU + RAM"]
        V_SSH["🔑 SSH Client"]

        V_TAILSCALE --- V_MUTAGEN
        V_TAILSCALE --- V_SSH
        V_MUTAGEN --- V_FILES
        V_FILES --- V_ANTI
    end

    K_TAILSCALE <-->|"Mutagen Sync<br/>Delta-compressed<br/>~100ms propagation"| WG
    WG <--> V_TAILSCALE

    style KALI fill:#1a1a2e,stroke:#e94560,stroke-width:2px,color:#fff
    style VM fill:#1a1a2e,stroke:#0f3460,stroke-width:2px,color:#fff
    style VPN fill:#16213e,stroke:#533483,stroke-width:2px,color:#fff
```

### Sync Flow Detail

```mermaid
flowchart LR
    subgraph Alpha["Alpha (Kali - Source of Truth)"]
        A1["File changed"] --> A2["Mutagen detects via fswatch"]
        A2 --> A3["Compute delta"]
    end

    A3 -->|"SSH over Tailscale"| B1

    subgraph Beta["Beta (VM - Working Copy)"]
        B1["Receive delta"] --> B2["Apply to local copy"]
        B2 --> B3["Antigravity CLI sees change"]
    end

    subgraph Reverse["Reverse: VM → Kali"]
        C1["Antigravity CLI writes file"] --> C2["Mutagen detects"]
        C2 --> C3["Sync back to Kali"]
        C3 --> C4["Kali receives change"]
    end

    subgraph Conflict["Conflict Resolution"]
        D1["Both sides change same file"] --> D2["two-way-resolved mode"]
        D2 --> D3["Alpha (Kali) wins ✅"]
    end
```

---

## 5. Setup Steps

### Prerequisites

| Component | Kali Linux (Local) | Remote VM (Cloud) |
|:---|:---|:---|
| OS | Kali Linux (Debian-based) | Ubuntu 22.04+ / Debian 12+ |
| RAM | Whatever you have | 8GB+ recommended |
| Disk | Your projects | 50GB+ SSD |
| Network | Any internet connection | Any internet connection |

---

### Phase 1: Install Tailscale (Both Machines)

#### On Kali Linux (Local)

```bash
# 1. Install Tailscale
curl -fsSL https://tailscale.com/install.sh | sh

# 2. Start and authenticate
sudo tailscale up

# 3. Follow the URL printed in terminal to authenticate via browser

# 4. Verify connection
tailscale status
tailscale ip -4  # Note your Tailscale IP (e.g., 100.64.0.1)
```

#### On Remote VM

```bash
# 1. Install Tailscale
curl -fsSL https://tailscale.com/install.sh | sh

# 2. Start with SSH enabled
sudo tailscale up --ssh

# 3. Authenticate via browser link

# 4. Verify
tailscale status
tailscale ip -4  # Note VM's Tailscale IP (e.g., 100.64.0.2)

# 5. Test connectivity from VM to Kali
ping $(tailscale status | grep kali | awk '{print $1}')
```

#### Configure Tailscale ACLs

In the [Tailscale Admin Console](https://login.tailscale.com/admin/acls), add SSH policies:

```json
{
  "ssh": [
    {
      "action": "accept",
      "src": ["autogroup:member"],
      "dst": ["autogroup:self"],
      "users": ["autogroup:nonroot", "root"]
    }
  ],
  "acls": [
    {
      "action": "accept",
      "src": ["autogroup:member"],
      "dst": ["autogroup:member:*"]
    }
  ]
}
```

---

### Phase 2: Configure SSH on Kali (Local)

Mutagen uses SSH to sync files. Your Kali machine needs an SSH server:

```bash
# 1. Install and enable SSH server
sudo apt update && sudo apt install -y openssh-server

# 2. Harden SSH - only allow Tailscale connections
sudo tee /etc/ssh/sshd_config.d/tailscale-only.conf << 'EOF'
# Only listen on Tailscale interface
ListenAddress 100.64.0.1   # ← Replace with YOUR Kali Tailscale IP

# Security hardening
PasswordAuthentication no
PermitRootLogin no
PubkeyAuthentication yes
MaxAuthTries 3
X11Forwarding no
AllowTcpForwarding no
EOF

# 3. Restart SSH
sudo systemctl restart sshd
sudo systemctl enable sshd

# 4. Verify SSH only listens on Tailscale
ss -tlnp | grep 22
# Should show 100.64.0.1:22 only, NOT 0.0.0.0:22
```

---

### Phase 3: Set Up SSH Keys (From VM to Kali)

```bash
# On the Remote VM:

# 1. Generate a dedicated key pair
ssh-keygen -t ed25519 -C "antigravity-vm-to-kali" -f ~/.ssh/kali_antigravity

# 2. Copy public key to Kali (use Tailscale hostname)
ssh-copy-id -i ~/.ssh/kali_antigravity.pub your-user@kali-hostname

# 3. Configure SSH client
cat >> ~/.ssh/config << 'EOF'
Host kali
    HostName kali-hostname    # ← Your Kali Tailscale hostname (from `tailscale status`)
    User your-user            # ← Your Kali username
    IdentityFile ~/.ssh/kali_antigravity
    StrictHostKeyChecking accept-new
    ServerAliveInterval 30
    ServerAliveCountMax 3
    Compression yes
EOF

# 4. Test connection
ssh kali "echo 'Connection successful! $(hostname)'"
```

---

### Phase 4: Install Mutagen (Both Machines)

#### On Kali Linux (Local)

```bash
# 1. Download latest Mutagen release
MUTAGEN_VERSION="0.18.1"  # Check https://github.com/mutagen-io/mutagen/releases for latest
curl -fsSL "https://github.com/mutagen-io/mutagen/releases/download/v${MUTAGEN_VERSION}/mutagen_linux_amd64_v${MUTAGEN_VERSION}.tar.gz" \
  | sudo tar xz -C /usr/local/bin

# 2. Verify
mutagen version

# 3. Start the Mutagen daemon
mutagen daemon start
```

#### On Remote VM

```bash
# Same installation steps
MUTAGEN_VERSION="0.18.1"
curl -fsSL "https://github.com/mutagen-io/mutagen/releases/download/v${MUTAGEN_VERSION}/mutagen_linux_amd64_v${MUTAGEN_VERSION}.tar.gz" \
  | sudo tar xz -C /usr/local/bin

mutagen version
mutagen daemon start
```

---

### Phase 5: Configure Mutagen Sync

#### Global Configuration (On Kali)

```bash
# Create Mutagen global config
cat > ~/.mutagen.yml << 'EOF'
sync:
  defaults:
    # Kali (Alpha) wins all conflicts
    mode: "two-way-resolved"

    # Watch for changes in real-time
    watch:
      mode: "force-poll"
      pollingInterval: 5

    ignore:
      vcs: true   # Ignore .git internals (git repos still sync)
      paths:
        # Language-specific
        - "node_modules/"
        - "__pycache__/"
        - "*.pyc"
        - ".pytest_cache/"
        - "target/"          # Rust
        - "vendor/"          # Go (if vendored)
        - ".gradle/"
        - "build/"

        # IDE/Editor
        - ".idea/"
        - ".vscode/"
        - "*.swp"
        - "*.swo"
        - "*~"

        # OS
        - ".DS_Store"
        - "Thumbs.db"

        # Large/binary
        - "*.iso"
        - "*.vmdk"
        - "*.img"

    permissions:
      defaultFileMode: 0644
      defaultDirectoryMode: 0755
EOF
```

#### Create Sync Sessions

**Option A: One session per repository (Recommended for control)**

```bash
# Sync individual repos
# Alpha = Kali (source of truth), Beta = VM

mutagen sync create \
  --name=repo-a \
  ~/projects/repo-a \
  your-user@vm-tailscale-hostname:~/projects/repo-a

mutagen sync create \
  --name=repo-b \
  ~/projects/repo-b \
  your-user@vm-tailscale-hostname:~/projects/repo-b

mutagen sync create \
  --name=repo-c \
  ~/projects/repo-c \
  your-user@vm-tailscale-hostname:~/projects/repo-c
```

**Option B: One session for all projects (Simpler)**

```bash
# Sync entire projects directory
mutagen sync create \
  --name=all-projects \
  ~/projects \
  your-user@vm-tailscale-hostname:~/projects
```

#### Verify Sync

```bash
# Check sync status
mutagen sync list

# Monitor a specific session in real-time
mutagen sync monitor repo-a

# You should see:
# Status: Watching for changes
# Alpha: /home/user/projects/repo-a
# Beta:  your-user@vm-hostname:~/projects/repo-a
```

---

### Phase 6: Persistence After Reboot

#### Tailscale (Auto-starts on both machines)

```bash
# Tailscale auto-starts via systemd after installation
# Verify on both machines:
sudo systemctl is-enabled tailscaled
# Output: enabled
```

#### Mutagen Daemon (systemd service on Kali)

```bash
# Create systemd service for Mutagen daemon
sudo tee /etc/systemd/system/mutagen-daemon.service << 'EOF'
[Unit]
Description=Mutagen Daemon
After=network-online.target tailscaled.service
Wants=network-online.target

[Service]
Type=forking
User=your-user
ExecStart=/usr/local/bin/mutagen daemon start
ExecStop=/usr/local/bin/mutagen daemon stop
Restart=on-failure
RestartSec=10
Environment=HOME=/home/your-user

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable mutagen-daemon
sudo systemctl start mutagen-daemon
```

#### Auto-Resume Mutagen Sessions

Mutagen sessions are persistent by default — they survive daemon restarts. After reboot:

```bash
# Sessions resume automatically when daemon starts
# Verify:
mutagen sync list
```

If you want a helper script to recreate sessions if they're lost:

```bash
# Save session setup script
cat > ~/bin/mutagen-setup.sh << 'SCRIPT'
#!/bin/bash
set -euo pipefail

VM_HOST="vm-tailscale-hostname"  # ← Replace
PROJECTS_DIR="$HOME/projects"

# Wait for Tailscale to be ready
until tailscale status &>/dev/null; do
    echo "Waiting for Tailscale..."
    sleep 5
done

# Wait for VM to be reachable
until ssh -o ConnectTimeout=5 "$VM_HOST" true &>/dev/null; do
    echo "Waiting for VM..."
    sleep 10
done

# Ensure Mutagen daemon is running
mutagen daemon start 2>/dev/null || true

# Create sync sessions if they don't exist
for repo in "$PROJECTS_DIR"/*/; do
    repo_name=$(basename "$repo")
    if ! mutagen sync list --label-selector="project=$repo_name" | grep -q "Status"; then
        echo "Creating sync for $repo_name..."
        mutagen sync create \
            --name="$repo_name" \
            --label="project=$repo_name" \
            "$repo" \
            "$VM_HOST:~/projects/$repo_name"
    fi
done

echo "All sync sessions active:"
mutagen sync list
SCRIPT

chmod +x ~/bin/mutagen-setup.sh
```

---

### Phase 7: Install Antigravity CLI on the VM

```bash
# SSH into the VM
ssh vm-tailscale-hostname

# Install Antigravity CLI (follow official instructions)
# The CLI will operate on ~/projects/ which contains synced files

# Verify files are present
ls ~/projects/
# Should show repo-a/ repo-b/ repo-c/

# Launch Antigravity CLI pointing at a project
cd ~/projects/repo-a
# Start Antigravity CLI as normal
```

---

## 6. How Antigravity CLI Interacts with Your Files

### File Operations — End to End

| Operation | What Happens | Latency |
|:---|:---|:---|
| **Read file** | Antigravity reads from VM's local disk (`~/projects/repo-a/file.py`). Already synced. | **<1ms** (local SSD) |
| **Create file** | Antigravity creates file on VM's local disk. Mutagen detects change → syncs to Kali. | **Create: <1ms**, Sync: ~100-500ms |
| **Edit file** | Antigravity writes to VM's local disk. Mutagen syncs delta to Kali. | **Write: <1ms**, Sync: ~100-500ms |
| **Delete file** | Antigravity deletes on VM's local disk. Mutagen propagates deletion to Kali. | **Delete: <1ms**, Sync: ~100-500ms |
| **Search/grep** | Antigravity greps VM's local filesystem. Full native speed. | **<50ms** for typical repos |
| **Directory walk** | Antigravity traverses VM's local filesystem. Full native speed. | **<10ms** for typical repos |

### The Sync Cycle

```
1. Antigravity CLI (on VM) writes ~/projects/repo-a/new_file.py
   └── VM local disk write: instant

2. Mutagen agent (on VM) detects filesystem change via inotify/fswatch
   └── Detection latency: ~50-200ms

3. Mutagen computes delta and sends to Kali over SSH/Tailscale
   └── Transfer latency: ~50-300ms (depends on network + file size)

4. Mutagen agent (on Kali) applies delta to ~/projects/repo-a/new_file.py
   └── Your local file is now updated

5. Total end-to-end: ~100-500ms for typical code files
```

### What Antigravity CLI "Sees"

From Antigravity CLI's perspective, it's working with a **normal local filesystem**. It has no idea files are being synced. This is why it performs well — there's no FUSE layer, no network filesystem, no special drivers. Just regular files on a regular disk.

---

## 7. Performance, Security & Failure Considerations

### Performance

| Metric | Value | Notes |
|:---|:---|:---|
| **Antigravity file I/O** | **Native SSD speed** | Files are local on VM |
| **Sync latency** | 100-500ms | Time for changes to propagate |
| **Initial sync** | 1-30 min | Depends on repo size (one-time) |
| **Bandwidth (steady)** | <1 MB/min | Delta sync, code files are small |
| **Bandwidth (burst)** | 10-50 MB | Large refactors, branch switches |
| **CPU overhead** | <2% | Mutagen agents are lightweight |

> [!TIP]
> **Optimize initial sync time:** For very large repos, clone the repo directly on the VM first (`git clone`), then start Mutagen. Mutagen will detect the files already match and skip most of the transfer.

### Security

| Layer | Protection | Details |
|:---|:---|:---|
| **Network** | WireGuard (Tailscale) | AES-256 encryption, no open ports, NAT traversal |
| **Transport** | SSH (Mutagen) | Ed25519 keys, encrypted file transfer |
| **Access** | Tailscale ACLs | Only your devices can reach each other |
| **SSH** | Tailscale-only binding | SSH on Kali only listens on Tailscale interface |
| **Authentication** | Tailscale SSO + SSH keys | MFA via your identity provider |
| **No public exposure** | Zero open ports | Neither machine exposes anything to the internet |

> [!WARNING]
> **Security checklist:**
> - Never bind SSH to `0.0.0.0` on Kali — only the Tailscale IP
> - Use `PasswordAuthentication no` in SSH config
> - Enable Tailscale key expiry and device approval
> - Use a dedicated SSH key for the VM→Kali connection
> - Enable Tailscale MagicDNS to avoid hardcoding IPs

### Failure Scenarios

| Failure | Impact | Recovery |
|:---|:---|:---|
| **Network drops briefly** | Mutagen queues changes, resumes when reconnected | Automatic — no action needed |
| **Kali goes to sleep** | VM can continue working on its local copy. Sync resumes on wake. | Automatic — open laptop lid |
| **Kali reboots** | Tailscale + Mutagen auto-start. Sessions resume. | Automatic — 30-60s |
| **VM reboots** | Need to restart Mutagen daemon on VM (or set up systemd) | `mutagen daemon start` on VM |
| **Conflict** | Alpha (Kali) wins. Conflicting Beta version saved as `.mutagen-conflict-*` | Review conflict file, delete if resolved |
| **VM disk full** | Sync fails for new files. Existing files intact. | Free disk space, `mutagen sync resume` |
| **Tailscale outage** | Rare. Direct WireGuard tunnel still works if both IPs known. | Wait for Tailscale coordination server recovery |
| **Large binary committed** | Slow sync for that file. Rest of sync unaffected. | Add to `.mutagen.yml` ignore list |

---

## 8. Complete Daily Workflow

### Morning: Start Working

```bash
# === ON KALI (your laptop) ===

# 1. Open laptop — Tailscale auto-reconnects
tailscale status                    # Verify VPN is up

# 2. Check Mutagen sync status
mutagen sync list                   # All sessions should show "Watching for changes"

# 3. SSH into the VM
ssh vm-tailscale-hostname           # Uses Tailscale hostname, no IP needed
```

### During the Day: Using Antigravity CLI

```bash
# === ON VM (via SSH) ===

# 4. Navigate to your project
cd ~/projects/repo-a

# 5. Launch Antigravity CLI
# Antigravity works on local files — full performance
# It reads, creates, edits, and deletes files normally
# All changes sync back to your Kali within ~500ms

# 6. Switch repos (Antigravity or manually)
cd ~/projects/repo-b
```

### Testing & Debugging (On Kali)

```bash
# === ON KALI (separate terminal) ===

# 7. Changes from Antigravity appear on Kali automatically
cd ~/projects/repo-a

# 8. Run tests locally
python -m pytest tests/
npm test
cargo test

# 9. Run your app locally
docker-compose up
python app.py
npm run dev

# 10. Debug with local tools
gdb ./myapp
wireshark  # Kali-specific tools work natively

# 11. Your local edits sync back to VM for Antigravity
vim src/fix.py   # Antigravity on VM sees this change within ~500ms
```

### Git Workflow

```bash
# === ON KALI (source of truth for git) ===

# 12. Git operations on Kali (where the real repo lives)
cd ~/projects/repo-a
git add -A
git commit -m "Changes from Antigravity + local fixes"
git push origin main

# The .git directory is synced (minus internals),
# but always do git operations from Kali for safety
```

### End of Day

```bash
# 13. Verify everything is synced
mutagen sync list                   # All sessions: "Watching for changes"

# 14. Optional: pause sync if shutting down VM
mutagen sync pause --all

# 15. Close laptop — Tailscale disconnects gracefully
# Mutagen will resume automatically tomorrow
```

### Quick Reference Card

```
┌─────────────────────────────────────────────────────┐
│              DAILY COMMANDS CHEAT SHEET              │
├─────────────────────────────────────────────────────┤
│                                                     │
│  CONNECT TO VM:                                     │
│    ssh vm-tailscale-hostname                        │
│                                                     │
│  CHECK SYNC:                                        │
│    mutagen sync list                                │
│    mutagen sync monitor <session-name>              │
│                                                     │
│  FORCE SYNC (if stale):                             │
│    mutagen sync flush <session-name>                │
│                                                     │
│  PAUSE/RESUME:                                      │
│    mutagen sync pause <session-name>                │
│    mutagen sync resume <session-name>               │
│                                                     │
│  ADD NEW REPO:                                      │
│    mutagen sync create --name=new-repo \            │
│      ~/projects/new-repo \                          │
│      vm-host:~/projects/new-repo                    │
│                                                     │
│  NETWORK STATUS:                                    │
│    tailscale status                                 │
│    tailscale ping vm-tailscale-hostname              │
│                                                     │
│  TROUBLESHOOT:                                      │
│    mutagen sync list (check for "Conflicts")        │
│    mutagen sync reset <session-name> (nuclear)      │
│    sudo systemctl restart tailscaled                │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## Summary

| Decision | Choice | Rationale |
|:---|:---|:---|
| **VPN** | Tailscale | Zero-config WireGuard, NAT traversal, no open ports |
| **File Strategy** | Mutagen sync | Local disk speed for CLI, survives disconnections |
| **Direction** | Bidirectional, Alpha-wins | Kali is source of truth, but VM changes sync back |
| **Ignore strategy** | `.mutagen.yml` | Skip `node_modules`, build artifacts, binaries |
| **Git** | Operate from Kali | Source of truth = where you commit and push |
| **Persistence** | systemd for both tools | Survives reboots on both machines |
| **SSH hardening** | Tailscale-only binding | SSH invisible to the public internet |

> [!IMPORTANT]
> **The key insight:** Don't mount a remote filesystem — sync files locally. Antigravity CLI (or any tool) that does heavy filesystem I/O needs local disk access. Mutagen gives you that while keeping Kali as the source of truth. This is the same pattern used by professional remote development setups at companies like Docker (who created Mutagen).
