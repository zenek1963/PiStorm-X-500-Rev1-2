# PiStorm X 500 · Rev. 1.2 · ALFA/B

[Polski](README.md) · **English**

**Prototype for testing** · Amiga 500

X500 BETA electronics on a four-layer board. The DIP64 and GPIO positions match the ALFA and PiStorm B modules and the A2000 R03 adapter.

## Files for this revision

- [KiCad project](Source/KiCad/PistormX500.kicad_pro)
- [Gerbers and drill files](Source/JLCPCB/PCB/PISTORM_X_500_REV1_2_Gerber.zip)
- [Original release ZIP](https://github.com/zenek1963/PiStorm-X-500-Rev1-2/releases/download/rev-1.2/PISTORM_X_500_REV1_2_ALFA_MASTER.zip)
- [Interactive bill of materials (HTML)](Source/iBOM/PISTORM_X_500_REV1_2_iBOM.html)

## Before testing

Trial-fit both connectors together and check clearance over the CPLD. The J1 annular ring is 0.15 mm in this revision. Account for the documented A13/A14 correction before building new firmware.

Open the KiCad project in `Source`, keeping its folder structure and local libraries together. For board fabrication, select this revision’s Gerber/Excellon file.

In your test report, include the Amiga model, board revision, configuration and observed result. Include the Raspberry Pi model and software version as well.

## Source material

[Original revision documentation (Polish)](Source/00_CZYTAJ_NAJPIERW_PL.txt) · [Browse all original files](Source) · [Release and assets](https://github.com/zenek1963/PiStorm-X-500-Rev1-2/releases/tag/rev-1.2)
