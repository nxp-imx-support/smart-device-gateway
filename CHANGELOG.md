# Changelog

All notable changes to smart-device-gateway will be documented in this file.

## [1.0.7] - 2026-11-20 (Q4 2026)

**BSP Version Compatibility:** LF6.18.54_2.2.0

### Added
- **espeak-ng installer script** - Renamed installer to avoid conflicts with demo installation script

### Changed
- **Token parameter update** - Replaced `generate_max_tokens` with `max_completion_tokens` for connector compatibility
- **Temperature adjustment** - Updated model temperature parameter to 0.1 for improved response consistency
- **STT short-segment handling** - Improved speech-to-text handling for short audio segments and stream completion signaling

### Fixed
- **AAF connector cleanup** - Fixed cleanup to restart systemd service on exit, ensuring other demos (VLM Edge Studio, LLM Edge Studio) can use the connector after Smart Device Gateway terminates
- **URL display issue** - Fixed URL parsing and parameter configuration for proper LLM output display
- **GoPoint provisioning failure** - Resolved provisioning failures when launched from GoPoint interface
- **espeak-ng installer references** - Updated installer references and removed obsolete model_tokenizer_path reference

### Known Issues
- **Ara240 with FRDM i.MX 8M Plus boot failures** - FRDM i.MX 8M Plus Ara240 initialization may fail or freeze the boot-up process if PCIe ASPM is not disabled. *Workaround:* Install Q4 BSP 6.18.54_2.2.0, stop at U-Boot, append `pcie_aspm=off` to `mmcargs`, save with `saveenv`, and continue boot.
- **FRDM i.MX 8MP, FRDM i.MX 95, and FRDM i.MX 95 Pro freeze after firmware upgrade** - After updating ARA240 firmware and rebooting, the board freezes during boot. *Workaround:* Power-cycle the board after firmware upgrade.

## [1.0.3] - 2026-09-01 (Q3 2026)

**BSP Version Compatibility:** LF6.18.37_2.1.0

### Added
- **SBOM** - Software Bill of Materials added for Q3 release

### Changed
- **README format** - Updated to meet Application Code Hub format requirements

### Known Issues
- **Ara240 with FRDM i.MX 8M Plus boot failures** - FRDM i.MX 8M Plus Ara240 initialization may fail or freeze the boot-up process if PCIe ASPM is not disabled. *Workaround:* Install Q3 BSP 6.18.37_2.1.0, stop at U-Boot, append `pcie_aspm=off` to `mmcargs`, save with `saveenv`, and continue boot.
- **FRDM i.MX 8MP, FRDM i.MX 95, and FRDM i.MX 95 Pro freeze after firmware upgrade** - After updating ARA240 firmware and rebooting, the board freezes during boot. *Workaround:* Power-cycle the board after firmware upgrade.

## [1.0.0] - 2026-04-30 (Q2 2026)

**BSP Version Compatibility:** LF6.18.20_2.0.0

### Added
- **Initial release** - Smart Device Gateway on Application Code Hub
- **Centralized AI server architecture** - Transform everyday devices into intelligent voice assistants
- **Voice-enabled endpoint support** - Natural language voice interaction
- **RAG database integration** - Per-device retrieval-augmented generation
- **Qwen 2.5-7B model acceleration** - Ara240 DNPU acceleration support
- **Speech-to-text (STT) and text-to-speech (TTS) pipeline** - Complete voice processing pipeline
- **Multi-device support** - Independent context management per device
- **Push-to-talk client application** - Cross-platform client for PC (macOS, Linux, Windows)
- **Generic device manuals** - BrewMaster Pro and Universal Oven documentation

---

## Version History Summary

| Version | Release Date | Quarter  | BSP Version      |
|---------|--------------|----------|------------------|
| 1.0.0   | 2026-04-30   | Q2 2026  | LF6.18.20_2.0.0  |
| 1.0.3   | 2026-09-01   | Q3 2026  | LF6.18.37_2.1.0  |
| 1.0.7   | 2026-11-20   | Q4 2026  | LF6.18.54_2.2.0  |

## Links

- [NXP i.MX Software](https://www.nxp.com/design/design-center/software/embedded-software/i-mx-software/embedded-linux-for-i-mx-applications-processors:IMXLINUX)
- [GoPoint for i.MX](https://www.nxp.com/design/design-center/software/i-mx-developer-resources/gopoint-for-i-mx-applications-processors:GOPOINT)
- [Ara240 User Guide](https://www.nxp.com/docs/en/user-guide/UG10166.pdf)
