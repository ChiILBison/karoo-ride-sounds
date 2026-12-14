# Ride Sounds 1.0.0 beta 3

## Karoo-native updates

Beta 3 connects Ride Sounds to Karoo's native application-update feed. A direct signed APK is now available alongside the ZIP installer, with checksum files for both.

**Already using beta 1 or beta 2? Install beta 3 once manually.** Install over the existing app; do not uninstall or clear app data. Those older builds do not contain the update-feed connection and cannot discover it just because it was published on GitHub.

After installing beta 3:

1. Connect the Karoo to the internet.
2. Open **Extensions → Ride Sounds** and check its app details for an offered update.
3. Confirm installation when an update is offered. Ride Sounds does not silently install software.

Karoo controls update-check timing and the update interface. This is not a guarantee of a pop-up immediately after every GitHub release. Karoo 2's native update screen remains unverified; the USB installer remains available.

On the newer Karoo, you may also share this release's direct **APK link** to the Hammerhead Companion app for installation. Do not share the ZIP as an APK. See [Hammerhead's instructions](https://support.hammerhead.io/hc/en-us/articles/31576497036827-Companion-App-Sideloading).

## What's changed—and what hasn't

- Added the SDK's native update-feed connection, a stable public application manifest, and version-specific signed APK downloads.
- Added release-contract checks for the feed's schema, package name, versions, download URL, and application-level metadata.
- No custom background updater, networking permission, or package-install permission was added to Ride Sounds.
- Preserved beta 2's Ki2 15/16 compatibility, 75–110 rpm cadence choices/default92, existing sound patterns, icon, preferences and button assignments, and segment/radar behavior.
- Same package identity and production signing certificate; Android version code increases to 3.
- This does not enroll the app in SRAM's public Extension Library catalog or claim SRAM approval.

## Beta limitations

Verification: **268 unit-test executions passed** (134 debug and 134 release),
including the native update-feed contract tests. Release lint/build passed with
0 errors and 102 non-blocking warnings. The compiled APK's update metadata,
package, version, and unchanged production signing certificate were checked.

Native update integration follows Hammerhead's SDK contract. A current-version details screen is not proof that a future higher-version prompt has been exercised. Karoo 2, SRAM button configurations, and audible hood-button/ride acceptance remain subject to physical testing. Earlier beta 2 tests established saved cadence behavior and a connected Di2 listener, not guaranteed audible operation on every setup.

Free for personal, noncommercial use under the existing proprietary license. Source code, signing credentials and private restorable archives are not distributed. Share the official GitHub page or release link.

## Integrity

- ZIP SHA-256: `b7831ff57c5e9fdf5a7b8dbc8576077730fb1c6976f15df068cecf57b274853a`
- APK SHA-256: `c60a895087da2fd68e42ce53476d03203be7dfe398f032ca0a39a8d0a9d273a0`
- APK signing-certificate SHA-256: `02a7b16b6c87afd4c47d5cf7f65270f364180e7b4c738056af19f837c27be681`
