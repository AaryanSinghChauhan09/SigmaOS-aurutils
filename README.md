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

## Commands

`sigmaos-aurutils` — AUR helper utilities.

- `add/list/update/remove`

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector & registry
- [SigmaOS-meta](https://github.com/AaryanSinghChauhan09/SigmaOS-meta) — fleet status & agent guide
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — bootable images + installers
- [SigmaOS-pacman](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman) — declared dependency
