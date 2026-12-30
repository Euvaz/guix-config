# Guix Config

This repository declared my laptop in [GNU Guix](https://guix.gnu.org/), from the bootloader to the desktop.
I now run Artix Linux, configured in [dotfiles](https://github.com/Euvaz/dotfiles), so this configuration is no longer maintained.

The system and home environments are written in Guile Scheme, so one command applies both, and Guix can roll back a bad change.

## Highlights

- **One definition for the whole machine:** The system configuration embeds Guix Home, so packages, services, and dotfiles change together.
- **Shared base:** `guix-base.scm` holds the common defaults, and each machine inherits them and overrides only what differs.
- **Encrypted storage:** The root file system is Btrfs on LUKS.
- **Hardware support:** The [Nonguix](https://gitlab.com/nonguix/nonguix) channel supplies the Linux kernel, microcode, and wireless firmware.
  Its channel introduction and substitute signing key are declared in code.
- **Wayland desktop:** Hyprland, Waybar, Foot, Fuzzel, and PipeWire.
- **Emacs:** A modular configuration with Tree-sitter modes, Magit, and Org.

## Usage

The configuration needs the channels in `config/systems/channels.scm`.
It also contains the disk identifiers and username of my laptop, so change `config/systems/laptop.scm` before using it on another machine.

Build the system without applying it:

```shell
guix system build -L . config/systems/laptop.scm
```

Apply the system and home environments:

```shell
sudo guix system reconfigure -L . config/systems/laptop.scm
```

Return to the previous system generation:

```shell
sudo guix system roll-back
```

## Repository structure

```text
config/
├── home/              # Guix Home environment
│   ├── guix-home.scm  # Shell, audio, D-Bus, and dotfiles
│   └── services/      # Desktop packages and environment variables
└── systems/           # Guix System configurations
    ├── core/          # Channels and substitute servers
    ├── channels.scm   # Channel list for Guix
    ├── guix-base.scm  # Shared base system
    └── laptop.scm     # Laptop configuration
files/                 # Dotfiles, linked into the home directory
```
