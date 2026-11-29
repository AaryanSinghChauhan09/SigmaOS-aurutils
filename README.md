# SigmaOS-aurutils

AUR helper utilities for SigmaOS, inspired by Arch Linux `aurutils`.

## Overview

`sigmaos-aurutils` provides utilities for working with the Arch User Repository (AUR), including dependency resolution and package building. It wraps common AUR operations with SigmaOS-native tracking and solver integration.

## Features

- **AUR search**: Query the AUR for packages
- **Dependency resolution**: Resolve AUR package dependencies recursively
- **Batch operations**: Install multiple AUR packages efficiently
- **Git integration**: Clone and update AUR repositories
- **Solver tracking**: Integrates with SigmaOS pkg-solver for dependency management

## Installation

```bash
./tools-sigmaos.sh install
```

## Usage

```bash
# Search AUR
sigmaos-aurutils search <query>

# Install AUR package
sigmaos-aurutils install <package>

# Update all AUR packages
sigmaos-aurutils -Su

# List installed AUR packages
sigmaos-aurutils -Qm
```

## Commands

| Command | Description |
|---------|-------------|
| `-Ss` | Search AUR |
| `-S` | Install from AUR |
| `-Su` | Update AUR packages |
| `-Qm` | List AUR packages |
| `-Rns` | Remove AUR package |

## See Also

- [SigmaOS-yay](https://github.com/AaryanSinghChauhan09/SigmaOS-yay) - AUR helper (yay/paru-style)
- [SigmaOS-pacman](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman) - Pacman wrapper
- [SigmaOS-makepkg](https://github.com/AaryanSinghChauhan09/SigmaOS-makepkg) - Package builder
- [SigmaOS-pkg-solver](https://github.com/AaryanSinghChauhan09/SigmaOS-pkg-solver) - Package solver
