# Hopkeeper

Hopkeeper is a native app for your SSH config, keys, known hosts and tunnels, for macOS and Linux. The beta is open on both.

- **Lossless config editor.** Edit `~/.ssh/config` visually. Comments, blank lines and `Include` files stay exactly as they were.
- **In-process tunnels.** Run `-L`, `-R` and `-D` forwards without a Terminal window or an `ssh` process. A dropped tunnel reconnects on its own.
- **Multi-hop ProxyJump.** Chain bastions, and Hopkeeper builds the whole path itself.
- **Keys and agent.** Inspect and use Ed25519, ECDSA and RSA keys, with ssh-agent support.
- **known_hosts.** Search, review and prune it. A tunnel asks before it trusts a new server and refuses one whose key changed.
- **Version history.** Every change the app makes is saved as a version that you can compare and restore.

## Get it

**macOS:** the beta is at [hopkeeper.app](https://hopkeeper.app/#mac), as a `.dmg` for macOS 15 or later. Apple has not checked the app, so macOS blocks its first start, and the website says how to open it. With Homebrew:

```sh
brew install --cask hopkeeper/hopkeeper/hopkeeper@beta
```

**Linux:** the beta is at [hopkeeper.app](https://hopkeeper.app/#linux), as `.deb`, `.rpm` and Flatpak packages.

Every feature is free for the first 14 days, with no account and no payment card. After that, most of the app stays free.

## Bugs, requests and questions

Bugs and requests are handled in public, in [Hopkeeper/feedback](https://github.com/Hopkeeper/feedback):

- [Report a bug](https://github.com/Hopkeeper/feedback/issues/new?template=bug_report.yml)
- [Ask for a feature](https://github.com/Hopkeeper/feedback/issues/new?template=feature_request.yml)
- [Ask a question or share an idea](https://github.com/Hopkeeper/feedback/discussions)

For a security problem, follow the [security policy](https://github.com/Hopkeeper/feedback/security/policy) and do not post it in public.

## Repositories

- [feedback](https://github.com/Hopkeeper/feedback): bug reports, feature requests and questions.
- [homebrew-hopkeeper](https://github.com/Hopkeeper/homebrew-hopkeeper): the Homebrew tap for the macOS app.

## Contact

For a license, a refund or anything you do not want to post in public: [contact@hopkeeper.app](mailto:contact@hopkeeper.app)
