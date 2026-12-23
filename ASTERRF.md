# AsterRF 0.1 (experimental)

Based on Mayhem v2.4.0, for PortaPack H4M with HackRF One.
This branch is experimental. It is not hardware-validated and must not be presented as a stable release.

- Audio RX: optional RF spectrum trace above the waterfall, using the existing RF spectrum bins.
- Auto-scale display levels (relative, not calibrated dBm).
- Custom AsterRF waterfall palette in WATERFALLS/AsterRF.txt.
- No changes to modulation, RF processing or transmission; original reception controls remain.
- First prototype remains portrait; landscape radio UI is a later milestone.

Build: GitHub Actions / AsterRF H4M experimental build. The workflow uses the upstream Docker toolchain and uploads the matching SD files and firmware binary plus checksums. Copy the palette to SD root as waterfall.txt only after backing up any old palette. Do not flash untested artifacts without a recovery plan, backup and confirmation of board compatibility. HackRF Pro is not targeted by this build.

Roadmap: landscape spectrum/waterfall, VFO A/B, S-meter, manual range/contrast, and frame-rate benchmarking.

Mayhem source and its license notices are preserved.
