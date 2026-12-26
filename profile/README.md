# Hopkeeper

Hopkeeper is a native app for your SSH config, keys, known hosts and tunnels. It runs on macOS 15 or later and on Linux, and it is in beta.

- **Lossless config editor.** Edit `~/.ssh/config` visually. Comments, blank lines and `Include` files stay exactly as they were.
- **In-process tunnels.** Run `-L`, `-R` and `-D` forwards without a Terminal window or an `ssh` process. A dropped tunnel reconnects on its own.
- **Multi-hop ProxyJump.** Chain bastions, and Hopkeeper builds the whole path itself.
- **Keys and agent.** Inspect and use Ed25519, ECDSA and RSA keys, with ssh-agent support.
- **known_hosts.** Search, review and prune it. A tunnel asks before it trusts a new server and refuses one whose key changed.
- **Version history.** Every change the app makes is saved as a version that you can compare and restore.

## Get it

**Linux:** `.deb`, `.rpm` and Flatpak packages are at [hopkeeper.app](https://hopkeeper.app/).

**Mac:**

```sh
brew install --cask hopkeeper/hopkeeper/hopkeeper@beta
```

Every feature is free for the first 14 days, with no account and no payment card. After that, most of the app stays free.

## Repositories

- [homebrew-hopkeeper](https://github.com/Hopkeeper/homebrew-hopkeeper): the Homebrew tap for the Mac app.

## Contact

[contact@hopkeeper.app](mailto:contact@hopkeeper.app)
