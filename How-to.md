# Update the Firmware

**1-Grab a Firmware**  
Just download a suitable firmware from here: [Software](https://github.com/NilsFC/Model-X/tree/main/Software).  
Usually firmware are .UF2 files

**2-Enter the BOOTLOADER**  
Use one of the two following methods:

- With stock layout, press Pause+F6 (on M122 press FN24+FN6);
- Double-Press within 1s the physical Reset button on the controller;

> At this point, a NICENANO (or MIKOTO) disk will show up.

**3-Upload the firmware**  
Copy to that disk the .UF2 file, containing the firmware you want to upload, by any method you prefer ( drag & drop / copy & paste / send-to)

> The controller will the reset automatically at the end of the copy procedure and the new firmware should be active immediately (if not, just cycle the power).

---

# Bluetooth pairing troubles

If you experience problems with the first Bluetooth pairing of the controller, probably it’s because it is still associated with the last computer it has been binded to.
It is recommended to delete the Bluetooth profiles with the key combination PAUSE + F1 and try pairing again.

---

# Service functions

With stock layout it is possible to achieve some useful funciton with following key combination:

- **Pause + F1**: Cancel all BT associations
- **Pause + F5**: Reset the keyboard;
- **Pause + F6**: Put the keyboard in Bootloader mode;

On M122, since there's on Pause key, just use the F24 as Pause:

- **FN24 + FN1**: Cancel all BT associations
- **FN24 + FN5**: Reset the keyboard;
- **FN24 + FN6**: Put the keyboard in Bootloader mode;

If above mentioned combination does not work, it's a good idea to check with [ZMK-Studio](https://zmk.studio/) if keys have been remapped to a different behaviour. From ZMK-Studio it's also possible to Restore Stock Settings.

---

# Layout Selection and Customisation

You can select and customize the keyboard layout with ZMK-Studio UI, available here:  
https://zmk.studio/ (1)
https://github.com/zmkfirmware/zmk-studio/releases/ (\*2)

> *1: configuration is possible with USB cable  
> *2: configuration is possible with both USB and BT cable

Actually available layouts are:

- ANSI 101 Keys: Model M with a "Horizontal" Enter key, such as 1391401 (US);
- ISO 102 Keys: Model M with an "L" shaped Enter key, such as 1391402 (Fr), 1391403 (De), 1391404 (It), 1391405 (Sp), 1391406 (UK);
- ISO 122 Keys: Model M122 (aka Battlecruiser) [Model M122](https://deskthority.net/wiki/IBM_122-key_terminal_keyboards)
- ANSI 84: SSK Model M with a "Horizontal" Enter key;
- ANSI 85: SSK Model M with an "L" shaped Enter key, not yet coded but planned;

> ZMK-Studio was released in Nov 2024, and it's improving day by day, thanks to the infaticable work of the ZMK development team.
