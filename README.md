# Osobní stránka

Osobní stránka Ivana Mytrofanova, školní projekt na přístupnost (SPŠE Ječná).

Na stránce je něco o mně, moje projekty (Wayoni, mMusic a portfolio), zájmy, tabulka dovedností a kontakt.
Je to jen HTML a CSS, stránka splňuje WCAG 2.2 na úrovni AA a přizpůsobí se tomu, co má uživatel
nastavené v systému (tmavý režim, vyšší kontrast, omezený pohyb a průhlednost, vynucené barvy).

Nasazená verze: https://vanish-gold16.github.io/osobni-stranka/

Zpráva o přístupnosti je v [ACCESSIBILITY.md](ACCESSIBILITY.md).

## Media rules

| Pravidlo | Co se mění a proč |
| --- | --- |
| `min-width: 40em`, `60em`, `80em` | Na mobilu je všechno pod sebou, od 40em je navigace v řádku a karty ve dvou sloupcích, od 60em ve třech a od 80em je stránka širší, aby se dobře četla na telefonu i na velkém monitoru. |
| `prefers-color-scheme: dark` | Když má uživatel v systému tmavý režim, stránka přepne barvy v CSS proměnných na tmavé a tmavé jsou i posuvníky, aby stránka v noci neoslňovala. |
| `prefers-contrast: more` | Text je černý na bílém (kontrast AAA), karty dostanou výrazný černý okraj, okraje tabulky jsou silnější a odkazy výrazně podtržené, aby se stránka dobře četla i se slabším zrakem. |
| `prefers-color-scheme: dark` a `prefers-contrast: more` | Kombinace obou nastavení: bílý text na černém pozadí, protože samotný vyšší kontrast by stránku přepnul zpátky na světlou. |
| `prefers-reduced-motion: reduce` | Vypne vysunutí karet při načtení, zvětšení karty při najetí myší a plynulé rolování, protože pohyb může lidem s poruchou rovnováhy dělat zle. |
| `prefers-reduced-transparency: reduce` | Karty mají místo poloprůhledného pozadí plnou barvu a nemají rozostření pozadí, aby text na nich byl čitelnější. |
| `forced-colors: active` | Ve vysokém kontrastu Windows mají karty, skip link a tabulka okraje v systémové barvě CanvasText a fokus barvu Highlight, aby byly vidět i když prohlížeč přepíše všechny barvy. |
