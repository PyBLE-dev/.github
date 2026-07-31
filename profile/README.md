<!-- SPDX-License-Identifier: MIT -->

<p align="center">
  <a href="https://pyble.dev">
    <img
      src="https://raw.githubusercontent.com/PyBLE-dev/.github/main/profile/assets/pyble-prompt-chip.svg"
      width="112"
      alt="PyBLE Prompt Chip logo"
    >
  </a>
</p>

<h1 align="center">PyBLE</h1>

<p align="center"><strong>Python over Bluetooth Low Energy</strong></p>

<p align="center">
  A free, MIT-licensed, tablet-first MicroPython IDE for compatible boards.
</p>

<p align="center">
  <a href="https://pyble.dev">Website</a> ·
  <a href="https://pyble.dev/flash">Firmware status</a> ·
  <a href="https://testflight.apple.com/join/yU4e8s6d">iPad beta</a> ·
  <a href="https://github.com/PyBLE-dev/PyBLE">Source</a> ·
  <a href="https://github.com/PyBLE-dev/PyBLE/tree/main/docs">Documentation</a>
</p>

<p align="center">
  <a href="https://github.com/PyBLE-dev/PyBLE/actions/workflows/ci.yml">
    <img
      src="https://github.com/PyBLE-dev/PyBLE/actions/workflows/ci.yml/badge.svg?branch=main"
      alt="PyBLE CI status"
    >
  </a>
</p>

## Build MicroPython projects without the everyday cable

PyBLE lets you edit, transfer, run, and stop MicroPython programs—and use a
live console—from a tablet over Bluetooth Low Energy. After one-time firmware
provisioning, the normal development loop needs no USB serial connection,
Wi-Fi onboarding, cloud account, or telemetry.

## One project, four connected parts

| Component                                                                              | What it provides                                                                                                                                    |
| -------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Tablet app](https://github.com/PyBLE-dev/PyBLE/tree/main/app)                         | A Flutter workspace with an editor, console, board files, and offline Blocks. The iPad beta is public; Android source and CI support are available. |
| [Agent firmware](https://github.com/PyBLE-dev/PyBLE/tree/main/firmware)                | Upstream MicroPython plus a portable BLE GATT agent for compatible boards.                                                                          |
| [PBLE/1](https://github.com/PyBLE-dev/PyBLE/blob/main/docs/specifications/protocol.md) | The open, versioned wire protocol connecting the app and board agent.                                                                               |
| [Browser installer status](https://pyble.dev/flash)                                    | Qualification state and, after the release gate opens, one-time wired provisioning for exact validated profiles.                                   |

### Capability-defined compatibility

Public v0.4.2 firmware is pending hardware-in-the-loop qualification for exactly
`esp32-4mb` and `esp32-s3-n16r8`; the S3 profile requires 16 MiB flash and
8 MiB **Octal** PSRAM. The public installer remains unavailable until both
profiles pass. ESP32-C3 has no public image. These are starting points, not a
permanent chip-family boundary. A future target becomes supported through a
maintained agent port, BLE GATT peripheral support, sufficient resources,
PBLE/1 conformance, and real-hardware validation.

## Start here

- [Check firmware qualification status](https://pyble.dev/flash). Install only
  after that page shows an active version, an exact matching profile, and an
  enabled action in desktop Chrome or Edge.
- [Join the public iPad beta](https://testflight.apple.com/join/yU4e8s6d)
  through Apple TestFlight.
- [Explore the source and build instructions](https://github.com/PyBLE-dev/PyBLE).
- [Read support and troubleshooting guidance](https://pyble.dev/support).

## Open by design

PyBLE-authored source is MIT-licensed. Development follows public
specifications, automated tests, DCO sign-off, and a clean-room contribution
boundary. PyBLE has no paid or closed feature tier.

Contributions are welcome—especially validated board ports, protocol and
transport tests, accessibility improvements, translations, and beginner
examples.

[Contributing guide](https://github.com/PyBLE-dev/PyBLE/blob/main/CONTRIBUTING.md)
· [Public roadmap](https://github.com/PyBLE-dev/PyBLE/blob/main/docs/ROADMAP.md)
· [Security policy](https://github.com/PyBLE-dev/PyBLE/blob/main/SECURITY.md)
· [Support](https://pyble.dev/support)

<p align="center">
  <strong>Independent, community-driven, and open source.</strong>
</p>
