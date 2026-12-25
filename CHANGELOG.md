# Changelog

All notable changes to this project are documented in this file.

## 0.2.2 - 2026-12-25

- Retry a dropped keep-alive connection once, with both attempts sharing one
  two-second HTTP budget. Never retry timeouts; reject invalid write responses.
- Require custom phase inputs to be independently fresh. Unchanged default
  phase readings may use the known meter's heartbeat, never an unrelated source.
  Future and non-finite reports cannot validate phase headroom.
- Tolerate failed device polls only within twenty seconds of a known good read;
  missing or future timestamps still block. Surface operator write failures
  while keeping background recovery scheduled.
- Decode the verified SolarFlow Mix AC+ minimum-SOC limit in tenths of a percent.
  A reported `minSoc: 50` is a 5% floor, not 50%.

0.2.1 was a private commissioning build; this release consolidates its reviewed
runtime fixes with regression coverage in the public repository.

## 0.2.0 - 2026-09-30

### Added
- Per-device options to configure the P1 grid phase power/current sensor
  entities and the allowed phase current limit/operating margin, instead of
  fixed constants tied to one household's own smart-meter integration and
  commissioned safety margin. Existing devices keep behaving exactly as
  before until deliberately reconfigured.

This is the first public release, extracted from a private, live
three-phase household HEMS repository.

## 0.1.2 and earlier

Pre-extraction history (Zendure Local Home Assistant control switch, command
number, phase-safety guard, dead-man timer, minimum-SOC/full-battery guards,
zeroconf discovery, battery model profiles) developed and commissioned live
against a real SolarFlow 3000 Mix AC+ three-battery installation.
