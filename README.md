# Knuckey Rover — Rebuild

A clean rebuild of the rover Raspberry Pi, ditching the fragile hotspot (hostapd/dnsmasq)
setup that made SSH unreliable. New approach, in one sentence:

> The Pi joins your home Wi-Fi directly with SSH enabled **from first boot** (baked into the SD
> card with Raspberry Pi Imager), your desktop talks to it directly, and Claude Code runs on both
> your control computer and the Pi — coordinating through this shared git repo.

No ethernet cable, no jump host, no custom access point. If you ever need a field/portable mode
later, we add it cleanly with NetworkManager — see [SETUP.md](SETUP.md).

- **Full step-by-step:** [SETUP.md](SETUP.md) — flash the SD, first boot, SSH from the desktop,
  install Claude Code on the Pi.
- **Secrets** (Wi-Fi password, Pi password) go in `credentials.local.md`, which is **gitignored** —
  never commit them. Template: `credentials.example.md`.

---

## ▶ Get Claude Code running on Windows (your control computer)

Open **PowerShell** and run:

```powershell
irm https://claude.ai/install.ps1 | iex
```

Prefer Command Prompt (CMD)?

```batch
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

Or via npm (needs Node.js 18+ from <https://nodejs.org>):

```powershell
npm install -g @anthropic-ai/claude-code
```

Notes:
- Native Windows is **fully supported — no WSL required**. No Administrator needed.
- [Git for Windows](https://git-scm.com/download/win) is optional but recommended (gives Claude
  Code a real Bash shell + `git`).

**Start it and log in:**

```powershell
claude
```

A browser window opens to sign in — use your Claude (Pro/Max/Team) or Anthropic Console account.
Credentials are saved and persist; use `/login` inside a session to re-auth later.

**Then grab this repo and start working:**

```powershell
git clone https://github.com/alexguymcintosh/rover-rebuild.git
cd rover-rebuild
claude
```

---

## Install Claude Code on the Pi (Ubuntu, arm64)

So Claude can run on the rover itself:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

(or npm: install Node 18+, then `npm install -g @anthropic-ai/claude-code`). Run `claude`, copy the
login URL to any browser to approve. Runs fine on the Pi 5 (Linux arm64). Details in
[SETUP.md](SETUP.md) step 4.

---

## How the pieces talk

```
[ Windows control PC ]        [ your desktop ]            [ Raspberry Pi "roverpi" ]
   Claude Code            \       Claude Code        /      Claude Code + ROS2
        \                  \          |             /            /
         \------------------ this shared git repo (GitHub) ------/
                    everyone commits + pulls; the repo is the single source of truth
```
