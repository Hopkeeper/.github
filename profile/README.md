# Hopkeeper

Hopkeeper is a native app for your SSH config, keys, known hosts and tunnels, for Linux and macOS. The Linux beta is open. The macOS app comes later.

- **Lossless config editor.** Edit `~/.ssh/config` visually. Comments, blank lines and `Include` files stay exactly as they were.
- **In-process tunnels.** Run `-L`, `-R` and `-D` forwards without a Terminal window or an `ssh` process. A dropped tunnel reconnects on its own.
- **Multi-hop ProxyJump.** Chain bastions, and Hopkeeper builds the whole path itself.
- **Keys and agent.** Inspect and use Ed25519, ECDSA and RSA keys, with ssh-agent support.
- **known_hosts.** Search, review and prune it. A tunnel asks before it trusts a new server and refuses one whose key changed.
- **Version history.** Every change the app makes is saved as a version that you can compare and restore.

## Get it

**Linux:** the beta is at [hopkeeper.app](https://hopkeeper.app/), as `.deb`, `.rpm` and Flatpak packages.

**macOS:** the app comes later. It will need macOS 15 or later.

Every feature is free for the first 14 days, with no account and no payment card. After that, most of the app stays free.

## Bugs, requests and questions

Report a bug or ask for a feature in [Hopkeeper/feedback](https://github.com/Hopkeeper/feedback). Questions and ideas go to its [Discussions](https://github.com/Hopkeeper/feedback/discussions). For a security problem, follow the [security policy](https://github.com/Hopkeeper/feedback/security/policy) and do not post it in public.

## Repositories

- [feedback](https://github.com/Hopkeeper/feedback): bug reports, feature requests and questions.
- [homebrew-hopkeeper](https://github.com/Hopkeeper/homebrew-hopkeeper): the Homebrew tap for the macOS app.

## Contact

[contact@hopkeeper.app](mailto:contact@hopkeeper.app)
