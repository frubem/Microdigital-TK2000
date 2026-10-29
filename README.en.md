# Microdigital - TK2000

[Português](README.md) | **English**

<p align="center">
    <img  height="200" src="https://github.com/user-attachments/assets/b7c42dfb-7c5d-46b4-8caf-4119a7e99b1b">
</p>

Microdigital Eletrônica Ltda was one of the pioneering companies in the Brazilian microcomputer market and played a major role in bringing computing to the general public during the 1980s. Founded in 1979, the company became known for designing and distributing a series of microcomputers compatible with international models. Microdigital benefited from the market reserve policy imposed by the Brazilian government, which led it to develop products that met the domestic demand for technology, education and entertainment.

Among its products is the TK2000, officially launched in 1984 after being shown at the 1983 Computer Fair. Inspired by the Apple II, the TK2000 was a microcomputer aimed at the home and education markets. It was partially compatible with Apple II software, but its hardware had some limitations, which made it more affordable for Brazilian consumers. Equipped with a 6502 CPU, 16K of ROM and 64K of RAM, the TK2000 was in fact a clone of the Micro-Professor MPF-II, a Taiwanese computer made by Multitech (later Acer). The success of the TK2000 made Microdigital one of the leaders of the Brazilian microcomputer market and contributed significantly to spreading computer culture in the country during the 80s. In 1985 an improved version, the TK2000 II, was released with an optional 128K of memory. The computer was discontinued in 1987.

## About this reproduction

<p align="center">
    <img height="200" src="https://github.com/user-attachments/assets/0bce09c0-2e63-4d3a-b3ec-127e16f080e1">
</p>

This reproduction was made without physical access to an original board, based on photos found on the internet. The schematic and the printed circuit board were drawn with Sprint Layout and KiCad. Thanks to everyone who shared the photos and the original schematic, which made this work possible.

Revision 1 of the board was assembled and tested by **hkzlab**, who wrote build notes describing the assembly process. <a href="https://github.com/hkzlab/TK2000_Build_Notes">Those observations</a> were incorporated into Revision 3. Thanks to **hkzlab** for sharing this experience, which was essential to validate the reproduction.

### Board details
The board is double-sided and its final size is 237x170 mm.

<p align="center">
  <img height="250" src="https://github.com/user-attachments/assets/b929285a-dc39-40ad-9baa-c7ed39590151" hspace="20">
  <img height="250" src="https://github.com/user-attachments/assets/beae97be-41e8-4d71-9df0-1ffe6181d6e7" hspace="20">
</p>

### Comparison with the original board
Although I had no direct access to an original board, I tried to make the recreation as faithful as possible. Some reference images were low resolution and had to have their proportions adjusted. They also showed components and stickers, which made it harder to reproduce the traces running underneath them.

<p align="center">
    <img height="200" src="https://github.com/user-attachments/assets/daf8d63f-add9-4cba-a503-e511ff91c387">
</p>

The RF section was removed and replaced with an audio output. In addition, the jumper that connects pin 28 of ROM U39 to pin 7 of the 74LS244 was routed directly on the board, allowing the use of a single 27C128 ROM.

### Manufacturing

In the releases section of this page you will find all the files needed to manufacture the board: the Gerbers in a zip file, the schematic in PDF and the interactive bill of materials in HTML. Just send the zip file to your PCB manufacturer of choice. See also the [Fabricação](Fabrica%C3%A7%C3%A3o/README.en.md) folder.

### Custom chip

The assembly requires programming a GAL16V8 PLD, which replaces the original PAL14L4 (U41). The `TK2000_PAL_GAL16V8.jed` file and the `TK2000_PAL.pld` equations are in `TK2000_PAL.zip`, in the [PAL](PAL) folder. More details (in Portuguese):

https://www.facebook.com/groups/cidadedosclassicos/posts/5769043533153302/?paipv=0&eav=AfbpHolPJ6P4nDAmXXkvS--qkC2yUR-xJ5SVl_j7wmNv-nLbxHa_C_v81FATnQMoCv0&_rdr

## Credits

### Board recreation:

Clemar Folly Jr.

https://x.com/clemarfolly/ - https://www.facebook.com/clemarjr

### Photos

Clube do TK90X

http://www.tk90x.com.br/Projetos_TK2000_clareamento.html

José Ferro - received by e-mail

Tabajara Labs

http://tabalabs.com.br/tk2k/reparo_teclado/

Microdigital TK 2000 group on Facebook

https://www.facebook.com/groups/2839171526116039/

A sound output for the TK2000

https://www.victortrucco.com/TK/TK2000Som/TK2000Som

### Schematic

TK2000 - Main board schematic - Datassette

https://datassette.org/manuais/hardware-tk-2000-microdigital-eletronica-manuais/tk2000-esquema-eletrico-placa-principal

#### If you would like to help make more reproductions like this one possible, please consider making a donation.

## Changes

### Revision 3

 - Fixed wrong and missing component values.
 - The *remote* drive diodes were changed to 12V zener diodes.
 - Fixed the feedback of the 741 in the cassette input - resistor R2 (an error inherited from the original schematic).
 - Added capacitor C110 to fix color artifacts in black and white images.
 - Changed the video output circuit to be closer to the *Apple II+*.

### Revision 2

Reversed the direction of the diodes in the *remote* circuit and added their footprints to the PCB, named D69 and D71.

### Revision 1

First version.
 Original board with the following modifications:

 - Added the 3k3 ohm resistors that were soldered under the original board. They were named R169 and R171.
 - Routed the *jumper* that allows using a single ROM.
 - Removed the RF circuit and added an audio output in its place.

If you would like to support projects like this, consider buying me a coffee.

https://buymeacoffee.com/clemarfolly
https://livepix.gg/clemarfolly

All support goes to producing recreations and buying components and tools.
