# FanCtl v2.2.0-pre

A pre-release for bringing up other Dell G-series models. It adds a read-only
AWCC probe so a machine can enumerate its own fan IDs and read RPM through the
firmware instead of guessing EC addresses.

This is a **pre-release**: `Casks/g15-fanctl.rb` still points at v2.1.1, so
`brew install --cask g15-fanctl` is unaffected.

## New

- **`kern.fanprobe.wmax`** — raw AWCC call from user space. Write
  `cmd<<24 | b0<<16 | b1<<8 | b2`; the result appears in `lastret`/`lastval`
  like the other write-only sysctls. Commands below `0x80` only.
- **`fanctl wmax <cmd> <b0> <b1> <b2>`** — one call, prints `lastret`/`lastval`
  and whether the firmware rejected the command.
- **`fanctl probe`** — walks the firmware's `Thermal_Information` interface
  (WMAX `0x14`): system description (`0x02`), resource enumeration (`0x03`),
  per-fan RPM/min/max/percentage (`0x05`/`0x08`/`0x09`/`0x06`), temperatures
  (`0x04`), then the EC tachometers for comparison. **Read-only** — it never
  writes EC registers or changes mode/duty.

## Documentation

- `docs/EC-REGISTERS.md` §2.1 and `docs/ARCHITECTURE.md` §4.1 document the
  `0x14` operations and the standard AWCC fan IDs (`0x32` CPU fan 1, `0x33` GPU
  fan 1, … `0x3B` CPU fan 2, `0x3C` GPU fan 2).
- The failure-code semantics are now written down: firmware-level failures are
  returned as **values** `0xFFFFFFFF` / `0xFFFFFFFE` (read back as `-1` / `-2`),
  not as `IOReturn`. `lastret == 0` only means the ACPI call itself succeeded.
- The bug report template now asks for `fanctl probe` output as well.

## Upgrade

The new sysctl lives in the kext, so **the kext must be updated**:

1. Replace `EFI/OC/Kexts/FanProbe.kext` with the one from the zip and reboot.
2. Run the `fanctl` from the zip (or `bash cli/fanctl probe`).

If the kext is still the old one, `fanctl probe` says
`kern.fanprobe.wmax 不存在`.

## Known limitations

- `apply_mode` / `apply_duty` still only check `lastret`; the `lastval`
  failure-code check exists in `probe` only. No behaviour change to mode/duty
  in this release.
- The `0x14` interface has **not** been confirmed on the G15 5511 yet; `probe`
  reports it as unsupported if `0x02` returns a failure code. It is documented
  upstream by the Linux `alienware-wmi` driver, which supports Dell G-Series
  models including the G16 7630.
- `lastval` remains a shared mailbox: quit FanCtl.app before probing, or the
  app's 2-second poll can overwrite the value being read.

## Compatibility

- Dell G15 5511 (i7-11800H + RTX 3060 Laptop), macOS 26 on OpenCore.
- Intel `x86_64` only.

## Checksums

The release includes `FanCtl-v2.2.0-pre.zip.sha256`. Verify with:

```bash
shasum -a 256 -c FanCtl-v2.2.0-pre.zip.sha256
```
