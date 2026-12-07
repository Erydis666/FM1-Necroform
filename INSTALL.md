# Install the Operator Overview build

This is an experimental FM-1 **application-only** image. Use an FM-1 with a working M-Bootloader installation and a USB data cable. The build was configured for the dev unit's measured flash map. Its writable PCM pool accepts only blank, recognized, or checksum-matched stock sectors. Other units and firmware histories have not been qualified.

1. With the FM-1 off, hold **REC** while switching it on to enter M-Bootloader download mode. Connect it to the desktop.
2. In [M-Flasher](https://jvitkauskas.github.io/m-apps/flasher/guide/), verify that the device is an FM-1. Back up the entire flash and retain the backup privately before installing.
3. Choose **Firmware** and select `outputs/fm1-dual-core-usb-operator-overview.fwsc`. Use the application firmware option. Leave the bootloader in place.
4. Restart the FM-1 and check audio and Home before loading user data. If needed, use the [M-Flasher recovery guide](https://jvitkauskas.github.io/m-apps/flasher/guide/) and your own backup.

## USB utilities on Windows

Run these in PowerShell from the extracted package folder. A Python installation with Tk is needed for the GUI.

```powershell
py -3 -m venv Studio/.venv
& .\Studio\.venv\Scripts\python.exe -m pip install -r Studio/requirements.txt
& .\Studio\.venv\Scripts\python.exe outputs/FM1_Uploader.py
```

The GUI uploads prepared `.fmpcm` samples and compiled reverb `.syx` files to selected slots. Use `prepare-fm1-sample.py ports` to check MIDI port names and `prepare-fm1-sample.py --help` for WAV conversion and command-line uploads. `compile-fm1-reverb.py input.wav output.syx` compiles a WAV impulse response you are allowed to use. Restart the FM-1 cold after a PCM upload to mount the sample.
