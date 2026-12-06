# dotfiles
dotfiles

## Management by Nix

- CLI Tools

## Setup

### Required

- [Nix](https://nixos.org/download/)
- [Homebrew](https://brew.sh/)
- [ghq](https://github.com/x-motemen/ghq)

### Execute script

```sh
ghq get ei-show/dotfiles
cd $(ghq root)/ei-show/dotfiles
chmod +x install.sh
./install.sh
```

```sh
nix run ~/.config/nix#home-manager -- switch --impure --flake ~/.config/nix#"$USER"
```

### 1Password CLI

1Password CLI (`op`) is installed by the Home Manager configuration above.
The Nix configuration allows the unfree license for `1password-cli` specifically.

1. Apply the Home Manager configuration, then check the installation with `op --version`.
2. Install and unlock [1Password for Mac](https://1password.com/downloads/mac/).
3. In 1Password, open **Settings > Developer** and enable **Integrate with 1Password CLI**.
4. Run `op vault list` and approve the authentication prompt to check the integration.

See the [official setup guide](https://developer.1password.com/docs/cli/get-started/) for details.
