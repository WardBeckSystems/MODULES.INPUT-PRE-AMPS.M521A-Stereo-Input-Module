# M521A Stereo Input Module · Input Pre Amps

Ward-Beck Systems M521A, 1982|15. Wiki page: [M521A on WBSps.ca](https://wardbecksystems.github.io/WBSps.ca/WBSps.ca/Github.WardBeckSystems/MODULES.INPUT-PRE-AMPS.M521A-Stereo-Input-Module/)

| Folder | What is in it | Files |
|---|---|---|
| [SCHEMATICS/](SCHEMATICS/) | electrical drawings: schematics, functional diagrams, component layouts, wiring | 40 |
| [MECHANICAL/](MECHANICAL/) | front panels, cover plates, metalwork, assemblies; the front panel as vectors | 7 |
| [PINOUTS/](PINOUTS/) | the RTO-144 connector: connection sheets, connector layouts, rear views | 2 |
| [MANUALS/](MANUALS/) | manuals, manual pages, price lists, brochures, documents | 28 |
| [KICAD/](KICAD/) | KiCad schematics traced from the drawings, the symbol, PCB projects | 7 |
| [OCR/](OCR/) | the note of every file: date, origin, title block, OCR text | 39 |

<!-- module data: tools/module_specs.py, tools/forum_quotes.py -->

**Rumblings from the factory:** [2 answers](RUMBLINGS.md) from the Beck family: how it was made, bought and looked after.

## Specifications

From the technical data sheet: [1982 - M521A - p6.jpg](MANUALS/1982%20-%20M521A%20-%20p6.jpg) page 1 (read by OCR; check against the page). As data: [`Specifications.json`](Specifications.json).

| | |
|---|---|
| **Input sensitivity** | -10 to +10 dBm (ref. 600 ohm source) |
| **Frequency response** | +/-0.25 dB from 30 Hz to 20 kHz |
| **Noise** | Greater than 75 to 80 dB signal to noise ratio for input sensitivities of -10 to +10 dBm. |
| **Harmonic distortion** | Less than 0.25% from 30 Hz to 20 kHz at +24 dBm output levels or less _ Less than 0.1% at kHz at +24 dBm output: |
| **Source impedance** | 600 ohms or less balanced |
| **Input impedances** | 30,000 ohms or greater |
| **Output impedances** | Less than 100 ohms at insert and direct outputs Load [mpedances 600 ohms balanced (at insertion point) 5000 ohms balanced (at direct outputs). |
| **Output levels** | dBm nominal, +26 dBm maximum. |
| **Channel separation** | 60 dB |
| **Phasing** | Low number or numbered terminals of the input pair is in phase with the similar terminals of the output pair |
| **Power requirements** | +/-25 volts dc, 100 mA nominal, 185 mA maximum. +12 volts dc, 50 mA |
| **Ambient temperature** | to 60 degrees Celsius |
| **Dimensions** | 1.60&quot; wide 14.15&quot; high 6.50&quot; deep (41 mm 360 mm 165 mm) |
| **Weight** | 0z (1.14 kg) net |

## Circuit description

From [1982 - M521A - p14.jpg](MANUALS/1982%20-%20M521A%20-%20p14.jpg) page 1 (read by OCR; check against the pages). As data: [`CircuitDescription.json`](CircuitDescription.json).

<details><summary>Read it</summary>

Prefade_Listen prefade signal take off point is prior to the program channel The fed through the PFL select switch Sw3 R63 and R64 switches It is left and right channel signals together_ u3 mixes and sum the prefade Listen signal The balanced output from u3 the is balances C26 and C27 to the mixing resistors R71 and R72 _ coupled through The mix bus output appears on connector P1 pins 33 and 34 _ Program Output The fader booster amplifier outputs from the 5A14-076 Subassembly module direct outputs the balance control and the auxiliary feed the post fade take offs. direct outputs appear at P2 pins and and P2 The left and right and K respectively, which follow the balance control. pins R2 toRS is inserted into the left and right mixer Balance control switch SW4 _ Mixer bus selectors SW5 through to Sw8 bus feeds via the outputs to be assigned to the appropriate stereo allow stereo The mixer bus outputs appear on connector P1 mixer buses. pins to 16 _ bus selector is provided with contact closure which feeds Each mix information to the 5A14-077 Logic Control Subassembly tally Sele The solid state solo switches are fed from the left and right bus following the balance control. Therefore the solo outputs monitoring will follow the operation of the balance control (R2 to R5) 02 along with U1 form solid state switch and buffer FETs 01 and amplifier the solo left channel Similarly Q3 and Q4 with u2 form for solid state switch and buffer amplifier for the solo right the left and right solo miz buses are fed through R43/R44 channel The R61/R62 These bus outputs appear at P1 pins 29 respectively to and 32 _ ' 2 _ _ Auxiliaries M521 has four auxiliary output buses Auxiliaries and feed The buses, while and feed mono buses Each has pre post stereo fade selector, level adjust control and an assignment source selector

</details>

<!-- /module data -->

## Mechanical

_Mechanical drawings: front panels, cover plates, metalwork and hardware (-03- drawings), AutoCAD files, each with its `(EXTRACTED).svg` vectors; `<module> - front panel.svg` is the front panel as vectors._

## 3-D model

[`MECHANICAL/M521A.stl`](MECHANICAL/M521A.stl) (GitHub turns it in 3-D) · [view, change and generate it on WBSps.ca](https://wardbecksystems.github.io/WBSps.ca/2026/stl.html?m=M521A)

- **Size:** 41 × 360 mm panel, 165 mm deep, 3.2 mm plate (TECHNICAL DATA: 1.60" wide 14.15" high 6.50" deep (41 mm 360 mm 165 mm))
- **From the drawing:** 6 holes and cut-outs, 0 knobs (front panel: `MECHANICAL/M521A - front panel.svg`)
- Made by `tools/module_models.py` (→ `MECHANICAL/M521A.model.json`) and `tools/stl/make_stl.mjs` in [WBSps.ca](https://github.com/WardBeckSystems/WBSps.ca); the site makes the same STL from the same JSON.

## Schematics

_Electrical drawings: schematics (-02-), functional diagrams (-01-), component layouts (-06-), wiring (-09-), PCB files (.pcb .dsn), and beside each scan its `(EXTRACTED).svg`: the vectors traced from it._

## Manuals and documents

_Manuals and manual pages, price lists, RTO-144 connection sheets, brochures, ads and other document scans._

<table>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKcG9QNUxYREdjckU/view?resourcekey=0-6cUVXBsDy6rw7hisiQr59w" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKcG9QNUxYREdjckU&resourcekey=0-6cUVXBsDy6rw7hisiQr59w" width="240" alt="1982 - M521A - p1.jpg"></a><br><sub>1982|15 · p1</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKNHNvNzlHM2ZPejQ/view?resourcekey=0-L0fs_eCKRhK6tGRS9w7Zkw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKNHNvNzlHM2ZPejQ&resourcekey=0-L0fs_eCKRhK6tGRS9w7Zkw" width="240" alt="1982 - M521A - p10.jpg"></a><br><sub>1982|15 · p10</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKa2tfVHRYNXpLcmc/view?resourcekey=0-QI50hUBzHSyR5NEEuW8FAA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKa2tfVHRYNXpLcmc&resourcekey=0-QI50hUBzHSyR5NEEuW8FAA" width="240" alt="1982 - M521A - p11.jpg"></a><br><sub>1982|15 · p11</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKdEJHSnFkRFVKVFk/view?resourcekey=0-0CTlyAX6MJeexodJO6Cm5w" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKdEJHSnFkRFVKVFk&resourcekey=0-0CTlyAX6MJeexodJO6Cm5w" width="240" alt="1982 - M521A - p12.jpg"></a><br><sub>1982|15 · p12</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKeHJTX3JEMlRNVUE/view?resourcekey=0-Qc-wWnVpffGGt2AOnQvApg" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKeHJTX3JEMlRNVUE&resourcekey=0-Qc-wWnVpffGGt2AOnQvApg" width="240" alt="1982 - M521A - p13.jpg"></a><br><sub>1982|15 · p13</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKZnFCRmRwOWlxUlU/view?resourcekey=0-Z2En9xXmAcznWNmEe1oNHA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKZnFCRmRwOWlxUlU&resourcekey=0-Z2En9xXmAcznWNmEe1oNHA" width="240" alt="1982 - M521A - p14.jpg"></a><br><sub>1982|15 · p14</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKcVRjN1g3cTlhc2s/view?resourcekey=0-IP2jwCyC3iOf5XjUODopDw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKcVRjN1g3cTlhc2s&resourcekey=0-IP2jwCyC3iOf5XjUODopDw" width="240" alt="1982 - M521A - p15.jpg"></a><br><sub>1982|15 · p15</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKV19FTGdOeEdLSDA/view?resourcekey=0-GHl8ANBGEJtd1YxfoAqZUw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKV19FTGdOeEdLSDA&resourcekey=0-GHl8ANBGEJtd1YxfoAqZUw" width="240" alt="1982 - M521A - p16.jpg"></a><br><sub>1982|15 · p16</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKWXJDSDNZV3RpbkU/view?resourcekey=0-gqY6YC9dLPwjYg54isO0fA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKWXJDSDNZV3RpbkU&resourcekey=0-gqY6YC9dLPwjYg54isO0fA" width="240" alt="1982 - M521A - p17.jpg"></a><br><sub>1982|15 · p17</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKNVN4N0RjSlBRc00/view?resourcekey=0-jfq5nguYiw13HRVk1zwXhg" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKNVN4N0RjSlBRc00&resourcekey=0-jfq5nguYiw13HRVk1zwXhg" width="240" alt="1982 - M521A - p18.jpg"></a><br><sub>1982|15 · p18</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKaVFDQWFZWEpJcU0/view?resourcekey=0-x2T1SKYuOaWM9UBrU-cTtA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKaVFDQWFZWEpJcU0&resourcekey=0-x2T1SKYuOaWM9UBrU-cTtA" width="240" alt="1982 - M521A - p19.jpg"></a><br><sub>1982|15 · p19</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKWG9CUjUzYzgyQjA/view?resourcekey=0-gI-qZkFYFbz-G5IfSoSnsQ" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKWG9CUjUzYzgyQjA&resourcekey=0-gI-qZkFYFbz-G5IfSoSnsQ" width="240" alt="1982 - M521A - p20.jpg"></a><br><sub>1982|15 · p20</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKdTlZejBRdEN0UlU/view?resourcekey=0-1STIhD_fVJA8AJmUw89vRA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKdTlZejBRdEN0UlU&resourcekey=0-1STIhD_fVJA8AJmUw89vRA" width="240" alt="1982 - M521A - p21.jpg"></a><br><sub>1982|15 · p21</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKazgwYWpIRmNLV0k/view?resourcekey=0-B3ySWhj9rEO_aLMkgEcJhg" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKazgwYWpIRmNLV0k&resourcekey=0-B3ySWhj9rEO_aLMkgEcJhg" width="240" alt="1982 - M521A - p22.jpg"></a><br><sub>1982|15 · p22</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKRU5YSFpRR1JEZWc/view?resourcekey=0-ISYbbzZywmIifVhJrS2pVQ" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKRU5YSFpRR1JEZWc&resourcekey=0-ISYbbzZywmIifVhJrS2pVQ" width="240" alt="1982 - M521A - p23.jpg"></a><br><sub>1982|15 · p23</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKVzdSUkVoWkw1SVk/view?resourcekey=0-RDJiOfZjDOzDxKfBOSJ-kA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKVzdSUkVoWkw1SVk&resourcekey=0-RDJiOfZjDOzDxKfBOSJ-kA" width="240" alt="1982 - M521A - p24.jpg"></a><br><sub>1982|15 · p24</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKSGx6dVo0aEJFTWc/view?resourcekey=0-GiQI_Fla3jhuonaIxgCAXg" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKSGx6dVo0aEJFTWc&resourcekey=0-GiQI_Fla3jhuonaIxgCAXg" width="240" alt="1982 - M521A - p25.jpg"></a><br><sub>1982|15 · p25</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKRFk2VHZLbS1fRVk/view?resourcekey=0-ZVBeEmcyXE1Ca2JgjpoAgw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKRFk2VHZLbS1fRVk&resourcekey=0-ZVBeEmcyXE1Ca2JgjpoAgw" width="240" alt="1982 - M521A - p26.jpg"></a><br><sub>1982|15 · p26</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKUjJEZVVhOUxHUTA/view?resourcekey=0-BgqkNjK1PCojFkI_8DGEkA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKUjJEZVVhOUxHUTA&resourcekey=0-BgqkNjK1PCojFkI_8DGEkA" width="240" alt="1982 - M521A - p27.jpg"></a><br><sub>1982|15 · p27</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKeFJtSGNYZHpOcWM/view?resourcekey=0-rDvvgxo4B8DsAC2aGiAVaA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKeFJtSGNYZHpOcWM&resourcekey=0-rDvvgxo4B8DsAC2aGiAVaA" width="240" alt="1982 - M521A - p28.jpg"></a><br><sub>1982|15 · p28</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKbFROVThwTHNRamc/view?resourcekey=0-T6gSoEHi6YGhCtbAma76tw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKbFROVThwTHNRamc&resourcekey=0-T6gSoEHi6YGhCtbAma76tw" width="240" alt="1982 - M521A - p3.jpg"></a><br><sub>1982|15 · p3</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKUHRfcVhvalFTVzA/view?resourcekey=0-7rbiJ8r75IlOWzYgOiUyzg" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKUHRfcVhvalFTVzA&resourcekey=0-7rbiJ8r75IlOWzYgOiUyzg" width="240" alt="1982 - M521A - p4.jpg"></a><br><sub>1982|15 · p4</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKZ0k3bnVsUkgyems/view?resourcekey=0--70Rj_SFfAYrfUY6I52nEA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKZ0k3bnVsUkgyems&resourcekey=0--70Rj_SFfAYrfUY6I52nEA" width="240" alt="1982 - M521A - p5.jpg"></a><br><sub>1982|15 · p5</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKZ2ZVNlh5QlA2Q00/view?resourcekey=0-eh9tRtJvVx6p-8clfA92rA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKZ2ZVNlh5QlA2Q00&resourcekey=0-eh9tRtJvVx6p-8clfA92rA" width="240" alt="1982 - M521A - p6.jpg"></a><br><sub>1982|15 · p6</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKSFhyajNVbUJpWDg/view?resourcekey=0-X8IFSqQ0Hl1_4KV2v4hb9w" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKSFhyajNVbUJpWDg&resourcekey=0-X8IFSqQ0Hl1_4KV2v4hb9w" width="240" alt="1982 - M521A - p7.jpg"></a><br><sub>1982|15 · p7</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKYi1PT0RlOEx0QUU/view?resourcekey=0-Br6I2WPb3ruHOxGAennDQw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKYi1PT0RlOEx0QUU&resourcekey=0-Br6I2WPb3ruHOxGAennDQw" width="240" alt="1982 - M521A - p8.jpg"></a><br><sub>1982|15 · p8</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKamxwWktyYUtkZU0/view?resourcekey=0-h_BQde9IAZznAkM9-clrdw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKamxwWktyYUtkZU0&resourcekey=0-h_BQde9IAZznAkM9-clrdw" width="240" alt="1982 - M521A - p9.jpg"></a><br><sub>1982|15 · p9</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKRzctX2pYVmQxa3c/view?resourcekey=0-PUOVJB5z6DA9EU2maMaong" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKRzctX2pYVmQxa3c&resourcekey=0-PUOVJB5z6DA9EU2maMaong" width="240" alt="1988 - M521A - p2.jpg"></a><br><sub>1988|21 · p2</sub></td></tr>
</table>

## KiCad

_KiCad: a schematic (`.kicad_sch`) traced from each electrical drawing, the module symbol (`.kicad_sym`) and its PCB projects. Traced schematics are the line work only: redraw with symbols over them._

- [1982 - M521A - [DWG 14-075-02-001] - SA14-075 - STEREO PREAMPLIFIER ASSEMBLY - SCHEMATIC.kicad_sch](KICAD/1982%20-%20M521A%20-%20%5BDWG%2014-075-02-001%5D%20-%20SA14-075%20-%20STEREO%20PREAMPLIFIER%20ASSEMBLY%20-%20SCHEMATIC.kicad_sch)
- [1982 - M521A - [DWG 14-075-06-001] - 521-02-002 - SOLO TALLY ATT SENSE.kicad_sch](KICAD/1982%20-%20M521A%20-%20%5BDWG%2014-075-06-001%5D%20-%20521-02-002%20-%20SOLO%20TALLY%20ATT%20SENSE.kicad_sch)
- [1982 - M521A - [DWG 14-075-06-001] - 521-02-002 - STEREO INPT MOPULE.kicad_sch](KICAD/1982%20-%20M521A%20-%20%5BDWG%2014-075-06-001%5D%20-%20521-02-002%20-%20STEREO%20INPT%20MOPULE.kicad_sch)
- [1982 - M521A - [DWG 14-076-02-001] - UNLESS OTHERWISE SPECIF IED LAST COMPONENT DESIGNATIONS.kicad_sch](KICAD/1982%20-%20M521A%20-%20%5BDWG%2014-076-02-001%5D%20-%20UNLESS%20OTHERWISE%20SPECIF%20IED%20LAST%20COMPONENT%20DESIGNATIONS.kicad_sch)
- [1982 - M521A - [DWG 14-077-02-001] - SA14-077 - CONTROL ASSEMBLY - SCHEMATIC (2).kicad_sch](KICAD/1982%20-%20M521A%20-%20%5BDWG%2014-077-02-001%5D%20-%20SA14-077%20-%20CONTROL%20ASSEMBLY%20-%20SCHEMATIC%20(2).kicad_sch)
- [1982 - M521A - [DWG 14-077-02-001] - SA14-077 - CONTROL ASSEMBLY - SCHEMATIC.kicad_sch](KICAD/1982%20-%20M521A%20-%20%5BDWG%2014-077-02-001%5D%20-%20SA14-077%20-%20CONTROL%20ASSEMBLY%20-%20SCHEMATIC.kicad_sch)
- [M521A.kicad_sym](KICAD/M521A.kicad_sym)

---
Archive: Anthony Peter Kuzub · [WBSps.ca](https://WBSps.ca) · [WBSps.Kuzub.com](https://WBSps.Kuzub.com)
