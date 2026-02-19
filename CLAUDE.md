# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a tmux configuration repository managed with [TPM (Tmux Plugin Manager)](https://github.com/tmux-plugins/tpm).

## Structure

- `tmux.conf` — main tmux configuration file
- `plugins/tpm/` — TPM plugin manager (submodule/install)

## Plugin Management

Plugins are listed in `tmux.conf` with `set -g @plugin '...'`. TPM handles installation/removal.

Key TPM keybindings (inside tmux):
- `prefix + I` — install plugins listed in `tmux.conf`
- `prefix + U` — update plugins
- `prefix + alt + u` — remove plugins not in `tmux.conf`

Or via CLI:
```sh
~/.config/tmux/plugins/tpm/bin/install_plugins
~/.config/tmux/plugins/tpm/bin/update_plugins all
~/.config/tmux/plugins/tpm/bin/clean_plugins
```

## Applying Changes

Reload the config without restarting tmux:
```sh
tmux source ~/.config/tmux/tmux.conf
```
