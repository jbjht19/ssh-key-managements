# How to Make an SSH Key on Mac (And Actually Use It on a Real Server)

So you've got a Mac and you need to set up SSH key authentication. Maybe you just spun up a VPS, maybe someone told you "stop logging in with passwords," or maybe you're finally doing this properly after years of ignoring it. Either way — you're in the right place.

This guide walks you through how to make an SSH key on Mac from scratch, explains what you're actually doing and why it matters, and finishes with how to connect to a server properly. If you're looking for a quality VPS to put those SSH keys to work, I'll also share one worth checking out.

---

## What Even Is an SSH Key, and Why Should You Care?

Here's the thing: most people SSH into servers using passwords. It works. But it's also the thing that makes security-conscious sysadmins cringe, because password logins are vulnerable to brute-force attacks, credential stuffing, and general human laziness (you know you've reused that password somewhere).

SSH keys use public-key cryptography. You have two keys: a **private key** that stays on your Mac forever and never leaves (like, ever), and a **public key** that you paste onto every server you want to access. The server uses the public key to verify you're holding the matching private key without you ever sending the private key itself.

The result: no password flying over the network, no brute-force vulnerability, and logging in is actually *faster* once it's set up. Win-win-win.

---

## Before You Start: What You Need

Good news — macOS comes with OpenSSH pre-installed. You don't need to download anything. Just open Terminal:

- **Spotlight**: Press `Cmd + Space`, type "Terminal", hit Enter
- **Finder**: Applications → Utilities → Terminal

Quick check to confirm OpenSSH is there:

bash
ssh -V


You should see something like `OpenSSH_9.x, OpenSSL 3.x.x`. If you do, you're ready.

---

## Step 1: Generate Your SSH Key Pair

The modern recommended key type is **Ed25519** — it's faster, more secure, and produces shorter keys than the old RSA standard. Here's the command:

bash
ssh-keygen -t ed25519 -C "your_email@example.com"


The `-C` flag adds a comment to help you identify the key later. Usually your email works fine.

After running this, you'll get a few prompts:

**Prompt 1 — Where to save the key:**

Enter file in which to save the key (/Users/yourname/.ssh/id_ed25519):

Just press **Enter** to accept the default. Unless you're managing multiple keys for different services, the default location is perfect.

**Prompt 2 — Passphrase:**

Enter passphrase (empty for no passphrase):

A passphrase encrypts your private key on disk. If someone steals your laptop, they can't use the key without cracking the passphrase. Recommended: set one. If you're on a secure, personal machine and want frictionless login, you can skip it (press Enter twice).

After confirming, you'll see something like:


Your identification has been saved in /Users/yourname/.ssh/id_ed25519
Your public key has been saved in /Users/yourname/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxx your_email@example.com


That's it. Your key pair is generated.

---

## Step 2: Check Your Keys Exist

Quick sanity check:

bash
ls -la ~/.ssh


You should see:
- `id_ed25519` — your **private key** (guard this with your life)
- `id_ed25519.pub` — your **public key** (safe to share)

While you're here, verify the permissions are correct:

bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519


SSH is strict about permissions. If your private key is world-readable, SSH will refuse to use it.

---

## Step 3: Add the Key to macOS Keychain (So You Don't Re-Enter the Passphrase Every Time)

This is the macOS-specific magic. Instead of typing your passphrase every single time you SSH somewhere, you add the key to the macOS Keychain:

bash
ssh-add --apple-use-keychain ~/.ssh/id_ed25519


For older macOS versions (pre-Ventura/Monterey), use:

bash
ssh-add -K ~/.ssh/id_ed25519


Now create or edit `~/.ssh/config` to make this permanent across reboots:

bash
nano ~/.ssh/config


Add these lines:


Host *
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_ed25519


Save with `Ctrl + O`, then `Ctrl + X`. From now on, the key loads automatically every time you log in.

---

## Step 4: Copy Your Public Key to a Server

Now the part where SSH keys actually become useful. You've got a server (more on picking one in a moment), and you need to put your public key on it.

**Method 1 — Using ssh-copy-id (easiest):**

bash
ssh-copy-id username@your-server-ip


This command logs into the server with your password one final time and appends your public key to `~/.ssh/authorized_keys` on the server. After this, you never need the password again.

**Method 2 — Manual copy (if ssh-copy-id isn't available):**

First, view your public key:

bash
cat ~/.ssh/id_ed25519.pub


Copy the entire output (it starts with `ssh-ed25519`). Then SSH into your server, and run:

bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo "your-public-key-here" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys


**Method 3 — Paste during VPS setup:**

Many VPS providers let you paste your public key during provisioning. When creating a server, there's usually a field asking for SSH public keys. Paste the output of `cat ~/.ssh/id_ed25519.pub` there, and the key is baked in from the first boot.

---

## Step 5: Test Your SSH Connection

bash
ssh username@your-server-ip


If everything's set up correctly, you should be dropped into a shell without ever seeing a password prompt. The first time connecting to a new server, you'll see:


The authenticity of host 'xxx.xxx.xxx.xxx' can't be established.
ED25519 key fingerprint is SHA256:xxxxxxxxx.
Are you sure you want to continue connecting (yes/no/[fingerprint])?


Type `yes` — this just adds the server's fingerprint to your `known_hosts` file so future connections skip this check.

---

## Managing Multiple SSH Keys (For When Things Get Real)

If you're accessing multiple servers or services (GitHub, multiple VPS providers, work servers), you'll end up with multiple key pairs. The `~/.ssh/config` file handles this elegantly:


Host myvps
  HostName 203.0.113.1
  User root
  IdentityFile ~/.ssh/id_ed25519

Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_github

Host work-server
  HostName 10.0.0.100
  User deploy
  IdentityFile ~/.ssh/id_ed25519_work


With this config, instead of:
bash
ssh -i ~/.ssh/id_ed25519 root@203.0.113.1


You just type:
bash
ssh myvps


Much cleaner, especially once you have more than two or three servers in rotation.

---

## Quick Troubleshooting

**"Permission denied (publickey)"**
- Check that your public key is in `~/.ssh/authorized_keys` on the server
- Verify permissions: `~/.ssh` should be `700`, `authorized_keys` should be `600`
- Run `ssh -v username@host` for verbose output that shows exactly where it's failing

**"Bad permissions" warning**
- Run `chmod 700 ~/.ssh` and `chmod 600 ~/.ssh/id_ed25519`

**Key not being picked up automatically**
- Confirm `ssh-add -l` shows your key is loaded in the agent
- Check your `~/.ssh/config` has the `IdentityFile` line pointing to the right key

---

## Now You Need a Server Worth SSHing Into

Setting up SSH keys without a server to use them on is like having a fancy key and no door. If you're looking for a solid VPS to actually connect to, [DMIT](https://www.dmit.io/aff.php?aff=18446) is worth a serious look — especially if you need good routing to Asia (mainland China, Hong Kong, Japan).

👉 [Check out DMIT's current plans](https://www.dmit.io/aff.php?aff=18446)

DMIT runs AMD EPYC processors with enterprise SSD storage (I/O averaging around 839 MB/s) and specializes in premium network routes: CN2 GIA, CMIN2, and CMI. If you've dealt with frustrating latency on budget VPS providers before, this is a different experience.

They have data centers in **Los Angeles**, **Hong Kong**, and **Tokyo** — coverage that makes sense if your users or use case has any Asian component.

---

## DMIT VPS Plans — Full Comparison

Here's a comprehensive look at what DMIT currently offers. Prices are in USD per month unless noted.

### Los Angeles Plans

| Plan | vCPU | RAM | Storage | Bandwidth | Price/mo | Get Started |
|------|------|-----|---------|-----------|----------|-------------|
| TINY (1GB) | 1 | 1GB | 20GB SSD | 1000 Mbps | $9.99 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| TINY (2GB) | 1 | 2GB | 20GB SSD | 2000 Mbps | $9.99 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| V2C2G | 2 | 2GB | 40GB SSD | 10 Gbps | $14.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| Pocket | 2 | 2GB | 40GB SSD | 4000 Mbps | $14.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| G2C4G | 2 | 4GB | 80GB SSD | 10 Gbps | $16.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| STARTER | 2 | 2GB | 80GB SSD | 10 Gbps | $29.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| V2C4G | 2 | 4GB | 80GB SSD | 10 Gbps | $23.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| V4C4G | 4 | 4GB | 120GB SSD | 10 Gbps | $36.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| G4C8G | 4 | 8GB | 160GB SSD | 10 Gbps | $36.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| MICRO | 4 | 4GB | 160GB SSD | 10 Gbps | $74.99 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| V4C8G | 4 | 8GB | 160GB SSD | 10 Gbps | $52.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| MINI | 4 | 4GB | 80GB SSD | 10 Gbps | $58.88 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| G8C16G | 8 | 16GB | 320GB SSD | 10 Gbps | $79.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| V8C16G | 8 | 16GB | 240GB SSD | 10 Gbps | $119.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| MEDIUM | 6 | 8GB | 160GB SSD | 10 Gbps | $168.88 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| G12C24G | 12 | 24GB | 480GB SSD | 10 Gbps | $119.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| V12C24G | 12 | 24GB | 320GB SSD | 10 Gbps | $199.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| G16C32G | 16 | 32GB | 640GB SSD | 10 Gbps | $199.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| LARGE | 8 | 16GB | 320GB SSD | 10 Gbps | $338.88 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| GIANT | 12 | 24GB | 640GB SSD | 10 Gbps | $619.99 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |

### Hong Kong Plans

| Plan | vCPU | RAM | Storage | Bandwidth | Price/mo | Get Started |
|------|------|-----|---------|-----------|----------|-------------|
| WEE | 1 | 1GB | 20GB SSD | — | $36.90/yr | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| TINYv2 | 1 | 1GB | 20GB SSD | 1000 Mbps | $29.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| TINY | 1 | 1GB | 20GB SSD | 1000 Mbps | $39.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| STARTER (no BW) | 1 | 2GB | 40GB SSD | — | $12.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| STARTERv2 | 1 | 2GB | 40GB SSD | 2000 Mbps | $59.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| STARTER | 1 | 2GB | 40GB SSD | 1000 Mbps | $79.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| MINI (no BW) | 2 | 2GB | 60GB SSD | — | $21.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| MINIv2 | 2 | 2GB | 60GB SSD | 2000 Mbps | $89.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| MINI | 2 | 2GB | 60GB SSD | 1000 Mbps | $119.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| MICRO (no BW) | 4 | 4GB | 80GB SSD | — | $32.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| MICROv2 | 4 | 4GB | 80GB SSD | 4000 Mbps | $129.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| MICRO | 4 | 4GB | 80GB SSD | 1000 Mbps | $159.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| MEDIUM (no BW) | 4 | 8GB | 160GB SSD | — | $49.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| MEDIUMv2 | 4 | 8GB | 160GB SSD | 4000 Mbps | $199.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| MEDIUM | 4 | 8GB | 160GB SSD | 1000 Mbps | $179.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| LARGE (no BW) | 8 | 16GB | 320GB SSD | — | $99.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| LARGEv2 | 8 | 16GB | 320GB SSD | 4000 Mbps | $389.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| LARGE | 8 | 16GB | 320GB SSD | 1000 Mbps | $239.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| GIANT (no BW) | 8 | 24GB | 640GB SSD | — | $199.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| GIANTv2 | 8 | 24GB | 640GB SSD | 4000 Mbps | $789.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| GIANT | 8 | 24GB | 640GB SSD | 1000 Mbps | $499.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |

### Tokyo Plans

| Plan | vCPU | RAM | Storage | Bandwidth | Price/mo | Get Started |
|------|------|-----|---------|-----------|----------|-------------|
| WEE | 1 | 1GB | 20GB SSD | — | $36.90/yr | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| TINY (no BW) | 1 | 1GB | 20GB SSD | — | $6.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| TINY | 1 | 1GB | 20GB SSD | 1000 Mbps | $21.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| STARTER (no BW) | 1 | 2GB | 40GB SSD | — | $12.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| STARTER | 1 | 2GB | 40GB SSD | 1000 Mbps | $39.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| STARTER | 1 | 2GB | 40GB SSD | 2000 Mbps | $55.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| MINI (no BW) | 2 | 2GB | 60GB SSD | — | $21.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| MINI | 2 | 2GB | 60GB SSD | 1000 Mbps | $79.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| MINI | 2 | 2GB | 60GB SSD | 2000 Mbps | $85.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| MICRO (no BW) | 4 | 4GB | 80GB SSD | — | $32.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| MICRO | 4 | 4GB | 80GB SSD | 1000 Mbps | $159.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| MICRO | 4 | 4GB | 80GB SSD | 4000 Mbps | $119.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| MEDIUM (no BW) | 4 | 8GB | 160GB SSD | — | $49.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| MEDIUM | 4 | 8GB | 160GB SSD | 1000 Mbps | $259.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| MEDIUM | 4 | 8GB | 160GB SSD | 4000 Mbps | $179.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| LARGE (no BW) | 8 | 16GB | 320GB SSD | — | $99.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| LARGE | 8 | 16GB | 320GB SSD | 1000 Mbps | $429.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| LARGE | 8 | 16GB | 320GB SSD | 4000 Mbps | $369.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| GIANT | 8 | 24GB | 640GB SSD | 1000 Mbps | $799.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |
| GIANT | 8 | 24GB | 640GB SSD | 4000 Mbps | $749.90 | 👉 [Order](https://www.dmit.io/aff.php?aff=18446) |

> **Promo codes worth knowing:**
> - `LAX-EB-LAUNCH-NON-MONTHLY-RECURRING-20OFF` — 20% recurring discount on LA Eyeball series (quarterly/annual billing)
> - `HKG-T1-ANNUALLY-45OFF-RECUR` — 45% recurring discount on HK Tier 1 annual plans + upgraded specs

👉 [Browse all DMIT plans and apply promo codes](https://www.dmit.io/aff.php?aff=18446)

---

## Adding Your SSH Key to a DMIT VPS

If you're spinning up a new DMIT server and want to start with SSH key authentication from day one, here's the workflow:

1. **Get your public key**: `cat ~/.ssh/id_ed25519.pub` — copy the output
2. **Paste it during DMIT setup**: When creating your VPS in the DMIT control panel, look for the SSH key field and paste your public key there
3. **First login**: `ssh root@your-dmit-ip` — lands you directly in root without a password
4. **Lock down password auth** (optional but recommended): Edit `/etc/ssh/sshd_config`, set `PasswordAuthentication no`, then `systemctl restart sshd`

From that point on, only machines holding your private key can log in. Anyone else trying to brute-force passwords gets nowhere.

---

## RSA vs Ed25519 — Which Should You Use?

| | Ed25519 | RSA 4096 |
|---|---|---|
| **Security** | Excellent | Good |
| **Key length** | Short (68 chars) | Long (~800 chars) |
| **Speed** | Very fast | Slower |
| **Compatibility** | Modern systems | Universal |
| **Recommended for** | New setups | Legacy systems |

**Short answer**: Use Ed25519 for everything new. Fall back to RSA 4096 only if you're dealing with very old servers or systems that explicitly don't support Ed25519.

Generate RSA if needed:
bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"


---

## Wrapping Up

Making an SSH key on Mac is genuinely one of those five-minute tasks that pays dividends forever. Generate your key pair, add it to Keychain, push the public key to your servers, and you're done — no more passwords, no more brute-force exposure.

If you're setting up a new server to go along with your shiny new SSH key, DMIT offers solid options across Los Angeles, Hong Kong, and Tokyo with premium routing that's particularly good for anything Asia-facing. The entry-level plans start cheap enough to experiment with, and the promo codes bring meaningful recurring savings.

👉 [Get started with DMIT — SSH key login ready from first boot](https://www.dmit.io/aff.php?aff=18446)

The servers are there. Your SSH key is ready. The only thing left is actually connecting to something.
