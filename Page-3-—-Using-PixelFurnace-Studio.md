# Using PixelFurnace Studio

PixelFurnace Studio allows you to customize the original Minecraft Gameband's 20×7 LED display using a modern Windows application.

This guide covers the main editing features and safe hardware operations.

## 1. Reading Your Gameband

1. Connect the Gameband to your computer.
2. Launch PixelFurnace Studio.
3. Click **Read Gameband**.
4. Wait for the application to read and validate the configuration.

The application automatically creates a backup after a successful read.

Backups are stored in the `gameband_backup` directory relative to the application's working directory.

**Recommendation:** Keep copies of your original configuration backups before making changes.

## 2. Understanding the Interface

PixelFurnace Studio has two interface modes.

### Simple Mode

Simple Mode is enabled by default.

It provides access to:

- Reading the Gameband
- Synchronizing date and time
- Applying configuration changes
- Selecting screens
- Generating scrolling text
- Editing pixels
- Previewing scrolling content

### Advanced Mode

Enable **Advanced mode** using the checkbox in the application.

Additional controls include:

- Open Backup
- Save Candidate
- Restore Backup
- Add Text / Pixel Scroll
- Delete Screen
- Move Up / Move Down
- Timing word editing
- Diagnostic log

Advanced Mode is intended for users who want more control over the stored configuration.

## 3. Creating Scrolling Text

1. Read the Gameband configuration.
2. Select an existing Text / Pixel Scroll screen.
3. Enter a message into the **Text** field.
4. Click **Generate**.
5. Review the generated pixels and scrolling preview.
6. Click **Apply Changes** when satisfied.

The built-in font supports uppercase letters, numbers, spaces, and a limited set of punctuation.

Unsupported characters will produce an error.

## 4. Drawing Custom Pixel Artwork

The Gameband has a monochrome LED display with:

- 20 columns
- 7 rows

PixelFurnace Studio allows you to edit a wider scrolling canvas.

### Drawing Controls

- **Left-click:** Turn a pixel on
- **Right-click:** Turn a pixel off
- **Clear:** Remove the current artwork
- **Horizontal scrollbar:** Navigate across a longer design

The preview displays a 20-column portion of the design, matching the bracelet's display width.

Use the preview arrow buttons or **Play Scroll** to inspect the scrolling effect.

## 5. Managing Screens

Enable Advanced Mode to access screen management.

### Adding a Screen

Click **+ Text / Pixel Scroll** to add a new scrolling screen.

### Deleting a Screen

Select a screen and click **Delete Screen**.

The application requires confirmation before deleting it.

### Reordering Screens

Select a screen and use **Move Up** or **Move Down** to change its position.

### Built-in Screens

The Gameband supports built-in Time and Date screen types.

These are different from editable scrolling text screens.

Legacy animation screens may be read and preserved, but animation editing is not supported.

## 6. Synchronizing Date and Time

Click **Sync Date & Time** to synchronize the Gameband's clock with your computer.

The application:

1. Reads and validates the existing configuration.
2. Creates a backup.
3. Determines the current UTC offset.
4. Checks for a future timezone offset transition.
5. Updates the relevant timezone configuration fields.
6. Writes and verifies the configuration.
7. Synchronizes the Gameband's real-time clock.

Version 1.1 includes fixes for DST detection, timezone formatting, and preservation of the configuration field believed to control display orientation.

**Important:** Make sure your computer's date, time, and timezone are correct before synchronizing.

## 7. Applying Changes Safely

After editing a screen:

1. Click **Apply Changes**.
2. Review the confirmation dialog.
3. Confirm the hardware write.
4. Enter `APPLY` when prompted.
5. Keep the Gameband connected until the process finishes.

PixelFurnace Studio uses a guarded writing process that includes:

- Fresh configuration reading
- Automatic backup
- Configuration validation
- Block-by-block writing
- Readback verification
- Configuration commit
- Final verification

Do not disconnect the Gameband during a write operation.

## 8. Saving and Restoring Configurations

### Save Candidate

Save the current configuration to a `.bin` file without writing it to the Gameband.

### Open Backup

Load a previously saved configuration into the editor.

### Restore Backup

Select a valid 4096-byte Gameband configuration backup and restore it using the guarded writing process.

Only restore configurations from trusted sources and compatible hardware.

## Limitations

- Animation creation and editing are not currently supported.
- Minecraft launcher and game functionality have not yet been restored.
- Hardware compatibility testing is ongoing.
- The application is currently focused on Windows.

For connection issues or configuration errors, see [[Troubleshooting](https://chatgpt.com/c/Troubleshooting)](Troubleshooting).