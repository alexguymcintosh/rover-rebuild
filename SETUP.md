# Setup — Pi rebuild from a fresh SD card

Goal: a Pi that boots straight onto your home Wi-Fi with SSH already on, reachable from your
desktop in one command. The trick is to bake the config into the SD card **before** first boot
with Raspberry Pi Imager, so there's no fiddling on the Pi afterward.

Real values (Wi-Fi password, Pi password) are in `credentials.local.md` (gitignored). The steps
below use placeholders — fill in your own.

---

## What you need
- A microSD card (16 GB minimum, 32 GB+ recommended) — this **erases** the old setup.
- A computer with an SD slot to flash it (your borrowed Windows PC).
- Raspberry Pi Imager: <https://www.raspberrypi.com/software/>

---

## Step 1 — Flash the SD with Raspberry Pi Imager (on the Windows PC)

1. Install and open **Raspberry Pi Imager**.
2. Insert the SD card.
3. Choose:
   - **Device:** Raspberry Pi 5
   - **Operating System:** *Ubuntu Server 24.04 LTS (64-bit)*
     (Other general-purpose OS → Ubuntu). This matches ROS 2 Jazzy.
     *(Alternative: Raspberry Pi OS Lite (64-bit) if you'd rather — both work.)*
   - **Storage:** your SD card.
4. Click **Next → Edit Settings** (the OS customisation dialog) and set:
   - **Hostname:** `roverpi`
   - **Enable SSH** → *Use password authentication* (or paste your SSH **public key** — more secure,
     and means no password prompts).
   - **Username:** `rover`   **Password:** *(set it — record the real value in `credentials.local.md`, not here)*
   - **Configure wireless LAN:**
     - **SSID:** `<YOUR_HOME_WIFI_SSID>`
     - **Password:** `<YOUR_HOME_WIFI_PASSWORD>`
     - **Wireless LAN country:** **`AU`**  ← *important: this unlocks 5 GHz Wi-Fi. The old Pi
       couldn't even see the network because this was unset.*
   - **Locale:** timezone `Australia/...`, keyboard as you like.
5. **Save → Write.** Let it write and verify, then eject.

> Why this fixes everything: SSH is on at first boot, the Pi joins your Wi-Fi by itself, and the
> Wi-Fi country is set — the three things that bit us on the old build.

---

## Step 2 — First boot
1. Put the SD in the Pi and power it on.
2. Wait — the **first** boot is slow (filesystem expand + cloud-init applies your settings); give it
   **2–3 minutes**. After that it's on your Wi-Fi with SSH listening.

---

## Step 3 — Connect from your DESKTOP (no laptop, no cable)
On the desktop, on the same home Wi-Fi:

```bash
ssh rover@roverpi.local
```

If `roverpi.local` doesn't resolve, find the Pi's IP in your **router's device list** (look for
`roverpi`) and use it:

```bash
ssh rover@10.0.0.XXX
```

First time: type `yes` to trust the host, then the `rover` password (or none, if you used a key).

Make `roverpi.local` reliable from then on:

```bash
sudo apt update && sudo apt install -y avahi-daemon
```

---

## Step 4 — Install Claude Code on the Pi

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

(or npm: `curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash - && sudo apt install -y nodejs`,
then `npm install -g @anthropic-ai/claude-code`).

Start and authenticate (headless-friendly):

```bash
claude
```

It prints a login URL — open it in a browser on your desktop or phone, approve, and the Pi picks it
up. Credentials save to `~/.claude`.

---

## Step 5 — Clone this repo on the Pi and work the shared loop

```bash
git clone https://github.com/alexguymcintosh/rover-rebuild.git
cd rover-rebuild
claude
```

Workflow: the Pi session and the desktop/Windows session both edit this repo, commit, and push;
the others pull. The repo is the single source of truth (one short `COMMS.md`-style note per
decision keeps it clean).

---

## Step 6 — Rebuild the rover software (later, once the Pi is reachable)
Placeholder for the ROS 2 Jazzy stack (workspace, bridge node to the ESP32 on `/dev/ttyUSB0`,
teleop). We'll plan this step properly once you can `ssh` in — it's much easier to write with a
working shell.

---

## Network notes
- **Default (this guide):** client mode on home Wi-Fi — simple, reliable, and your desktop reaches
  the Pi directly. This is all you need at home.
- **Field / portable later (optional):** if you need the rover with no router around, add a hotspot
  using **NetworkManager** (`sudo nmcli device wifi hotspot ssid <name> password <pw>`), which is
  far less fragile than the old hostapd/dnsmasq stack. Don't bother until you actually need it.
