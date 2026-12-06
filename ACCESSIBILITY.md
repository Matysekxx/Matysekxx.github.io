# Zpráva o přístupnosti

Audit osobní stránky Matěje Chaloupky (HTML + CSS, jedna statická stránka).
Automatické kontroly: Lighthouse 100/100, axe-core 0 nálezů, W3C validátor bez chyb.
Ručně ověřeno ovládání klávesnicí, reflow při 320 px a zvětšení textu na 200 %.

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 95 – 1 vážný nález: `target-size` (malé klikací cíle) | 100 – bez nálezů |
| WAVE (Errors a Contrast Errors) | WAVE je rozšíření prohlížeče a headless ho nelze spustit; náhradní kontrola axe-core na původní kostře: 1 serious (`target-size`, 4 uzly), 0 contrast errors | axe-core: 0 violations, 0 incomplete, 0 contrast errors; WAVE je vhodné spustit ručně v prohlížeči |
| Test klávesnicí | V kostře nebyl viditelný fokus (`:focus-visible` v CSS chybělo) | 7 odkazů v pořadí skip → navigace → kontakt, každý s viditelným 3px outline, cyklus se vrací na začátek bez pasti |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Obrázky projektů a profilu bez alternativního textu | Lighthouse / WAVE | `578c15a` | 1.1.1 |
| Při ovládání klávesnicí nebyl vidět fokus | Test klávesnicí | `dd5845b` | 2.4.7 |
| Nedostatečný kontrast textu a odkazů | Lighthouse (contrast) | `ed965fc` | 1.4.3 |
| Malé klikací cíle v navigaci | Lighthouse `target-size` | `d0e76f0` | 2.5.8 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Pozadí `#121212`, text `#f1f5f9`, karty `#1a1f25`; díky `color-scheme: light dark` se tmavě vykreslí i posuvníky. | Ano |
| prefers-contrast: more | Bílé pozadí, černý text i okraje, okraje 2px, odkazy podtržené `#003399`, žádné přechody ani stíny. | Ano |
| prefers-reduced-motion: reduce | `scroll-behavior: auto`, animace a přechody zkrácené na 0,01 ms, zrušené hover posuny. | Ano |
| prefers-reduced-transparency: reduce | Karty mají plnou barvu, `backdrop-filter: none`, pozadí bez gradientu a teček. | Ano |
| forced-colors: active | Okraje 2px v systémové barvě `CanvasText`, fokus outline 3px `Highlight`, stíny zmizí. | Ano |
| dark + prefers-contrast: more | Černé pozadí `#000000`, bílý text, plochy `#0a0a0a`, odkazy `#99ccff`, bílé okraje. | Ano |
| forced-colors + prefers-contrast: more | Okraje karet, navigace a tabulky 3px, fokus outline 4px. | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Kritérium 4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.
Stav je jedno ze slov **Splněno**, **Nevztahuje se** nebo **Nesplněno**.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všech 8 obrázků má výstižný `alt`, dekorativní obrázky nejsou. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje žádné audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Není zde žádné video s mluveným obsahem. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Není zde žádné video ani audio. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Není zde žádné živé vysílání. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Není zde žádné video s audiem. |
| 1.3.1 | Info and Relationships | A | Splněno | Sémantické landmarky (`header`, `nav`, `main`, `footer`), hierarchie nadpisů h1→h2→h3, tabulka s `caption` a `th[scope]`, seznamy `ul`/`li`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí v DOM odpovídá vizuálnímu pořadí (jednosloupcový tok) a přístupový strom dává stejné pořadí. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Žádný pokyn se neopírá o tvar, barvu ani polohu; odkazy mají textové popisy. |
| 1.3.4 | Orientation | AA | Splněno | Žádné uzamčení orientace, rozvržení reaguje jen na šířku, funguje na výšku i na šířku. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje žádné formulářové prvky. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy nesou textový popis (názvy v navigaci, „E-mail:“, „Github:“) a v režimu vyššího kontrastu se podtrhávají; barva není jediný nosič významu. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Žádné automaticky přehrávané audio. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Naměřeno: běžný text 17,4 : 1 (světlý) a 17,1 : 1 (tmavý), odkazy `#003399` 10,86 : 1; vše nad 4,5 : 1. |
| 1.4.4 | Resize Text | AA | Splněno | Ověřeno 200% zvětšením textu na 320 a 640 px bez přetečení a bez ztráty obsahu (po opravě `max-width` obrázku). |
| 1.4.5 | Images of Text | AA | Nevztahuje se | Na stránce nejsou obrázky textu, všechen text je skutečný text. |
| 1.4.10 | Reflow | AA | Splněno | Ověřeno v 320, 640 a 1280 px: `scrollWidth` se rovná šířce viewportu, žádný vodorovný posuv. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Fokus má 3px outline s kontrastem 10,86 : 1 (světlý) a 10,4 : 1 (tmavý); v režimech kontrastu a vynucených barev mají okraje 21 : 1. Okraje karet jsou v běžném režimu dekorativní (1,5 : 1), identitu nese text odkazu. |
| 1.4.12 | Text Spacing | AA | Splněno | Relativní jednotky (`rem`, `em`) a žádné pevné výšky, obsah se při zvětšení řádkování nerozbije (ověřeno 200% zvětšením). |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Žádné tooltipy ani vyskakovací obsah. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny interaktivní prvky jsou odkazy dostupné Tabem; ověřeno projitím všech 7 odkazů. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Fokus projde celou stránkou a cyklicky se vrací na začátek, nikde neuvízne (ověřeno Tabem). |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nemá žádné klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Žádné časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Žádný pohyblivý ani blikající obsah; animace jsou krátké vstupní přechody pod 1 s a respektují `prefers-reduced-motion`. |
| 2.3.1 | Three Flashes or Below Threshold | A | Nevztahuje se | Žádný blikající obsah. |
| 2.4.1 | Bypass Blocks | A | Splněno | Skip link „Přejít na obsah“ je první v tab pořadí a cílí na `main#obsah` (`tabindex="-1"`); landmarks umožňují přeskočit bloky. |
| 2.4.2 | Page Titled | A | Splněno | Titulek stránky: „Matěj Chaloupka – osobní stránka“. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu odpovídá DOM i vizuálnímu pořadí (skip → navigace → kontakt), žádné `tabindex` > 0. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Texty odkazů dávají smysl i mimo kontext (názvy sekcí, e-mail, GitHub). |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Web je jedna stránka, v rámci sady stránek není co vyhledávat; její obsah je dostupný navigací a skip linkem. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy popisují obsah sekcí a hierarchie nepřeskakuje úrovně; odkazy mají popisné názvy. |
| 2.4.7 | Focus Visible | AA | Splněno | `:focus-visible` s 3px outline; ověřeno, že každý z 7 odkazů má viditelný fokus. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Žádné přilehlé lišty ani overlaye, fokus není ničím zakrytý (ověřeno projitím Tabem). |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Žádné vícibodové ani tažené gesto. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Použity jsou nativní odkazy, které se aktivují při dokončení kliknutí (up-event), bez vlastních pointer handlerů. |
| 2.5.3 | Label in Name | A | Splněno | Přístupný název každého odkazu odpovídá jeho viditelnému textu. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Žádné ovládání pohybem zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Nic se netahá (žádné drag & drop ani slidery). |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Navigační cíle mají při 320 px šířce min. ~39×78 px, odkazové cíle v textu splňují výjimku pro inline odkazy. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | `<html lang="cs">`. |
| 3.1.2 | Language of Parts | AA | Splněno | Všechny texty jsou v češtině; anglické názvy technologií (Java, GitHub apod.) jsou vlastní jména a jazykovou změnu nevyžadují. |
| 3.2.1 | On Focus | A | Splněno | Fokus nic nemění – žádné automatické přesměrování ani otevírání oken. |
| 3.2.2 | On Input | A | Nevztahuje se | Žádné formulářové prvky. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Jedna stránka, jedna navigace ve stejné pozici a pořadí. |
| 3.2.4 | Consistent Identification | AA | Splněno | Stejné prvky mají stejné názvy (navigace, skip link, kontakt). |
| 3.2.6 | Consistent Help (nové) | A | Splněno | Kontaktní údaje jsou na jednom místě (sekce Kontakt) a na jediné stránce se nemění. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Žádné formuláře ani vstupy uživatele. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Žádné formulářové prvky. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Žádné formuláře. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Žádné právní ani finanční transakce a žádné vstupy. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Žádné vícestupňové formuláře. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nevyžaduje přihlášení. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Nativní odkazy mají roli `link` a přístupný název z textu; přístupový strom ověřen (7 odkazů, landmarky, tabulka). |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Žádné stavové zprávy ani dynamický obsah. |
