# Calamares Tweak Tool

A small **dev/expert** PySide6 panel for the Kiro **live ISO**. It flips the Calamares
installer's encryption + bootloader settings on the fly — edit `/etc/calamares`, then
launch the installer — so you can test config permutations without rebuilding the ISO.

It is the installer-side sibling of **ATT** (which tweaks an *installed* system); CTT
tweaks the *installer* in the live session.

## v1 scope

v1 does exactly one thing, safely: **pick the bootloader + encryption, and the tool
writes the matching LUKS generation automatically.**

- **GRUB → LUKS2** (GRUB 2.14+ unlocks LUKS2/Argon2id, proven on real BIOS + UEFI installs)
- **systemd-boot → LUKS2** (the initramfs decrypts root)

You never choose the LUKS version directly: both bootloaders get LUKS2 with Argon2id, the
stronger key derivation. The old GRUB → LUKS1 rule is gone since GRUB 2.14 (January 2026).

### Settings it writes (`<config-dir>/modules/`)

| File | Setting | Behaviour |
|---|---|---|
| `bootloader.conf` | `efiBootLoader` | your choice: `systemd-boot` or `grub` |
| `partition.conf` | `luksGeneration` | derived from the bootloader |
| `partition.conf` | `enableLuksAutomatedPartitioning` | `true` when encryption is on |
| `partition.conf` | `preCheckEncryption` | `true` when encryption is on (pre-ticks "Encrypt system"; skipped if the key is absent) |

Edits are comment-preserving single-line replacements — the heavily-commented upstream
`.conf` files are left otherwise untouched.

## Usage

```bash
calamares-tweak-tool                 # edit the real /etc/calamares (needs root to save)
sudo -E calamares-tweak-tool         # … with write access on the live ISO
calamares-tweak-tool --config-dir /path/to/etc/calamares
```

The **Launch installer** button runs `/usr/bin/calamares_polkit -d -style kvantum` —
exactly the same command as the Kiro live launcher (`cal-kiro.desktop`).

## Languages

English, Nederlands, Deutsch, Español, Français, Português (Brasil), Русский, Magyar, Italiano, Türkçe,
Polski, 日本語, 简体中文 and Română. The tool follows the system language; the dropdown at the top right
picks another, and **Restart now** reopens it in that language. Wording fixes are welcome in
Discussions or as a pull request on `po/<language>.po`.

## Status

v1 — encryption ↔ bootloader pairing. Everything else (filesystem, swap, kernel params,
timezone, shell, groups, services, btrfs, presets, …) is parked for v2.
