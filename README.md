# Desktop Workspace

Six public GNOME desktop tools in one checkout, pinned to tested commits.
Each component keeps its own repository and releases.

![Startup HUD on a full GNOME desktop](docs/images/hud-and-desktop.png)

Native GNOME demo with disposable profiles and example HUD telemetry.

![Chrome, Alacritty with tmux, VS Code and Nemo](docs/images/desktop-apps.png)

The same desktop with the HUD closed. [Screenshot details](docs/screenshots.md).

![Repository layout](docs/repositories.svg)

[PlantUML source](docs/repositories.puml).

## Setup

```sh
git clone --recurse-submodules https://github.com/Sage-Cat/desktop-workspace.git
cd desktop-workspace
npm --prefix login-hud ci
make check
make integration
```

See [dependencies and setup](https://github.com/Sage-Cat/workspace-state/blob/main/docs/reference.md#install).
Integration checks use disposable GNOME sessions, not the working desktop.

## Workspace lifecycle

The candidate includes opt-in Workspace Lifecycle Manager support in Workspace
State and Login HUD. Permanent GNOME workspace slots remain managed by Activity
Workspaces/WinCtl. Independent checkpoints and desktop profiles coordinate the
session and explicitly owned runtime units. Read the [migration and rollback
procedure](workspace-state/docs/lifecycle-manager/installation.md) before enabling
lifecycle mode.

## Install

```sh
make stage      # build the pinned public components
make install    # schedule activation at the next graphical login
```

Requires clean, initialized submodules at the recorded commits. Running
applications stay unchanged; personal profiles are not packaged.

## Documentation

- [Testing: commands, real VM cycles and coverage](docs/validation.md)
- [Updating components and publishing releases](docs/development.md)
- [Workspace usage](https://github.com/Sage-Cat/workspace-state)
- [Releases](https://github.com/Sage-Cat/desktop-workspace/releases)
