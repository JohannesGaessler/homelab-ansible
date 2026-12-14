# Homelab Execution & Submission Node Setup

Ansible playbook to configure a fresh Ubuntu 26.04 (Resolute) node as an HTCondor execution + submission node with NFSv4 `/home` (via `autofs`), local scratch directories (`/local/<user>`), GPU support, and hardened SSH.

## 1. Fresh Node Bootstrap (on the target machine)

Run these steps on the freshly installed machine before running Ansible:

1. **Install OpenSSH server** (if not already installed during OS setup):
   ```bash
   sudo apt update
   sudo apt install -y openssh-server
   ```

2. **Create the `localadmin` user** with a local home directory under `/localhome/localadmin` (important because `/home` is managed by `autofs` over NFS):
   ```bash
   sudo useradd -m -d /localhome/localadmin -s /bin/bash -G sudo localadmin
   ```
   *(Create `/localhome` first with `sudo mkdir -p /localhome` if it does not exist yet, and run `sudo passwd localadmin` if `localadmin` will use a `sudo` password.)*

3. **(Optional) Enable passwordless `sudo` for `localadmin`** so Ansible doesn't require `--ask-become-pass`:
   ```bash
   echo 'localadmin ALL=(ALL) NOPASSWD:ALL' | sudo tee /etc/sudoers.d/localadmin
   sudo chmod 0440 /etc/sudoers.d/localadmin
   ```

4. **Add your SSH public key to `localadmin`** (required before the playbook disables SSH password authentication):
   From your control machine:
   ```bash
   ssh-copy-id localadmin@<target-host>
   ```
   Verify key-based login works:
   ```bash
   ssh localadmin@<target-host>
   ```

## 2. Control Machine Prerequisites

On the machine running Ansible:

1. **Install Ansible**:
   ```bash
   sudo apt install -y ansible
   ```
2. **Add the target host** to `inventory.ini` under `[homelab]`.
3. **Verify connectivity**:
   ```bash
   cd ~/ansible
   ansible homelab -m ping
   ```

## 3. Run the Playbook

```bash
cd ~/ansible
ansible-playbook execution-node.yml
sudo ansible-playbook central-manager.yml
```
*(If `localadmin` does not have passwordless `sudo`, add `-K` / `--ask-become-pass` for `execution-node.yml`. On Ubuntu 26.04, `sudo-rs` breaks `ansible-playbook -K` locally, so run `central-manager.yml` with `sudo ansible-playbook`.)*

> **Note:** After the playbook runs, SSH password authentication is disabled via `/etc/ssh/sshd_config.d/10-disable-password-auth.conf`.

## 4. HTCondor Pool Configuration & Token

1. **Deploy `files/10-roles.conf`** to `/etc/condor/config.d/10-roles.conf` on the target node (`root:root`, `0644`).
2. **Create an IDTOKEN** on the Central Manager (`johannes-a2sdi`):
   ```bash
   sudo condor_token_create -identity condor@fritz.box -file /tmp/homelab.token
   ```
3. **Install the token on the target node** (must be owned by `root:root` with `0600` permissions) and restart HTCondor:
   ```bash
   sudo install -o root -g root -m 0600 /tmp/homelab.token /etc/condor/tokens.d/homelab.token
   sudo systemctl restart condor
   ```
4. **Verify** the node joined the pool:
   ```bash
   condor_status
   condor_q
   ```

## 5. Opt-In Job Preemption (`+Preemptable`)

Execution nodes advertise the `Preemptable` job ClassAd attribute (`STARTD_JOB_ATTRS` in `files/10-roles.conf`) and allow a 60-second graceful retirement window (`MaxJobRetirementTime = 60`, `KILL = $(ActivityTimer) > 60`).

### Central Manager Setup (`johannes-a2sdi`)

Managed by `central-manager.yml` via `files/03-preemption.config` (deployed to `/etc/condor/config.d/03-preemption.config` and applied with `condor_reconfig`):

```ini
NEGOTIATOR_CONSIDER_PREEMPTION = True
PREEMPTION_REQUIREMENTS = (MY.Preemptable =?= True) && (TARGET.Preemptable =!= True)
```

This allows any normal job (`Preemptable` unset or `false`) to preempt a running job marked `Preemptable = true`, while preventing two preemptable jobs from preempting each other.

### Usage in Submit Files

To mark a long-running job as safe to preempt, add `+Preemptable = true` to its submit description:

```ini
+Preemptable = true
```

When preempted, the job receives `SIGTERM` and has up to 60 seconds to exit cleanly before `SIGKILL`. Unless the job implements checkpointing, it returns to `Idle` and restarts from the beginning when rescheduled.

## 6. Automated Node Power Management (`johannes-b450gpcac`, `johannes-x10sra`)

Nodes in `[power_managed]` (`inventory.ini`) automatically power off (`S5`) when idle and wake via Wake-on-LAN (`81-wol.rules` in `execution-node.yml`) when matching jobs are queued:

- **Central Manager (`files/04-power-management.config`):** enables `OFFLINE_LOG` in `condor_collector` to retain offline machine ClassAds and runs `condor_rooster` (`ROOSTER_INTERVAL = 30`, `condor_power -d -i`), allowing wakeups only from `09:00` to `24:00` (`int(formatTime(CurrentTime, "%H")) >= 9`).
- **Execution Nodes (`files/30-hibernation.conf`, `files/htcondor-ssh-users`):** checks every 60s, prevents new Condor jobs between `00:00` and `09:00`, and triggers `S5` shutdown if no SSH users are connected (`SshUsers =?= 0`) and no Condor jobs are running (`NumDynamicSlots =?= 0`)—either immediately during `00:00`–`09:00` or after 30 minutes (`1800`s) of idle time during `09:00`–`24:00`.
