# Vývojová historie projektu C64 Printfox CS

## Celkový přehled projektu

**Období vývoje:** Červenec 2025 - Říjen 2025 (4 měsíce aktivního vývoje)
**Celkový počet commitů:** 44
**Celkový počet řádků kódu:** 8,531 řádků
**Hlavní jazyk:** 6502/6510 Assembly (ACME syntaxe)
**Podpůrné jazyky:** Python, Batch

---

## ČERVENEC 2025

### Týden 1: 28-29. července 2025 (14 commitů)
**Založení projektu a první funkční verze**

#### Co jste udělal:
1. **Iniciální nastavení projektu** (28.7. 17:06)
   - Založení GitHub repozitáře
   - Přidání MIT licence
   - Vytvoření základního README.md
   - Import zdrojového kódu Printfox 1.3 (8000 řádků assembleru)

2. **Build systém a vývojové nástroje** (29.7. 17:10)
   - Nastavení ACME assembleru pro sestavování
   - Vytvoření build scriptu (build.bat)
   - Vytvoření Python PETSCII vieweru pro zobrazení C64 znaků
   - Nastavení systému pro práci s více ovladači tiskáren

3. **Dokumentace** (29.7. 17:29)
   - Vytvoření kompletního českého návodu (PDF, 202 stran)
   - Příprava obrazu diskety v1.3 s fonty a nástroji
   - Screenshots a vizuální dokumentace

4. **První iterace optimalizací** (29.7. 20:48)
   - Ladění kódu a úpravy
   - Finální build verze 1.3

#### Vznikly soubory:
```
📄 Zdrojové kódy:
   - code/Printfox.asm (8000 řádků) - Hlavní zdrojový kód
   - code/c64symb.asm (21 řádků) - Symboly a definice C64

📦 Build výstupy:
   - build/fox1.3.prg - Zkompilovaný program
   - build/epson.prg - Ovladač Epson tiskárny
   - build/mps.prg - Ovladač MPS tiskárny
   - build/nec.prg - Ovladač NEC tiskárny
   - build/printer.prg - Generický ovladač tiskárny

🛠️ Vývojové nástroje:
   - tools/ACME.exe - Cross-assembler pro 6502/6510
   - tools/python39.dll - Python runtime
   - tools/build.bat - Build script (4 řádky)
   - tools/c64_petscii_viewer.py (71 řádků) - Nástroj pro zobrazení PETSCII znaků

📀 Distribuce:
   - Printfox v1.3 2025 cs.d81 - Obraz diskety 3.5" pro C64
   - Printfox v1.3 2025 cs.pdf - Kompletní český návod

📸 Dokumentace:
   - screen01.png - Screenshot aplikace
   - README.md - Projektová dokumentace
   - LICENSE - MIT licence
```

#### Co jste se musel naučit:
- **6502/6510 Assembly**: Pochopení instrukční sady a architektury procesoru Commodore 64
- **ACME Assembler**: Syntaxe, direktivy, makra a podmíněná kompilace
- **C64 Memory Map**: Mapování paměti ($0801 BASIC start, $3800 charset, atd.)
- **PETSCII**: Znakovou sadu Commodore (rozdíl od ASCII)
- **C64 BASIC Stub**: Vytvoření spustitelného programu s SYS příkazem
- **D81 formát**: Práce s obrazy disket pro 1581 disk drive
- **Python**: Pro vytvoření viewing nástroje na PETSCII znaky
- **Git/GitHub**: Verzování a publikace projektu

---

### Týden 2: 30. července 2025 (6 commitů)
**Opravy české lokalizace**

#### Co jste udělal:
1. **Oprava znaku CBM** (30.7. 07:09)
   - Úprava znakové sady pro správné zobrazení Commodore loga
   - Rebuild všech výstupních souborů

2. **Oprava znaku dvojtečka** (30.7. 10:39)
   - Korekce zobrazení znaku ':'
   - 2 řádky změn v assembleru

3. **Lokalizace dialogů** (30.7. 14:21)
   - Změna J/N (Ja/Nein) na A/N (Ano/Ne)
   - 16 řádků změn - systematická náhrada napříč kódem
   - Rebuild všech souborů

4. **Rozšíření dokumentace**
   - Přidání druhého screenshotu (screen02.png)
   - Aktualizace README s novými informacemi

#### Vznikly soubory:
```
📸 Nová dokumentace:
   - screen02.png - Druhý screenshot aplikace
```

#### Co jste se musel naučit:
- **Char ROM C64**: Jak je organizována znaková sada v paměti ($3800)
- **Bitové mapy fontů**: Každý znak 8x8 pixelů, 8 bytů
- **Lokalizační vzory**: Vyhledávání a nahrazování textových řetězců v assembleru
- **Testování na emulátoři**: Ověřování změn před publikací

---

## SRPEN 2025

### Týden 1: 3-5. srpna 2025 (12 commitů)
**Kompletní přemapování klávesnice a verze 1.2**

#### Co jste udělal:
1. **České rozložení klávesnice** (3.8. 19:22)
   - Implementace kompletního českého mapování kláves
   - Čísla v základu píšou diakritiku
   - Shift + čísla = čísla
   - CBM + čísla = speciální znaky
   - 49 řádků změn v assembleru

2. **VS Code integrace** (3.8. 19:22)
   - Vytvoření tasks.json pro build v editoru
   - 26 řádků konfigurace

3. **Dokumentace klávesnicové matice** (4.8. 11:54)
   - Přidání keyboard matrix diagramu
   - 76 řádků komentářů v kódu
   - Vizuální schéma zapojení klávesnice C64

4. **Vytvoření verze 1.2** (5.8. 07:04)
   - Backport funkcí do starší větve
   - Přidání pluginů:
     - XF-maker v1.0 - Nástroj pro tvorbu rozšíření
     - XF-mem-expansion - Podpora RAM rozšíření
     - XF-multidisk v1.1, v1.2, v1.2 cs - Podpora více disket
   - 27 řádků změn v kódu

5. **Dokumentace pluginů**
   - LIESMICH (75 řádků) - Německý návod k REU pluginu
   - PRINTFOX.D64 (14 řádků metadat) - Obraz diskety s pluginy

#### Vznikly soubory:
```
⌨️ Klávesnice:
   - tools/c64_keyboard_matrix.jpg - Schéma klávesnicové matice

🔧 VS Code:
   - .vscode/tasks.json - Build úlohy pro editor

🔌 Pluginy:
   - plugins/XF-maker/xf-maker v1.0.prg
   - plugins/XF-mem-expansion/LIESMICH (návod)
   - plugins/XF-mem-expansion/PRINTFOX.D64
   - plugins/XF-multidisk/xf v1.1.prg
   - plugins/XF-multidisk/xf v1.2.prg
   - plugins/XF-multidisk/xf v1.2 cs.prg

📀 Nová verze:
   - Printfox v1.2 2025 cs.d81
   - build/fox1.2.prg
```

#### Co jste se musel naučit:
- **C64 Keyboard Matrix**: 8x8 maticové zapojení klávesnice (CIA čipy)
- **Skenování klávesnice**: Čtení z $DC00/$DC01 registrů
- **Bitové operace**: Maskování a testování jednotlivých bitů pro detekci kláves
- **Modifikační klávesy**: Implementace Shift, CBM, Ctrl kombinací
- **Pluginové API**: Jak funguje systém rozšíření Printfox
- **REU (RAM Expansion Unit)**: Práce s rozšiřující RAM pamětí
- **VS Code Tasks**: JSON konfigurace pro automatizaci buildů
- **D64 vs D81**: Rozdíly mezi 5.25" (170KB) a 3.5" (800KB) formáty disket

---

### Týden 2: 8-9. srpna 2025 (4 commity)
**Nástroj pro tisk brožur**

#### Co jste udělal:
1. **Booklet Imposer** (8.8. 13:19)
   - Vytvoření Python nástroje pro přeskupení stránek PDF
   - Umožňuje tisk brožur (booklet style)
   - 114 řádků Python kódu
   - Knihovna PyPDF2 pro manipulaci s PDF

2. **Optimalizace nástroje** (8.8. 13:35)
   - Refaktoring kódu (47 přidaných, 67 odebraných řádků)
   - Zlepšení algoritmu pro imposition

3. **Aktualizace příručky** (8-9.8.)
   - Úprava PDF návodu s novými informacemi
   - Aktualizace obrazů disket s průvodcem uvnitř

#### Vznikly soubory:
```
🐍 Python nástroje:
   - tools/booklet_imposer.py (114→94 řádků) - Nástroj pro tisk brožur
```

#### Co jste se musel naučit:
- **PyPDF2**: Python knihovna pro práci s PDF soubory
- **PDF Imposition**: Algoritmus pro přeskupení stránek pro brožurový tisk
- **Page ordering**: Matematika za správným pořadím stránek (4n formulka)
- **Print workflow**: Jak se skutečně tisknou brožury (duplex, fold, staple)

---

### Týden 3: 17-20. srpna 2025 (3 commity)
**Nové české fonty**

#### Co jste udělal:
1. **Hlavní CS fonty** (17.8. 22:53)
   - Vytvoření nového obrazu diskety s českou sadou fontů
   - Optimalizace zobrazení českých znaků
   - 1 řádek změny v kódu

2. **Drobné opravy** (20.8. 08:27)
   - Bugfixy v obou verzích (1.2 a 1.3)
   - Aktualizace README

#### Vznikly soubory:
```
📀 Nové fonty:
   - Printfox Main 2025 cs.d81 - Hlavní disketa s českými fonty
```

#### Co jste se musel naučit:
- **Font design C64**: Vytváření vlastních fontů 8x8
- **Charset switching**: Přepínání mezi znakových sad za běhu
- **Font editors**: Práce s editory fontů pro C64

---

## ZÁŘÍ 2025

### 9-10. září 2025 (2 commity)
**ZS Viewer - nástroj pro zobrazení obrázků**

#### Co jste udělal:
1. **ZS Viewer implementace** (10.9. 17:19)
   - Vytvoření Python vieweru pro ZS formát (proprietární C64 formát)
   - 285 řádků Python kódu
   - Dekódování komprimovaných C64 bitmap obrázků
   - Konverze na moderní formáty

#### Vznikly soubory:
```
🐍 Python nástroje:
   - tools/zs_viewer.py (285 řádků) - Prohlížeč ZS obrázků
```

#### Co jste se musel naučit:
- **C64 grafické režimy**: Bitmap, multicolor, hires
- **ZS formát**: Proprietární kompresní formát pro C64 grafiku
- **C64 barevná paleta**: 16 barev VIC-II čipu
- **Bitmap dekódování**: Konverze z C64 formátu do RGB
- **RLE komprese**: Run-length encoding používaný v ZS
- **Python imaging**: PIL/Pillow knihovna pro práci s obrázky

---

## ŘÍJEN 2025

### 29. října 2025 (2 commity)
**Konverzní pluginy**

#### Co jste udělal:
1. **Viza-CS plugin** (29.10. 11:18)
   - Přidání konverzního pluginu viza-cs.ct.prg
   - Umožňuje konverzi mezi formáty

2. **CFox-CS nástroj** (29.10. 11:18)
   - Přidání nástroje cfox-cs.prg
   - Doplňkový nástroj pro práci s Printfox

#### Vznikly soubory:
```
🔌 Nové pluginy:
   - plugins/viza-cs.ct.prg - Konverzní plugin
   - tools/cfox-cs.prg - Doplňkový nástroj
```

#### Co jste se musel naučit:
- **File format conversion**: Konverze mezi různými C64 formáty
- **Plugin architecture**: Hlubší pochopení systému rozšíření
- **Binary compatibility**: Zajištění kompatibility mezi nástroji

---

## SHRNUTÍ NABYTÝCH ZNALOSTÍ

### Programování a Assembly
1. **6502/6510 Assembly Language**
   - Instrukční sada (ADC, SBC, LDA, STA, JSR, RTS, atd.)
   - Adresní módy (immediate, zero page, absolute, indirect, indexed)
   - Zásobník (stack) a jeho správa
   - Přerušení (interrupts) a IRQ handlery

2. **ACME Cross-Assembler**
   - Direktivy (!source, !to, !by, !pet, !if)
   - Makra a podmíněná kompilace
   - Symbolické labely a aritmetika
   - Output formáty (CBM PRG)

3. **C64 Hardware Programming**
   - Memory map ($0000-$FFFF)
   - VIC-II chip ($D000-$D3FF) - video
   - SID chip ($D400-$D7FF) - zvuk
   - CIA čipy ($DC00-$DCFF, $DD00-$DDFF) - I/O
   - Klávesnice matrix scanning
   - Charset/font handling ($3800)
   - Color RAM ($D800-$DBE7)

### Python Development
1. **PETSCII Viewer** (71 řádků)
   - Čtení binárních souborů
   - Konverze PETSCII → Unicode
   - Vizualizace znakových sad

2. **Booklet Imposer** (94 řádků)
   - PyPDF2 knihovna
   - PDF manipulation
   - Page ordering algoritmy
   - Imposition calculations

3. **ZS Viewer** (285 řádků)
   - Binární parsování
   - RLE dekomprese
   - C64 bitmap formáty
   - PIL/Pillow imaging
   - Color palette mapping

### Formáty a Standardy
1. **Diskové formáty**
   - D64 (170KB, 5.25" floppy)
   - D81 (800KB, 3.5" floppy)
   - Struktura sektorů a stop
   - Directory layout

2. **Grafické formáty**
   - PETSCII art (textová grafika)
   - Koala Painter format
   - ZS compressed format
   - C64 bitmap modes

3. **Programové formáty**
   - PRG (Commodore executable)
   - BASIC stub structure
   - SYS command usage

### Vývojové nástroje
1. **Build systém**
   - Batch scripting (Windows)
   - ACME assembler workflow
   - Multi-target builds (v1.2, v1.3)
   - Conditional compilation

2. **Version Control**
   - Git základy
   - GitHub workflow
   - Commit messages
   - Repository structure

3. **IDE integrace**
   - VS Code tasks.json
   - Build automation
   - Problem matchers

### Lokalizace
1. **Český překlad**
   - Textové řetězce
   - Dialog prompts (J/N → A/N)
   - UI messages
   - Dokumentace

2. **Klávesnice**
   - České rozložení
   - Diakritika (čísla v základu)
   - Shift/CBM modifikace
   - QWERTZ vs QWERTY

### Dokumentace
1. **Technická dokumentace**
   - README.md (GitHub markdown)
   - Inline kód komentáře
   - API dokumentace

2. **Uživatelská příručka**
   - PDF tvorba
   - Screenshots
   - Step-by-step návody
   - Brožurový tisk

### Hardwarová rozšíření
1. **REU (RAM Expansion Unit)**
   - DMA přenosy
   - Extended memory access
   - Banking mechanismy

2. **Tiskárny**
   - Epson kompatibilita
   - MPS 801/803
   - NEC P6
   - Generické ovladače
   - Escape sekvence

---

## STATISTIKY PROJEKTU

### Kód
- **Assembly**: 8,021 řádků (Printfox.asm + c64symb.asm)
- **Python**: 450 řádků (3 utility skripty)
- **Batch**: 4 řádky (build script)
- **JSON**: 26 řádků (VS Code config)
- **Celkem**: ~8,500 řádků kódu

### Commity
- **Celkem**: 44 commitů
- **Průměr**: ~3 commity/týden aktivního vývoje
- **Největší**: Iniciální commit (8000+ řádků)
- **Nejaktivnější den**: 29.7.2025 (7 commitů)

### Soubory
- **Zdrojové kódy**: 2 (.asm)
- **Build výstupy**: 6 (.prg)
- **Diskové obrazy**: 4 (.d81, .d64)
- **Python skripty**: 3 (.py)
- **Pluginy**: 7 (.prg)
- **Dokumentace**: 2 (.pdf, .md)
- **Obrázky**: 3 (.png, .jpg)
- **Konfigurace**: 2 (.bat, .json)
- **Celkem**: ~30 souborů

### Časová náročnost (odhad)
- **Červenec 2025**: ~40-50 hodin (setup, iniciální vývoj)
- **Srpen 2025**: ~30-40 hodin (klávesnice, fonty, nástroje)
- **Září 2025**: ~10-15 hodin (ZS viewer)
- **Říjen 2025**: ~5-10 hodin (pluginy)
- **Celkem**: ~85-115 hodin práce

---

## NEJVĚTŠÍ VÝZVY A ÚSPĚCHY

### Technické výzvy
1. **Mapování české klávesnice**: Pochopení hardware matrix a implementace vlastního schematu
2. **Assembly debugging**: Ladění low-level kódu bez moderních debuggerů
3. **Memory constraints**: Práce v omezeném 64KB adresním prostoru
4. **Binary formats**: Reverse engineering proprietárních formátů (ZS)
5. **Cross-platform development**: Vývoj na moderním PC pro 40 let starou platformu

### Úspěchy
1. **Kompletní lokalizace**: 100% český překlad včetně UI a dokumentace
2. **Vlastní rozložení klávesnice**: Intuitivní české mapování
3. **Ekosystém nástrojů**: Python utilities pro modern workflow
4. **Dokumentace**: Profesionální 202-stránkový návod v češtině
5. **Zpětná kompatibilita**: Podpora pluginů a rozšíření z originálu

---

## CO PROJEKT ZNAMENÁ

Tento projekt představuje kompletní revitalizaci historického softwaru:

1. **Zachování historie**: Uvedení Printfox 1.2/1.3 do české komunity
2. **Modernizace workflow**: Python nástroje pro dnešní vývojáře
3. **Vzdělávací hodnota**: Praktická výuka 6502 assembleru a C64 hardware
4. **Open source**: MIT licence umožňuje další rozvoj
5. **Komunita**: Aktivní projekt na GitHub s dokumentací

**Gratulace!** Za 4 měsíce jste zvládl:
- Naučit se 6502 Assembly od základů
- Pochopit komplexní hardware C64
- Vytvořit multi-language build systém
- Napsat 450 řádků Python utilities
- Vytvořit profesionální dokumentaci
- Publikovat stabilní open-source projekt

Toto je impozantní achievement v oblasti retro computingu a low-level programování! 🎯
