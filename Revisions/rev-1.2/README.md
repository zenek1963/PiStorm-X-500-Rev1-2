# PiStorm X 500 · Rev. 1.2 · ALFA/B

**Polski** · [English](README.en.md)

**Prototyp do testów** · Amiga 500

Elektronika X500 BETA na płytce czterowarstwowej. Położenie DIP64 i GPIO jest dopasowane do modułów ALFA i PiStorm B oraz adaptera A2000 R03.

## Pliki tej rewizji

- [Projekt KiCad](Source/KiCad/PistormX500.kicad_pro)
- [Gerbery i wiercenia](Source/JLCPCB/PCB/PISTORM_X_500_REV1_2_Gerber.zip)
- [Pakiet źródłowy ZIP](https://github.com/zenek1963/PiStorm-X-500-Rev1-2/releases/download/rev-1.2/PISTORM_X_500_REV1_2_ALFA_MASTER.zip)
- [Interaktywna lista elementów (HTML)](Source/iBOM/PISTORM_X_500_REV1_2_iBOM.html)

## Przed testem

Przymierz oba złącza razem i sprawdź luz nad CPLD. W tej rewizji pierścień J1 ma 0,15 mm. Przed przygotowaniem nowego wsadu uwzględnij opisaną w wydaniu korektę A13/A14.

Otwórz projekt KiCad z katalogu `Source`, z zachowaniem układu podkatalogów i bibliotek. Do produkcji płytki wybierz plik Gerber/Excellon tej rewizji.

W zgłoszeniu podaj model Amigi, rewizję płytki, konfigurację i wynik próby. Podaj również model Raspberry Pi i wersję oprogramowania.

## Materiały źródłowe

[Oryginalna dokumentacja rewizji (PL)](Source/00_CZYTAJ_NAJPIERW_PL.txt) · [Wszystkie pliki źródłowe](Source) · [Wydanie i załączniki](https://github.com/zenek1963/PiStorm-X-500-Rev1-2/releases/tag/rev-1.2)
