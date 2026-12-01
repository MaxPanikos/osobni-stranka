# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami                             | Po opravách                                                                 |
| --- |-------------------------------------------|-----------------------------------------------------------------------------|
| Lighthouse (Accessibility) | 80/100 - performance mé fotky             | 99/100                                                                      |
| WAVE (Errors a Contrast Errors) | 0 errorů, 10/10                           | 0 Errors, 0 Contrast Errors                                                 |
| Test klávesnicí | Skip-link nebyl na světlém pozadí čitelný | Celá stránka plně ovladatelná klávesou Tab a Enter, fokus je vždy viditelný |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Odkaz `.skip-link` měl průhledné pozadí a bílý text, takže při fokusu nebyl čitelný | Test klávesnicí | `63dea10` | 1.4.3 |
| Anglické názvy projektů nebyly označeny atributem `lang="en"` | Ruční kontrola kódu | `3fc181d` | 3.1.2 |
| Odkazy v navigaci neměly explicitně zajištěnou minimální klikací plochu 24×24 px | Ruční kontrola WCAG 2.2 | `78c0ed2` | 2.5.8 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Stránka se přepnula do tmavého barevného schématu včetně posuvníků, text zůstal dobře čitelný | Ano |
| prefers-contrast: more | Zvýšil se kontrast textu na černou/bílou, zesílily se okraje karet a tabulky, odkazy se podtrhly (funguje i v kombinaci s dark mode) | Ano |
| prefers-reduced-motion: reduce | Vypnulo se plynulé rolování (`scroll-behavior: auto`) a zkrátily se přechody odkazů v navigaci | Ano |
| prefers-reduced-transparency: reduce | Poloprůhledné pozadí karet se nahradilo plnou barvou a vypnul se `backdrop-filter` | Ano |
| forced-colors: active | Stránka převzala systémové barvy, zůstaly viditelné okraje karet, tabulky i rámeček fokusu | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky (`MojeFoto.webp`, `FinanceManager.webp`, `MusicHub.webp`, `Hra.webp`) mají výstižný atribut `alt`. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádné přednahrané audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není žádné přednahrané video se zvukem. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není žádné video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není žádný živý přenos. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není žádné video. |
| 1.3.1 | Info and Relationships | A | Splněno | Použity sémantické značky (`header`, `nav`, `main`, `section`, `article`, `footer`), správná hierarchie nadpisů `h1`–`h3` a tabulka s `caption`, `thead`, `th scope="col"` a `th scope="row"`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v HTML dává smysl i bez CSS a při čtení čtečkou obrazovky. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Žádné pokyny ani obsah neodkazují pouze na barvu, tvar nebo polohu na obrazovce. |
| 1.3.4 | Orientation | AA | Splněno | Stránka nezamyká orientaci displeje a funguje na výšku i na šířku. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce nejsou žádné formulářové prvky (`input`). |
| 1.4.1 | Use of Color | A | Splněno | Informace nejsou předávány pouze barvou; odkazy jsou rozlišeny kontextem, tučným písmem a při najetí nebo vysokém kontrastu podtržením. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se automaticky nepřehrává žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Kontrast textu a odkazů vůči pozadí splňuje minimálně 4,5:1 ve světlém i tmavém režimu, ověřeno v WAVE a Lighthouse. |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti písma jsou v relativních jednotkách (`rem`) a při zvětšení na 200 % zůstává veškerý obsah čitelný bez překrývání. |
| 1.4.5 | Images of Text | AA | Splněno | Text je zapsán přímo v HTML; obrázky slouží pouze jako fotografie a náhledy projektů. |
| 1.4.10 | Reflow | AA | Splněno | Při šířce 320 px (zoom 400 %) se rozvržení přepne do jednoho sloupce bez vodorovného posuvníku. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Ohraničení tabulek, karet a indikátor fokusu (`:focus-visible`) mají dostatečný kontrast vůči okolí. |
| 1.4.12 | Text Spacing | AA | Splněno | Při zvětšení řádkování, mezer mezi písmeny a slovy v DevTools se text nepřekrývá ani neořezává. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Stránka nezobrazuje žádné vyskakovací tipy ani skrytý obsah při najetí myší či zaostření (kromě skip-linku). |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny interaktivní prvky (skip-link, navigace, e-mailový odkaz) jsou plně ovladatelné klávesnicí. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Při procházení stránky pomocí `Tab` a `Shift+Tab` nikde nevzniká past fokusu. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nedefinuje žádné vlastní klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce není žádný časový limit. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Na stránce není žádný automaticky se pohybující, blikající nebo aktualizovaný obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje žádné blikající prvky. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku `<body>` je odkaz `.skip-link` („Přejít na obsah“) odkazující na `#obsah`. |
| 2.4.2 | Page Titled | A | Splněno | Prvek `<title>` obsahuje výstižný název „Max Páník – osobní stránka“. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu odpovídá logickému čtení stránky (skip-link → navigace → kontakt). |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Každý odkaz má jasný a srozumitelný text (O mně, Projekty, Dovednosti, Kontakt, e-mailová adresa). |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jde o jednostránkovou prezentaci, nikoli sadu více webových stránek. |
| 2.4.6 | Headings and Labels | AA | Splněno | Všechny sekce a projekty mají výstižné nadpisy (`h1`–`h3`) a tabulka má `caption`. |
| 2.4.7 | Focus Visible | AA | Splněno | V CSS je definován výrazný rámeček `:focus-visible { outline: 3px solid var(--accent-color); outline-offset: 3px; }`. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nepoužívá fixní ani lepivé prvky (`position: fixed/sticky`), které by zakrývaly zaostřený prvek. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje vícedotyková ani složitá gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Použity jsou pouze standardní HTML odkazy, které se aktivují až po uvolnění tlačítka myši. |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text všech odkazů se přesně shoduje s jejich přístupným názvem. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Žádná funkce na stránce se neovládá pohybem nebo nakláněním zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka nevyžaduje žádné přetahování prvků (drag and drop). |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Navigační odkazy mají dostatečnou velikost (minimálně 24×24 px) i mezery; e-mailový odkaz je součástí řádkového textu. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Kořenový prvek má nastaven `<html lang="cs">`. |
| 3.1.2 | Language of Parts | AA | Splněno | Anglické názvy projektů v českém textu jsou označeny atributem `lang="en"`. |
| 3.2.1 | On Focus | A | Splněno | Zaostření žádného prvku nespouští neočekávanou změnu kontextu. |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou žádné formulářové ani ovládací prvky měnící nastavení. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Jde o jedinou stránku, navigace je v rámci ní jednotná. |
| 3.2.4 | Consistent Identification | AA | Splněno | Stejné typy prvků (odkazy, karty projektů, nadpisy) jsou pojmenovány a stylovány jednotně. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Na stránce není žádný mechanismus nápovědy ani chat, jde o jednostránkový web. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce není žádný formulář. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce nejsou žádná vstupní pole. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce není žádný formulář. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neumožňuje odesílání právních, finančních ani uživatelských dat. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Na stránce není žádný vícekrokový proces zadávání údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nevyžaduje přihlašování ani ověřování uživatele. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Všechny interaktivní prvky jsou nativní HTML odkazy (`<a>`) a sekce používají standardní sémantické značky a `aria-labelledby` / `aria-label`. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na stránce se nezobrazují žádné dynamické stavové zprávy. |