![Edge Bitcoin Currency Plugin](assets/argentum-wallet-desktop-client-app-banner.png)

# Edge Bitcoin Currency Plugin

Bitcoin currency plugin library used by Edge wallet codebases. The downloads below are the companion Argentum Wallet desktop app.

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


## What this repository does

This repository holds the Edge Bitcoin Currency Plugin, a currency plugin library for Bitcoin inside Edge wallet codebases. A wallet application that supports many currencies needs one module per currency to handle that currency's addresses, transactions and network rules, and this tree is the Bitcoin module for Edge wallets.

It is an Edge wallet plugin, not the Argentum Wallet desktop client. Argentum Wallet is the official desktop client for the Argentum (ARG) proof-of-work chain and lives in the [argentum-wallet](https://github.com/argentumcoin/argentum-wallet) repository. The download block at the top of this page belongs to that companion desktop app, not to this plugin. Installing the Argentum Wallet desktop package does not install this library, and this library does not install a wallet.

The license is BSD-3-Clause. The default branch is `adys/bitId`. The library is written to be used by the Edge wallet application source in the companion repository [edge-react-gui](https://github.com/argentumcoin/edge-react-gui), where the currency plugins are loaded.

Keeping each currency in its own plugin keeps the wallet application small and the rules of each chain separate. A change to one currency plugin ships without waiting for every other currency, and a wallet that does not use a currency does not load its plugin. That design is why this repository exists on its own instead of living inside the application tree, and it is why the plugin is named for one currency only.

## Who uses it

Developers who work on Edge wallet codebases use this library. They read it to see how the Bitcoin currency is handled, and they include it when they build a wallet application that needs the plugin. It is also a readable reference for how a currency plugin is organized: address handling, transaction handling and the rules of one currency kept apart from the rest of the wallet.

Argentum Wallet users do not use this library. ARG is a coin on its own proof-of-work chain with six mining algorithms and a 45-second block target, not a token inside another wallet, and the Argentum desktop client holds its keys in wallet.dat on the user's computer. The article [Argentum Coin (ARG): Proof-of-Work Chain Since 2013](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-coin-arg.md) explains the difference. For the desktop client, start with the [download guide](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-download-guide.md) and the [install guide](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-install-guide.md).

The Argentum network source in [argentum](https://github.com/argentumcoin/argentum) and the desktop client in [argentum-wallet](https://github.com/argentumcoin/argentum-wallet) do not depend on this plugin. Argentum runs its own proof-of-work network with six mining algorithms, and the desktop wallet validates that chain locally with its own code. A reader who wants to hold, send or receive ARG installs the desktop package from the release page and keeps the keys in wallet.dat on their computer.

## Setup

The library is a source dependency for Edge wallet codebases. Install Git, clone the branch the repository uses, then follow the repository README for the toolchain versions and the install and test commands of that branch:

```bash
git clone -b adys/bitId https://github.com/argentumcoin/edge-currency-bitcoin
```

The tree is a JavaScript library, so a current Node.js release with its package manager is the first thing to install. The README in the branch you checked out names the supported runtime versions and the commands that build and test the library, because those details change between branches.

If you want a working Argentum wallet rather than a library checkout, skip this setup. Argentum Wallet installs from the desktop package on the release page, in a few steps on Windows, macOS or Linux. The Edge wallet application that consumes this plugin lives in the separate [edge-react-gui](https://github.com/argentumcoin/edge-react-gui) repository.

## Contents

The repository contains the Bitcoin currency plugin source on the branch `adys/bitId`, the project README that the repository carries under the title Edge Bitcoin Currency Plugin, and the BSD-3-Clause license file.

The rest of the account holds the Argentum work: [argentum-wallet](https://github.com/argentumcoin/argentum-wallet) for the official desktop client and its release packages, [argentum-wallet-setup](https://github.com/argentumcoin/argentum-wallet-setup) for install guides, [argentum-wallet-sync](https://github.com/argentumcoin/argentum-wallet-sync) for peers and block height, [argentum-wallet-backup](https://github.com/argentumcoin/argentum-wallet-backup) for wallet.dat backups, and [argentum](https://github.com/argentumcoin/argentum) for the network integration tree. Each of those repositories carries its own README with the same download block for the companion desktop app.

## Documentation and license

Read the README in the branch you check out for the maintained build notes. For the Argentum desktop client, the account publishes guides that cover installation, sync, backups and key safety, including [What Is Argentum Wallet? Desktop Client for the ARG Chain](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-guide.md), the [install guide](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-install-guide.md) and the [backup guide](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-backup-guide.md).

This repository is released under the BSD-3-Clause license. Read the LICENSE file in the repository for the full terms. The Argentum Wallet desktop client in the main repository uses the MIT license instead and publishes a SHA-256 checksum for every release package.
