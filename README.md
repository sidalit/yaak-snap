<div align="center">

<img src="snap/gui/yaak.png" alt="Yaak logo" width="128" />

# Yaak

**Send, organize and share API requests for REST, GraphQL, WebSocket, SSE and gRPC.**

[![yaak](https://snapcraft.io/yaak/badge.svg)](https://snapcraft.io/yaak)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64, arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Yaak](https://github.com/mountain-loop/yaak), an offline, Git friendly desktop API client with plugins, encrypted secrets and a command-line companion.

</div>

---

## Getting Started

<a href="https://snapcraft.io/yaak"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install yaak
yaak
```

The command-line client, `yaak.cli`, works with the same workspaces as the desktop application:

```bash
yaak.cli workspace list
yaak.cli send <request-id>
```

## Configure

There are no `snap set` options.

Git commits use the snap's own Git configuration, so set your identity once:

```bash
snap run --shell yaak -c 'git config --global user.name "Your Name"'
snap run --shell yaak -c 'git config --global user.email "you@example.com"'
```

Optional connections:

| Feature | Command |
| --- | --- |
| Encrypted secrets, kept in the desktop keyring | `sudo snap connect yaak:password-manager-service` |
| Git remotes over SSH with the keys in `~/.ssh` | `sudo snap connect yaak:ssh-keys` |
| Files under `/media` or `/mnt` | `sudo snap connect yaak:removable-media` |

## Limitations

- Updates come through `snap refresh yaak`.
- Host Git settings and credential helpers are not used.
- Hidden folders directly in your home directory are not accessible.
- `yaak.cli` cannot open a browser, so `auth login` prints the sign-in URL, and `agent install` writes into the snap's own home, where host coding agents do not look.

## Build

```bash
git clone https://github.com/sidalit/yaak-snap.git
cd yaak-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/yaak-snap/issues).
- **Application bugs:** [report them upstream](https://yaak.app/feedback).

## License

Snap packaging: [MIT](https://github.com/sidalit/yaak-snap/blob/main/LICENSE).
