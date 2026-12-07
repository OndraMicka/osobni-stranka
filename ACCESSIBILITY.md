# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj                         | Před opravami                                       | Po opravách                                               |
| ------------------------------- | --------------------------------------------------- | --------------------------------------------------------- |
| Lighthouse (Accessibility)      | 96                                                  | 100                                                       |
| WAVE (Errors a Contrast Errors) | 0 Errors, 0 Contrast Errors                         | 0 Errors, 0 Contrast Errors                               |
| Test klávesnicí                 | Stránku lze projít klávesou Tab, skip link funguje. | Všechny prvky jsou ovladatelné, fokus je dobře viditelný. |

## Nalezené problémy a jejich opravy

| Problém                                                            | Jak jsem ho našel                | Oprava (commit) | Kritérium WCAG |
| ------------------------------------------------------------------ | -------------------------------- | --------------- | -------------- |
| Malé odkazy v kartách a kontaktu (výška pod 24 × 24 px)            | Kontrola rozměrů v DevTools      | `651b9cf`       | 2.5.8          |
| Dlouhý URL odkaz přetékal z karty při 400% přiblížení              | Přiblížení na 400 % v prohlížeči | `9420c47`       | 1.4.10         |
| Anglické názvy stavů robota (idle, tired, sleep) bez atributu lang | Čtečka obrazovky NVDA            | `eff7119`       | 3.1.2          |

## Test media rules

| Nastavení                            | Co jsem při emulaci viděl                                                     | V pořádku |
| ------------------------------------ | ----------------------------------------------------------------------------- | --------- |
| prefers-color-scheme: dark           | Stránka se přepne do tmavých barev a kruhy na pozadí ztmavnou.                | Ano       |
| prefers-contrast: more               | Černobílé barvy, zmizí kruhy na pozadí, zesílí rámečky a podtrhnou se odkazy. | Ano       |
| prefers-reduced-motion: reduce       | Vypne se plynulé posouvání stránky.                                           | Ano       |
| prefers-reduced-transparency: reduce | Karty a tabulka nejsou průhledné, mají plnou barvu.                           | Ano       |
| forced-colors: active                | Zobrazí se systémové rámečky kolem karet, odkazů a fokusu.                    | Ano       |

## Kritéria WCAG 2.2 úrovně A a AA

### 1 Perceivable (vnímatelnost)

| Kritérium | Název                                                | Úroveň | Stav          | Kde a jak / proč ne                                                                 |
| --------- | ---------------------------------------------------- | ------ | ------------- | ----------------------------------------------------------------------------------- |
| 1.1.1     | Non-text Content                                     | A      | Splněno       | Všechny obrázky mají výstižný atribut alt.                                          |
| 1.2.1     | Audio-only and Video-only (Prerecorded)              | A      | Nevztahuje se | Na stránce není audio ani video.                                                    |
| 1.2.2     | Captions (Prerecorded)                               | A      | Nevztahuje se | Na stránce není video.                                                              |
| 1.2.3     | Audio Description or Media Alternative (Prerecorded) | A      | Nevztahuje se | Na stránce není video.                                                              |
| 1.2.4     | Captions (Live)                                      | AA     | Nevztahuje se | Na stránce není živé vysílání.                                                      |
| 1.2.5     | Audio Description (Prerecorded)                      | AA     | Nevztahuje se | Na stránce není video.                                                              |
| 1.3.1     | Info and Relationships                               | A      | Splněno       | Použité sémantické tagy, nadpisy h1 až h3 a tabulka má caption i scope.             |
| 1.3.2     | Meaningful Sequence                                  | A      | Splněno       | Pořadí prvků v HTML odpovídá vizuálnímu zobrazení.                                  |
| 1.3.3     | Sensory Characteristics                              | A      | Splněno       | Pokyny se neodkazují jen na tvar nebo polohu prvků.                                 |
| 1.3.4     | Orientation                                          | AA     | Splněno       | Stránka funguje na výšku i na šířku.                                                |
| 1.3.5     | Identify Input Purpose                               | AA     | Nevztahuje se | Na stránce nejsou žádné formuláře.                                                  |
| 1.4.1     | Use of Color                                         | A      | Splněno       | Informace nejsou předávány jen barvou, odkazy jsou podtržené a fokus má rámeček.    |
| 1.4.2     | Audio Control                                        | A      | Nevztahuje se | Na stránce nehraje žádný zvuk.                                                      |
| 1.4.3     | Contrast (Minimum)                                   | AA     | Splněno       | Kontrast textu je nad 4,5 : 1 ve světlém i tmavém režimu.                           |
| 1.4.4     | Resize Text                                          | AA     | Splněno       | Písmo je v jednotkách rem, při zvětšení na 200 % nic nezmizí.                       |
| 1.4.5     | Images of Text                                       | AA     | Splněno       | Text je běžný HTML text, ne obrázek.                                                |
| 1.4.10    | Reflow                                               | AA     | Splněno       | Při 400% přiblížení se obsah srovná do jednoho sloupce a dlouhé odkazy se zalamují. |
| 1.4.11    | Non-text Contrast                                    | AA     | Splněno       | Rámečky karet, tabulky i fokus mají kontrast alespoň 3 : 1.                         |
| 1.4.12    | Text Spacing                                         | AA     | Splněno       | Po zvětšení rozestupů textu v DevTools se nic nepřekrývá.                           |
| 1.4.13    | Content on Hover or Focus                            | AA     | Nevztahuje se | Nic se neotvírá po najetí myší nebo zaměření fokusem.                               |

### 2 Operable (ovladatelnost)

| Kritérium | Název                               | Úroveň | Stav          | Kde a jak / proč ne                                               |
| --------- | ----------------------------------- | ------ | ------------- | ----------------------------------------------------------------- |
| 2.1.1     | Keyboard                            | A      | Splněno       | Vše lze ovládat klávesnicí (Tab, Enter).                          |
| 2.1.2     | No Keyboard Trap                    | A      | Splněno       | Fokus se nikde nezasekne.                                         |
| 2.1.4     | Character Key Shortcuts             | A      | Nevztahuje se | Stránka nepoužívá klávesové zkratky.                              |
| 2.2.1     | Timing Adjustable                   | A      | Nevztahuje se | Na stránce nejsou časové limity.                                  |
| 2.2.2     | Pause, Stop, Hide                   | A      | Nevztahuje se | Nic se samo nehýbe ani nebliká.                                   |
| 2.3.1     | Three Flashes or Below Threshold    | A      | Splněno       | Nic na stránce nebliká.                                           |
| 2.4.1     | Bypass Blocks                       | A      | Splněno       | Nahoře je skip link pro přeskočení navigace.                      |
| 2.4.2     | Page Titled                         | A      | Splněno       | Stránka má výstižný title (Ondřej Micka – osobní stránka).        |
| 2.4.3     | Focus Order                         | A      | Splněno       | Klávesa Tab prochází prvky logicky shora dolů.                    |
| 2.4.4     | Link Purpose (In Context)           | A      | Splněno       | Z textu odkazů je jasné, kam vedou.                               |
| 2.4.5     | Multiple Ways                       | AA     | Nevztahuje se | Jde o jednostránkovou prezentaci, ne o web s více podstránkami.   |
| 2.4.6     | Headings and Labels                 | AA     | Splněno       | Každá sekce i projekt má svůj výstižný nadpis.                    |
| 2.4.7     | Focus Visible                       | AA     | Splněno       | Fokus je viditelný díky pravidlu :focus-visible.                  |
| 2.4.11    | Focus Not Obscured (Minimum) (nové) | AA     | Splněno       | Hlavička není pevně ukotvená (sticky), takže nic nezakrývá fokus. |
| 2.5.1     | Pointer Gestures                    | A      | Nevztahuje se | Stránka nevyžaduje složitá dotyková gesta.                        |
| 2.5.2     | Pointer Cancellation                | A      | Splněno       | Odkazy fungují standardně až při puštění tlačítka myši.           |
| 2.5.3     | Label in Name                       | A      | Splněno       | Viditelný text odkazů odpovídá jejich názvu pro čtečku.           |
| 2.5.4     | Motion Actuation                    | A      | Nevztahuje se | Stránka nereaguje na naklánění zařízení.                          |
| 2.5.7     | Dragging Movements (nové)           | AA     | Nevztahuje se | Na stránce není přetahování prvků (drag and drop).                |
| 2.5.8     | Target Size (Minimum) (nové)        | AA     | Splněno       | Odkazy v navigaci i v textu mají plochu alespoň 24 × 24 px.       |

### 3 Understandable (srozumitelnost)

| Kritérium | Název                                      | Úroveň | Stav          | Kde a jak / proč ne                                                   |
| --------- | ------------------------------------------ | ------ | ------------- | --------------------------------------------------------------------- |
| 3.1.1     | Language of Page                           | A      | Splněno       | V kořenovém prvku html je nastaveno lang="cs".                        |
| 3.1.2     | Language of Parts                          | AA     | Splněno       | Anglická slova u robota jsou v prvku span s lang="en".                |
| 3.2.1     | On Focus                                   | A      | Splněno       | Zaměření fokusem nevyvolá žádnou neočekávanou změnu.                  |
| 3.2.2     | On Input                                   | A      | Nevztahuje se | Na stránce nejsou formuláře.                                          |
| 3.2.3     | Consistent Navigation                      | AA     | Nevztahuje se | Jde o jedinou stránku, navigace se neopakuje na dalších podstránkách. |
| 3.2.4     | Consistent Identification                  | AA     | Splněno       | Karty i odkazy mají na celé stránce jednotný vzhled.                  |
| 3.2.6     | Consistent Help (nové)                     | A      | Nevztahuje se | Jde o jedinou stránku bez opakující se nápovědy.                      |
| 3.3.1     | Error Identification                       | A      | Nevztahuje se | Na stránce nejsou formuláře.                                          |
| 3.3.2     | Labels or Instructions                     | A      | Nevztahuje se | Na stránce nejsou formuláře.                                          |
| 3.3.3     | Error Suggestion                           | AA     | Nevztahuje se | Na stránce nejsou formuláře.                                          |
| 3.3.4     | Error Prevention (Legal, Financial, Data)  | AA     | Nevztahuje se | Na stránce se neodesílají žádná data.                                 |
| 3.3.7     | Redundant Entry (nové)                     | A      | Nevztahuje se | Na stránce není vícekrokový formulář.                                 |
| 3.3.8     | Accessible Authentication (Minimum) (nové) | AA     | Nevztahuje se | Na stránce není přihlašování.                                         |

### 4 Robust (robustnost)

| Kritérium | Název             | Úroveň | Stav          | Kde a jak / proč ne                                       |
| --------- | ----------------- | ------ | ------------- | --------------------------------------------------------- |
| 4.1.2     | Name, Role, Value | A      | Splněno       | Odkazy jsou nativní tagy a s atributem href a textem.     |
| 4.1.3     | Status Messages   | AA     | Nevztahuje se | Stránka je statická, negeneruje dynamické stavové zprávy. |
