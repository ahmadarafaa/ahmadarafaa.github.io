---
layout: post
title: "SSH Vault Manager 3.0: What I Found When I Reviewed My Own Code"
date: 2026-12-07 10:00:00 +0000
categories: [devops, security, tools]
tags: [ssh, security, bash, encryption, vault, credentials, google-drive, rclone]
excerpt: "A year after releasing SSH Vault Manager, I reread every line of it. Version 3.0 fixes the weak spots I found, adds Google Drive sync, and installs with one command."
description: "SSH Vault Manager 3.0 release notes: security fixes found in a self-audit (secrets in ps output, host key checking, unsalted hashes), encrypted Google Drive sync with rclone, a new terminal UI and one-command install."
keywords: "SSH Vault Manager, SSH password manager, sshpass, bash password vault, OpenSSL PBKDF2, rclone Google Drive sync, SSH credential management"
author: "Ahmed Arafa"
---

Let me paint you a different picture this time: no production fire, no 2 AM alarm. Just a quiet Friday, a cup of coffee, and a tool I built a year ago that I decided to read again. Slowly. Every line.

You know that feeling when you reread something you wrote a while back, an old email, an old essay, and wonder what you were thinking? That was my Friday. Except this time, it was a tool that keeps passwords.

**TL;DR:** SSH Vault Manager 3.0 is out. It fixes the weak spots I found when I reviewed my own code, syncs your vaults through Google Drive, and installs with one command. Already using it? Skip to [Upgrading](#upgrading-the-easy-part).

<!--more-->

## A Quick Recap

If you missed [the first post](/2025/07/27/ssh-vault-manager-secure-ssh-credential-management/): **SSH Vault Manager** (SVM) is a password safe for servers. Engineers like me connect to dozens of remote machines every day, and many of them still ask for a password. SVM keeps those passwords locked in encrypted vaults behind one master passphrase, and logs you in when you pick a server from a list. No more typing the same 16-character password five times at 2 AM.

I've used it every day since. But a tool that holds other people's passwords needs a higher bar than "it works for me". So I reviewed it the way I'd review someone else's code: assume nothing, check everything.

## What I Found (The Honest Part)

Here's the good news first: the lock itself was solid. The vaults use the same kind of encryption banks and password managers rely on, and nothing I found breaks it.

The problems were all *around* the lock. Think of a great safe in a room where the code is written on a sticky note next to it. That's where security usually fails in real life, and it's where mine did too.

### 1. The passphrase was "said out loud"

Every time SVM opened or saved a vault, it handed the master passphrase to the encryption tool in a way that other users of the same computer could see for a moment, if they happened to be looking.

It's like saying your PIN out loud in a busy office. It only takes a second, and most people aren't listening. But on a shared server, "most people" isn't good enough.

**Now:** the passphrase and the server passwords are passed privately, through a channel no one else can read.

### 2. SVM trusted any server that answered

When you connect to a server, it shows an ID card (a "host key") so you know it's really the machine you meant to reach. SVM was told to skip that check. If someone placed a fake server in the middle, SVM would have happily handed it your password.

Picture a courier who gives your house keys to anyone wearing the right uniform, without ever checking an ID.

**Now:** SVM remembers each server's ID the first time you connect, and refuses to connect if it ever changes.

### 3. The master passphrase was too easy to guess offline

To check that you typed the right master passphrase, SVM stored a "fingerprint" of it. The trouble is that this kind of fingerprint is designed to be fast to compute. If someone copied that file, a regular gaming graphics card could try billions of guesses per second.

**Now:** the fingerprint is deliberately slow to compute, hundreds of thousands of times slower per guess. You won't notice it when you log in. An attacker will notice it on every guess. Existing installs are upgraded automatically the next time you log in.

### 4. The small stuff that adds up

- **Unlocked data was left in a shared place.** While you worked, the unlocked server list sat in a folder other users of the computer could find. It now lives in a private folder that only you can open, usually kept in memory, and is wiped as soon as you're done.
- **A failed save could delete your vault.** If something went wrong while saving, the old copy was already gone. Now the new copy is written first, and only then replaces the old one. Either way, you keep a working vault.
- **Some characters broke passwords.** A password containing `|` would quietly corrupt the saved server. Any character works now.
- **Restarting reset the lockout.** After too many wrong passphrases SVM locks you out, but simply restarting it reset the count. Not much of a lockout. Failed attempts are now remembered.
- **Closing the window skipped the cleanup.** If your terminal closed or your connection dropped, unlocked files could be left behind. Cleanup now runs however the session ends.

### 5. The labels didn't match the box

This one hurt the most. The code had notes in it promising security features, like "military-grade memory wiping", that the code never actually did. And about 200 lines of code never ran at all.

A promise that isn't kept is worse than no promise, because it stops the next person from checking. All of it is gone. The notes now describe what the code really does, and nothing more.

<details markdown="1">
<summary><strong>Under the hood (for the technical folks)</strong></summary>

The vault encryption is AES-256-CBC through OpenSSL with a PBKDF2-SHA512 key (600,000 iterations). It was fine before and is unchanged. Everything below is about the code around it.

**Secrets in `ps`.** Arguments of a running process are visible to every local user through `ps` or `/proc/<pid>/cmdline`:

```bash
# Before (v2)
openssl enc -aes-256-cbc -pbkdf2 ... -pass pass:"$passphrase"
sshpass -p "$password" ssh ...

# After (v3)
openssl enc "$@" -pass fd:3 3< <(printf '%s' "$pass")   # printf is a builtin
SSHPASS="$pass" sshpass -e ssh ...
```

**Host keys.** `StrictHostKeyChecking=no` became `accept-new`: keys are pinned on first use and a changed key is refused. A `--` before the destination also stops a username starting with `-` (say, from an imported vault) from being read as an option like `-oProxyCommand=...`.

**Master passphrase check.** An unsalted, single-round SHA-256 hash (`.master_hash`) was replaced by a PBKDF2-protected verifier (`.master_check`), migrated on the next successful login.

**The rest.** Decrypted data moved from the shared, predictable `/tmp/.svm-temp` to a per-session directory under `$XDG_RUNTIME_DIR`. Saves are atomic (write, then `mv`). Passwords are stored base64-encoded, because `|` is the field separator. The failed-login counter is persisted. Cleanup also runs on `SIGHUP` and `SIGQUIT`.

The [changelog](https://github.com/ahmadarafaa/ssh-vault-manager/blob/main/CHANGELOG.md) has every change.

</details>

### Corrections to my last post

In the same spirit, the first post got a few things wrong:

- **"Automatic session timeouts"**: there was a setting for it, but nothing ever used it. SVM wipes unlocked data when you finish and before each connection starts, but it doesn't time out on its own.
- **"Passwords stay encrypted" on export**: encrypted export is the default, but a plain text export exists too. Now it asks you to confirm first.
- **"No runtime dependencies"**: you need Bash 4+, OpenSSL 1.1.1+ and ssh. `sshpass` is optional (without it, you type the password yourself).

I've added a note to the old post pointing here.

## What's New (The Fun Part)

| Area | What changed in 3.0 |
|------|---------------------|
| Security | No secrets in `ps`, host keys pinned, PBKDF2 passphrase verifier, private temp folders, atomic saves |
| Sync | Encrypted vaults synced with Google Drive through rclone |
| Interface | Standard Linux CLI style: aligned tables, grouped menu, no emojis or boxes |
| Install | One command, no root, vaults kept on reinstall and (by default) on uninstall |
| Command line | `svm web01` searches every vault and connects; `svm --version`, `svm --sync` |

### Google Drive sync

Work laptop, home laptop, a jump server: the moment you use SVM on more than one machine, you're copying vault files around by hand. Not anymore.

```bash
$ svm --sync          # sync all vaults
$ svm --sync prod     # or just one
$ svm --sync-status   # what differs between here and Drive
```

What I cared about most is what Google *doesn't* see:

- Only the **encrypted** vault files and the passphrase verifier are uploaded. Google sees vault names and file sizes, never your servers.
- A file downloaded from Drive must open with your master passphrase before it replaces anything.
- The Google login itself is stored encrypted, with a key protected by your master passphrase.
- rclone only gets access to the files it creates, not your whole Drive.

If a vault changed on both machines, SVM doesn't guess. It shows you the conflict and you choose: keep this one, keep the other one, or keep both. You need [rclone](https://rclone.org/) 1.64+ installed; the setup is in the [usage guide](https://github.com/ahmadarafaa/ssh-vault-manager/blob/main/docs/usage.md).

### A terminal UI that looks like it belongs in a terminal

The old UI had emojis, colored boxes and a lot of personality. Too much personality. v3 looks like a regular Linux tool. This is real output, not a mockup:

```text
SSH Vault Manager v3.0.0
vault: default  ·  ~/.svm

Servers
  1  Connect                4  Modify
  2  Add                    5  List
  3  Remove                 6  Search this vault

Vaults & tools
  v  Vault management       7  Search all vaults
  y  Sync (Google Drive)    8  Logs
  s  Statistics             9  Verify integrity
  h  Health check           ?  Configuration
  c  Clear screen

  q  Quit

svm (default) > 5
  #   NAME          ADDRESS         USER     GROUP    INFO
  1   prod-web-01   10.0.1.11:22    deploy   web      nginx, behind the LB
  2   prod-db-01    10.0.1.21:22    root     db       postgres primary
  3   legacy-ftp    10.0.9.5:2222   admin    legacy   vendor box, do not reboot

  3 server(s) in vault 'default'
```

Adding a server is a short form with defaults in brackets:

```text
==> Add server
  Name:       legacy-ftp
  IP address: 10.0.9.5
  Username:   [root] admin
  Port:       [22] 2222
  Group:      legacy
  Info:       vendor box, do not reboot
  Password:   (hidden)
  ok   Server 'legacy-ftp' added (admin@10.0.9.5:2222)
```

Color is used only when it means something (green `ok`, yellow `warn`, red `err`), and it turns off automatically when the output isn't a terminal or when `NO_COLOR` is set. Tables fit your terminal width. And you can now pick a server by **name** as well as by number.

### Skip the menu entirely

Remember the morning routine from the first post, opening the menu three times? Now:

```bash
$ svm prod-web-01      # searches every vault and connects
$ svm --vault prod db  # search only the "prod" vault
```

## Installing (The Easier Part)

```bash
$ curl -fsSL https://raw.githubusercontent.com/ahmadarafaa/ssh-vault-manager/main/install.sh | sh
```

Piping a script from the internet into your shell is a matter of trust. If you'd rather read it first (I would), it's about 400 lines of plain shell. Or install from a clone:

```bash
$ git clone https://github.com/ahmadarafaa/ssh-vault-manager.git
$ cd ssh-vault-manager
$ sh install.sh
```

No root needed. The installer checks the requirements, shows you what it's about to do, and creates three commands: `svm`, `svm-update` and `svm-uninstall`. Want your vaults on an encrypted disk or a USB stick? `sh install.sh --data-dir /secure/disk/svm`.

## Upgrading (The Easy Part)

```bash
$ svm-update
```

That's it. Your vaults stay where they are, the old passphrase hash is converted to the new verifier the next time you log in, and `svm --version` shows what you're running:

```text
$ svm --version
SSH Vault Manager v3.0.0 (commit c12ab01, running from source)
data: ~/.svm
```

And if you ever want to leave, `svm-uninstall` keeps your vaults unless you explicitly ask it to delete them. (In v2, `--force` deleted everything. Yes, really. Fixed.)

## "Just Use SSH Keys" (Fair Point)

When I shared the first version, someone commented that password-based SSH is outdated and I should use keys or identity-based access instead.

They're right. If you can use keys, use keys. If you can use short-lived certificates or your cloud's session manager, even better.

SVM is for the servers where you *can't*: network appliances, legacy boxes, client environments where you're not allowed to install keys, and that vendor's "temporary" machine from 2019. Those passwords exist either way. The only question is whether they live in an encrypted vault or in `servers-FINAL-v2.txt`.

## What I Learned

- **Read your code like an attacker would.** Not "does it work?" but "who else can see this, and when?" Most of what I found was about secrets leaking *around* the encryption, not through it.
- **Comments are claims.** A comment that says "secure wipe" when the code doesn't wipe anything is worse than no comment at all, because it stops the next person from checking.
- **Delete code.** 200 lines that never ran were 200 lines I had to read every time I wanted to understand anything.

## Try It Out

The project is open source (MIT) on GitHub: **[ssh-vault-manager](https://github.com/ahmadarafaa/ssh-vault-manager)**. The [changelog](https://github.com/ahmadarafaa/ssh-vault-manager/blob/main/CHANGELOG.md) lists every change in 3.0, including the ones I was too embarrassed to put in this post.

Found a bug? Found a security problem? Please report security issues to me privately rather than in a public issue. Everything else: issues and pull requests are welcome.

---

*P.S. - If you have a project you wrote a year ago, go read it this weekend. You'll find something. I found about forty things.*
