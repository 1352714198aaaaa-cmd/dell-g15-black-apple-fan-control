# FanCtl v2.2.0-pre.2

Follow-up to `v2.2.0-pre` with the two fan bugs found while answering
[#1](https://github.com/1352714198aaaaa-cmd/dell-g15-black-apple-fan-control/issues/1).
**Use this instead of `v2.2.0-pre`.**

This is a **pre-release**: `Casks/g15-fanctl.rb` still points at v2.1.1.

## Fixes

- **Firmware rejections are no longer reported as success.** A duty or mode
  write only checked `lastret` (the ACPI call), but the firmware reports
  command-level failures in the return *value*: `0xFFFFFFFF` /
  `0xFFFFFFFE`, which read back through the signed `lastval` as `-1` / `-2`.
  `fanctl` now checks both (`fw_check`) for `mode`/`duty`/`restore`, falls back
  to balanced (`0xA0`) and exits 2; the app reports the rejection in
  `lastMsg`. This is why `fanctl duty 2 100` used to print `OK` on a model
  without fan `0x33`.
- **`readEC` no longer returns a stale value.** The app returns 0 when the
  ACPI call itself failed, instead of whatever `lastval` held from an earlier
  call.

- **Fan RPM falls back to AWCC when the EC tachometer is dead.**
  `fanctl rpm`, `fanctl diag` and the app's `readFanRPM` still read EC
  `0x57`/`0x59` first, but if that read fails or returns 0 for a fan, they
  retry that fan through `Thermal_Information` (`0x14` / `0x05`, by fan ID)
  and print which source answered. This is the path for models whose EC map
  differs (G16 7630).
- `fanctl duty` now prints `fan1`/`fan2` instead of the raw fan ID
  (`fan0x32`).

## Verified

- On the G15 5511 a successful mode write returns `lastret = 0`,
  `lastval = 0` — so 0 is not treated as a rejection.
- `fanctl rpm` on the 5511 still reports both fans from the EC tachometers
  (`EC 0x57` / `EC 0x59`), unchanged by the fallback.
- CLI behaviour covered by mock runs: success, firmware rejection (`-1`),
  ACPI failure, EC 0 fallback, and a firmware without `0x14`.

## Known limitations

- The AWCC `0x14` fallback could not be exercised on the G15 5511 (the new
  kext cannot be loaded at runtime under macOS 26 approval); it only runs when
  the EC path fails, so 5511 behaviour is unaffected.
- `lastval` is a shared mailbox: FanCtl.app polls every 2 s and can overwrite
  it, so a rejection can still be missed in the ~1 ms window between the write
  and the read-back. Fixing that needs an ABI change (ioctl or a direct
  return).

## Compatibility

- Dell G15 5511 (i7-11800H + RTX 3060 Laptop), macOS 26 on OpenCore.
- Intel `x86_64` only.

## Checksums

The release includes `FanCtl-v2.2.0-pre.2.zip.sha256`. Verify with:

```bash
shasum -a 256 -c FanCtl-v2.2.0-pre.2.zip.sha256
```
