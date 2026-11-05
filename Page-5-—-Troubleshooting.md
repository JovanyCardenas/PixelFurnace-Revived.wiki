# Troubleshooting

This guide covers common problems when using PixelFurnace Studio with original Gameband hardware.

## Gameband Not Detected

**Error:** `Gameband HID 2A90:0021 not found.`

Try the following:

1. Disconnect and reconnect the Gameband.
2. Try another USB port.
3. Confirm the Gameband is recognized by Windows.
4. Close any other application that may be communicating with the Gameband.
5. Restart PixelFurnace Studio.

If the problem continues, check whether the device appears in Windows Device Manager.

## Multiple Gameband Interfaces Detected

The application may display an error if multiple matching HID interfaces are found.

Disconnect additional Gameband devices and retry.

This behavior is a safety precaution to avoid communicating with the wrong device.

## Configuration Validation Failed

PixelFurnace Studio checks configuration data before accepting it.

Possible causes include:

- An incomplete configuration read
- Invalid screen records
- Unexpected configuration lengths
- Checksum mismatches
- Unsupported or corrupted configuration data

Do not repeatedly attempt hardware writes when configuration validation fails.

Preserve the original configuration and report the issue.

## Clock or Date Is Incorrect

1. Verify your computer's time and timezone settings.
2. Connect the Gameband.
3. Open PixelFurnace Studio.
4. Select **Sync Date & Time**.
5. Confirm the displayed timezone information.
6. Wait for synchronization to finish.
7. Check the bracelet's Time and Date screens.

Version 1.1 addresses several timezone and DST issues, but hardware verification remains important.

## Display Orientation Changes

If the display appears flipped or changes orientation unexpectedly:

1. Stop making additional configuration changes.
2. Preserve a backup of the current configuration.
3. Record which operation caused the issue.
4. Report the problem on GitHub.

Version 1.1 no longer intentionally overwrites header word 6 during clock synchronization.

The exact interpretation of this field is still being investigated.

## Changes Are Not Appearing

1. Confirm you selected an editable scrolling screen.
2. Generate or draw the desired content.
3. Review the preview.
4. Click **Apply Changes**.
5. Complete the confirmation steps.
6. Wait for verification to finish.

Remember that editing the preview alone does not write changes to the Gameband.

## Application Does Not Open

If the Windows executable does not start:

- Verify that you downloaded the correct Windows release.
- Extract the ZIP before running the application, if applicable.
- Check whether Windows Security blocked or quarantined the file.
- Download a fresh copy from the official GitHub Releases page.

Do not disable your security software globally.

## HID Communication Timeout

A timeout may indicate that the Gameband did not respond to a command.

Try reconnecting the device and reading the configuration again.

Avoid disconnecting the device while a configuration write is in progress.

## Restoring a Backup

If a recent change caused problems and the Gameband can still be read normally:

1. Enable Advanced Mode.
2. Click **Restore Backup**.
3. Select a valid 4096-byte configuration backup.
4. Review the confirmation.
5. Follow the guarded restore process.

Restoration is not guaranteed to recover every hardware or configuration failure.

## Reporting a Problem

If an issue is not covered here, open a GitHub Issue:

[[Report an Issue](https://github.com/JovanyCardenas/PixelFurnace-Revived/issues)](https://github.com/JovanyCardenas/PixelFurnace-Revived/issues)

Include:

- Windows version
- PixelFurnace Studio version
- What you were trying to do
- What happened
- Exact error message, if available
- Steps to reproduce the problem
- Whether the Gameband was detected successfully

Do not publicly upload configuration backups without checking them for personal information.

Community discussion and troubleshooting are also welcome through [[GitHub Discussions](https://github.com/JovanyCardenas/PixelFurnace-Revived/discussions)](https://github.com/JovanyCardenas/PixelFurnace-Revived/discussions).