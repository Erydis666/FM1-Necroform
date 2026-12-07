# FM1-Necroform ver. Operator Overview

An application-only firmware for the FM-1.

BASIC USAGE GUIDE:

HOME button takes you to home screen.

FX opens effects menu. Press SAVE to retain current effects settings. On the Echo effect screen it saves the preset (every preset saves its own echo; reverb and chorus are global.)

SEQ opens Operator Overview. Handy for building the algorithm. You might want to start here after creating a new patch.

EDIT opens edit menu. Knob 4 jumps through parameter categories. REC initializes patch, SAVE saves patch, GLO recalls last saved patch. Mod matrix is in MODULATIONS category. To use a new patch slot, change the patch slot in the editor and press save. It does not ask confirmation for overwrites! Beware.

If you want to upload PCM and reverb impulse responses, download FM1-Necroform.zip from this main page, then go to Releases and download the graphical tools and install them to the unzipped files' "outputs" folder.

See [INSTALL.md](INSTALL.md) for installation and the Python USB upload utilities. See [BUILD.md](BUILD.md) for the corresponding source and build settings. Keep [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md), the licence texts and the matching MPL source available alongside any redistribution of the firmware.

Might or might not support importing microtonal scales with Microtonality's studio: https://github.com/Erydis666/FM1-Microtonality/releases

The MIT licence applies to the project-owned firmware and bundled utility scripts. The DX7 routing table, BSP and WaveGraph keep the terms identified in the third-party notices. The nine included built-in PCM assets reproduce byte for byte with the bundled procedural generator and are covered by the project MIT licence. The package excludes the stock firmware, bootloader, user PCM, impulse responses and DX7 banks. The Python dependencies are installed separately.
