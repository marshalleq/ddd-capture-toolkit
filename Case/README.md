# DdD Clockgen Lite case, version 1

A 3D printed case for the Domesday Duplicator, a Raspberry Pi Pico (Clockgen Lite), a PCM1802 board and, optionally, Rene Wolf's ADA4857 RF amplifier.

Build guide: [Domesday Duplicator VHS audio sync with Clockgen Lite](https://digital-archivist.com/domesday-duplicator-vhs-audio-sync/)

## Download

The files are attached to the [case-v1 release](https://github.com/marshalleq/ddd-capture-toolkit/releases/tag/case-v1).

| Zip file | What is in it |
|---|---|
| `DdD_Clockgen_Lite_Case_v1_with_RF_amp.zip` | Case body with the RF amplifier chamber (STL and multicolour OBJ) |
| `DdD_Clockgen_Lite_Case_v1_no_RF_amp.zip` | Case body without the amplifier chamber (STL, multicolour OBJ and STEP) |
| `DdD_Clockgen_Lite_Lids_v1.zip` | The four lids (STL and multicolour OBJ).  Leave out the ADA lid if you have no amplifier chamber |
| `DdD_Clockgen_Lite_STEP_Master_v1.zip` | STEP master with the case bodies with and without the RF amplifier chamber, the standalone amplifier box, the four lids and the lettering |
| `DdD_Clockgen_Lite_RF_Case_v1.zip` | The RF amplifier box on its own (STL, multicolour OBJ and STEP) |

## Printing in more than one colour

Use the OBJ files.  The colours travel with the model in the matching MTL file, so a slicer such as Orca Slicer can map them to filaments when you open it, without you selecting the lettering and logos part by part.  I found this worked much better.  Keep each OBJ and its MTL file in the same folder.  STL files carry no colour.

The lids use two colours.  The case bodies use three, because the floor is a darker grey.  Map the floor to the same filament as the walls if you want two.

## Licence

Copyright (c) 2026 marshalleq.

- **STL, OBJ and MTL files:** [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0).
- **STEP files:** your choice of CC BY-SA 4.0 or the GNU General Public License, version 3 or any later version ([GPL-3.0.txt](GPL-3.0.txt)).  They come with no warranty.

The Domesday Duplicator section is based on [DomesdayDuplicator-Case](https://github.com/simoninns/DomesdayDuplicator-Case) by Simon Inns, whose 3D model files are licensed CC BY-SA 4.0 and whose OpenSCAD source files are licensed GPLv3.  In 2026 I redrew it in SolidCraft from his OpenSCAD files, fixed some errors and added further chambers.  Simon Inns does not endorse this version.

## Trademarks

VHS, Betamax, Video8 and LaserDisc names and logos are trademarks of their respective owners.  This is an unofficial hobby project, not affiliated with or endorsed by them.  The CC BY-SA 4.0 licence does not cover those trademarks.
