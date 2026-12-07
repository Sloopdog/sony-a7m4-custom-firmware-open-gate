# Sony α7 IV firmware failure and successful recovery

**Incident:** November 25–December 7, 2026. **Result:** the owner confirmed firmware **6.02**, photograph capture, photograph playback, and normal operation with all recovery cables unplugged.

This report reconstructs the incident from the earlier timecode-development chat, installation records, the December 7 recovery chat, saved host logs, and the owner's physical observations. It distinguishes observations from inferences. The exact internal cause of the original boot failure remains undetermined.

The successful recovery combined a temporary RP2040/Fastboot entry, a verified MODE5 SD-update trigger, Sony's official 6.02 package, and a later owner-performed power/card/battery sequence. The camera did not visibly start updating immediately after the first host-requested reboot. Its display returned after the later sequence.

For the procedure, see [Recovery guide](RECOVERY-GUIDE.md). For hashes and redacted receipts, see [Technical evidence](TECHNICAL-EVIDENCE.md).

## 1. Before recovery: the experiment and the failure

On November 25, 2026, a working Sony α7 IV (ILCE-7M4) went dark after its owner started an experimental firmware update prepared by OpenAI Codex. The experiment was intended to check whether a Tentacle SYNC E could send timecode directly through the camera’s Multi terminal. The rear screen and viewfinder went black, the access lamp stayed off, and the Mac stopped seeing the camera. The owner confirmed on December 7 that the camera was working again on Sony 6.02 and could take and play back a photo with the cables disconnected.

### November 24, 2026 · The camera worked before the timecode experiment

The owner initially reported official Sony firmware 6.02. Temporary open-gate tests produced playable 3840 × 2560 and 5760 × 3840 clips. A subsequent custom open-gate installation restarted successfully, reconnected over USB and recorded two further 5760 × 3840 clips. The camera displayed **6.01**, the version label used by the custom build. The owner also reported that the C3-button de-squeeze control appeared to work. This history explains why both 6.01 and 6.02 appear in the records.

That evening, a separate timecode experiment succeeded over USB. The Mac read MIDI timecode from the Tentacle and sent a timecode preset to the Sony. The owner watched the hours, minutes and seconds match on the two displays. The requested feature was a direct Tentacle-to-camera connection that could work on a shoot without the Mac. The earlier test had established that the Sony accepted a preset over USB.

### November 24–25 · What the receiver test actually established

With the camera working, the owner disconnected, connected and disconnected the Tentacle adapter. Camera-side readings tracked all three cable states. This established accessory detection. Reading valid LTC timecode through the port remained unproven.

Codex built a first diagnostic on top of the working custom firmware. It changed the camera’s CP firmware image and its checksum. Its intended purpose was to capture input for inspection. Setting the internal camera clock from that input was still unfinished. Offline tests covered package integrity, modeled startup and the receiver logic. Some diagnostic code would run during startup, before the owner could request a capture. The team had never observed that startup on a physical α7 IV. The saved material included the updater partition and previous working package, while recovery of an unbootable body had never been demonstrated.

### November 25 · The failed physical test

Times below are U.S. Eastern Standard Time (UTC−5). The Mac recorded installer and USB timestamps. The owner supplied the display and lamp observations.

| Time | What happened |
| --- | --- |
| Around 7:26 a.m. | The Mac finished six preparation stages. Codex had placed the diagnostic package on the slot 1 card. The owner confirmed a charged genuine Sony battery and that the Tentacle was unplugged. The installer reported success for its own preparation steps. Its records contained no camera-side installation result. |
| By 7:33 a.m. | After unplugging USB and selecting **Software Update → Execute**, the owner reported a black screen and no red access light. The viewfinder was black too. No completion screen or normal restart was observed. |
| Around 7:46–7:57 a.m. | After waiting at least 15 minutes, the owner followed Codex’s instructions to remove the battery for three minutes and try again. The owner then tried Sony’s 30-second shutter-button reset. The body showed no light or display after either attempt. A passive USB-C check at 7:53 a.m. found no Sony camera. |
| Around 8:07–8:10 a.m. | The Mac also failed to see the camera over its Multi/Micro USB port. The same cable and host connection successfully detected an NVIDIA Shield. Reconnecting the Sony again produced no camera USB device. The Shield accounted for the fastboot device seen during the cable test. |

The November record establishes the sequence and the loss of normal boot. It does not identify which internal update stage completed or which component first failed. The planned post-update input-capture test was never reached. The previous C3 firmware package and the updater backup were preserved, but neither furnished a demonstrated way to recover the unresponsive camera that morning.

The owner also shared a [photograph of a packaged RCA A/V cable](PHOTO-LOG.md#november-25-cable-considered-during-troubleshooting) while investigating connections that morning. That cable was considered during troubleshooting; it was not the final December recovery lead.

### Codex’s role

The owner asked Codex to develop the direct timecode feature and agreed to test it. Codex designed the diagnostic, judged it ready for a first physical trial, prepared the card and directed the owner to press **Execute**. The technical error in that decision was treating offline startup tests as sufficient to risk a working body without a demonstrated route back. The owner followed the instructions. Nothing in the contemporaneous observations identifies an owner action as the cause of the boot failure.

Codex also used a 15-minute troubleshooting threshold when advising battery removal. Sony’s guidance specifically for a stalled **memory-card update** says to wait **more than 30 minutes** before removing the battery. The displays were already black and the lamp already dark before the reset. The records cannot establish whether waiting longer would have changed the outcome. [Sony’s memory-card update guidance](https://www.sony.co.uk/electronics/support/articles/00300065)

### November 29 · Recovery was still pending

The owner used a multimeter to identify connections on an available cable and breakout board. The measurements alone did not identify all the signals needed for recovery. A read-only audit also distinguished two saved updater images. The earlier image contained an updater and kernel matching Sony 6.02. The later image, captured before the receiver test, contained a modified updater. The November recovery tool’s compatibility list did not recognize those saved updater images. No recovery write or successful boot was recorded that day.

![Owner's green DJ-15P female test board with a cable plug inserted](images/2026-11-29-multi-test-board.jpg)

*Submitted November 29: the owner's breakout/test board during continuity investigation. Its pad labels are not interchangeable with the later male connector's labels. [Photo context](PHOTO-LOG.md#november-29-breakout-board-and-continuity-investigation).*

The owner retained the official Sony 6.02 package and requested recovery that would preserve the body’s calibration. By the end of November, neither normal USB operation nor direct Multi-port timecode reception had been restored or demonstrated. The successful December camera test closed the boot-recovery incident. Direct Tentacle timecode remained unverified.

## 2. December 7: symptoms and equipment at the start

At 1:48 p.m., the owner described the body as doing nothing when switched on or off: no lights, no sounds, and no display. This was an unresponsive body after an experimental update, not a functioning camera being updated through its menus.

The owner had obtained an RP2040-Zero and wired a 15-pin Sony Multi-terminal breakout. Both a USB-C lead for the RP2040 and a separate USB data lead from the Multi breakout were needed at the Mac. The RP2040 handled boot-entry/control signaling; the breakout's data connection carried camera USB traffic. The camera used its own battery.

The owner supplied close-up wiring photographs and reported continuity checks and no shorts. That report was not an independent electrical measurement by the assistant. The build used OPEN_DRAIN signaling, without UART_TX, rather than substituting a historically bundled bridge binary with a different electrical configuration. Pad numbers applied to the pictured/reference breakout, not automatically to every board sold as a Sony 15-pin breakout.

![USB-contact face of the owner's soldered Sony Multi breakout](images/2026-12-07-usb-contact-wiring.jpg)

*Submitted December 7: the USB-contact face of the recovery cable assembly. The [photo log](PHOTO-LOG.md) also shows the opposite service-contact face and the reference diagram the owner used. These photographs do not show every RP2040-side termination or independently verify continuity.*

The camera stayed disconnected during the initial RP2040 programming. Holding BOOT while connecting the RP2040 made the RPI-RP2 drive appear. The exact board was identified as RP2040-Zero; the reviewed build was copied to it, and the board later appeared as a serial bridge. A successful bridge ping proved communication with the RP2040, not with the camera.

## 3. Recovery timeline

All times below are **Eastern Standard Time (UTC−5), December 7, 2026**. A time attached to an owner report is the time the report arrived, not an assertion that every physical action happened at that exact second.

| Time | Action and evidence | Result |
| --- | --- | --- |
| 1:43–2:35 p.m. | Recovery planning; owner described an unresponsive body, obtained RPI-RP2, and identified the RP2040-Zero. | Host bridge preparation could proceed with the camera disconnected. |
| 2:46–3:04 p.m. | Wiring photographs and owner-reported no-short checks; reviewed OPEN_DRAIN-only bridge build; RP2040 reconnected without BOOT. | The bridge enumerated normally and answered its ping. |
| By 3:19 p.m. | Owner connected the camera while off, then confirmed it ON with a charged Sony battery and both USB paths attached to the Mac. | The RAM-entry procedure was attempted. |
| Around 3:20 p.m. onward | Temporary payload produced `[mira] fastboot ready`; USB visibility was intermittent. | Camera execution in the RAM recovery environment was established, but reliable host data access still needed work. |
| 3:24–3:28 p.m. | Camera data cable replugged at the Mac, accessory prompt checked, different Mac port tried with the Apple adapter. | Owner saw no accessory-approval prompt. The data path remained unreliable. |
| 3:33–3:35 p.m. | Official 6.02 file and first SD-card copy were hashed and matched. Card safely ejected; owner inserted it into slot 1 and turned camera ON. | A verified official update was available to the camera. |
| 3:40 p.m. | Owner changed the camera data path to another adapter/hub. Host used one persistent libusb connection. | Reliable data access became possible. |
| From 3:40:37 p.m. | Six required recovery partitions were read and checked; a subsequent probe also succeeded. | 125,763,584 bytes captured. This was not a whole-camera or physical NOR backup. |
| 3:47:53 p.m. | One guarded MODE5 settings write returned `wrote 2 sectors to nflasha2`. | Only two settings sectors were written by the host; full 20 MiB readback matched the prepared candidate. |
| 3:47:55 p.m. | Camera acknowledged the host's reboot command. | The host had requested the SD update; completion was still unknown. |
| 3:48, 3:54, 3:58 p.m. | Owner reported no screen or lights immediately afterward, at six minutes, and at ten minutes. | No visible evidence that the official updater had begun. |
| Approximately 3:58:37–3:59:07 p.m. | A new RAM-entry attempt sent its reset pulse but received no UART output or ready message. | It timed out. No additional persistent write was performed. |
| 3:59–4:14 p.m. | Owner clarified the earlier red flashing happened during reads, asked about 1.05, and prepared another card. Sources and logs were reviewed. | No evidence required 1.05. A deeper NOR repair was researched but not executed. |
| Before 4:30 p.m. | Further reset attempts were stopped. Sony's memory-card-specific guidance was checked; the wait was conservatively counted from the latest possible reset. | The owner was asked to leave power and connections alone until after 4:30. |
| By 4:35 p.m. | Owner reported switching OFF after 4:30, replacing the SD card and battery, seeing update-like flashing, then a working screen with USB mass-storage mode. | The first reported normal screen/USB operation since the failure. Owner disconnected USB and reported the body seemed to work. |
| 4:43 p.m. | After instructions to remove the remaining bridge and test disconnected operation, owner reported Body **6.02**, a captured photo and successful playback, with cables unplugged. | Operational recovery confirmed by the owner. No further recovery command was needed. |

## 4. What did not work, and what each result meant

### Normal power and USB checks before hardware recovery

The November battery-removal and shutter-button resets did not restore the display. USB-C and Multi/Micro USB checks did not reveal a normal Sony device. The working cable test with a different device established that the cable could carry USB data; it did not diagnose the Sony's internal fault.

### Early USB connection attempts during recovery

The camera sometimes appeared with USB vendor/product information but without usable configuration/interface information. libusb returned an I/O/not-ready error in some attempts. Replugging and moving ports did not by themselves provide the final reliable workflow. No accessory prompt appeared for the owner.

The original Apple adapter was present during unreliable enumeration. Reliable reads followed both an adapter/hub change and transport changes. The evidence does not prove that the Apple adapter was defective or that all such adapters are incompatible.

### Separate native Fastboot commands on this Mac

A native Fastboot product query worked, but a later separate invocation stalled. Source review suggested a USB endpoint-toggle mismatch: the Mac Fastboot implementation cleared endpoint stalls/toggles when reopening, while the camera payload did not fully reset the device-side state for that request. This remained a source-supported hypothesis, not a USB-analyzer measurement.

The successful workaround retained one libusb device handle/interface for the operation and reused the existing Google Python Fastboot protocol. It avoided endpoint clearing, alternate-setting changes, packet flushing and repeated opening between commands. The guarded reader, followed by the recovery writer, then completed. This was a host transport adaptation; it was not a new experimental camera firmware image.

### First reboot after the MODE5 trigger

The host's write/readback/reboot receipts were successful, but the camera remained dark. A reboot `OKAY` means the request was acknowledged; it is not proof that the native updater started or finished. The passive UART capture contained zero bytes. A later RAM re-entry also returned no ready message. The internal reason was not identified.

The red blinking reported during earlier data reads was not evidence of a Sony SD update. The later flashing accompanied a returned screen and ultimately version 6.02 and working photo capture/playback; that outcome was much stronger evidence.

### The observation-window correction

The initial December diagnostic re-entry was attempted after roughly ten minutes of darkness. It sent a reset pulse, even though no persistent write followed. That was earlier than the over-30-minute memory-card troubleshooting threshold later found in Sony's documentation. After discovering the specific guidance, the assistant stopped further resets and extended the wait to after 4:30 p.m., measured conservatively from that latest possible restart.

This correction matters when reusing the account. The ten-minute attempt is recorded as something that happened, **not an instruction to reproduce**. A silent screen alone should not be used to justify repeatedly resetting a possibly active update.

## 5. What the saved firmware and logs showed

The pre-trigger camera update log reported earlier MODE6 update stages, including NOR programming, ending with `Updater: END. User Update OK`. Its internal dates were not a reliable calendar. This was a log read **before** the successful December recovery. It did not prove that the later MODE5 attempt had started.

The eMMC CP application read from the camera exactly matched the failed diagnostic firmware prepared during the earlier experiment. It differed from the last working custom CP image and from official Sony 6.02. This established that the experimental CP file had reached eMMC storage. The camera's actual physical NOR copy was never read, and no fault address or crash trace was obtained. Therefore the report does not claim a specific CP instruction, NOR corruption, or hardware defect as the proven root cause.

The existing updater was modified but recognized by the pinned recovery compatibility profile. Earlier November compatibility-list mismatches were not bypassed: the current source/profile was retrieved and checked in December. The selected official package was independently identified by its verified hash.

## 6. The sequence that succeeded

The host reused the recovery project's logic to create the MODE5 settings trigger. It preserved the checked settings filesystem and existing personalization data within that narrowly scoped candidate, read the full settings image back, and only then requested reboot. The camera's own updater was expected to read official BODYDATA.DAT from slot 1.

When no visible update followed, the owner waited and prepared another card. The successful physical sequence, in the owner's words normalized for readability, was:

1. After 4:30, turn the camera off.
2. Replace the SD card with the prepared alternate card.
3. Replace the battery.
4. Observe flashing like a firmware update.
5. Observe the display returning and showing USB mass-storage mode.
6. Disconnect USB, then remove the remaining recovery setup as instructed.
7. Check version 6.02 and verify capture/playback with cables unplugged.

The exact battery-out duration, battery charge readings at the final swap, alternate-card make/capacity/format, exact update duration, and exact cable-disconnection sequence before the first returned display were not recorded. The owner reported disconnecting USB **after** mass-storage mode appeared. The guide must not convert a proposed minute-long reset or proposed earlier cable removal into an action proved to have occurred.

Several variables changed together. The report cannot decide whether a cold power cycle was necessary for the pending trigger, whether the replacement card was better accepted, whether the battery state mattered, or whether waiting contributed. It can say that the **combined recovery preparation and final sequence succeeded on this body**.

Firmware **1.05 was not installed**. Sony specifies it as an intermediate step for cameras on 1.01 or earlier; this body had already run 6.x. No downgrade, donor-camera backup, direct host NOR write, or board replacement was needed in this recovery.

## 7. Confirmed outcome and remaining limits

At 4:43 p.m. the owner confirmed all four acceptance checks:

- Camera displayed **Body 6.02**.
- A photograph could be taken.
- That photograph could be played back.
- The camera worked with the cables unplugged.

That closes the reported boot-failure recovery. It does not establish that every lens, video mode, network feature, calibration value, or previously modified updater component was exhaustively tested. No post-success internal firmware readback was performed, and none was needed to prepare this report. Direct Tentacle timecode remained unverified; this recovery should not be presented as a successful timecode modification.

## 8. Lessons from the case

- A diagnostic firmware that executes code during boot can prevent the very diagnostic path it was meant to enable. Offline checks and a valid container are not physical startup validation.
- Have a proven recovery entry and appropriate hardware available before testing persistent boot-time firmware changes. A saved package alone is not a rollback mechanism for a camera that no longer reaches its updater.
- Distinguish RP2040 enumeration, RAM Fastboot, readable camera storage, a verified settings write, native updater execution, and successful normal operation. Each is a different milestone.
- Preserve the full failure chronology. A successful host receipt should not erase a later dark-screen observation.
- Follow the memory-card-specific waiting guidance. Do not treat historical early resets as the preferred recovery procedure.
- Attribute uncertain causes correctly. This recovery supports the combined method on one body; it does not prove that a particular card, battery, adapter, or timeout caused the failure.

## 9. Supporting material

- [Detailed guide](RECOVERY-GUIDE.md)
- [Technical evidence, exact hashes and source references](TECHNICAL-EVIDENCE.md)
- [Captioned photographs from the two chats](PHOTO-LOG.md)

The November and December private chats were reviewed for this report. Selected technical receipts are included with personal paths and device identifiers omitted. The report is the requested publishable account; raw chat transcripts, personal camera backups and complete Sony firmware are not published here.
