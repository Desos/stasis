> [!NOTE] I no longer use Arch Linux and can’t actively maintain this package. If you’d like to take over `stasis` and `stasis-git`, please let me know and I’ll transfer ownership.

> [!WARNING]
>
> **Rewrite Notice (Non-Breaking for Most Users)**
>
> Stasis has undergone a **full internal rewrite** and now operates as a **fully event-driven idle manager**.
>
> - 🧠 **No more internal polling loops** — all behavior is driven by explicit events and state transitions
> - 🔄 **Configuration changes are minimal**
>   - A **built-in config converter** automatically migrates existing configs to the final format
> - 🎵 **`media-bridge` is no longer used**
>   - It can be safely removed from your system
>   - New installs will **no longer install or depend on media-bridge**
>
> While this is a major internal change, **most users should not experience breaking behavior**. Please report any issues — especially around edge-case configurations — as the new engine settles.

------------------------------------------------------------------------

# Features

Stasis is not a simple timer-based screen locker.It is a **context-aware, event-driven idle manager** built around explicit state and decisions.

- 🧠 Smart idle detection with sequential, configurable timeouts
- 🎵 Media-aware idle handling
  - Optional audio-based detection
  - Differentiates active, paused, and muted streams
- 🌐 Per-tab browser media detection
  - Built-in and event-driven
  - No browser extensions required
- 🚫 Application-specific inhibitors
  - Prevent idle when selected apps are running
  - Regex-based matching supported
- ⏸️ Wayland idle inhibitor support
  - Honors compositor and application inhibitors
- 🛌 Laptop-aware power handling
  - Optional D-Bus integration for lid events and suspend/resume
- ⚙️ Flexible action plans
  - Startup steps, sequential steps, instant actions, resume hooks
- 🔁 Manual idle inhibition
  - Toggle idle on/off via CLI or status bars (Waybar-friendly)
- 📝 Clean configuration
  - Uses the expressive [RUNE](https://github.com/saltnpepper97/rune-cfg) configuration language
- ⚡ Live reload
  - Reload configuration without restarting the daemon
- 📜 Structured logging
  - Powered by [eventline](https://github.com/saltnpepper97/eventline) for journaling and traceable logs

------------------------------------------------------------------------

# Architecture

Stasis is built around a deterministic, event-driven state machine.

There are no hidden timers, background polling loops, or implicit behavior.

```
External signals
  ↓
Event (pure data)
  ↓
Manager (decision logic)
  ↓
State (authoritative)
  ↓
Actions (declarative)
  ↓
Services (side effects)
```

Design principles:

- State is authoritative
- Events are pure data
- Managers decide, services act
- Side effects are isolated
- Data flows strictly forward

------------------------------------------------------------------------

# Installation

## Arch Linux (AUR)

```
yay -S stasis
yay -S stasis-git
```

## Nix / NixOS (Flakes)

```
nix build 'github:saltnpepper97/stasis#stasis'
```

## From Source

Dependencies:

- rust / cargo
- wayland (for native input detection)
- dbus (optional, for lid events and suspend/resume handling)
- libnotify (optional, for desktop notifications)
- pulseaudio or pipewire-pulse (optional, for audio/media detection)

Build & install:

```
git clone https://github.com/saltnpepper97/stasis
cd stasis
cargo build --release --locked
sudo install -Dm755 target/release/stasis /usr/local/bin/stasis
```

------------------------------------------------------------------------

# Quick Start

Start the daemon:

```
stasis
```

Full quick start guide, configuration examples, and documentation:https://saltnpepper97.github.io/stasis-site/

------------------------------------------------------------------------

# CLI Usage

```
stasis info [--json]
stasis pause [for <duration> | until <time>]
stasis resume
stasis toggle-inhibit
stasis trigger <step|all>
stasis list actions
stasis list profiles
stasis profile <name|none>
stasis reload
stasis stop
```

------------------------------------------------------------------------

# Compositor Support

Stasis integrates with each compositor’s available IPC and standard Wayland protocols.

| Compositor        | Support Status | Notes                        |
| ----------------- | -------------- | ---------------------------- |
| **Niri**          | ✅ Full Support | Tested and working perfectly |
| **Hyprland**      | ✅ Full Support | Native IPC integration       |
| **labwc**         | ⚠️ Limited     | Process-based fallback       |
| **River**         | ⚠️ Limited     | Process-based fallback       |
| **Your Favorite** | 🤝 PRs Welcome  | Help us expand support       |


## River & labwc Notes

These compositors have IPC limitations that affect window enumeration.

- Stasis falls back to process-based detection
- Regex patterns may need adjustment
- Enable verbose logging to inspect detected applications

------------------------------------------------------------------------

# Contributing

Thank you for helping improve Stasis!

Guidelines:

1.  Bug reports and feature requests must start as issues
2.  Packaging and compositor support PRs are welcome directly
3.  Other changes should be discussed before submission

------------------------------------------------------------------------

# ❤️ Support Development

If you find this project useful, consider sponsoring its development.

GitHub Sponsors helps ensure continued maintenance, faster bug fixes, and long-term improvements.

➡ https://github.com/sponsors/saltnpepper97

------------------------------------------------------------------------

# License

Released under the MIT License.

------------------------------------------------------------------------
