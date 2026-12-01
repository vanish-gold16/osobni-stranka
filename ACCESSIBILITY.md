# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 93 (obrázek bez alt z rozšíření Chrome, ne z mé stránky) | 100 |
| WAVE (Errors a Contrast Errors) | 1 / 0 (stejný obrázek z rozšíření) | 0 / 0 |
| Test klávesnicí | skip link ve VoiceOveru nefungoval | všechno funguje |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Odkazy měly kontrast jen 2,7:1 | kontrola kontrastu | `f094b8f` | 1.4.3 |
| Tabulka na mobilu přetekla při větším rozestupu textu | test rozestupu textu | `2bac780` | 1.4.12 |
| Skip link nepřesunul fokus ve VoiceOveru | VoiceOver v Safari | `c81be4e` | 2.4.1 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | tmavé pozadí, světlý text | Ano |
| prefers-contrast: more | černý text na bílém, silnější okraje | Ano |
| prefers-reduced-motion: reduce | žádné animace | Ano |
| prefers-reduced-transparency: reduce | karty bez průhlednosti | Ano |
| forced-colors: active | okraje i fokus jsou vidět | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | všechny obrázky mají alt |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | není audio ani video |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | není video |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | není video |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | není živé vysílání |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | není video |
| 1.3.1 | Info and Relationships | A | Splněno | sémantické HTML, nadpisy, tabulka s th |
| 1.3.2 | Meaningful Sequence | A | Splněno | pořadí v HTML odpovídá stránce |
| 1.3.3 | Sensory Characteristics | A | Splněno | žádné instrukce podle tvaru nebo barvy |
| 1.3.4 | Orientation | AA | Splněno | funguje na výšku i na šířku |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | není formulář |
| 1.4.1 | Use of Color | A | Splněno | odkazy jsou podtržené |
| 1.4.2 | Audio Control | A | Nevztahuje se | není zvuk |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | kontrast aspoň 4,5:1 |
| 1.4.4 | Resize Text | AA | Splněno | jednotky rem, zoom 200 % je v pořádku |
| 1.4.5 | Images of Text | AA | Splněno | text není v obrázcích |
| 1.4.10 | Reflow | AA | Splněno | na šířce 320 px bez posuvníku |
| 1.4.11 | Non-text Contrast | AA | Splněno | fokus má kontrast aspoň 3:1 |
| 1.4.12 | Text Spacing | AA | Splněno | opraveno v 2bac780 |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | při najetí se nic neobjevuje |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | všechno jde klávesnicí |
| 2.1.2 | No Keyboard Trap | A | Splněno | klávesnice se nikde nezasekne |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | nejsou klávesové zkratky |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | nejsou časové limity |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | animace trvá jen 0,6 s |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | nic nebliká |
| 2.4.1 | Bypass Blocks | A | Splněno | skip link, opraveno v c81be4e |
| 2.4.2 | Page Titled | A | Splněno | stránka má titulek |
| 2.4.3 | Focus Order | A | Splněno | fokus jde po řadě |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | odkazy mají jasný text |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | jen jedna stránka |
| 2.4.6 | Headings and Labels | AA | Splněno | nadpisy popisují sekce |
| 2.4.7 | Focus Visible | AA | Splněno | oranžový rámeček fokusu |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | nic nezakrývá fokus |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | žádná gesta |
| 2.5.2 | Pointer Cancellation | A | Splněno | jen obyčejné odkazy |
| 2.5.3 | Label in Name | A | Splněno | jméno odkazu je jeho text |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | nic se neovládá pohybem |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | nic se netahá |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | odkazy jsou dost velké nebo daleko od sebe |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | lang="cs" |
| 3.1.2 | Language of Parts | AA | Splněno | všechno česky, cizí jsou jen názvy |
| 3.2.1 | On Focus | A | Splněno | fokus nic nezmění |
| 3.2.2 | On Input | A | Nevztahuje se | není formulář |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | jen jedna stránka |
| 3.2.4 | Consistent Identification | AA | Splněno | stejné odkazy mají stejný text |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | jen jedna stránka |
| 3.3.1 | Error Identification | A | Nevztahuje se | není formulář |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | není formulář |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | není formulář |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | není formulář |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | není formulář |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | není přihlášení |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | jen standardní odkazy |
| 4.1.3 | Status Messages | AA | Nevztahuje se | nejsou stavové zprávy |
