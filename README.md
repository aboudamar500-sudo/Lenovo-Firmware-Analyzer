# Lenovo Firmware Analyzer

An Android project for analyzing and comparing Lenovo Tab E7 firmware.

## Target device
- Model: Lenovo TB-7104I
- Device: TB7104I
- Platform: MediaTek MT6580
- Board: P98996AA1

## Firmware research
- S000042: Full firmware reference archive.
- S000062 -> S000063: Official incremental OTA package.
- Installed firmware reference: S000063.

## Planned features
- Firmware archive inspection.
- Scatter and partition analysis.
- OTA metadata and transfer-list analysis.
- Device and firmware compatibility checks.
- SHA-256 verification.
- Application and firmware update catalog.

## Safety
This project is an analysis tool. It does not execute OTA scripts,
write device partitions, or modify NVRAM, NVDATA, or IMEI data.

Firmware installation must only be considered after compatibility
and signature requirements are independently verified.
