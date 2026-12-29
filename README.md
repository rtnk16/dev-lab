# dev-lab

[日本語](README_jp.md)

A personal workspace for learning, experimentation, and development.

## Contents

### Where to Start

Every learning note opens with a short summary, so you can read only that part first and decide whether to go deeper.

| What you want | Read in this order |
| --- | --- |
| Use AI coding agents well | [AI agent architecture](learning/ai/agent_architecture.md) |
| Run an LLM on your own machine | [Local LLM inference environments](learning/ai/local_llm_environment.md), sections 1–3, then 11 and 12 |
| Get the big picture of robots and AI | [Physical AI overview](learning/ai/physical_ai_overview.md) |
| Connect sensors or devices to a Jetson | [Jetson AGX Orin peripherals](learning/embedded/jetson_agx_orin_peripherals.md) → the note for your interface |
| Enable pins or a camera on a Jetson | [Device tree and overlays](learning/embedded/device_tree.md) → [MIPI CSI-2](learning/embedded/mipi_csi.md) for cameras |

### AI Learning Guides

- [Local LLM inference environments](learning/ai/local_llm_environment.md) ([日本語](learning/ai/local_llm_environment_jp.md)) — GPU/VRAM/bandwidth, RTX and DGX examples, inference engines, open-weight models, and setup examples.
- [AI agent architecture](learning/ai/agent_architecture.md) ([日本語](learning/ai/agent_architecture_jp.md)) — an overview diagram followed by components, execution environments, I/O, and customization mechanisms; diagrams are embedded Mermaid.
- [Physical AI overview](learning/ai/physical_ai_overview.md) ([日本語](learning/ai/physical_ai_overview_jp.md)) — the perception, planning, and control loop, and where VLA models, world models, sim-to-real transfer, training data, and edge computers such as Jetson fit.

### Embedded Learning Guides

- [Jetson AGX Orin peripherals](learning/embedded/jetson_agx_orin_peripherals.md) ([日本語](learning/embedded/jetson_agx_orin_peripherals_jp.md)) — module interfaces, Developer Kit connectors, and the Linux driver and user-space access for GPIO, UART, I2C, SPI, CAN, PWM, audio, USB, PCIe, Ethernet, cameras, display, and storage.
- [I2C](learning/embedded/i2c.md) ([日本語](learning/embedded/i2c_jp.md)) — START/STOP, addressing, ACK, pull-ups, speed modes, and `i2c-dev` usage.
- [SPI](learning/embedded/spi.md) ([日本語](learning/embedded/spi_jp.md)) — shift-register transfers, the four clock modes, chip selects, and `spidev` usage.
- [UART](learning/embedded/uart.md) ([日本語](learning/embedded/uart_jp.md)) — frame format, baud rate tolerance, flow control, RS-232/RS-485, and `termios` usage.
- [USB](learning/embedded/usb.md) ([日本語](learning/embedded/usb_jp.md)) — USB 2.0/3.x/Type-C pins, CC detection, enumeration, descriptors, transfer types, and host/device mode on Jetson.
- [MIPI CSI-2](learning/embedded/mipi_csi.md) ([日本語](learning/embedded/mipi_csi_jp.md)) — camera connector pins, D-PHY/C-PHY, CSI-2 packets, bandwidth, and camera bring-up on Jetson.
- [Device tree and overlays](learning/embedded/device_tree.md) ([日本語](learning/embedded/device_tree_jp.md)) — DTS/DTB/DTBO, `dtc`, how Jetson applies overlays at boot, writing overlays for `jetson-io`, and the link to PWM and camera settings.

### Projects

- [BLOCKWAVE](projects/blockwave/README.md) ([日本語](projects/blockwave/README_jp.md)) — a TypeScript falling-block puzzle game for the browser and terminal, with a shared engine, touch controls, and automated tests.

## Repository Rules

- [Repository rules](CLAUDE.md) ([日本語](CLAUDE_jp.md)) — Claude Code loads `CLAUDE.md` automatically. This repository is configured for Claude Code only.
- The `codex` branch keeps the earlier Codex and Copilot layout (`AGENTS.md`, `.github/copilot-instructions.md`, `.agents/skills/`).

## Using Claude Code

- Shared settings live in `.claude/settings.json`: read-only Git and validation commands are pre-allowed, and a `Stop` hook runs the documentation check when Claude finishes a turn.
- Put personal overrides in `.claude/settings.local.json` or `CLAUDE.local.md`; both are ignored by Git.

## Validation

- Prerequisite: Python 3.9 or later and Git.
- Check documentation pairs and links:

  ```bash
  python3 scripts/check_docs.py
  ```

  Expected result: `check_docs: OK` and exit code 0. Problems are listed with exit code 1.
- Before a pull request, also check that each changed document's language pair changed:

  ```bash
  python3 scripts/check_docs.py --base origin/main
  ```

- GitHub Actions runs the same checks on pushes and pull requests (`.github/workflows/checks.yml`). The BLOCKWAVE tests and build run only when `projects/blockwave/` or the workflow file changes; otherwise that job is skipped.

## Directory Structure

```text
dev-lab/
├── .claude/              Claude Code settings
├── .github/workflows/    GitHub Actions checks
├── learning/<topic>/     Learning notes, one English/Japanese pair per subject
├── projects/<name>/      Applications, each with its own README pair
├── scripts/              Repository tools such as check_docs.py
├── CLAUDE.md             Repository rules (Japanese: CLAUDE_jp.md)
└── README.md             This file (Japanese: README_jp.md)
```

- Naming and placement rules are in [Layout](CLAUDE.md#layout).
