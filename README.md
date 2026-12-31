# Pro-SWG_2

## Română

Pro-SWG_2 este o aplicație Windows pentru controlul unui generator de semnale dreptunghiulare cu trei canale prin portul serial.
Pentru fiecare canal poți regla frecvența, factorul de umplere și faza sau poți programa o secvență ciclică de până la 10 pași.
La fiecare pas alegi frecvența și durata.

- În folderul [PC_Soft/User_info](./PC_Soft/User_info/) găsești [specificațiile tehnice în limba română (PDF)](./PC_Soft/User_info/Specificatii_Tehnice_SWG2.pdf).
- În folderul [PC_Soft/Setup](./PC_Soft/Setup/) găsești [programul de instalare pentru Windows](./PC_Soft/Setup/FrequencyGenerator_2.exe) și arhiva 7z.
- În folderul [Hardware](./Hardware/) găsești schemele electrice, lista de componente, planul de amplasare a componentelor și fișierele Gerber.
- În folderul [Firmware](./Firmware/) găsești [fișierul HEX pentru programarea generatorului](./Firmware/0000100008_R1-00.hex) și arhiva 7z.

Pentru fabricarea plăcilor de circuit imprimat (PCB), poți trimite la Elecrow arhiva [Gerber_Files_CMA013.zip](./Hardware/Gerber_Files/Gerber_Files_CMA013.zip) direct din proiect, fără să o dezarhivezi. Detalii despre comandă găsești pe [www.elecrow.com](https://www.elecrow.com/).

Pentru a încărca fișierul HEX în microcontroler, folosește programatorul **ST-LINK/V2**. Adaptează cablajul programatorului la conectorul **CN300** conform [paginii 3 din schema electrică](./Hardware/Schematic_Page3.pdf). Conectează semnalele **SWDIO**, **SWCLK**, **RESET** și **GND**.

## English

Pro-SWG_2 is a Windows application that controls a three-channel square wave generator over a serial port.
For each channel, you can adjust the frequency, duty cycle and phase or program a repeating sequence of up to 10 steps.
You set the frequency and duration of each step.

- The [PC_Soft/User_info](./PC_Soft/User_info/) folder contains the [technical specifications in English (PDF)](./PC_Soft/User_info/Technical_Specs_SWG2.pdf).
- The [PC_Soft/Setup](./PC_Soft/Setup/) folder contains the [Windows installer](./PC_Soft/Setup/FrequencyGenerator_2.exe) and a 7z archive.
- The [Hardware](./Hardware/) folder contains the schematics, bill of materials, component placement diagram and Gerber files.
- The [Firmware](./Firmware/) folder contains the [HEX file for programming the generator](./Firmware/0000100008_R1-00.hex) and a 7z archive.

For printed circuit board (PCB) fabrication, you can send Elecrow the [Gerber_Files_CMA013.zip](./Hardware/Gerber_Files/Gerber_Files_CMA013.zip) archive directly from the project without extracting it. For ordering details, visit [www.elecrow.com](https://www.elecrow.com/).

To load the HEX file into the microcontroller, use an **ST-LINK/V2** programmer. Adapt the programmer’s wiring to the **CN300** connector as shown on [page 3 of the schematic](./Hardware/Schematic_Page3.pdf). Connect **SWDIO**, **SWCLK**, **RESET** and **GND**.
