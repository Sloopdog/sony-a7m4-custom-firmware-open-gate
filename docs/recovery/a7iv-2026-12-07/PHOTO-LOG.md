# Photographs from the troubleshooting and recovery process

These five images were supplied by the owner in the November timecode/recovery chat and the December 7 recovery chat. They document the available cable and wiring stages. Dates below are **submission dates**, not independently verified capture times; times are Eastern Standard Time (UTC−5).

The black display, update-like flashing, SD-card/battery replacement, and final Body 6.02 screen were described in text. No photographs of those stages were supplied. The final successful capture/playback test is an owner observation, not a pictured test in this gallery. See the [complete report](REPORT.md) for the sequence and the [technical evidence](TECHNICAL-EVIDENCE.md) for host results.

## November 25: cable considered during troubleshooting

![Packaged RCA audio/video cable considered during early troubleshooting](images/2026-11-25-cable-considered.jpg)

**Submitted at 8:15 a.m.** The owner photographed a packaged RCA audio/video lead while investigating connections after the camera stopped responding. This records an item considered during troubleshooting; it does not establish that this lead provided the required recovery signals. It was **not the final December RP2040 recovery cable**.

## November 29: breakout board and continuity investigation

![Green DJ-15P female test board with a cable plug seated in its connector](images/2026-11-29-multi-test-board.jpg)

**Submitted at 1:09 p.m.** The owner's DJ-15P female breakout/test board with a plug inserted, during the continuity investigation. The owner used a multimeter, but the photograph itself does not record resistance readings or establish all signal assignments. The numbering on this female board must not be substituted for the numbering on the later male breakout.

## December 7: service-contact side of the soldered connector

![Close-up of the service-contact face of the owner's Sony Multi breakout and soldered wires](images/2026-12-07-service-contact-wiring.jpg)

**Submitted at 2:46 p.m., before the camera connection.** One face of the owner's male Multi breakout, showing the service-side pad labels and soldered leads. The owner reported checking continuity and finding no shorts. This photo shows joints and connector-side routing; it does not show the RP2040-side terminations or independently prove the electrical checks. Compare the [guide's reference contact mapping](RECOVERY-GUIDE.md#reference-only-contact-mapping).

## December 7: USB-contact side of the same assembly

![Opposite face of the owner's Multi breakout showing the USB-contact pads and soldered data lead](images/2026-12-07-usb-contact-wiring.jpg)

**Submitted with the preceding photo at 2:46 p.m.** The opposite face shows the USB contacts and the separately wired USB data lead, with the plug inserted into the green test board. This helps explain why the setup needed both the RP2040 USB connection and a separate camera USB data connection to the Mac. Wire colors and visible solder joints are not substitutes for end-to-end measurements.

## December 7: wiring reference photographed from a screen

![Photograph of the upstream wiring diagram showing both Multi connector faces, a USB data lead and the RP2040-Zero](images/2026-12-07-wiring-reference-photo.jpg)

**Submitted at 2:51 p.m.** The owner photographed a wiring diagram displayed on a screen. It is **reference material**, not a photograph of the owner's completed RP2040 circuit. It depicts the separate USB data path and RP2040 service-signal path. The surrounding screen text is not an additional wiring specification; use the [reviewed guide](RECOVERY-GUIDE.md#3-hardware-distinguish-the-two-usb-connections) and verify the actual connector orientation.

**Artwork attribution:** the diagram is `images/multi_pinout.png` from [DavidBuchanan314/ILCE-7M4-RE, pinned revision e85e137](https://github.com/DavidBuchanan314/ILCE-7M4-RE/blob/e85e137fc3b88b7cb26e69faa9f1304184678ff7/images/multi_pinout.png). Its [upstream license](https://github.com/DavidBuchanan314/ILCE-7M4-RE/blob/e85e137fc3b88b7cb26e69faa9f1304184678ff7/LICENSE) permits the Markdown and attached images under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The owner supplied the screen photograph. This reference-photo derivative is shared under CC BY-SA 4.0; that separate license applies to this image, rather than the repository's default GPL-3.0-only contribution terms. Changes from the upstream artwork are the owner's screen photograph, HEIC-to-JPEG conversion and removal of identifying metadata; no wires or labels were redrawn. No upstream endorsement of this particular recovery is implied.

## Publication preparation and scope

- The first four photographs are owner-supplied documentation of physical equipment and are published at the owner's request under the repository's [contribution terms](../../../CONTRIBUTING.md).
- The November 29 PNG and December 7 HEIC were converted to JPEG for browser display. The other three images retain their supplied JPEG format. Publication copies preserve the full framing; no visual details were generated, retouched, or replaced.
- Identifying metadata was removed from publication copies. Display orientation and standard color profiles were retained where present. The original attachments were left unchanged.
- [Image manifest](evidence/image-manifest.json) records each published file's hash, dimensions, source category, submission time, conversion and license scope. It contains no private computer paths or location metadata.

Return to the [report](REPORT.md), [recovery guide](RECOVERY-GUIDE.md), or [case overview](README.md).
