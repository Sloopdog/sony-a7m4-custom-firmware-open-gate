# Technical evidence and source references

These records support the [full report](REPORT.md). All recovery timestamps in the original host receipts use UTC. The report converts them to America/New_York, which was EST (UTC−5) on December 7, 2026. The camera's old update log contains unset/internal January 2020 dates; they must not be treated as the incident's real calendar dates.

## Evidence included

| File | What it supports | What it does not establish |
| --- | --- | --- |
| [recovery-summary.json](evidence/recovery-summary.json) | Redacted derived facts, versions, hashes, write scope, and owner confirmation | A complete camera backup or independent testing of every function |
| [ram-fastboot-startup.txt](evidence/ram-fastboot-startup.txt) | The temporary payload reached Fastboot and initialized eMMC | Normal Sony startup or successful firmware installation |
| [mode5-write-and-reboot.json](evidence/mode5-write-and-reboot.json) | One two-sector settings write and acknowledged reboot | Whether the camera subsequently executed the SD updater |
| [prior-update-log-excerpt.txt](evidence/prior-update-log-excerpt.txt) | The pre-recovery log reports a prior update's NOR stages and successful end | A fresh log from the successful December 7 recovery |
| [post-reboot-timeout.txt](evidence/post-reboot-timeout.txt) | The later RAM re-entry got no ready message and no UART bytes | The internal cause of the failed connection or a hardware defect |

The owner supplied the decisive final evidence: Body **6.02**, successful photograph capture, successful playback, and operation with cables disconnected. There is no post-recovery eMMC/NOR dump. The report therefore says the body reported 6.02 and operated normally after the recovery and SD-update sequence; it does not claim that every previously modified updater component was independently proved stock.

## Hardware and software used

| Item | Recorded configuration |
| --- | --- |
| Camera | Sony α7 IV / ILCE-7M4 |
| Host | Apple-silicon Mac, using macOS; exact OS build was not recorded for this report |
| Bridge | RP2040-Zero, USB-C, 133 MHz |
| Bridge build | Arduino CLI 1.6.0, Arduino-Pico 6.3.0, Pico SDK USB; `OPEN_DRAIN` defined, `UART_TX` absent |
| Bridge UF2 | 153,088 bytes; SHA-256 `bbaf872e1a700233bf3b6ab25719ec98c3d745a5e52e23622e91dc1a02a51893` |
| RAM camera payload | 29,900 bytes; SHA-256 `330ac322bd0e40a7bb4974f69a2667e7d59a25e59c1322339690f30a3ceadbdc` |
| USB host libraries | Native libusb 1.0.30; Python libusb1 3.4.0 |
| Other host packages | pyserial 3.5, tqdm 4.70.1, six 1.17.0 |
| Native Fastboot tried | Google platform-tools Fastboot 37.0.3-16887417; separate CLI invocations were unreliable in this session |
| Camera USB adapter | Initial Apple USB-C-to-USB adapter; later replaced with the owner's other adapter/hub, whose make/model was not recorded |
| Battery | Owner-confirmed charged genuine Sony NP-FZ100 for recovery preparation; owner later reported replacing the battery |

The RAM payload was reused from the archived project's distributed binary. It matches that artifact and its recorded hash. Its associated historical source was reviewed, but a byte-identical rebuild of the deployed binary was not established. This is a provenance limitation, not a claim of a newly compiled camera payload.

## Source provenance

- [David Buchanan's ILCE-7M4-RE](https://github.com/DavidBuchanan314/ILCE-7M4-RE/tree/e85e137fc3b88b7cb26e69faa9f1304184678ff7): pinned RP2040 bridge and `push_payload.py` sources. Loader SHA-256: `0e48dacf14ae98f8c72a551cec4f536151edfec12f88c715fd052369ac412b26`.
- [Erlla MODE5 recovery source](https://github.com/Erlla/sony-a7m4-custom-firmware/blob/4f5b5bb97b1be18e7510f9902391b2c1d2f1a1be/a7m4/sd_recovery.py): reused recovery logic and current profile. The local recovery function matched the pinned source; the host transport was adapted for this Mac.
- [Erlla SD recovery documentation](https://github.com/Erlla/sony-a7m4-custom-firmware/tree/4f5b5bb97b1be18e7510f9902391b2c1d2f1a1be/methods/00-sd-recovery): native updater and compatibility assumptions.
- [Google python-adb](https://github.com/google/python-adb/tree/f4e597fe55900651a8a91fccc1e09061fd96b5e9): existing Apache-2.0 Fastboot protocol reused over one libusb connection.
- [PySIMG at commit `00ffeb084df3d3b07cdf248dc024eff5095b634c`](https://github.com/dlenski/PySIMG/tree/00ffeb084df3d3b07cdf248dc024eff5095b634c): existing GPL-3.0-or-later sparse writer reused for the small settings delta. The session retained its source and license locally.
- [Sony 6.02 instructions](https://www.sony.com/electronics/support/e-mount-body-ilce-7-series/ilce-7m4/software/00280505): official package, slot 1, expected update lamps and version check.
- [Sony stalled memory-card update guidance](https://www.sony.co.uk/electronics/support/articles/00300065): over-30-minute threshold and alternate-card retry.

The case-local adapters were named `persistent_readback.py`, `persistent_mode5_recovery.py`, and `mode5_sparse.py`. Their purpose and restrictions are documented here; they are not distributed in this report as a general recovery product. In particular, a camera-specific saved candidate or hash is evidence for this case, not a reusable image for another body.

## Official file and the firmware comparison

The selected official update was **BODYDATA.DAT**, version **6.02**, **757,480,856 bytes**, SHA-256:

```text
ad6df47a0a93a46336b9920a0d8891d0c766f8c96fa68ebda8685f6c21621188
```

The Mac copy and the first card copy matched. The owner prepared the replacement card independently; its bytes were not hashed by the host during this session.

Before the trigger, the readback's `nflasha8:/CPAPP-B.BIN` was 16,236,816 bytes and exactly matched the failed diagnostic image:

```text
8c8d27769ff76433c39b865f6d95278b5771d0a5adac73cf94ebfcf208c8a3dc
```

The earlier working custom CP image had SHA-256 `cebf825e159fbf6974dbbf95a5e987d18b7db8526a98a96130257a2b808ae5da`. The official 6.02 CP image had SHA-256 `7b9b137d696e5972d20db7f9119076172ed8e0730805d7f0b4c31b87689e2c2b`. Equal sizes did not mean equal firmware. The failed image differed from the earlier working custom CP image in 3,888 bytes. This comparison identifies the stored eMMC file, not the physical NOR contents or the exact crash location.

The updater initrd read from the body had SHA-256 `d385a2ba5cdf51a6cf80f2de6ec259aa9198c702b144ae70488579b84e6afec2`. It was a modified updater recognized by the pinned recovery profile. The selected Sony DAT was identified independently by its known hash; the modified updater's acceptance alone was not treated as stock signature validation.

## The persistent write actually performed

The helper acquired `nflashaB0`, `nflashaB1`, `nflasha1`, `nflasha2`, `nflasha8`, and `nflasha13`: **125,763,584 bytes**, about 120 MiB. This was the recovery tool's six-partition scope, not a full eMMC/NOR backup.

The settings candidate created `MODE` and `MODE5` and changed the temporary `DAT4` version gate from `6.01` to `0.00`. It changed **44 bytes across two 512-byte sectors**, indices **133 and 19013**. The candidate preserved the existing FAT and other files, including the saved personalization file. This proves preservation within that candidate, not a post-update audit of every calibration value.

Because the payload allowed only 512 KiB per download, the host represented the full settings candidate as a **1,112-byte sparse delta**. Reviewed payload behavior left DONT_CARE sectors untouched. An independent decoder replayed the delta onto the original snapshot and required exact equality with the candidate before writing. Ten mocked host-protocol/guard tests and malformed-sparse-input checks were completed; these were separate from the later physical operation.

At **20:47:53 UTC**, the camera reported `wrote 2 sectors to nflasha2` and returned `OKAY`. The full **20 MiB settings partition** was read back and matched candidate SHA-256:

```text
a4305716f062859740f1662b9085bf59d10d1c90ec5593a03da02a594732fa45
```

At **20:47:55 UTC**, `reboot` returned `OKAY`. No permanent boot partition, whole firmware image, or physical NOR was directly written by the host during this recovery. The later official SD updater performs its own installation; its detailed final write log was not acquired after success.

## Sources investigated but not used to repair this camera

Public reports described both [alternate-card recovery with an existing blinking error light](https://www.reddit.com/r/SonyAlpha/comments/1qm1obn/firmware_update_failure_blinking_led_7_times_long/) and [a no-light failure sent to Sony for a board replacement](https://www.reddit.com/r/SonyAlpha/comments/1paxu57/sony_a7iv_60_firmware_update_horror_story/). Neither was a diagnosis of this body.

The [alpha-recovery-tools project](https://github.com/happyfrog2026/alpha-recovery-tools/tree/7f28d4fed0ec6431bd26cdeba742b8d66e13349e) was reviewed for its broader native NOR rebuild. It was not run. No donor snapshot, whole-NOR restoration, direct CP/NOR repair, or firmware 1.05 downgrade was used. A read-only physical NOR helper was prepared and reviewed but never executed; the camera recovered before that diagnostic became necessary.
