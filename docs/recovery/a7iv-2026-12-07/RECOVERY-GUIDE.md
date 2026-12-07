# Sony a7 IV recovery: the December 7, 2026 case

This camera recovered. Its owner confirmed **Body firmware 6.02, successful photo capture and playback, and operation with every cable unplugged**. This guide records the hardware, software, checks, and observations that led to that result.

It is a case report documenting preparation and verification, not a universal unbricking recipe. The recovery depended on this ILCE-7M4's readable storage, a recognized updater, and a candidate generated from its own settings. Do not copy another camera's settings image, calibration data, candidate hash, or sparse delta into a different body. No camera dumps or Sony firmware binaries belong in this public report.

This publication contains documentation and redacted evidence, **not an installed or packaged recovery toolkit**. Names such as `persistent_readback.py`, `persistent_mode5_recovery.py` and `mode5_sparse.py` identify case-local host adapters. Commands below are historical examples with paths replaced by placeholders, not a complete set of runnable instructions supplied by this repository. The existing upstream projects are linked for source review.

The final successful start followed a verified MODE5 trigger, a wait, and a power-off sequence in which the owner changed **both the battery and the SD card**. Those changes were not tested separately. We cannot determine which one was decisive, whether several were necessary, or precisely when the native update began.

## 1. What failed, and what was actually recovered

The camera had become black and unresponsive after an experimental CP receiver-input diagnostic firmware update. Before that experiment, a custom package reporting 6.01 had worked on a body previously running official 6.02. Neither LCD nor viewfinder provided a useful recovery interface.

On December 7, an RP2040 bridge successfully loaded an existing community Fastboot program into temporary camera RAM. That exposed enough storage to inspect the current updater and settings, preserve the six partitions required by the recovery tool, and request the camera's SD-card update mode through a tightly restricted settings change.

The host directly wrote **two 512-byte sectors of `nflasha2`**, the settings partition. It did not directly replace boot partitions, CP NOR, calibration files, or a whole firmware image. The normal Sony SD update was the intended mechanism for installing official firmware afterward.

The final display and photo test establish useful recovery to normal operation. There was no post-recovery internal-flash audit proving every boot/updater/NOR component byte-identical to a stock image, and no exhaustive test of every camera function.

## 2. Pinned components and provenance

Use the recorded revisions when studying this case. A newer upstream checkout or a similarly named binary is not automatically equivalent.

| Component | Revision or observed build |
| --- | --- |
| RP2040 bridge and host loader | [DavidBuchanan314/ILCE-7M4-RE, `e85e137fc3b88b7cb26e69faa9f1304184678ff7`](https://github.com/DavidBuchanan314/ILCE-7M4-RE/tree/e85e137fc3b88b7cb26e69faa9f1304184678ff7) |
| Camera RAM Fastboot source reference | [Historical payload, `2328d18ce640e6c8cd9341efcf0043ce9042a135`](https://github.com/DavidBuchanan314/ILCE-7M4-RE/tree/2328d18ce640e6c8cd9341efcf0043ce9042a135/payloads/fastboot) |
| RP2040 compiler environment | Arduino CLI 1.6.0; Arduino-Pico 6.3.0; Waveshare RP2040-Zero; 133 MHz; Pico SDK USB stack; debug disabled |
| Recovery logic | Existing `a7m4.sd_recovery.recover`, unchanged; reviewed source hashes recorded with the host adapter |
| Updater compatibility profile | [Erlla/sony-a7m4-custom-firmware, `4f5b5bb97b1be18e7510f9902391b2c1d2f1a1be`](https://github.com/Erlla/sony-a7m4-custom-firmware/blob/4f5b5bb97b1be18e7510f9902391b2c1d2f1a1be/a7m4/profiles/sd-recovery.json) |
| Fastboot protocol library | [Google python-adb, `f4e597fe55900651a8a91fccc1e09061fd96b5e9`](https://github.com/google/python-adb/tree/f4e597fe55900651a8a91fccc1e09061fd96b5e9), Apache-2.0 |
| Sparse encoder | [PySIMG, `00ffeb084df3d3b07cdf248dc024eff5095b634c`](https://github.com/dlenski/PySIMG/tree/00ffeb084df3d3b07cdf248dc024eff5095b634c), GPL-3.0-or-later |
| Persistent USB adapter dependencies | `libusb1==3.4.0`, `six==1.17.0`; an available libusb runtime |

The actual camera RAM binary was **29,900 bytes**, SHA-256:

```text
330ac322bd0e40a7bb4974f69a2667e7d59a25e59c1322339690f30a3ceadbdc
```

That was an archived binary retained with the reviewed source bundle. It was not rebuilt during this recovery; the source reference is not a claim of a demonstrated byte-identical reproducible build.

The exact locally built RP2040 UF2 was **153,088 bytes**, SHA-256:

```text
bbaf872e1a700233bf3b6ab25719ec98c3d745a5e52e23622e91dc1a02a51893
```

These hashes identify what was used in this case. They are not substitute downloads, compatibility checks, or permission to use a settings image from this camera.

The unchanged `a7m4/sd_recovery.py` used locally had SHA-256 `79a9597a783e466e6a3b66cbbf5760c18502ec1695f659b55c2162444afed7a1`. The separately pinned profile below matters: a repository's default profile may differ from the reviewed December profile even when its recovery function matches.

## 3. Hardware: distinguish the two USB connections

The working arrangement had two independent USB paths to the Mac:

1. **Mac → RP2040-Zero USB.** This provides the bridge's USB serial connection. The bridge's GPIO wiring reaches the camera's Multi serial/reset signals.
2. **Mac → separate camera USB data lead → Multi connector USB contacts.** This carries the camera Fastboot bulk transfers. The RP2040 GPIO connection does not carry this USB data.

The camera also had a charged genuine Sony battery. It was not powered by applying an RP2040 power pin to a camera signal. The successful camera USB path used the Multi connector breakout and a replacement USB adapter/hub supplied by the owner.

The [photo log](PHOTO-LOG.md) shows the earlier test board and both faces of the owner's soldered Multi connector, with dates and the limits of what each picture establishes.

### Reference-only contact mapping

The following mapping refers to **the same male Multi breakout and orientation shown in the reviewed reference photograph/diagram**. Connector vendors, opposite viewing directions, and female test boards may use different numbers. It must not be transferred to a different board by number alone. Compare the [upstream Multi pinout](https://github.com/DavidBuchanan314/ILCE-7M4-RE/blob/e85e137fc3b88b7cb26e69faa9f1304184678ff7/images/multi_pinout.png) and [breakout photograph](https://github.com/DavidBuchanan314/ILCE-7M4-RE/blob/e85e137fc3b88b7cb26e69faa9f1304184678ff7/images/multi_breakout.jpg).

| Contact on that reference breakout | Connection | Meaning |
| --- | --- | --- |
| 2 | RP2040 GND | Common signal ground |
| 7 | RP2040 GP28 | Bridge transmit → camera Multi RX |
| 8 | RP2040 GP29 | Bridge receive ← camera Multi TX |
| 9 | RP2040 GP27 | Camera reset request, driven low and released |

The USB side of that same reference uses a separate cable:

| Reference USB contact | Signal | Conventional cable color in the reference |
| --- | --- | --- |
| A5 | USB ground | Black |
| A3 | USB D+ | Green |
| A2 | USB D− | White |
| A1 | USB VBUS | Red |
| A4 | Unconnected in this case | — |

GPIO numbers are not connector contact numbers. Cable color is not proof of signal identity. USB VBUS belongs on its verified USB contact, not a Multi serial/reset line or an RP2040 GPIO.

Before connecting a camera, identify the actual board orientation and verify each signal end-to-end, isolation between neighboring pads, and absence of power-to-ground shorts with everything unpowered and unplugged. The owner reported checking the wiring and finding no shorts; exact resistance readings were not recorded. The later submitted reference image was a photograph of a diagram, not a new photograph proving every completed wire endpoint.

![Owner-supplied photograph of an on-screen Multi connector and RP2040-Zero wiring reference](images/2026-12-07-wiring-reference-photo.jpg)

*Reference material photographed and submitted by the owner on December 7. This is not a photograph of the finished RP2040 wiring. Use the mapping and orientation checks above; the diagram's wire colors are not measurements. [Image context and attribution](PHOTO-LOG.md#december-7-wiring-reference-photographed-from-a-screen).*

## 4. Build and verify the RP2040 bridge

The upstream [bridge sketch](https://github.com/DavidBuchanan314/ILCE-7M4-RE/blob/e85e137fc3b88b7cb26e69faa9f1304184678ff7/tools/uart_boot/uart_boot.ino), `serialboot.pio`, and `Makefile` were reused. The case build defined **`OPEN_DRAIN` only**. `UART_TX` was absent and debug output was disabled.

This matters electrically: the open-drain serial-boot path drives low or releases the line to the camera's pull-up. The upstream source says enabling console `UART_TX` requires a level shifter. A historical bundled UF2 enabled that option and was deliberately not substituted for this build.

The actual compile settings, with private paths replaced by relative paths, were:

```sh
arduino-cli compile \
  --config-file arduino-cli.yaml \
  --fqbn 'rp2040:rp2040:waveshare_rp2040_zero:freq=133,dbgport=Disabled,dbglvl=None,usbstack=picosdk' \
  --build-path build \
  --build-property 'compiler.cpp.extra_flags=-DOPEN_DRAIN' \
  --verbose source/uart_boot
```

This assumes the pinned Arduino-Pico 6.3.0 core is installed in the configured environment and the PIO header has been generated from the pinned `serialboot.pio` using its `pioasm` tool:

```sh
pioasm -o c-sdk source/uart_boot/serialboot.pio source/uart_boot/serialboot.pio.h
```

The compiler's macro output was checked for `OPEN_DRAIN` present and `UART_TX` absent. The resulting UF2 was checked for valid RP2040 blocks and flash addresses before installation. Do not infer those properties from the filename alone.

With the camera disconnected, the board was started in BOOTSEL mode and the UF2 copied to its `RPI-RP2` drive. The drive disappeared when the board rebooted. Subsequent normal connections did **not** hold BOOTSEL.

A board-only protocol ping sent bytes `01 00 00` and received `81 0b 00` followed by ASCII `uart_boot 1`. That confirmed bridge firmware and host communication. It did not verify camera wiring, camera acceptance of a loader, or recovery success.

## 5. Prepare the official SD update file

The selected package was [Sony's official ILCE-7M4 6.02 download](https://www.sony.com/electronics/support/e-mount-body-ilce-7-series/ilce-7m4/software/00280505). The first prepared card held `BODYDATA.DAT` at the card root. Both the downloaded file and that first card copy were independently hashed:

```text
Size:    757480856 bytes
SHA-256: ad6df47a0a93a46336b9920a0d8891d0c766f8c96fa68ebda8685f6c21621188
```

A generic macOS file check is:

```sh
shasum -a 256 /path/to/BODYDATA.DAT
shasum -a 256 /Volumes/CARD/BODYDATA.DAT
```

Do not use this historical hash for a different release. Obtain the package for the exact model and follow Sony's applicable version prerequisites. The native recovery route described here also checked the actual installed updater; a displayed or saved version string alone was insufficient.

The first card was safely ejected, inserted in **slot 1**, and the card door closed. The owner confirmed the camera was switched on with a genuine charged battery. A different SD card was later used in the successful restart; that replacement was prepared by the owner and was **not mounted or cryptographically verified by the recovery host**.

## 6. Connect with the camera off, then enter the temporary RAM environment

For the first connection in this case:

1. Keep the camera switch **OFF** while inserting the verified 15-pin Multi plug.
2. Connect the RP2040 USB-C lead to the Mac normally, without holding BOOT.
3. Connect the breakout's separate USB data lead to the Mac as well.
4. With a charged genuine battery installed, switch the camera **ON**. A black screen at this stage was expected on this unresponsive body; it was not a reason to assume RAM entry had succeeded.
5. Run the reviewed host RAM-entry procedure only after the bridge and wiring checks. The first card preparation was completed later during this actual session; for a planned recovery, have the verified official file ready in slot 1 before the MODE5 write/reboot stage.

The camera switch being ON did not itself enter Fastboot. The host loader and RP2040 supplied the special entry sequence. The USB cable carrying the RP2040 serial traffic and the cable carrying camera USB data both stayed connected during successful host recovery operations.

The pinned [host loader](https://github.com/DavidBuchanan314/ILCE-7M4-RE/blob/e85e137fc3b88b7cb26e69faa9f1304184678ff7/scripts/push_payload.py) uses `pyserial` and `tqdm`. The following is a **historical invocation example**, with an explicitly selected RP2040 serial port and reviewed camera payload. The local `camera-tools` path and payload are not supplied by this documentation publication:

```sh
python camera-tools/push_payload.py /path/to/reviewed/fastboot.bin \
  --port /dev/cu.usbmodemYOUR_RP2040 \
  --expect '[mira] fastboot ready' \
  --expect-timeout 20 \
  --log camera-uart.log
```

**This command resets the camera's execution state. Do not run it while a normal SD update may be active.** It is not a passive USB probe. The bridge pulses reset low for 10 microseconds and releases it; that is not a battery power cycle. It then sends the existing RAM loader and waits for camera UART output.

Successful entries showed the Cetus greeting, eMMC readiness, and `[mira] fastboot ready`. A progress bar reaching 100% only confirms that the RP2040 finished transmitting records. It does not acknowledge camera execution. Missing camera output or a timeout is not permission to proceed to storage commands.

The reviewed payload's startup initialized its processors, memory, storage interfaces and USB service. No persistent firmware/settings/calibration write was identified before a host command. Loading this RAM environment nevertheless interrupts normal camera execution, so it belongs only in a deliberate recovery session.

## 7. macOS USB failures and the persistent connection

Two distinct problems appeared during this case.

First, some port/adapter combinations exposed the camera's USB vendor/product IDs but never produced a usable configuration/interface. Descriptor retrieval varied between attempts; libusb reported `-99`, and the underlying open could return `kIOReturnNotReady`. There was no reported macOS accessory approval prompt. Changing the USB path eventually gave complete enumeration and a usable handle. These symptoms alone did not prove a permission failure, a specific bad wire, or a unique macOS defect.

Second, after enumeration worked, the official Google Fastboot 37.0.3 CLI completed `getvar product`, but a separate invocation of `oem partition` stalled. The [macOS Fastboot implementation](https://android.googlesource.com/platform/system/core/+/refs/heads/main/fastboot/usb_osx.cpp) clears endpoint stalls/toggles when opening its interface. The [reviewed camera USB implementation](https://github.com/DavidBuchanan314/ILCE-7M4-RE/blob/2328d18ce640e6c8cd9341efcf0043ce9042a135/payloads/fastboot/src/usb.c) does not implement the corresponding `CLEAR_FEATURE` behavior normally. This is a source-supported explanation for the command-boundary desynchronization, not proof that it was the only USB problem present.

The host fix reused Google's existing Fastboot protocol with a small direct `libusb1` adapter. It opened and claimed **one connection for the whole operation**, without clearing halts, resetting endpoints, flushing input, changing alternate settings, or reopening between commands. It selected standard USB configuration 1 only when the device was unconfigured.

The adapter verified the expected interface:

| Field | Expected value |
| --- | --- |
| VID:PID | `18d1:4ee0` |
| Configuration/interface/alternate | `1 / 0 / 0` |
| Class/subclass/protocol | `ff / 42 / 03` |
| Bulk endpoints | OUT `01`, IN `81`, 512-byte packets |
| `getvar product` | `ILCE-7M4` |
| Transport serial string | `ILCE7M4-fastboot` |

The product and transport serial are **payload constants**, not unique body identification. Same-camera checks also relied on the partition table, unchanged boot/settings snapshots and the controlled physical connection.

After the replacement adapter/hub and a successful fresh RAM entry, the persistent reader completed the required reads. This case does not establish that all Macs require a hub, that a particular brand fixes the issue, or that repeated resets are a useful troubleshooting strategy.

## 8. Make and verify the limited recovery backup

`persistent_readback.py` permits only the product query, partition listing, six allowed partition dump commands, and upload. It contains no download, flash, erase, reset, reboot, or arbitrary OEM command path.

The full six-partition read used the following **historical invocation shape** with a reviewed checkout containing `a7m4/common.py`, `a7m4/transport.py`, and `a7m4/sd_recovery.py`, and a new output directory. The case-local adapter is not packaged here; this block documents what ran rather than promising an executable tool in this repository:

```sh
python camera-tools/persistent_readback.py \
  --source-checkout /path/to/reviewed/source-checkout \
  --output /path/to/new-private-recovery-backup
```

The optional `--probe-only` queries product and the partition table without dumping partitions. It does not produce a backup, and a separate probe is not required before every full read.

The successful snapshot contained:

| Partition | Saved bytes |
| --- | ---: |
| `nflashaB0` | 4,194,304 |
| `nflashaB1` | 4,194,304 |
| `nflasha1` | 25,100,288 |
| `nflasha2` | 20,971,520 |
| `nflasha8` | 67,108,864 |
| `nflasha13` | 4,194,304 |
| **Total** | **125,763,584** |

These are the six partitions required by the existing MODE5 recovery flow, selected because the owner wanted recovery without an unnecessary full-device dump. They are **not a full eMMC or whole-camera backup, and include no physical NOR read**.

Reads were staged in chunks up to 8 MiB, with raw USB receive requests no larger than 64 KiB. The helper checked exact Fastboot `DATA` lengths, finite deadlines and final responses. Files remained `.partial` until completion, size and SHA-256 verification. The manifest stayed incomplete until all six files were independently rehashed from disk. A filename's existence is not enough; preserve the manifest and check its completion status.

Keep these files private and retain the originals unchanged. They can contain unique camera settings and calibration information.

## 9. Review the actual updater and settings before any write

The current `nflasha1` contained a modified updater whose initrd SHA-256 matched an entry in the pinned published recovery profile:

```text
d385a2ba5cdf51a6cf80f2de6ec259aa9198c702b144ae70488579b84e6afec2
```

The profile itself was pinned by file SHA-256:

```text
af126af13830bf516a7558bdefc0858fe8d921e0cbfbecb1713a2b6af6b315fe
```

The earlier allowlist uncertainty was resolved by comparing the actual installed updater against this independently published profile. No compatibility guard was disabled and no unknown updater was added merely to make the check pass. An unrecognized updater, unexpected partition layout, damaged settings filesystem, conflicting update flag, or failed backup is a stop condition for this particular flow.

The pre-write settings recorded `DAT4=6.01` and no conflicting update modes. The unchanged upstream `make_trigger` logic generated a candidate from **this body’s own 20 MiB settings image**. It created empty `MODE` and `MODE5` entries and set the temporary version gate `DAT4` to `0.00`. Candidate validation preserved the FAT, unrelated files and the existing `Backup.bin` contents.

Only 44 bytes changed, falling in logical sectors **133 and 19013**. These offsets describe this candidate, not a universal patch location for every body or filesystem state. Preservation verified during this host operation is not a post-update audit of every calibration item.

## 10. The one restricted MODE5 write

The host adapter called the original, unchanged `a7m4.sd_recovery.recover` function through the persistent transport. It did not replace its recovery policy. Among its checks were fresh six-partition backups, updater/profile checks, candidate validation, re-selection of the same connected camera/table, and immediately preceding rereads of `nflashaB0`, `nflashaB1`, and `nflasha2`.

The reviewed payload accepted at most **512 KiB per download**, while the settings image was 20 MiB. The host therefore reused PySIMG to produce an Android sparse delta of **1,112 bytes**:

- RAW chunks contained only the two changed 512-byte sectors.
- DONT_CARE chunks covered unchanged sectors.
- In this exact camera payload, DONT_CARE advances the logical sector position without writing, erasing, discarding or zeroing those sectors. This behavior was checked in source; it must not be assumed for other implementations.
- The source's RAW write encryption used the correct absolute sector position.
- An independent host replay over the original snapshot had to reconstruct the entire candidate exactly, including its SHA-256, before download.

Only that validated sparse buffer could enter the RAM download phase, followed by one literal `flash:nflasha2`. The write permission was consumed before the attempt. There were no automatic retries, alternative flash targets, erase commands, direct NOR writes, or generic camera command passthrough.

The case-local recovery CLI required `--output`, the exact reviewed `--profile`, and `--expected-candidate-sha256`. Its `--source-checkout` option selected the reviewed source; a case-local default also existed. **Invoking that adapter was a write-and-reboot operation.** The expected hash came from a concrete candidate reviewed for the currently attached body. This guide does not package that adapter or supply a transferable write command or private candidate image. Any new recovery needs a separate review of its source, guards and body-specific evidence; this case's candidate hash cannot authorize another camera's recovery.

At **20:47:53 UTC**, the single flash returned `wrote 2 sectors to nflasha2` and `OKAY`. The adapter then read the **entire 20 MiB settings partition** back and required an exact candidate match. Only after that validation did it allow reboot, acknowledged at **20:47:55 UTC**.

The host result correctly said:

```text
status: SD_UPDATE_TRIGGERED_PENDING_CAMERA
flash_attempted: true
readback_verified: true
reboot_attempted: true
update_completed: false
```

The last value was not a failure report. It accurately distinguished a verified host trigger from a camera-side update that had not yet been observed completing. The later owner-confirmed result is recorded separately.

Host validation before this operation included ten protocol/guard mock tests and independent sparse replay and malformed-input checks. Those checks complemented the real readback; they were not hardware proof by themselves.

## 11. What happened after reboot, and why waiting mattered

The camera initially remained black without visible LED activity. The owner reported that condition at both six and ten minutes. Passive receive-only UART capture also produced no bytes.

One later RAM-entry attempt, approximately **20:58:37–20:59:07 UTC**, reached 100% host transmission but produced no camera UART and timed out waiting for Fastboot readiness. It did not reestablish a recovery session. This attempt is part of the record, not a recommended early retry after an update request.

Sony's [SD-card update troubleshooting guide](https://www.sony.co.uk/electronics/support/articles/00300065) explains that a black display can be normal during an update, and advises waiting more than 30 minutes before interrupting a stalled attempt. It describes trying a different prepared card and battery reinsertion, with update progress indicated by the access lamp. The recovery team adopted a conservative deadline after **21:30 UTC / 16:30 EST**, counting from the latest possible reset activity rather than only the first reboot acknowledgment.

No further RAM reset was to be sent if update-related LED activity appeared. MODE5 is a persistent settings request; a later cold start can still encounter it. A black screen or absent UART alone does not prove that interruption is safe or that the update never started.

After the wait, the owner reported switching the camera off, replacing the SD card and replacing the battery. Update-like blinking appeared, the display eventually showed USB mass-storage behavior, and the camera subsequently worked after disconnection.

The observation has important limits:

- The cold-power transition, replacement battery and replacement card occurred together, after the wait. Their individual effects were not isolated.
- The battery-out interval was not measured or confirmed to be one minute. Do not rewrite the history as a verified one-minute procedure.
- Cable disconnection **before that first successful restart was not confirmed**. All cables being unplugged was confirmed later during the final working-camera test.
- The replacement card's file was not independently hashed by the recovery host.
- A reboot `OKAY`, a completed upload bar, and the MODE5 write alone did not prove the native update had started. The later LED/display behavior and final firmware/photo test supplied the additional evidence.

The owner finally confirmed **Body 6.02**, took a photograph, viewed it in playback, and confirmed continued operation with **all cables unplugged**. No further experimental camera operation was needed to document the recovery.

## 12. Confirm completion and remove the recovery setup

After the camera returned to normal menus/live view and the update flashing had stopped, the owner was instructed to:

1. Switch the camera **OFF** and wait for the access light to go out.
2. Remove the **15-pin cable from the camera**, then disconnect the RP2040 from the Mac.
3. Turn the camera **ON with no cables attached**.
4. Open **MENU → Setup → Setup Option → Version → Body** and confirm **6.02**.
5. Take a photograph and play that photograph back.

The owner subsequently confirmed 6.02, photograph capture/playback, and operation with all cables unplugged. Do not treat USB mass-storage mode alone as the final acceptance test. If update flashing is still active, leave the battery/card in place and let that update finish before this disconnection sequence. Sony documents the normal update pattern as one, then three, then five flashes, followed by restart; the owner reported update-like flashing but did not count that exact pattern in this case.

## 13. Troubleshooting boundaries from this case

| Observation | Supported interpretation and next boundary |
| --- | --- |
| RP2040 ping works | The bridge responds; camera wiring and camera execution remain unproved. |
| Loader reaches 100%, no camera log | RP transmission completed. Do not treat it as successful RAM entry. |
| VID/PID visible, no usable USB interface | Enumeration is incomplete. Inspect the connection path and descriptors; do not infer a specific permission or wiring fault from that alone. |
| First native macOS Fastboot command works, next invocation stalls | The endpoint-reset mismatch is a plausible source-supported cause. The tested alternative was a persistent connection after a known successful RAM entry. |
| Backup incomplete or `.partial` files remain | Preserve the evidence; do not proceed to recovery writes. |
| Updater/profile, table, candidate or pre-write checks fail | Stop this flow. Do not widen the allowlist or remove the guard to force execution. |
| Flash, readback or reboot returns an error | Preserve logs. The adapter does not retry automatically; reassess the actual camera state before another operation. |
| Camera black shortly after MODE5 reboot | Update completion is unknown. Follow the observation window; do not repeatedly pulse reset. |
| Update-related lamp activity appears | Leave the update uninterrupted. Do not reload the RAM environment to investigate it. |

## 14. What was not done, and what to publish

A separate read-only NOR diagnostic helper was prepared during the investigation but **never run on the camera**. There was no physical NOR dump or direct NOR repair in this recovery. Its reviewed OSPI path can zero-pad failed reads, so a complete-length upload with a hash would not by itself establish a valid physical NOR backup. That unused investigation is not a missing step in the successful flow.

This publication includes the narrative and redacted receipts, with source/version references and upstream links. The case-local adapters and test results are described for auditability, not offered as a new generic camera-writing toolkit. Any later distribution of source must preserve its licenses and provenance: the Google protocol is Apache-2.0; PySIMG and the adapted sparse writer hook are GPL-3.0-or-later. The bridge, loader and recovery toolkit retain their respective upstream licenses as well.

The archived source notes distinguish licenses by component and note ambiguity in the historical camera-payload licensing. This report does not assert a single blanket license for all upstream firmware or redistribute those camera binaries.

Do not publish whole `nflasha*` dumps, settings candidates, calibration files, Sony `BODYDATA.DAT`, private serial numbers, or machine-specific paths. Link the official firmware and upstream repositories instead of redistributing large body-specific or vendor binaries.

This report's practical result is a recovered camera and an auditable account of the limited host write. Its central reproducibility constraint is that each future body needs its own evidence, backups, recognized updater and reviewed candidate—not this body's saved bytes.
