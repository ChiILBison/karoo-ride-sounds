# Ride Sounds for Karoo

Ride Sounds is a free-for-personal-use beta extension that plays speaker-tuned cues for ride events. It includes one built-in soundpack and one optional, nameable user soundpack.

## Download the official build

[Download Ride Sounds 1.0.0 beta 2 for Karoo 2 and Karoo 3](https://github.com/ChiILBison/karoo-ride-sounds/releases/download/v1.0.0-beta.2/Ride-Sounds-1.0.0-beta.2-Karoo2-Karoo3.zip)

**[Help fund Bison or Bust! on Venmo → @ObstinacyCC](https://venmo.com/u/ObstinacyCC)**

Ride Sounds is free. If you’d like to say thanks, all contributions go toward [Bison or Bust!](https://www.obstinacy.cc/), our annual National Bison Day ride to see a wild herd of bison near Chicago. Contributions are optional, aren’t tax-deductible, and don’t buy app features.

Share this page or the official link above. Do not mirror or send copies of the application. The source code is privately maintained and is not included in this repository or download.

Official ZIP SHA-256: `439f387a63e0f680010d46f656e96e48e9917e5619e30c2ad8a5adc33737a081`

Official APK SHA-256: `27a281bd4209cbdd7b025c79d1ea32da6e00bbeebe1549ab714f30a0df1b8036`

Official APK signing-certificate SHA-256: `02a7b16b6c87afd4c47d5cf7f65270f364180e7b4c738056af19f837c27be681`

**Beta 2** adds support for the audited Ki2 16.0 release, fixing the compatibility check that disabled the Di2 hood-button listener after a Ki2 update. It also adds 36 built-in Invincible tempos, **75–110 rpm**, with a saved target-cadence setting defaulting to **92 rpm**. Earlier segment-handoff and Ride Start fixes are retained. [Read the release notes](RELEASE-NOTES-1.0.0-beta.2.md).

The signed build passed **260 unit-test executions** and on-device cadence-entry/save tests. Installation, retained settings, and the background Ki2 connection were verified on a Karoo 3. Physical hood-button sound and ride verification of this update remain pending; automated tests do not establish audible success.

Built-in cue names: **Ride Start, Pause, Rush, Invincible, Cha-ching, Level-up, Completion, Climb, Bunnyhop, Blast, End, Extra, and Enter.**

## Status

- Karoo 3 behavior is inherited from the validated personal build and covered by automated regression tests.
- Karoo 2 installation is expected to work because the app supports Android 6 and later, but this public edition remains **beta** until a physical Karoo 2 ride test confirms event delivery and speaker behavior.
- The private Hammerhead Binder connection and Ki2 15.0 / 16.0 integration are **experimental**. Only audited publisher builds are accepted; unknown or modified Ki2 builds leave button sounds disabled with an explanation in the app.

## Easiest installation

1. Download the release ZIP and unzip it on a Mac, Windows PC, or Linux computer.
2. Follow [INSTALL.md](INSTALL.md) to enable developer mode and USB debugging on the Karoo.
3. Connect the Karoo by USB and approve its USB-debugging prompt.
4. Run the installer for your computer. It verifies the APK checksum before installing.
5. Open **Ride Sounds (Beta)** on the Karoo, review the settings, then enable the extension.
6. When finished, turn USB debugging off again.

The installer never removes another app. If Android reports a signature conflict, read the message and stop; uninstalling an older package would erase that package's settings and must be a deliberate manual choice.

**Updating from beta 1:** install beta 2 over the existing app using the installer. Do not uninstall or clear app data. Existing preferences and button assignments are preserved.

## Invincible cadence

- Enter a whole number from **75 to 110 rpm** under **Invincible target cadence**, then tap **Save cadence**. The default is **92 rpm**.
- Each number selects a pitch-preserving version of the built-in melody, with one musical beat per full pedal revolution. This is your chosen pacing target, not automatic cadence tracking or a calculation of your optimal cadence.
- Use **Preview Invincible** to hear it. A change during a segment applies to the next preview or segment; music already playing keeps its tempo.
- Duration remains independent: **11 seconds on every live segment**, or looping only on segments expected to last **under three minutes**, capped at three minutes.
- User sound files keep their recorded tempo. Other built-in cues are unchanged.

## User soundpack

Tap **Create or repair user soundpack folders** in the app. The template appears at:

`Download/Karoo Ride Sounds/User Soundpack/`

Each event folder may contain one optional file named exactly `sound.wav`. Missing sounds are allowed and remain silent. A malformed present file makes the pack unselectable and the app names the invalid category.

Every file must be:

- uncompressed PCM WAV;
- mono;
- 16-bit;
- 48,000 Hz;
- free of clipping;
- no more than 100 ms of leading silence; and
- within the duration printed in that event folder's instructions.

Use only audio you created or have permission to use and share.

## Optional in-app icon

Tap **Create custom icon folder** and copy `custom-icon.png` to:

`Download/Karoo Ride Sounds/App Icon/`

The file must be PNG, square, 72–512 pixels per side, non-animated, and no larger than 1 MB. It appears inside the settings screen only.

The installed app and Karoo Extensions list use the bundled example image. That installed icon is fixed in the official download. The optional image above appears only inside the Ride Sounds settings screen.

## Legal and privacy

See [RIGHTS_AND_SUPPORT.md](RIGHTS_AND_SUPPORT.md), [PRIVACY.md](PRIVACY.md), and [LICENSING.md](LICENSING.md).

Ride Sounds is proprietary software offered free for personal use. Share the official GitHub link, not copies of the application. Modification, rebranding, redistribution, resale, and soliciting donations or other compensation through copies or derivatives are not permitted. Voluntary donations made through the copyright holder's official link are not sales, do not buy ownership, a special license, or a service, and are not tax-deductible.
