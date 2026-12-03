# Zpráva o přístupnosti

Příklady řádků nahraďte vlastními výsledky. Zapište alespoň tři skutečné nálezy
a u každého hash commitu, který ho opravil (najdete ho v `git log --oneline`).

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 90/100 | 100/100 |
| WAVE (Errors a Contrast Errors) | Neměřeno | 0 errors / 0 contrast errors; alert „Possible heading“ u e-mailu byl prověřen a nebyl problém |
| Test klávesnicí | Skip link měl špatně viditelný fokus | Po opravě je fokus viditelný; Tab a Shift+Tab fungují |
| Validátor HTML (W3C) | Neprovedeno | Lokální Nu HTML Checker: 0 chyb |
| Čtečka obrazovky | Neprovedeno | Windows Narrator přečetl obsah stránky včetně tabulky; NVDA se nepodařilo spustit |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Nedostatečný kontrast odkazů, protože se nenačetl stylesheet | Lighthouse | `cd3b058` | 1.4.3 |
| Navigační odkazy měly příliš malé klikací cíle | Lighthouse | `20371bd` | 2.5.8 |
| Fokus skip linku byl špatně viditelný | Test klávesnicí | `d9c8147` | 2.4.7 |

## Test media rules

| Nastavení | Původní stav | Výsledek při emulaci | Ověřeno |
| --- | --- | --- | --- |
| prefers-color-scheme: dark | — | Černé pozadí, bílý text a odkazy; obsah zůstal čitelný | Ano |
| prefers-contrast: more | Obrys fokusu skip linku měl 2,4 px | Obrys měl 3,6 px a větší odsazení | Ano |
| prefers-reduced-motion: reduce | — | Na stránce nebyl vidět pohyb ani animace; stránka zůstala použitelná | Ano |
| prefers-reduced-transparency: reduce | — | Nebyly vidět průhledné prvky; stránka zůstala čitelná a použitelná | Ano |
| prefers-reduced-data: reduce | — | Emulace zatím neprovedena; pravidlo vypíná CSS obrázky na pozadí, kterých stránka nemá | Neověřeno |
| forced-colors: active | Text byl žlutý; modrá výplň skip linku se odstranila | Text zůstal čitelný a obrys fokusu byl viditelný; kombinace pěti tehdy emulovaných nastavení byla použitelná | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

U každého kritéria nahraďte TODO. Ve sloupci Stav ponechte jedno ze tří slov:

- **Splněno**: do posledního sloupce napište, kde a jak (například „všechny obrázky mají alt“).
- **Nevztahuje se**: do posledního sloupce napište, proč (například „na stránce není video“).
- **Nesplněno**: kritérium opravte a stav změňte. V odevzdané verzi nesmí zůstat žádné
  Nesplněno ani TODO.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny čtyři obrázky mají popisný atribut alt. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předem nahraný zvuk ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka neobsahuje živé video. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Stránka neobsahuje video. |
| 1.3.1 | Info and Relationships | A | Splněno | Stránka používá nadpisy, pojmenovanou navigaci, sekce a tabulku s caption a scope u hlaviček. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí obsahu v HTML vede od hlavičky přes hlavní sekce ke kontaktu a patičce. |
| 1.3.3 | Sensory Characteristics | A | Nevztahuje se | Pokyny nezávisí na tvaru, barvě, poloze ani zvuku. |
| 1.3.4 | Orientation | AA | Splněno | CSS nezamyká orientaci zařízení a rozvržení reaguje na šířku okna. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje vstupní pole formuláře. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou podtržené a mají textové názvy; význam není sdělen jen barvou. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se nepřehrává zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Po opravě cesty ke stylesheetu má Lighthouse 100 a WAVE hlásí 0 Contrast Errors. |
| 1.4.4 | Resize Text | AA | Splněno | Při přiblížení prohlížeče na 200 % a 400 % se obsah neztratil. |
| 1.4.5 | Images of Text | AA | Nevztahuje se | Obrázky jsou fotografie a ilustrace, nikoli obrázky textu. |
| 1.4.10 | Reflow | AA | Splněno | Při 400% přiblížení zůstal obsah dostupný bez ztráty informací. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Fokus skip linku je viditelný; WAVE nehlásí Contrast Errors a fokus zůstal viditelný i ve forced-colors. |
| 1.4.12 | Text Spacing | AA | Splněno | Při line-height 1.5, letter-spacing 0.12em, word-spacing 0.16em a mezeře odstavců 2em se nic nepřekrývalo ani nezmizelo. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Hover ani fokus nezobrazují další obsah; fokus pouze mění vzhled skip linku. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Odkazy a skip link fungují přes Tab, Shift+Tab a Enter. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Při průchodu Tab a Shift+Tab se fokus nikde nezasekl. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nedefinuje klávesové zkratky z jednoho znaku. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka nemá časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Stránka neobsahuje automaticky se pohybující ani blikající obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Nevztahuje se | Stránka neobsahuje blikající obsah. |
| 2.4.1 | Bypass Blocks | A | Splněno | První odkaz „Přejít na obsah“ vede na main#obsah. |
| 2.4.2 | Page Titled | A | Splněno | Dokument má popisný title „Trong Hieu Tran – osobní stránka“. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu při průchodu klávesnicí odpovídá pořadí odkazů na stránce. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Odkazy mají názvy navigačních sekcí, projektů nebo e-mailové adresy. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jde o jedinou stránku; navigace vede na její jednotlivé sekce. |
| 2.4.6 | Headings and Labels | AA | Splněno | Sekce mají popisné nadpisy a navigace má aria-label. |
| 2.4.7 | Focus Visible | AA | Splněno | Fokus je při ovládání klávesnicí viditelný; skip link má kontrastní výplň a obrys. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nemá pevnou ani sticky hlavičku, která by fokus zakrývala. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Funkce stránky nevyžadují vícedotyková ani složitá gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Navigace používá standardní odkazy aktivované po dokončení kliknutí. |
| 2.5.3 | Label in Name | A | Splněno | Přístupné názvy odkazů odpovídají jejich viditelnému textu. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka neovládá funkce pohybem zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka neobsahuje funkci vyžadující přetahování. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Navigační cíle mají minimální výšku 48 px; Lighthouse po opravě hlásil 100. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Kořenový element html má lang="cs". |
| 3.1.2 | Language of Parts | AA | Nevztahuje se | Text je česky; anglické názvy projektů jsou vlastní názvy. |
| 3.2.1 | On Focus | A | Splněno | Samotné zaměření odkazu nemění kontext ani nepřesměruje stránku. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka nemá vstupní pole ani ovládání měnící obsah po zadání hodnoty. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web obsahuje jedinou stránku. |
| 3.2.4 | Consistent Identification | AA | Splněno | Odkazy a navigační položky jsou označeny konzistentním viditelným textem. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka nenabízí mechanismus nápovědy. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka neobsahuje formuláře, které by mohly generovat chyby vstupu. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka nemá ovládací prvky vyžadující zadávání údajů. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neobsahuje formuláře ani chyby při zadávání údajů. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neprovádí právní, finanční ani datové transakce. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka neobsahuje formulář ani opakované zadávání údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nemá autentizaci. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Navigace, odkazy, sekce a tabulka používají nativní sémantické HTML; nejsou zde vlastní ovládací prvky. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka nevytváří dynamická stavová hlášení. |
