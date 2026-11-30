# Cadraj

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.3.3 · **Poslední aktualizace:** 2026-11-22

**Stav:** stabilní · **Offline:** sbírka, poznámky a exporty fungují offline; k přehrávání klipů a otevírání profilů je potřeba internet (oficiální přehrávač TikToku a www.tiktok.com).

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Cadraj — pro TikTok, bez účtu: osobní „kontaktní list“ (contact sheet) klipů z TikToku, které přidáváte ručně.

**Živě:** https://chiuta.github.io/Cadraj/

![Snímek obrazovky](screenshot.en.png)

## Co to je

Cadraj je aplikace v jediném souboru HTML, do které ručně přidáváte odkazy na klipy určitého autora z TikToku; aplikace je seskupuje do sbírek (jedna na autora) a zobrazuje je přes oficiální vložený přehrávač TikToku, bez účtu a bez algoritmického kanálu. Aplikace výslovně uvádí, co nedělá: automaticky nevypisuje klipy z profilu, neobchází ochrany TikToku a nestahuje videosoubory.

## Funkce

- Přidání klipu pomocí odkazu (`https://www.tiktok.com/@author/video/...`) se stavovou zprávou; můžete vložit více odkazů najednou (oddělených mezerou, čárkou nebo novým řádkem) — souhrn uvede, kolik jich bylo přidáno, kolik už ve sbírce bylo a kolik bylo ignorováno.
- „Kopírovat odkazy“: všechny odkazy ve sbírce, jeden na řádek, do schránky.
- Tiskový styl: tiskne se pouze seznam sbírek.
- Sbírky podle autora, s textovou poznámkou ke každému klipu.
- Otevření profilu TikToku v nové kartě (pole „@author“, tlačítko „Otevřít profil ↗“); offline se místo chybové stránky prohlížeče zobrazí vysvětlující zpráva.
- Vyhledávání ve sbírkách (podle autora nebo slov v poznámkách) a filtr „Pouze neshlédnuté záběry“.
- Značka „shlédnuto“ u každého záběru (tlačítko ○/✓; automaticky se zaškrtne, když záběr otevřete v přehrávači), s počítadlem „N shlédnutých“ na listu; uchovává se ve sbírce a v exportu JSON.
- Zvětšené zobrazení (lightbox) s navigací ‹ / ›, klávesami šipka vlevo / šipka vpravo a Escape pro zavření.
- Export a import sbírky jako souboru JSON; „Smazat vše“.
- Rozhraní v 8 jazycích: RO, EN, FR, IT, ES, PT, DE, HU.
- **Monitorovací sešity (2.0.0):** tematické sbírky klipů s analytickým listem (autor, uvedené datum, datum vypočtené z ID, zdroj, shrnutí), kontrolním seznamem ověření (zpětné vyhledávání, kontext, datum) a citacemi vázanými na sekundu v klipu; export/kopírování do Markdownu s frontmatterem. V přehrávači „rychlá citace“ (sekunda se zadává ručně; „použít aktuální sekundu“ a „přeskočit na sekundu“ spoléhají na zprávy přehrávače TikToku, v režimu nejlepší snahy, netestováno na živém přehrávači). Tentýž klip nemůže být ve dvou sbírkách (klíč = ID).
- **Poznámky a export (2.1.0):** každý klip uchovává poznámku do 140 znaků (zobrazuje se i v přehrávači). Nová tlačítka: „Exportovat poznámky (Markdown)“ (podle autora: odkaz, ✓ shlédnuto/○ neshlédnuto, datum přidání, poznámka; s frontmatterem) a „Exportovat (CSV)“ (`user,id,kind,url,note,seen,added`; UTF-8 s BOM pro tabulkové procesory, buňky začínající `= + - @` jsou neutralizovány proti vkládání vzorců). Oba jsou lokální soubory; nic se nikam neodesílá.
- **Poznámky v každém exportu dat (ověřeno ve verzi 2.2.0):** JSON, Markdown i CSV již obsahovaly poznámku ke každému klipu; verze 2.2.0 přidává výslovný test a volitelné zaškrtávací políčko **„s poznámkami“** vedle „Kopírovat odkazy“: je-li zaškrtnuto, každý zkopírovaný řádek má tvar `odkaz<TAB>poznámka` (poznámky s více mezerami nebo zalomeními řádků se sloučí do jednoho řádku; klipy bez poznámky zůstávají prostým odkazem). QR kód záměrně stále **neobsahuje poznámky** (kvůli velikosti a soukromí). Popisek v 8 jazycích (FR/IT/ES/PT/DE/HU strojový překlad). Limit 140 znaků zůstává beze změny.
- **Data a TikTok (2.1.0):** nový panel „Co se děje s vašimi daty a co se o vás dozví TikTok“ vysvětluje, co zůstává v prohlížeči, co TikTok obdrží při přehrání záběru (IP adresu, obvyklé údaje o prohlížeči, identifikátor klipu, zpravidla adresu hostitelského webu; může používat vlastní cookies a rozpoznat vás, pokud jste ve stejném prohlížeči přihlášeni k TikToku) a co neobdrží (poznámky, sbírky, značky, další klipy). Překlady nových textů do FR/IT/ES/PT/DE/HU jsou automatické a **nebyly ověřeny rodilými mluvčími**.

## Nové funkce (v1.1.0)

- **QR kód pro sbírku**: obsahuje pouze uživatelské jméno a ID záběrů (fotografie jsou označeny `p`), nikoli poznámky ani jiné sbírky. Nejvýše 40 klipů v jednom kódu, se zprávou „40 z N“. Načtení z obrázku QR sbírku znovu vytvoří; druhé načtení nevytvoří duplicity, cizí QR a neplatná uživatelská jména (např. `__proto__`) se odmítnou, neplatná ID se ignorují.
- **Režim přístupnosti**: větší text (+25 %), vysoký kontrast, bez animací; předvolby se uchovávají a jsou součástí kopie `.fff.json`.
- **Přehrávač s uvězněným fokusem**: při otevření se pozadí stane neaktivním (`inert`), Tab/Shift+Tab přehrávač neopustí, Home/End/šipky navigují, Esc zavírá a fokus se vrátí na záběr, ze kterého byl přehrávač otevřen.
- **Sada (Kit)**: Transparentnost a kopie `.fff.json` (sbírky), `core, label, bundle, qr`.
- **Jazyky a překlady**: Nové texty jsou v 8 jazycích aplikace (RO, EN, FR, IT, ES, PT, DE, HU). Překlady do FR/IT/ES/PT/DE/HU jsou automatické a **nebyly ověřeny rodilými mluvčími**; dialog sady má 8 jazyků.

## Uživatelská příručka

1. Vyberte jazyk tlačítky RO / EN / FR / IT / ES / PT / DE / HU.
2. Chcete-li najít klipy, zadejte „@author“ do pole profilu a stiskněte „Otevřít profil ↗“; profil se otevře na TikToku v samostatné kartě.
3. Zkopírujte odkaz na klip, vložte jej do pole „Odkaz na klip z TikToku“ a stiskněte „Přidat“.
4. Klip se objeví ve sbírce autora; pod ním můžete napsat poznámku (Enter potvrdí).
5. Kliknutím na klip jej otevřete v přehrávači; pohybujete se pomocí ‹ › nebo šipek na klávesnici a zavíráte pomocí ✕ nebo Escape.
6. K filtrování použijte „Hledat ve sbírkách“.
7. „Exportovat (JSON)“ uloží sbírku do souboru; „Importovat“ ji načte zpět; „Smazat vše“ sbírku vyprázdní.

## Soukromí a síť

- Sada „bez hranic“ (`fff-kit`, moduly `core, label, bundle, qr`) je vložena do `index.html`: neprovádí žádné síťové požadavky. Dialog „Transparentnost“ (kliknutí na verzi) zobrazuje deklarovanou síť (0 externích požadavků), klíče `localStorage`, SHA-256 souboru a nabízí záložní kopii `.fff.json` (volitelně šifrovanou heslem, AES-GCM). Kódy QR se generují a čtou lokálně; čtení probíhá pouze z obrázku zvoleného uživatelem, bez kamery.

- Lokálně: sbírka (odkazy a poznámky) se uchovává v `localStorage` prohlížeče pod klíčem `cadraj.collection`. Neexistuje účet ani vlastní server aplikace; v auditovaném kódu nejsou žádná volání `fetch`.
- Síť: aplikace není zcela offline (bez sítě zobrazení ukáže vysvětlující zprávu). Když se klip přehrává, oficiální přehrávač `https://www.tiktok.com/player/v1/<id>` se načte v iframe s `sandbox`, takže TikTok obdrží požadavek (a může uplatnit vlastní cookies/zásady). Tlačítko profilu a odkazy na klipy otevírají `www.tiktok.com`. V kódu nejsou žádní jiní cizí hostitelé.
- Patička aplikace nyní výslovně uvádí: „bez účtu · bez telemetrie · bez vlastního serveru · přehrání klipu načte přehrávač TikToku“ (tvrzení „bez telemetrie“ se týká samotné aplikace, nikoli přehrávače TikToku v iframe).
- Ochranné známky: TikTok je ochranná známka svého vlastníka, použitá popisně (aplikace není s TikTokem nijak spojena).

## Spuštění lokálně / offline

Stáhněte `index.html` a otevřete jej v prohlížeči. Sbírka a rozhraní fungují lokálně; k přehrávání klipů a otevírání profilů je potřeba internet.

## Licence

MIT pro kód a strukturu aplikace — viz soubor `LICENSE`. Všechny knihovny třetích stran zahrnuté v souboru si ponechávají vlastní licence.

## Historie / Seznam změn

- 2.2.0 — 2026-10-27: volitelné „s poznámkami“ v „Kopírovat odkazy“; test, že poznámky jsou v JSON/Markdown/CSV (`tests/copy-notes.test.mjs`). Dříve: v2.1.0.
- 2.1.0 — 2026-10-27: poznámky + export do Markdown/CSV, panel „data a TikTok“, delší popis, řádky stav/offline, `CHANGELOG.md`. Dříve: v2.0.0.

- 1.2.6 — 2026-10-23: Klíče úložiště nyní nesou předponu aplikace (`cadraj.collection`); stávající data (uložená sbírka) se při spuštění automaticky migrují a staré kopie `.fff.json` lze stále importovat. fff-kit 1.2.0: opraveno úložiště bez předpony
- 1.2.4 — 2026-10-22: fff-kit 1.1.4: dotykové plochy a minimální velikost textu
- 1.2.3 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iterací, ochrana proti clickjackingu
- 1.2.1 — 2026-10-22: **oprava**: dokončeno maďarské rozhraní (řetězce kódu QR a panel přístupnosti, včetně nápovědy ke klávesám přehrávače).
- 1.1.0 — 2026-10-14: QR kód pro sbírky, režim přístupnosti, přehrávač s uvězněným fokusem, sada „bez hranic“. Testy: `tests/fff-r8.test.mjs`.

### 1.2.2 — 2026-10-22
- Blokující okna alert()/confirm() byla nahrazena: chyby importu se zobrazují ve stavovém řádku stránky a potvrzení smazání/vyprázdnění používají přeložený přístupný dialog.
- Větší dotykové plochy (přepínač jazyků a malá tlačítka alespoň 32–36 px).
- Mobil: žádný text pod 12 px a dotykové plochy alespoň 24 px (WCAG 2.5.8).

### 1.0.0 — 2026-10-12
- Verze a datum poslední aktualizace se zobrazují v aplikaci (patička, v 7 jazycích).

### 11. října 2026 (kolo 7)
- Opraveno: otevření profilu offline nyní zobrazí zprávu v aplikaci (7 jazyků), nikoli chybovou stránku prohlížeče.
- Nové: značka „shlédnuto“ u každého záběru, počítadlo na listu a filtr „Pouze neshlédnuté záběry“ (nový klíč `seen` v uložené/exportované sbírce).

### 11. října 2026 (kolo 6)
- Přidáno: hromadné přidávání odkazů, tlačítko „Kopírovat odkazy“, tiskový styl, nové zprávy v 7 jazycích.
- Zabezpečení: CSP se `script-src` podle hashe (bez `'unsafe-inline'` pro skripty).

### 11. října 2026
- Přidáno: atribut `sandbox` na iframe přehrávače TikToku a politika CSP (frame-src pouze `www.tiktok.com`, bez connect-src).
- Přidáno: jasná zpráva v zobrazení, když je prohlížeč offline (místo prázdného rámce), ve všech 7 jazycích.
- Opraveno: obsah stránky je nyní zabalen do `<main>` (0 porušení axe-core při 1280 a 360 px).

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Shrnutí

Cadraj je jednosouborový nástroj HTML pro vytvoření osobního kontaktního listu klipů z TikToku, které ručně přidáváte pomocí odkazu, seskupených podle autora, přehrávaných přes oficiální vložený přehrávač TikToku, s poznámkami, vyhledáváním, lightboxem, hromadným vkládáním odkazů, kopírováním všech odkazů a exportem/importem JSON. Data zůstávají v localStorage; přehrávání načte tiktok.com v iframe, proto je potřeba internet. 8 jazyků rozhraní. Neprochází profily ani nestahuje videa.

## Audit

Audit: 2026-10-10 — ověřeno: 0 chyb JS, 0 vážných/kritických problémů axe; jediný externí provoz je iframe oficiálního přehrávače `tiktok.com/player/v1/<id>` (ID prochází validací `\d{5,25}`, import JSON je sanitizován, texty se vkládají přes `textContent`). Patička „bez účtu · bez telemetrie · bez serveru“ se týká aplikace; když se přehrává klip z TikToku, TikTok obdrží IP adresu a ID klipu (aplikace to uvádí v panelu „Info“). Aplikace není s TikTokem nijak spojena; dodržování podmínek TikToku pro vkládání zůstává odpovědností uživatele.
