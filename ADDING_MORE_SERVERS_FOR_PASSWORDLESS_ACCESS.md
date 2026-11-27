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
