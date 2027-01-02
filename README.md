# Bayun Dev

Early versions of the [Bayun](https://github.com/getbayun/bayun) app for Android. They come out by themselves after changes in the code, so they are often new and can have errors. For now this is the app to take if you want to read: the stable one in [its releases](https://github.com/getbayun/bayun/releases) is older and can't open comics yet.

Bayun Dev is a separate app. It installs next to Bayun, with its own icon and settings, and doesn't touch the stable one.

## Install

1. Download the APK from the [latest release](https://github.com/getbayun/bayun-dev/releases/latest). Most phones need the one with `arm64-v8a` in its name.
2. Open the file and allow the installation. Newer phones can also ask you to allow apps from unregistered developers in the developer options.
3. Connect the app to your server, just like the stable one. Your reading progress is on the server, so both apps show the same.

After that the app finds new versions itself, in its settings under **Updates**.

An early version can need a server built from the newest code. Then the app tells you to update the server first.

Every package is signed with a certificate that has this SHA-256 fingerprint:

```
D5:1E:65:7F:72:35:47:09:2D:4E:C9:40:01:C8:60:3E:23:DE:60:AA:A7:69:A5:74:38:F3:6B:9E:A4:68:09:8B
```

## Report a problem

Open an [issue in the main repository](https://github.com/getbayun/bayun/issues) and give the whole version, such as `0.1.2-dev.7`.

## How it works

This repository has no code of the app, only the workflow that releases it. [getbayun/bayun](https://github.com/getbayun/bayun) starts it when all checks of a change in `main` have passed, and a schedule starts it every hour in case that fails. When the app has changed, it builds, signs and publishes a new version. The decisions are in [ADR-0094](https://github.com/getbayun/adr/blob/main/decisions/0094-bayun-dev.md) and [ADR-0100](https://github.com/getbayun/adr/blob/main/decisions/0100-start-of-early-versions.md).

In `0.1.2-dev.7`, the last number is the count of changes since the last stable version. Numbers can be missing.

GitHub turns the schedule off after 60 days without activity in this repository. The Actions tab then has a button that turns it on again.

## License

[MPL-2.0](LICENSE). The app has its own licenses, see [LICENSING.md](https://github.com/getbayun/bayun/blob/main/LICENSING.md).
