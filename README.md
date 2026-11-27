# 🚀 One-Command Passwordless SSH (`ssh server1`) — Beginner-to-Senior Operations Guide

> **Who is this guide for?**
>
> If you are managing multi-node cloud infrastructure (like our **server OpenStack & Ceph cluster**: `server1`–`serverc3` controllers and `server4`–`server6` compute/storage nodes) and you are tired of typing long IP addresses and passwords every single time you check server health—this guide is for you.

By the end of this walkthrough, instead of typing:

```
ssh ubuntu@10.121.XX.XX
# (wait for prompt, type password, press Enter...)
ubuntu@theserver4:~$ sudo su

```

You will simply type:

```
ssh server1

```

And land straight inside `root@theserver1:~#` in **under 1 second**—with zero IP typing and zero password prompts.

## 🧠 Part 1: The Big Picture (Why This Exists & How It Works)

Before running a single command, let's build a crystal-clear mental model of what happens behind the scenes. Senior engineers don't use magic; they combine **two simple files** inside a hidden `~/.ssh/` folder on **their own laptop or jump-host** (the machine you SSH *from*—never on the target servers themselves).

### 1. The Phone Speed-Dial Analogy (`~/.ssh/config`)

* **Why it exists:** By default, the `ssh` command only understands real DNS domain names or raw IP addresses (`10.121.XX.XX`). It has no memory of nicknames.

* **What it is:** `~/.ssh/config` is literally the **speed-dial contacts list on your phone**.

* **How it works:** Inside this text file, you save a short nickname (`Host server1`) mapped to the server's real IP address (`HostName 10.121.XX.XX`), the login user (`User root`), and which key to show (`IdentityFile`). When you type `ssh server1`, OpenSSH looks up `"server1"` in your speed-dial list, swaps in the real IP and username automatically, and connects.


### 2. The Lock & Key Analogy (SSH Key Pair: `id_ed25519` + `id_ed25519.pub`)

* **Why it exists:** Typing passwords manually is slow, error-prone, prevents you from running automated health-check loops across all 6 servers, and leaves servers exposed to password brute-force attacks.

* **What it is:** When you generate an SSH key pair on your jump-host, Linux creates **two mathematically linked files**:

  1. **`id_ed25519` (Private Key — stays on YOUR machine):** Think of this as your personal metal house key. It never leaves your jump-host. You **never** copy, email, or share this file with anyone.

  2. **`id_ed25519.pub` (Public Key — copied to the servers):** Think of this as the matching padlock. It is a single line of harmless public text that you paste into `~/.ssh/authorized_keys` on `theserver1` through `theserver6`.

* **How it works at login:** When you run `ssh server1`, your jump-host uses your private key (`id_ed25519`) to mathematically prove it matches the public padlock (`id_ed25519.pub`) hanging on `theserver1`'s door. The server recognizes your badge and opens the door immediately—no password required.

---
## ❓ Clearing Common Beginner Doubts First
Before we touch the terminal, let's clear up the three questions every beginner asks:


### Doubt 1: *"Does generating this SSH key pair affect or overwrite the OpenStack key pairs used when launching VMs?"*

**No—100% zero connection.** They live in two completely different worlds for two completely different doors:

| Feature | 1\. Jump-Host Staff SSH Key Pair (This Guide) | 2\. OpenStack VM Key Pair (`openstack keypair create`) | 
| ----- | ----- | ----- | 
| **Where it lives** | On your jump-host (`/root/.ssh/id_ed25519`) | Inside OpenStack Nova's MariaDB database | 
| **Which door it opens** | Logs **you** into the physical host servers (`theserver1`–`theserver6`) | Injected by `cloud-init` into **tenant cloud VMs** at boot time | 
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

> **Where to run all commands below:** On your **local laptop or jump-host** (`root@ubuntu:~#`), **NOT** on `theserver1`–`theserver6`.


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
ssh-keygen -t ed25519 -C "root@ubuntu-server-ops"

```

* **Command & flag breakdown:**

  * `ssh-keygen`: The built-in OpenSSH key generator.

  * `-t ed25519`: **T**ype of cryptographic key (`ed25519` is faster, shorter, and more secure than legacy `rsa`).

  * `-C "root@ubuntu-server-ops"`: **C**omment stamped at the end of your `.pub` key so any teammate inspecting `authorized_keys` on `theserver1`–`6` immediately knows whose key it is.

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

Paste the configuration below for all **6 server nodes** (replace `<IP_OF_THEserver1>` through `<IP_OF_THEserver3>` with your 3 controller management IPs; if direct `root` SSH login is disabled on your servers, change `User root` to `User ubuntu`):

```
# ==========================================
# Server Controllers (OpenStack Control Plane)
# ==========================================
Host server1
    HostName 10.121.XX.XX
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519

Host server2
    HostName 10.121.XX.XX
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519

Host server3
    HostName 10.121.XX.XX
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519

# ==========================================
# server Compute + Ceph Storage Nodes
# ==========================================
Host server4
    HostName 10.121.XX.XX
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519

Host server5
    HostName 10.121.XX.XX
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519

Host server6
    HostName 10.121.XX.XX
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
ssh -G server4 | grep -E "^(hostname|user|identityfile)"

```

* **`-G` flag:** Prints how SSH resolves all settings for `server4` without actually connecting. You should see `hostname 10.121.XX.XX`, `user root`, and `identityfile /root/.ssh/id_ed25519`.

--- 

## Step 4: Copy Your Public Padlock to All 6 Servers (`ssh-copy-id`)

Now we copy your public key (`id_ed25519.pub`) onto each of the 6 servers **one time**. `ssh-copy-id` logs in with your password **one final time**, appends your `.pub` key into `~/.ssh/authorized_keys` on the remote server, and fixes permissions automatically.

Run this for each server (start with `server1` to test):

```
ssh-copy-id server1

```

Once `server4` succeeds, copy your key to the remaining 5 nodes:

```
ssh-copy-id server1
ssh-copy-id server2
ssh-copy-id server3
ssh-copy-id server5
ssh-copy-id server6

```

> **Troubleshooting Note:** If `ssh-copy-id server1` says `Permission denied (publickey,password)` when when you are using `User root` , it means Ubuntu's `sshd` blocks direct `root` password login (`PermitRootLogin prohibit-password`). Simply change `User root` to `User ubuntu` in `~/.ssh/config`, run `ssh-copy-id server4` using your `ubuntu` password, and `ssh server4` will log you right into `ubuntu@theserver4` passwordlessly!

**Verify Step 4 (The Moment of Truth!):**

```
ssh server1

```

You should drop straight into `theserver1` in less than a second—no IP typed, no password asked. Type `exit` to return to your jump-host.

---
## ⚡ Bonus Senior Tricks: Fleet-Wide Health Checks in One Command

Once `server1` through `server6` are in your `~/.ssh/config` with key authentication, you don't even have to log into servers one by one during daily health checks. You can pass a command inside quotes right after `ssh <nickname>`, and SSH will run it remotely and bring the output straight back to your screen:

### 1. Check Ceph Storage Health in 1 Second (Without Staying Logged In)

```
ssh server4 "sudo ceph -s"

```

### 2. Check Uptime & Unhealthy Docker Containers Across All 6 Servers at Once

```
for h in server1 server2 server3 server4 server5 server6; do
  echo "================ $h ================"
  ssh $h "uptime && sudo docker ps --format '{{.Names}}: {{.Status}}' | grep -i unhealthy || echo 'All Docker containers healthy'"
done

```

### 3. Grab Missing Controller IPs From `server4`'s `/etc/hosts`

If you only knew `server4`'s IP (`10.121.XX.XX`) at first, you can read `theserver4`'s `/etc/hosts` file remotely to pull all 6 server IPs in one shot:

```
ssh server1 "grep -i server /etc/hosts"

```
## **CLICK HERE TO >>> [ADD MORE SRVERS FOR ONE COMMAND PASSWORDLESS ACCESS](https://github.com/Prabhakarrayal/ONE_COMMAND_PASSWORDLESS_SSH_FOR_SERVERS/blob/main/ADDING_MORE_SERVERS_FOR_PASSWORDLESS_ACCESS.md)**

## 📋 Quick Troubleshooting Reference

| Symptom / Error | Cause | How to Fix It | 
| ----- | ----- | ----- | 
| `Bad owner or permissions on ~/.ssh/config` | Permissions on `config` are too open (e.g., `644`). | Run `chmod 700 ~/.ssh && chmod 600 ~/.ssh/config` on your jump-host. | 
| Still asks for a password after `ssh-copy-id` | Either `IdentityFile` path is wrong, or remote `~/.ssh/authorized_keys` has wrong permissions. | Run `ssh -v server4` (verbose mode) to see whether SSH offered `id_ed25519` or skipped it. | 
| `ssh: Could not resolve hostname server1` | You are running `ssh` as `ubuntu` instead of `root` (so it's reading `/home/ubuntu/.ssh/config` instead of `/root/.ssh/config`). | Run `sudo su` first so you are `root@ubuntu:~#`, or copy `config` + keys to `/home/ubuntu/.ssh/`. | 
