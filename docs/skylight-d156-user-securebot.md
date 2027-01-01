# Skylight Calendar 150-CAL, firmware D156 (locked `user` build, secure boot on)

One unit, tested 2027-01-01 from a Linux host (headless Ubuntu). Observations are separate from
guesses, and guesses are marked. Same product as the 150-CAL in [next-session.md](next-session.md)
and [skylight-d156.md](skylight-d156.md) (USB name `rockchip D156`), on the locked
`skylightOS-D156-user-release-keys` firmware with **secure boot enabled**.

**Headline:** the read-limit-patched `usbplug`, loaded into RAM via MaskROM, **was accepted and
returned real data past the 32 MiB cap on this secure-boot unit.** [loader-research.md](loader-research.md)
left that unverified, and the RK3562 sibling in [#222](https://github.com/wesbos/photo-frame-dashboard/issues/222)
was refused. Nothing was written to flash to get in — ADB came from the hidden menu, not a reflash.

## Identify it

Settings → About (Skylight app):

- Software Version `26.37.0`
- Firmware Version `skylightOS-D156-user-release-keys`

Recovery (Vol − at power-on) and fastboot screens:

| Check | This unit |
| --- | --- |
| `ro.build.fingerprint` (recovery banner) | `rockchip/D156/D156:12/AndroidS/skylightOS-D156-user-release-keys` |
| Fastboot screen | `Product name D156`, **`Secure boot - yes`**, bootloader unlocked |
| SoC / Android | Rockchip RK3566 / Android 12 |
| Flash | Samsung eMMC, ~14.9 GB (`0x1d20000` sectors) |
| USB IDs | `2207:0007` (MTP, normal boot) · `2207:350a` (MaskROM) |
| Partitions | GPT; `boot` at LBA `0xc800` (`0x20000`), `super` mid-disk, `vbmeta` present |

Serial and MAC omitted per the repo's [keep-dumps-private rule](../README.md#rules-we-learned-the-hard-way).

## Recommended path: ADB with no flashing

The whole "getting in" half is non-destructive — reads plus a built-in menu toggle:

1. **Reach the flash read route** (below) only to pull the Skylight launcher APK out of `super`.
2. **Find your own manufacturer code.** Decompile the APK (`jadx`). The gate is an obfuscated class
   with a 5-tap counter and a keypad handler that does `code.equals("####")`; a correct entry opens
   Dev Options. Locate it by behaviour, not by name — class names are build-specific:
   - `grep -rln "adb_enabled"` → `DeviceManagerImpl` (writes `Settings.Global "adb_enabled"`)
   - `grep -rln "setAdbEnabled"` → `DevOptionsViewModel`
   - one hop upstream is the keypad handler with the `equals("####")` check.
   The code itself is **not published here** (same stance as the rest of the repo). The app in
   `system_ext/priv-app/Skylight/Skylight.apk` is the post-factory-reset version, so its code is the
   one the setup screen will check.
3. **Enable it:** factory reset → on the **first setup screen, before Wi-Fi**, tap the top-left
   corner 5×, enter your code → **Dev Tools → Enable ADB**. (The 5-tap is blocked on the running
   home screen on this firmware; it only works on the setup screen.)
4. ADB survives reboots here (verified), so it's a stable backdoor. Keep it before disabling the app.

## Read the flash past 32 MiB (the confirmation)

The stock loader fills reads past sector `0x10000` (~32 MiB) with `0xCC`. Build `rkdeveloptool`
and `xrock` ([xboot/xrock](https://github.com/xboot/xrock)), then pull the **exact** versions the
repo's scripts SHA-check from `rkbin` history (HEAD ships newer):

- `rk356x_usbplug_v1.14.bin` — `sha256 66088682…`
- `rk3568_ddr_1056MHz_v1.13.bin` — `sha256 6f165b37…`

Make the read-unlimited helper with `scripts/patch-usb-reader.py`, then:

```sh
# device in MaskROM (2207:350a)
sudo xrock maskrom rk3568_ddr_1056MHz_v1.13.bin rk356x_usbplug_v1.14-read-unlimited.bin
sudo xrock flash                       # prints the Samsung eMMC -> helper is live
sudo xrock flash read 70000 256 past32.bin
xxd past32.bin | head                  # real ARM64, not 0xCC -> cap removed on this unit
```

- **Do not pass `--rc4-off`.** With it, the MaskROM transfer failed with `usb bulk send error`.
  The default (RC4 on) loaded cleanly. (Guess: Skylight's fused secure-boot config still accepts
  the Rockchip-signed DDR stage, and the signed stage didn't re-verify the RAM `usbplug` here.)
- `xrock flash read` takes **decimal** sector args.
- Reads are capped by an **absolute end sector** (~`0x10000`), not a per-read size: a read works as
  long as it *ends* at or below that sector. That's the tell it's the documented 32 MiB cap.

Then dump `super`, `lpunpack` it, mount `system_ext.img`, and copy out `Skylight.apk` for step 2
above.

## Kiosk + live dashboard

- **Kiosk:** [nktnet1/webview-kiosk](https://github.com/nktnet1/webview-kiosk) has a `category.HOME`
  activity. The release APK installs as package `uk.nktnet.webviewkiosk.debug` (debug build — mind
  the suffix in every `adb`/`pm` command). Set it as Home with
  `cmd package set-home-activity …/uk.nktnet.webviewkiosk.HomeActivity`, set the URL in its settings.
- **Prove the way back first** ([rule 9](../README.md#rules-we-learned-the-hard-way)): confirm
  `adb shell am start -a android.settings.SETTINGS` works and that ADB survives a reboot, *then*
  `pm disable-user --user 0 skylight.watchdog` and `pm disable-user --user 0 com.skylight`. No
  separate OTA package was found (`grep` for update/ota/fota returned only a Rockchip pinner
  service); update checks live in `com.skylight`.
- **Live data in this repo's `dashboard/`:** the mock `window.DATA` maps cleanly to real sources.
  A small `live.js` (imported last) can replace `D.weather` from Open-Meteo and `D.events` from a
  Google "secret iCal" link served same-origin as `./calendar.ics` (recurrences expanded with
  `ical.js`), then `App.emit('data'); App.rerender()`. Also flip the demo clock: in `app.js`,
  `App.setTime(15, 18)` → `App.setTime(null)` for real time.

## Gotchas

- A charge-only micro-USB cable enumerates as a HID device, not ADB. Test the cable first.
- `xrock maskrom` may look like it hangs; check with `xrock flash` rather than trusting the console.
- The kiosk and the disable steps are fine because ADB persists; re-enable with
  `adb shell pm enable com.skylight`, and MaskROM is always reachable as a last resort.

Credit: built entirely on this repo's loader analysis, `patch-usb-reader.py`, and app-analysis
work. This doc only adds a secure-boot `user`-build data point that the existing docs flagged as open.
