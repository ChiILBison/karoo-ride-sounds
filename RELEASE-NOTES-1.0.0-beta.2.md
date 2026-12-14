# Ride Sounds 1.0.0 beta 2

Published December 13, 2026. Official signed beta for Karoo 2 and Karoo 3 testing.

## What's new

- **Di2 hood-button compatibility fix:** the previous release accepted only the audited Ki2 15.0 build. Updating Ki2 to 16.0 therefore disabled the listener. Beta 2 accepts the audited official Ki2 16.0 release as well as 15.0, while continuing to reject unknown or modified builds. Existing button assignments are preserved.
- **Selectable Invincible tempo:** 36 native-speaker versions cover every whole-number cadence from **75 to 110 rpm**, default **92 rpm**. Enter your target under **Invincible target cadence**, tap **Save cadence**, then try **Preview Invincible**.
- **Pitch preserved:** tempo changes keep the approved melody's notes and pitches. One musical beat represents one full pedal revolution. This is a user-selected target, not automatic cadence tracking or a calculation of optimal cadence.
- **Steady loop timing:** the loop clock follows the selected version. Changing the setting does not retime or restart music already playing; it applies to the next preview or segment.

## Unchanged

- Short mode plays for **11 seconds on every live segment**. Loop mode is eligible only for segments expected to last **under three minutes**, with a three-minute maximum.
- Earlier approach/start, overlapping-segment, completion, and Ride Start repairs are retained.
- Other built-in cues, radar policy, installed icon, existing preferences, and user soundpack support are unchanged. User audio files retain their recorded tempo.

## Installation and updating

Download `Ride-Sounds-1.0.0-beta.2-Karoo2-Karoo3.zip`, unzip it, and follow `INSTALL.md`. The ZIP includes USB-debugging instructions and installers for macOS, Windows, and Linux; Android Platform Tools are required.

Install over the existing beta 1 app. **Do not uninstall or clear app data**: an in-place update preserves preferences and button assignments. The package identity and production signing certificate are unchanged; Android version code increases to 2.

## Verification and beta limitations

- **260 unit-test executions passed**: 130 debug and 130 release, including all 36 tempos, duration limits, invalid-input handling, active-tempo preservation, exact Ki2 compatibility checks, and existing segment regressions.
- Release build and lint passed with **0 errors**; 102 non-blocking lint warnings remain, including untranslated interface strings.
- Installed on a Karoo 3; APK readback matched the release byte-for-byte. Existing settings and assignments survived, and the background Ki2 listener connected.
- Actual on-device cadence controls passed: 75 and 110 saved, 74 and 111 rejected, and 92 persisted after reopening the app.
- **Physical hood-button sound and ride verification remain pending.** Karoo 2 and SRAM configurations remain experimental until physically tested. Automated tests and a connected listener do not guarantee audible behavior on every setup.

## Integrity and licensing

- ZIP SHA-256: `439f387a63e0f680010d46f656e96e48e9917e5619e30c2ad8a5adc33737a081`
- APK SHA-256: `27a281bd4209cbdd7b025c79d1ea32da6e00bbeebe1549ab714f30a0df1b8036`
- APK signing-certificate SHA-256: `02a7b16b6c87afd4c47d5cf7f65270f364180e7b4c738056af19f837c27be681`

Free for personal, noncommercial use under the existing proprietary license. The APK is code-shrunk and obfuscated; source code and signing material are privately maintained and are not distributed. Modification, rebranding, redistribution, resale, and third-party monetization or donation solicitation are not permitted. Share the official GitHub page or release link.
