# Max Páník – osobní stránka

Osobní webová prezentace obsahující sekce O mně, Projekty, Dovednosti a Kontakt. Stránka je responzivní, splňuje požadavky přístupnosti WCAG 2.2 na úrovni AA a přizpůsobuje se uživatelským nastavením systému a prohlížeče pomocí CSS media queries.

## Živá verze

Stránka je nasazena přes GitHub Pages:  
https://maxpanikos.github.io/[nazev-repozitare]/

## Struktura projektu

* `index.html` – sémantická struktura stránky (hlavička, navigace, sekce O mně, Projekty, Dovednosti, Kontakt a patička)
* `css/style.css` – styly, CSS proměnné, rozvržení (Grid/Flexbox) a media queries
* `img/` – optimalizované obrázky ve formátu `.webp`
* `ACCESSIBILITY.md` – zpráva o přístupnosti, výsledky testů (Lighthouse, WAVE, klávesnice) a kontrola všech 55 kritérií WCAG 2.2 (A a AA)
* `.github/workflows/` – GitHub Actions workflow pro automatické nasazení na GitHub Pages

## Media rules

| Pravidlo (`@media`) | Co se mění a proč |
|---|---|
| `max-width: 80em` | Zužuje šířku bočních sloupců a zmenšuje písmo v navigaci, aby se třísloupcové rozvržení pohodlně vešlo na menší monitory a notebooky bez vodorovného posuvníku. |
| `max-width: 60em` | Přepíná rozvržení ze tří sloupců na dva, přesouvá navigaci pod jméno a mění tabulku dovedností na seznam položek pod sebou, aby zůstal obsah na tabletech přehledný a čitelný. |
| `max-width: 40em` | Skládá všechny sekce do jednoho sloupce, zmenšuje nadpisy a vrací tabulku dovedností do běžného zobrazení, aby se stránka na mobilu snadno ovládala bez přetékání. |
| `prefers-color-scheme: dark` | Přepíná CSS proměnné barev na tmavou paletu (včetně nativních prvků prohlížeče přes `color-scheme`), aby stránka ve tmavém prostředí méně namáhala oči při zachování dostatečného kontrastu. |
| `prefers-contrast: more` | Nastavuje barvy na maximální kontrast (úroveň WCAG AAA), ruší stíny, zesiluje ohraničení a podtrhává odkazy, aby byl text a ovládací prvky lépe čitelné pro uživatele se zhoršeným zrakem. |
| `prefers-contrast: more` + `prefers-color-scheme: dark` | Kombinuje čistě černé pozadí s čistě bílým textem a vysoce kontrastními odkazy, aby i v tmavém režimu zůstala zachována maximální čitelnost. |
| `prefers-reduced-motion: reduce` | Vypíná plynulé rolování (`scroll-behavior: auto`) a zkracuje všechny animace a přechody na minimum, aby pohyb na stránce nezpůsoboval nevolnost nebo nesoustředěnost citlivým uživatelům. |
| `prefers-reduced-transparency: reduce` | Nahrazuje poloprůhledné pozadí karet a navigace plnými barvami a odstraňuje rozostření (`backdrop-filter`), aby byl text lépe čitelný bez rušivého prosvítání pozadí. |
| `forced-colors: active` | Nahrazuje vlastní barvy a stíny systémovými klíčovými slovy (`Canvas`, `CanvasText`, `LinkText`, `Highlight`) a přidává viditelné okraje karet, tabulek i fokusu, aby stránka zůstala plně použitelná v režimu vysokého kontrastu operačního systému. |

## Přístupnost

Stránka byla otestována nástroji Lighthouse a WAVE, validátorem W3C, průchodem pomocí klávesnice, přiblížením na 200 % / 400 % a čtečkou obrazovky. Podrobný přehled všech nalezených problémů, oprav i souladu s WCAG 2.2 (A a AA) je v souboru [`ACCESSIBILITY.md`](ACCESSIBILITY.md).