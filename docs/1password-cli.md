# 1Password CLI

1Password CLI (`op`) is installed by the [Home Manager configuration](../README.md#execute-script).
The Nix configuration allows the unfree license for `1password-cli` specifically.

1. Apply the Home Manager configuration, then check the installation with `op --version`.
2. Install and unlock [1Password for Mac](https://1password.com/downloads/mac/).
3. In 1Password, open **Settings > Developer** and enable **Integrate with 1Password CLI**.
4. Run `op vault list` and approve the authentication prompt to check the integration.

See the [official setup guide](https://developer.1password.com/docs/cli/get-started/) for details.
