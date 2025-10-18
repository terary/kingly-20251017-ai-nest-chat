# Git Setup

Its important that you set-up git to allow you to make `commits` and `push`. This is the same as save work to cloud. This is how you share your work with me. It is not difficult to set-up but there are several steps involved. Basically, you need to add an authentication token to github.com so it can authenticate you (your computer).

I recommend using your own chat/AI tool to give you instructions how to set-up git to allow you to make `commit`s and `push`. I would use the prompt below "#### My prompt" to help you find instructions that are good for you. I have added ChatGPT's directions. They look ok to me but I do not use Windows and I am native English speaker.

### ChatGPT Said

#### My prompt:

```
How to set-up git so I can do 'clone' with ssh.  I think I need to set-up PAT. Can you give me step-by-step instructions for using github.  I will need ssh because I will also make commits and push
```

#### ChatGPT's response

Nice — SSH is the best choice for cloning + pushing without typing a PAT every time. Below is a practical, copy-pasteable step-by-step guide that works on macOS, Linux, and Windows (Git Bash / WSL / PowerShell). I’ll also show common fixes and how to switch if you accidentally cloned with HTTPS.

---

# 1) Decide key type (recommended)

Use **ed25519** (modern, small, secure). If your system doesn't support it, fall back to rsa (4096).

---

# 2) Create an SSH key pair

Open a terminal (macOS / Linux / WSL / Git Bash). Replace the email with your GitHub account email.

```bash
# ed25519 (recommended)
ssh-keygen -t ed25519 -C "you@example.com"

# If ed25519 isn't supported, use RSA:
# ssh-keygen -t rsa -b 4096 -C "you@example.com"
```

When prompted:

- Save to the default file (`~/.ssh/id_ed25519`) unless you need multiple keys.
- Choose a passphrase (recommended). You can leave it empty, but passphrase adds security.

---

# 3) Start ssh-agent and add your key

macOS / Linux:

```bash
# start the agent
eval "$(ssh-agent -s)"

# add your private key
ssh-add ~/.ssh/id_ed25519
```

Windows (PowerShell / Git Bash):

- In **PowerShell** (Windows 10+), ensure the OpenSSH Authentication Agent service is running:

```powershell
# start service (requires admin once)
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent

# then add key
ssh-add ~\.ssh\id_ed25519
```

If using Git Bash, `eval "$(ssh-agent -s)"` then `ssh-add ~/.ssh/id_ed25519` should work.

---

# 4) Copy the public key to your clipboard

macOS:

```bash
pbcopy < ~/.ssh/id_ed25519.pub
```

Linux (with xclip):

```bash
xclip -sel clip < ~/.ssh/id_ed25519.pub
```

Windows (Git Bash):

```bash
cat ~/.ssh/id_ed25519.pub | clip
```

If clipboard tools are missing, just `cat ~/.ssh/id_ed25519.pub` and copy manually.

---

# 5) Add SSH key to your GitHub account

1. Sign in to GitHub.
2. Go to **Settings → SSH and GPG keys → New SSH key**.
3. Paste your public key (from clipboard), give it a descriptive title (e.g., “laptop — Oct 2025”), save.

> Note: you do **not** need a PAT to use SSH. PATs are only required for authenticated HTTPS pushes or API access.

---

# 6) Test the SSH connection

```bash
ssh -T git@github.com
```

Expected reply the first time might say something like:
`The authenticity of host 'github.com (IP)' can't be established...` — type `yes` to accept.
A successful auth response: `Hi username! You've successfully authenticated, but GitHub does not provide shell access.`

If that appears, your SSH is working.

---

# 7) Configure git (user identity)

Only need to do this once per machine (or per repo if you want different identities):

```bash
git config --global user.name "Your Name"
git.config --global user.email "you@example.com"
```

(If you use different emails per repo, run the same commands without `--global` inside that repo.)

---

# 8) Clone with SSH

On any repository page on GitHub, choose the **SSH** tab and copy the URL (looks like `git@github.com:owner/repo.git`).

```bash
git clone git@github.com:owner/repo.git
cd repo
```

Now commits and `git push`/`git pull` will use SSH authentication.

---

# 9) If you already cloned with HTTPS — switch to SSH

If you cloned via HTTPS and want to switch to SSH:

```bash
# inside the repo
git remote -v
# change origin to SSH
git remote set-url origin git@github.com:owner/repo.git
# verify
git remote -v
```

Then `git pull` / `git push` will use SSH.

---

# 10) Working with multiple SSH keys / identity per host

If you have multiple keys (work/personal), create `~/.ssh/config`:

```
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_personal
  IdentitiesOnly yes

Host github-work
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_work
  IdentitiesOnly yes
```

Then clone with the host alias for work:

```bash
git clone git@github-work:org/repo.git
```

---

# 11) Troubleshooting (common errors)

- **Permission denied (publickey)**

  - Your public key isn't added to GitHub, or you added the wrong key. Re-copy `~/.ssh/id_ed25519.pub` to GitHub.
  - ssh-agent isn't running or `ssh-add` wasn't run. Start agent and add key.
  - Wrong file permissions: ensure `~/.ssh` is `700` and private keys are `600`:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
```

- **`Agent admitted failure to sign`**

  - The ssh-agent didn't load the key; run `ssh-add ~/.ssh/id_ed25519` again.

- **Multiple keys used by ssh causing wrong key selected**

  - Use `~/.ssh/config` to force IdentityFile and `IdentitiesOnly yes`.

- **SSH works locally but git still fails**

  - Ensure `GIT_SSH_COMMAND` or other env vars aren't overriding. Check remote URL: `git remote -v`.

---

# 12) Optional: When to use a PAT

- If you prefer **HTTPS** (not SSH), when pushing you must authenticate. Since GitHub removed password auth, you must use a **Personal Access Token (PAT)** or a credential manager. PAT is **not required** when using SSH.

If you want the PAT steps, I can include them, but for SSH you do **not** need a PAT.

---

# 13) Quick checklist (copy this)

1. `ssh-keygen -t ed25519 -C "you@example.com"`
2. `eval "$(ssh-agent -s)"; ssh-add ~/.ssh/id_ed25519`
3. Copy `~/.ssh/id_ed25519.pub` → GitHub Settings → **SSH and GPG keys** → **New SSH key**
4. `ssh -T git@github.com` (confirm success)
5. `git clone git@github.com:owner/repo.git`

---

If you want, I can give exact commands tailored to your OS (macOS/Linux/Windows) and whether you want the ssh key passphrase automated via system keychain (macOS `ssh-add --apple-use-keychain` or use `ssh-add -K` on older macOS) — tell me which OS and I'll paste exact commands.
