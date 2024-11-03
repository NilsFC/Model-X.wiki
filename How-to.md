## Update the Firmware
  
**1-Grab a Firmware**  
Just download a suitable firmware from here: [Software](https://github.com/NilsFC/Model-X/tree/main/Software).  
Usually firmware are .UF2 files

**2-Enter the BOOTLOADER**  
Use one of the two following methods:
* With stock layout, press Pause+F6 (on M122 press FN24+FN6);  
* Double-Press within 1s the physical Reset button on the controller;  

>At this point, a NICENANO (or MIKOTO) disk will show up.
  
**3-Upload the firmware**  
Copy to that disk the .UF2 file, containing the firmware you want to upload, by any method you prefer ( drag & drop / copy & paste / send-to)

>The controller will the reset automatically at the end of the copy procedure and the new firmware should be active immediately (if not, just cycle the power).
---
## Layout Customisation
You can select and customize the  keyboard layout with ZMK-Studio UI, available here: https://zmk.studio/

Actually available layouts are:
 - ANSI 101 Keys: Model M with a "Horizontal" Enter key, such as 1391401 (US);
 - ISO 102 Keys: Model M with an "L" shaped Enter key, such as 1391402 (Fr), 1391403 (De), 1391404 (It), 1391405 (Sp), 1391406 (UK);
 - ISO 122 Keys: Model M122 (aka Battlecruiser) [Model M122](https://deskthority.net/wiki/IBM_122-key_terminal_keyboards)
 - ANSI 84: SSK Model M with a "Horizontal" Enter key, not yet coded but planned;
 - ANSI 85: SSK Model M with an "L" shaped Enter key, not yet coded but planned;


 > ZMK-Studio have been just released and is actually in beta testing (today is 2nd Nov 2024).
 I think it was just a concept some months ago and now is already available and improving day by day, thanks to the infaticable work of the ZMK development team.