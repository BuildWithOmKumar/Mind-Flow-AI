# Mind Flow AI

**Speak naturally. Type effortlessly.**

An Android keyboard customization project maintained by **BuildWithOmKumar**.

![Version](https://img.shields.io/badge/version-0.19-blue) ![Android](https://img.shields.io/badge/platform-Android-3DDC84) ![OTP](https://img.shields.io/badge/OTP-device%20validation%20pending-orange)

## Core features

- **Smart dictation:** conservative AI cleanup, grammar, punctuation and explicit self-corrections.
- **Multilingual dictation:** Hindi, Hinglish and Indian English cleanup without forced translation.
- **Native screenshot paste:** one-tap screenshot suggestions, with optional clipboard history.
- **Smart clipboard:** control screenshot retention without removing regular clipboard entries.
- **Automatic OTP suggestions:** native Android autofill integration; validation of the new candidate is pending.

## Customization

Keyboard styles (Samsung-inspired, Apple-inspired and Default), AMOLED Dark and Light, glass-inspired color modes, font preview grid and adaptive launcher icon.

## Device status

The maintainer reports that v0.18 works on their Android device except for automatic OTP suggestions. Version 0.19 is a targeted OTP repair candidate; it has passed static regression and signature checks, not device acceptance yet. The existing speech recognition engine has not been retrained. The glass effect and alternative typefaces are approximations.

## Release information

Current signed private handoff: v0.19. See [OTP repair notes](docs/OTP.md) and [checksums](SHA256SUMS.txt). No public APK has been uploaded. This repository currently contains documentation and incremental dictation material, not complete buildable source for the entire modified keyboard. A public release requires corresponding patch source and redistribution authorization for the underlying proprietary binary.

## Technology and licensing

Keyboard baseline: Google Keyboard (Gboard). Independently maintained by BuildWithOmKumar. See [third-party notices](NOTICE.md) for applicable attribution and licensing.
