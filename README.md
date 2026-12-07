# Osobní stránka

Statická osobní webová stránka Matěje Chaloupky postavená na HTML a CSS. Stránka obsahuje sekce O mně, Projekty, Dovednosti a Kontakt a slouží jako jednoduché portfolio.

**Nasazená verze:** [matysekxx.github.io](https://matysekxx.github.io/)

## Media rules

Přehled implementovaných CSS media pravidel pro přizpůsobení vzhledu a chování stránky nastavením uživatele:

| Media rule | Co se mění | Proč |
| --- | --- | --- |
| `min-width: 40em`, `60em`, `80em` | Na 40em se navigace přeskupí do řady a tabulka se zobrazí jako tabulka, na 60em se projekty rozloží do dvou sloupců a na 80em se stránka rozšíří na 85rem. | Rozvržení je psané mobile-first, takže obsah funguje od nejmenšího telefonu po široký monitor bez vodorovného posuvníku. |
| `prefers-color-scheme: dark` | Přepnou se barevné proměnné v `:root` na tmavé pozadí `#121212`, tmavé plochy `#1a1f25` a světlý text `#f1f5f9` a díky `color-scheme: light dark` se tmavě vykreslí i posuvníky. | Respektuje systémový tmavý režim, snižuje únavu očí a kontrast textu zůstává dostatečný v obou schématech. |
| `prefers-contrast: more` | Nastaví se bílé pozadí, černý text a okraje, odkazy `#003399` se podtrhnou, okraje karet, tabulky i navigace zesílí na 2px a vypnou se přechody i obrázky na pozadí. | Zajišťuje maximální čitelnost na úrovni WCAG AAA pro uživatele se slabším zrakem. |
| `prefers-reduced-motion: reduce` | Vypne se plynulé posouvání (`scroll-behavior: auto`), animace a přechody se zkrátí na minimum a zruší se posuny karet a odkazů při najetí. | Chrání uživatele citlivé na pohyb před nevolností a rušivými efekty a žádná informace nezávisí jen na pohybu. |
| `prefers-reduced-transparency: reduce` | Poloprůhledné karty s `backdrop-filter: blur()` nahradí plná barva `var(--surface)`, rozostření se vypne a zmizí dekorativní gradient i tečkovaná textura pozadí. | Zvyšuje čitelnost pro uživatele, kterým dělá problém průhlednost a splývání prvků s pozadím. |
| `forced-colors: active` | Karty, navigace, buňky tabulky i skip link dostanou 2px okraj v `CanvasText`, hover a fokus používají `Highlight` (outline 3px s odsazením 3px) a spoléháme výhradně na okraje místo `box-shadow`. | V režimu vysokého kontrastu Windows prohlížeč stíny i obrázky na pozadí odstraní, takže struktura a fokus musí být viditelné přes okraje a outline v systémových barvách. |
| `(prefers-color-scheme: dark) and (prefers-contrast: more)` | Tmavé schéma se přepíše na černé pozadí `#000000`, bílý text a bílé okraje s tmavými plochami `#0a0a0a`. | Zaručuje, že tmavý režim nepřebije požadavek na maximální kontrast, když jsou zapnuté obě nastavení současně. |
| `(forced-colors: active) and (prefers-contrast: more)` | Okraje karet, navigace, tabulky a skip linku zesílí na 3px a fokus outline na 4px. | V nejnáročnější kombinaci vynucených barev a vyššího kontrastu zůstává struktura i fokus co nejzřetelnější. |
