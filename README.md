# Native LHDC v5 on the Xperia 1 V

A reversible SukiSU module for the Sony Xperia 1 V running the November 29, 2026 LineageOS 24 nightly. Version 2 uses the phone’s built-in Bluetooth. With v2.0, playback through MOONDROP MIRAGE earbuds was confirmed by ear, and ADB showed an active A2DP output, LHDC v5 and transmitted audio frames after reboot and reconnection.

**[Download v2.2](https://github.com/horse5g/xperia-1v-lineage-lhdc/releases/download/v2.2/pdx234-LHDC-20261129-v2.2.zip)**

If activation fails, v2.2 posts **Xperia LHDC failed to load** in Android and adds the reason to the module description in SukiSU Nova. The description remains available if notifications are blocked. Read `/data/adb/modules/pdx234_lhdc_live/last-run.log` with root for the command output. This reports failures after the root manager starts the module’s boot script.

The module verifies the LineageOS build during installation and at startup. When Android returns an empty `ro.lineage.version`, it reads the same property from `/product/etc/build.prop`. The log identifies the source and reports missing or unsupported builds.

| Tested component | Version |
| --- | --- |
| Phone | Sony Xperia 1 V, XQ-DQ72 (pdx234) |
| ROM | `24.0-20261129-NIGHTLY-pdx234` |
| Sony vendor firmware | XQ-DQ72 Customized SEA, `67.2.A.3.178` |
| Root manager | SukiSU Nova 3.0.0 |
| Earbuds | MOONDROP MIRAGE, LHDC enabled in the Moondrop app |
| Observed transmission | LHDC v5, adaptive mode at 400 kbps during testing |

### Install

1. Download the module ZIP linked above. Its SHA-256 is `aa68d8288d3d330daabe670373b36e912c00310e49c77e4784aae046ac15ca6f`. The GitHub **Code → Download ZIP** button downloads the repository wrapper and cannot be used in the module installer.
2. Disable any earlier Xperia LHDC module or generic LHDC audio-policy module and reboot if its policy is currently active. V2 uses its own two file mounts and needs no mount provider.
3. In **SukiSU Nova → Modules**, install the downloaded module and reboot. The installer checks the build and firmware fingerprint. The startup script checks the original policy, driver and Qualcomm library hashes before applying either mount.
4. Once Android has finished booting, enable LHDC in the earbud app, reconnect the earbuds and play a track. If the earbuds connected during boot and media stays on the speaker, disconnect and reconnect them or cycle Bluetooth once.

### Verify playback

Run these PowerShell commands from the folder containing ADB while music is playing:

```powershell
.\adb shell dumpsys bluetooth_manager | Select-String 'Current Codec:|mIsPlaying:|Frames per packet|LHDC transmission bitrate'
.\adb shell dumpsys audio | Select-String 'mBluetoothName='
.\adb shell dumpsys media.audio_policy | Select-String 'Handle:.*"bluetooth"|IOProfile name:a2dp output'
```

Look for `Current Codec: LHDCv5`, `mIsPlaying: true`, transmitted frames, and the earbuds as the named output. The driver appears under the handle **bluetooth**. Hearing music through the earbuds confirms the full path. A codec name or a count of `AUDIO_FORMAT_LHDC` entries alone only shows negotiation or policy support.

### How it works and how to undo it

After Android boots, v2 bind-mounts the Sony firmware’s Qualcomm Bluetooth output driver over `/vendor/lib64/hw/audio.bluetooth.default.so` and the patched policy over `/vendor/etc/audio_policy_configuration.xml`. It restarts the vendor audio HAL and audioserver, briefly interrupting audio. The policy adds a software route for LHDC while preserving the original primary route for SBC. If the route fails the startup check after the services restart, the script attempts to unmount both files, restore the services and disable itself. The activation log is `/data/adb/modules/pdx234_lhdc_live/last-run.log` (root access required).

**Rollback:** Disable or remove **Xperia 1 V LHDC (two-file mount)** in SukiSU and reboot. Turn off LHDC in the Moondrop app to use the verified SBC fallback. Disable the module before updating LineageOS. Other nightlies, Xperia variants and higher LHDC bitrates have not been validated here.

The driver is extracted from Sony firmware. The starting policy comes from the tested LineageOS build. Prior work on Qualcomm software A2DP routing is documented in the [OnePlus SM8550 fix](https://github.com/LineageOS/android_device_oneplus_sm8550-common/commit/11a04a275911c835e9a7653ab529354d87399e3c).
