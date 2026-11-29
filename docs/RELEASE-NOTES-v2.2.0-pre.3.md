# FanCtl v2.2.0-pre.3

UI fixes on top of `v2.2.0-pre.2` (which contains the fan fixes from
[#1](https://github.com/1352714198aaaaa-cmd/dell-g15-black-apple-fan-control/issues/1)).
Still a **pre-release**: `Casks/g15-fanctl.rb` remains on v2.1.1.

## Fixes

- **No more crash when opening the panel from the status menu.** The main
  window was created with the default `isReleasedWhenClosed = true`, so
  closing it (red button / ⌘W) released it while `window` still held the
  pointer. The next "Open Control Panel…" from the right-click menu messaged
  freed memory and the app died with `EXC_BAD_ACCESS` in `showWindow()`
  (two matching crash reports). The window is now retained.
- **The popover's control-panel button is visible and big enough to hit.**
  It used to be a bare 12pt `slider.horizontal.3` glyph with no label. It is
  now a labelled "控制面板 / Panel" capsule with padding and an explicit
  `contentShape`.
- **Opening the panel actually brings it up.** On macOS 14+ an accessory
  (`LSUIElement`) app cannot reliably activate itself from a popover click, so
  the window was ordered in but stayed behind the previously active app and
  the button read as dead. The window is now ordered front regardless and the
  app briefly takes the `.regular` activation policy (restored on the next
  runloop) so it comes up with focus.
- The window is deminiaturized and un-minimized before being ordered front.

## Notes

- No kext or CLI changes in this release; `FanProbe.kext` stays at 0.2 and
  the new `kern.fanprobe.wmax` / `fanctl probe` from pre.2 are unchanged.
- The panel window is no longer released on close, so ⌘W just hides it and
  the next "Open Control Panel…" reuses it.

## Compatibility

- Dell G15 5511 (i7-11800H + RTX 3060 Laptop), macOS 26 on OpenCore.
- Intel `x86_64` only.

## Checksums

The release includes `FanCtl-v2.2.0-pre.3.zip.sha256`. Verify with:

```bash
shasum -a 256 -c FanCtl-v2.2.0-pre.3.zip.sha256
```
