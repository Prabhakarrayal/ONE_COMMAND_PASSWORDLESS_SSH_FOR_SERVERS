# 🚀 One-Command Passwordless SSH (`ssh wahda1`) — Beginner-to-Senior Operations Guide

> **Who is this guide for?**
>
> If you are managing multi-node cloud infrastructure (like our **Wahda OpenStack & Ceph cluster**: `thewahda1`–`thewahda3` controllers and `thewahda4`–`thewahda6` compute/storage nodes) and you are tired of typing long IP addresses and passwords every single time you check server health—this guide is for you.

By the end of this walkthrough, instead of typing:

```
ssh ubuntu@10.121.56.34
# (wait for prompt, type password, press Enter...)
ubuntu@thewahda4:~$ sudo su

```

You will simply type:

```
ssh wahda4

```

And land straight inside `root@thewahda4:~#` in **under 1 second**—with zero IP typing and zero password prompts.

## 🧠 Part 1: The Big Picture (Why This Exists & How It Works)

Before running a single command, let's build a crystal-clear mental model of what happens behind the scenes. Senior engineers don't use magic; they combine **two simple files** inside a hidden `~/.ssh/` folder on **their own laptop or jump-host** (the machine you SSH *from*—never on the target servers themselves).

### 1. The Phone Speed-Dial Analogy (`~/.ssh/config`)

* **Why it exists:** By default, the `ssh` command only understands real DNS domain names or raw IP addresses (`10.121.56.34`). It has no memory of nicknames.

* **What it is:** `~/.ssh/config` is literally the **speed-dial contacts list on your phone**.

* **How it works:** Inside this text file, you save a short nickname (`Host wahda4`) mapped to the server's real IP address (`HostName 10.121.56.34`), the login user (`User root`), and which key to show (`IdentityFile`). When you type `ssh wahda4`, OpenSSH looks up `"wahda4"` in your speed-dial list, swaps in the real IP and username automatically, and connects.


### 2. The Lock & Key Analogy (SSH Key Pair: `id_ed25519` + `id_ed25519.pub`)

* **Why it exists:** Typing passwords manually is slow, error-prone, prevents you from running automated health-check loops across all 6 servers, and leaves servers exposed to password brute-force attacks.

* **What it is:** When you generate an SSH key pair on your jump-host, Linux creates **two mathematically linked files**:

  1. **`id_ed25519` (Private Key — stays on YOUR machine):** Think of this as your personal metal house key. It never leaves your jump-host. You **never** copy, email, or share this file with anyone.

  2. **`id_ed25519.pub` (Public Key — copied to the servers):** Think of this as the matching padlock. It is a single line of harmless public text that you paste into `~/.ssh/authorized_keys` on `thewahda1` through `thewahda6`.

* **How it works at login:** When you run `ssh wahda4`, your jump-host uses your private key (`id_ed25519`) to mathematically prove it matches the public padlock (`id_ed25519.pub`) hanging on `thewahda4`'s door. The server recognizes your badge and opens the door immediately—no password required.

---
## ❓ Clearing Common Beginner Doubts First
Before we touch the terminal, let's clear up the three questions every beginner asks:


### Doubt 1: *"Does generating this SSH key pair affect or overwrite the OpenStack key pairs used when launching VMs?"*

**No—100% zero connection.** They live in two completely different worlds for two completely different doors:

| Feature | 1\. Jump-Host Staff SSH Key Pair (This Guide) | 2\. OpenStack VM Key Pair (`openstack keypair create`) | 
| ----- | ----- | ----- | 
| **Where it lives** | On your jump-host (`/root/.ssh/id_ed25519`) | Inside OpenStack Nova's MariaDB database | 
| **Which door it opens** | Logs **you** into the physical host servers (`thewahda1`–`thewahda6`) | Injected by `cloud-init` into **tenant cloud VMs** at boot time | 
| **Affects running VMs?** | **Zero** — never touches VMs or OpenStack services | Used only when SSHing inside a customer VM | 


### Doubt 2: *"Why does `sudo su` matter before I set this up?"*

In Linux, `~` means **"the home directory of whichever user you currently are."**

* If you are logged in as `ubuntu@jump-host:~$`, `~` points to `/home/ubuntu/.ssh/`.

* If you switch to root (`sudo su` → `root@jump-host:~#`), `~` points to `/root/.ssh/`.

**Rule of thumb:** Always generate your keys and create your `config` file under the **exact user** you normally run `ssh` from (in our workflow, `root@ubuntu:~#`).

### Doubt 3: *"What does `IdentityFile` mean inside `~/.ssh/config`?"*

`IdentityFile ~/.ssh/id_ed25519` simply tells SSH: *"When the remote server asks who I am, present the private key stored at `/root/.ssh/id_ed25519` instead of asking me to type a password."* Always point it to the **private** key (`id_ed25519`), never the `.pub` file.


---


## 🛠️ Step-by-Step Setup Walkthrough

> **Where to run all commands below:** On your **local laptop or jump-host** (`root@ubuntu:~#`), **NOT** on `thewahda1`–`thewahda6`.


## Step 1: Inspect What Already Exists in `~/.ssh/` (Read-Only)

First, check whether you already have an SSH key pair or a `config` file on your jump-host.

```
ls -la ~/.ssh/

```

* **Flag breakdown:**

  * `ls -l`: Long listing format (shows file permissions like `-rw-------`, which OpenSSH strictly enforces).

  * `-a`: Show hidden files starting with a dot (`.`—like `.ssh`).

* **What to look for:**

  * If you see `id_ed25519` and `id_ed25519.pub`, you already have a key pair and can skip to Step 3.

  * If you only see `known_hosts` (which stores server fingerprints from your past logins) and `authorized_keys`, move to Step 2.
   
---
## Step 2: Generate Your Staff SSH Key Pair (`ssh-keygen`)

Create a modern, fast **Ed25519** key pair on your jump-host:

```
ssh-keygen -t ed25519 -C "root@ubuntu-wahda-ops"

```

* **Command & flag breakdown:**

  * `ssh-keygen`: The built-in OpenSSH key generator.

  * `-t ed25519`: **T**ype of cryptographic key (`ed25519` is faster, shorter, and more secure than legacy `rsa`).

  * `-C "root@ubuntu-wahda-ops"`: **C**omment stamped at the end of your `.pub` key so any teammate inspecting `authorized_keys` on `thewahda1`–`6` immediately knows whose key it is.

* **Interactive prompts (press `Enter` three times):**

  1. `Enter file in which to save the key (/root/.ssh/id_ed25519):` → Press **`Enter`** (accepts default path).

  2. `Enter passphrase (empty for no passphrase):` → Press **`Enter`** (keeps logins 100% passwordless).

  3. `Enter same passphrase again:` → Press **`Enter`** to confirm.

**Verify Step 2:**

```
ls -la ~/.ssh/

```

Confirm both **`id_ed25519`** (`-rw-------`) and **`id_ed25519.pub`** (`-rw-r--r--`) now exist.

---

## Step 3: Build Your Speed-Dial File (`~/.ssh/config`)

Open (or create) `~/.ssh/config` using `nano`:

```
nano ~/.ssh/config

```

Paste the configuration below for all **6 Wahda nodes** (replace `<IP_OF_THEWAHDA1>` through `<IP_OF_THEWAHDA3>` with your 3 controller management IPs; if direct `root` SSH login is disabled on your servers, change `User root` to `User ubuntu`):

```
# ==========================================
# Wahda Controllers (OpenStack Control Plane)
# ==========================================
Host wahda1
    HostName 10.121.xx.xx
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519

Host wahda2
    HostName 10.121.xx.xx
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519

Host wahda3
    HostName 10.121.xx.xx
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519

# ==========================================
# Wahda Compute + Ceph Storage Nodes
# ==========================================
Host wahda4
    HostName 10.121.xx.xx
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519

Host wahda5
    HostName 10.121.xx.xx
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519

Host wahda6
    HostName 10.121.xx.xx
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519

```

*(In `nano`: press `Ctrl + O`, then `Enter` to save, and `Ctrl + X` to exit.)*

#### Lock Down Config File Permissions (Mandatory!)

OpenSSH refuses to read `~/.ssh/config` if other users on the system can read or write to it:

```
chmod 700 ~/.ssh && chmod 600 ~/.ssh/config

```

**Verify Step 3 (Dry-Run Resolution):**

```
ssh -G wahda4 | grep -E "^(hostname|user|identityfile)"

```

* **`-G` flag:** Prints how SSH resolves all settings for `wahda4` without actually connecting. You should see `hostname 10.121.56.34`, `user root`, and `identityfile /root/.ssh/id_ed25519`.

--- 

## Step 4: Copy Your Public Padlock to All 6 Servers (`ssh-copy-id`)

Now we copy your public key (`id_ed25519.pub`) onto each of the 6 servers **one time**. `ssh-copy-id` logs in with your password **one final time**, appends your `.pub` key into `~/.ssh/authorized_keys` on the remote server, and fixes permissions automatically.

Run this for each server (start with `wahda1` to test):

```
ssh-copy-id wahda1

```

Once `wahda4` succeeds, copy your key to the remaining 5 nodes:

```
ssh-copy-id wahda1
ssh-copy-id wahda2
ssh-copy-id wahda3
ssh-copy-id wahda5
ssh-copy-id wahda6

```

> **Troubleshooting Note:** If `ssh-copy-id wahda1` says `Permission denied (publickey,password)` when when you are using `User root` , it means Ubuntu's `sshd` blocks direct `root` password login (`PermitRootLogin prohibit-password`). Simply change `User root` to `User ubuntu` in `~/.ssh/config`, run `ssh-copy-id wahda4` using your `ubuntu` password, and `ssh wahda4` will log you right into `ubuntu@thewahda4` passwordlessly!

**Verify Step 4 (The Moment of Truth!):**

```
ssh wahda1

```

You should drop straight into `thewahda1` in less than a second—no IP typed, no password asked. Type `exit` to return to your jump-host.

---
## ⚡ Bonus Senior Tricks: Fleet-Wide Health Checks in One Command

Once `wahda1` through `wahda6` are in your `~/.ssh/config` with key authentication, you don't even have to log into servers one by one during daily health checks. You can pass a command inside quotes right after `ssh <nickname>`, and SSH will run it remotely and bring the output straight back to your screen:

### 1. Check Ceph Storage Health in 1 Second (Without Staying Logged In)

```
ssh wahda4 "sudo ceph -s"

```

### 2. Check Uptime & Unhealthy Docker Containers Across All 6 Servers at Once

```
for h in wahda1 wahda2 wahda3 wahda4 wahda5 wahda6; do
  echo "================ $h ================"
  ssh $h "uptime && sudo docker ps --format '{{.Names}}: {{.Status}}' | grep -i unhealthy || echo 'All Docker containers healthy'"
done

```

### 3. Grab Missing Controller IPs From `wahda4`'s `/etc/hosts`

If you only knew `wahda4`'s IP (`10.121.56.34`) at first, you can read `thewahda4`'s `/etc/hosts` file remotely to pull all 6 server IPs in one shot:

```
ssh wahda1 "grep -i wahda /etc/hosts"

```

# Adding More Servers or Clusters Later (e.g., abc)

You never need to run `ssh-keygen` again when onboarding new servers. Think of your existing `id_ed25519` key pair as a single **universal staff badge**—you simply add new nicknames to your `~/.ssh/config` phonebook and hand out copies of your `.pub` padlock to the new servers once.

## What Stays the Same vs. What Changes

| Setting | Stays the Same? | What to Put | 
| ----- | ----- | ----- | 
| **Config file location** | Yes | `~/.ssh/config` (add new blocks at the bottom) | 
| **`IdentityFile`** | Yes | `~/.ssh/id_ed25519` (reuse your existing private key) | 
| **`Host <nickname>`** | Changes | Give each cluster a clear prefix (e.g., `bhumitech1`, `bhumitech2`) | 
| **`HostName <IP>`** | Changes | The IP address of the new server | 
| **`User <username>`** | Changes | The SSH login user on that server (e.g., `ubuntu` or `root`) | 

---
## Step 1: Add the New Servers to `~/.ssh/config`

Open your existing SSH config file on your jump-host:

```
nano ~/.ssh/config

```

Append a new section underneath your Wahda hosts (for example, adding Bhumitech servers that use `ubuntu` as the login user):

```
# ==========================================
# ABC CLOUD CLUSTER
# ==========================================
Host abc1
    HostName <IP_OF_ABC>
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519

Host abc2
    HostName <IP_OF_ABC>
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519

Host abc3
    HostName <IP_OF_ABC>
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519

Host abc4
    HostName <IP_OF_ABC>
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519

Host abc5
    HostName <IP_OF_ABC>
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519

Host abc6
    HostName <IP_OF_ABC>
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519

```

> **Tip:** Save and exit `nano` (`Ctrl + O`, `Enter`, `Ctrl + X`), then verify SSH reads the new nickname cleanly with `ssh -G bhumitech1 | grep -E "^(hostname|user|identityfile)"`.

 ---

## Step 2: Copy Your Existing Public Key One Time (`ssh-copy-id`)

Run `ssh-copy-id` for each new nickname and enter that server's password **one final time**:

```
# Run one by one:
ssh-copy-id abc1
ssh-copy-id abc2
ssh-copy-id abc3
ssh-copy-id abc4
ssh-copy-id abc5
ssh-copy-id abc6

# Or push to all of them in a single loop:
for host in abc1 abc2 abc3 abc4 abc5 abc6; do
  ssh-copy-id $host
done

```

**What this does:** Because `User ubuntu` is already saved in `~/.ssh/config`, `ssh-copy-id` automatically connects as `ubuntu` and appends your `id_ed25519.pub` key into `/home/ubuntu/.ssh/authorized_keys` on each new server.

---
### Step 3: Verify One-Go Passwordless Login

```
ssh abc1

```

You should drop straight into `ubuntu@abc1:~$` with **no IP typing and no password prompt**.

---
## 📋 Quick Troubleshooting Reference

| Symptom / Error | Cause | How to Fix It | 
| ----- | ----- | ----- | 
| `Bad owner or permissions on ~/.ssh/config` | Permissions on `config` are too open (e.g., `644`). | Run `chmod 700 ~/.ssh && chmod 600 ~/.ssh/config` on your jump-host. | 
| Still asks for a password after `ssh-copy-id` | Either `IdentityFile` path is wrong, or remote `~/.ssh/authorized_keys` has wrong permissions. | Run `ssh -v wahda4` (verbose mode) to see whether SSH offered `id_ed25519` or skipped it. | 
| `ssh: Could not resolve hostname wahda1` | You are running `ssh` as `ubuntu` instead of `root` (so it's reading `/home/ubuntu/.ssh/config` instead of `/root/.ssh/config`). | Run `sudo su` first so you are `root@ubuntu:~#`, or copy `config` + keys to `/home/ubuntu/.ssh/`. | 
