# Sony α7 IV recovered after an experimental firmware failure

**Outcome: recovered on December 7, 2026.** The owner confirmed **Body 6.02**, took a photograph, played it back, and reported normal operation with all recovery cables disconnected.

The camera had been unresponsive since an experimental timecode firmware update prepared with OpenAI Codex on November 25. It showed a black rear display and viewfinder, no access light, no sound, and no normal USB connection. Recovery used an RP2040-Zero and a Sony Multi-terminal service cable to enter a temporary RAM Fastboot environment, followed by a verified MODE5 SD-update trigger and Sony's official 6.02 package.

The first software reboot produced no visible update. After waiting, the owner switched the camera off, replaced the SD card and battery, and saw update-like flashing followed by a working display and USB mass-storage mode. **These changes happened together; the evidence does not identify the card, battery, cold restart, or waiting time as the single decisive factor.**

## Read the case

- [Full incident and recovery report](REPORT.md): previous working state, the failed experiment, symptoms, unsuccessful attempts, the successful sequence, and evidence limits.
- [Detailed recovery instructions and case procedure](RECOVERY-GUIDE.md): hardware, wiring reference, software preparation, USB troubleshooting, the guarded trigger, and final verification.
- [Technical evidence and source references](TECHNICAL-EVIDENCE.md): versions, hashes, command receipts, limitations, and upstream attribution.
- [Photographs from troubleshooting and recovery preparation](PHOTO-LOG.md): five captioned images from the November and December chats.
- [Redacted machine-readable recovery summary](evidence/recovery-summary.json).

This is a report of **one recovered ILCE-7M4**, not a promise that every black-screen camera can be recovered this way. It is not a new firmware release or an endorsement of the experimental timecode image. Direct Tentacle-to-camera timecode was never established by this work.

## Recovery sequence on this camera

1. A correctly configured **OPEN_DRAIN RP2040-Zero bridge** enabled temporary RAM recovery access.
2. A replacement USB adapter/hub and a persistent Mac USB transport allowed reliable reads and a narrowly scoped settings write.
3. The host created and verified the camera's **MODE5 SD-update trigger**. The host did not directly flash a complete official firmware image or the physical NOR.
4. The owner supplied Sony **6.02 BODYDATA.DAT in slot 1**, then performed the final card/battery/power sequence after the observation period.
5. The camera returned to operation and passed the owner's version, photograph, playback, and disconnected-operation checks.

The report distinguishes host measurements from owner observations. It includes corrected advice where earlier guidance was inadequate. No new recovery commands were sent after the successful camera test.

## Publication scope

This folder publishes the requested reports, procedure, photographs, and selected redacted evidence. It does not contain complete Sony firmware, personal camera backups, calibration data, a raw private-chat export, or a portable camera-writing toolkit. Obtain official firmware from [Sony](https://www.sony.com/electronics/support/e-mount-body-ilce-7-series/ilce-7m4/software/00280505). Existing upstream projects are credited in [Technical evidence](TECHNICAL-EVIDENCE.md).

The photographs cover the available cable and wiring stages. No photographs of the black display, update flashing, or final Body 6.02 screen were supplied; those stages are documented through the owner's reports and the saved host evidence. The photographed wiring diagram is labeled as reference material, not a photograph of the completed circuit.

The documents were prepared with Codex from the owner's two relevant chats, installation records, recovery logs, and final physical checks. They are published at the owner's request under this repository's contribution terms.
