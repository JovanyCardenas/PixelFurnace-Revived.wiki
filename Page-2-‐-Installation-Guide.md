# Installation Guide

This guide explains how to install and run PixelFurnace Studio on Windows.

## Requirements

- Windows 10 or Windows 11
- An original Minecraft Gameband bracelet
- A working USB connection
- The latest PixelFurnace Studio Windows release

Python is not required when using the standalone executable.

## Downloading PixelFurnace Studio

1. Visit the [[PixelFurnace-Revived Releases](https://github.com/JovanyCardenas/PixelFurnace-Revived/releases)](https://github.com/JovanyCardenas/PixelFurnace-Revived/releases) page.
2. Find the latest Windows release.
3. Download `PixelFurnaceStudio.exe` or the Windows ZIP package, if available.
4. If you downloaded the ZIP, extract its contents to a folder.
5. Run `PixelFurnaceStudio.exe`.

The application should open with the PixelFurnace Studio interface.

### Windows Security Notice

PixelFurnace Studio is currently distributed without a commercial code-signing certificate.

Windows SmartScreen may display a warning when launching an unsigned application.

Only run files downloaded from a release you trust. Do not disable Windows security protections globally.

## Connecting Your Gameband

1. Connect your original Gameband to a USB port.
2. Open PixelFurnace Studio.
3. Click **Read Gameband**.
4. Wait for the application to retrieve and validate the configuration.
5. The stored screens should appear in the editor.

PixelFurnace Studio communicates with the Gameband directly using USB HID.

No original Gameband cloud service is required for LED configuration.

## Running From Source

Developers can run PixelFurnace Studio using Python.

### Requirements

- Python 3
- `hidapi`
- `Pillow`

Clone the repository:

```bash
git clone https://github.com/JovanyCardenas/PixelFurnace-Revived.git
cd PixelFurnace-Revived
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Start the application:

```bash
python PixelFurnaceStudio.py
```

On Windows, you can also use `Launch from Source.bat` if it is included in your checkout.

## Building the Windows Executable

The project includes a Windows build script:

`Build Windows EXE.bat`

Run this script from the project directory to install the necessary build dependencies and package the application using PyInstaller.

The generated executable will be located at:

`PixelFurnace Studio Windows/PixelFurnaceStudio.exe`

The executable includes the Python runtime and application resources.

## macOS and Linux

Official macOS and Linux builds are not currently provided or verified.

The Python application may require platform-specific changes and testing, especially for HID device access.

## Next Steps

After installing the application, see [[Using PixelFurnace Studio](https://chatgpt.com/c/Using-PixelFurnace-Studio)](Using-PixelFurnace-Studio) to learn how to customize your Gameband.