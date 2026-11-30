# Cadraj

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.3.3 · **Posledná aktualizácia:** 2026-11-22

**Stav:** stabilná · **Offline:** zbierka, poznámky a exporty fungujú offline; na prehrávanie klipov a otváranie profilov je potrebný internet (oficiálny prehrávač TikTok a www.tiktok.com).

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Cadraj — pre TikTok, bez účtu: osobný „kontaktný list“ (contact sheet) klipov z TikToku, ktoré pridávate ručne.

**Naživo:** https://chiuta.github.io/Cadraj/

![Snímka obrazovky](screenshot.en.png)

## Čo to je

Cadraj je aplikácia v jedinom súbore HTML, do ktorej ručne pridávate odkazy na klipy z TikToku od určitého autora; aplikácia ich zoskupuje do zbierok (jedna na autora) a zobrazuje ich cez oficiálny vložený prehrávač TikToku, bez účtu a bez algoritmického prúdu. Aplikácia výslovne uvádza, čo nerobí: automaticky nevypisuje klipy z profilu, neobchádza ochrany TikToku a nesťahuje videosúbory.

## Funkcie

- Pridanie klipu pomocou odkazu (`https://www.tiktok.com/@author/video/...`) so stavovou správou; môžete vložiť naraz viac odkazov (oddelených medzerou, čiarkou alebo novým riadkom) — súhrn uvedie, koľko bolo pridaných, koľko už bolo v zbierke a koľko bolo ignorovaných.
- „Kopírovať odkazy“: všetky odkazy zo zbierky, jeden na riadok, do schránky.
- Tlačový štýl: tlačí sa iba zoznam zbierok.
- Zbierky podľa autora, s textovou poznámkou ku každému klipu.
- Otvorenie profilu TikToku v novej karte (pole „@author“, tlačidlo „Otvoriť profil ↗“); offline sa namiesto chybovej stránky prehliadača zobrazí vysvetľujúca správa.
- Vyhľadávanie v zbierkach (podľa autora alebo slov v poznámkach) a filter „Iba nevidené zábery“.
- Značka „videné“ na každom zábere (tlačidlo ○/✓; automaticky sa označí, keď záber otvoríte v prehrávači), s počítadlom „N videných“ na liste; uchováva sa v zbierke a v exporte JSON.
- Zväčšené zobrazenie (lightbox) s navigáciou ‹ / ›, klávesmi šípka vľavo / šípka vpravo a Escape na zatvorenie.
- Export a import zbierky ako súboru JSON; „Vymazať všetko“.
- Rozhranie v 8 jazykoch: RO, EN, FR, IT, ES, PT, DE, HU.
- **Zošity monitorovania (2.0.0):** tematické zbierky klipov s analytickým listom (autor, uvedený dátum, dátum vypočítaný z ID, zdroj, zhrnutie), kontrolným zoznamom overenia (spätné vyhľadávanie, kontext, dátum) a citátmi viazanými na sekundu v klipe; export/kopírovanie do Markdownu s frontmatterom. V prehrávači „rýchly citát“ (sekunda sa zadáva ručne; „použiť aktuálnu sekundu“ a „skočiť na sekundu“ sa opierajú o správy prehrávača TikToku, v režime najlepšej snahy, netestované na živom prehrávači). Ten istý klip sa nemôže nachádzať v dvoch zbierkach (kľúč = ID).
- **Poznámky a export (2.1.0):** každý klip uchováva poznámku do 140 znakov (zobrazuje sa aj v prehrávači). Nové tlačidlá: „Exportovať poznámky (Markdown)“ (podľa autora: odkaz, ✓ videné/○ nevidené, dátum pridania, poznámka; s frontmatterom) a „Exportovať (CSV)“ (`user,id,kind,url,note,seen,added`; UTF-8 s BOM pre tabuľkové procesory, bunky začínajúce `= + - @` sú neutralizované proti vkladaniu vzorcov). Obe sú lokálne súbory; nič sa nikam neodosiela.
- **Poznámky v každom exporte údajov (overené v 2.2.0):** JSON, Markdown aj CSV už obsahovali poznámku ku každému klipu; verzia 2.2.0 pridáva výslovný test a voliteľné políčko **„s poznámkami“** vedľa „Kopírovať odkazy“: keď je zaškrtnuté, každý skopírovaný riadok má tvar `odkaz<TAB>poznámka` (poznámky s viacerými medzerami alebo zalomeniami riadkov sa zjednotia do jedného riadka; klipy bez poznámky zostávajú obyčajným odkazom). QR kód zámerne **neobsahuje poznámky** (kvôli veľkosti a súkromiu). Popis v 8 jazykoch (FR/IT/ES/PT/DE/HU strojový preklad). Limit 140 znakov sa nemení.
- **Údaje a TikTok (2.1.0):** nový panel „Čo sa deje s vašimi údajmi a čo sa o vás dozvie TikTok“ objasňuje, čo zostáva v prehliadači, čo TikTok dostane pri prehraní záberu (adresu IP, bežné údaje prehliadača, identifikátor klipu, zvyčajne adresu hostiteľskej stránky; môže používať vlastné súbory cookie a rozpoznať vás, ak ste v tom istom prehliadači prihlásení do TikToku) a čo nedostane (poznámky, zbierky, značky, ďalšie klipy). Preklady nových textov do FR/IT/ES/PT/DE/HU sú automatické a **neoverili ich rodení hovoriaci**.

## Nové funkcie (v1.1.0)

- **QR kód pre zbierku**: obsahuje iba používateľské meno a ID záberov (fotografie sú označené `p`), nie poznámky ani iné zbierky. Najviac 40 klipov v jednom kóde, so správou „40 z N“. Načítanie z obrázka QR znovu vytvorí zbierku; druhé načítanie nevytvorí duplikáty, cudzí QR a neplatné používateľské mená (napr. `__proto__`) sa zamietnu, neplatné ID sa ignorujú.
- **Režim prístupnosti**: väčší text (+25 %), vysoký kontrast, bez animácií; predvoľby sa uchovávajú a sú zahrnuté v kópii `.fff.json`.
- **Prehrávač s uväzneným fokusom**: pri otvorení sa pozadie stane neaktívnym (`inert`), Tab/Shift+Tab neopustia prehrávač, Home/End/šípky navigujú, Esc zatvára a fokus sa vráti na záber, z ktorého bol prehrávač otvorený.
- **Súprava (Kit)**: Transparentnosť a kópia `.fff.json` (zbierky), `core, label, bundle, qr`.
- **Jazyky a preklady**: Nové texty sú v 8 jazykoch aplikácie (RO, EN, FR, IT, ES, PT, DE, HU). Preklady do FR/IT/ES/PT/DE/HU sú automatické a **neoverili ich rodení hovoriaci**; dialóg súpravy má 8 jazykov.

## Používateľská príručka

1. Vyberte jazyk tlačidlami RO / EN / FR / IT / ES / PT / DE / HU.
2. Ak chcete nájsť klipy, zadajte „@author“ do poľa profilu a stlačte „Otvoriť profil ↗“; profil sa otvorí na TikToku v samostatnej karte.
3. Skopírujte odkaz na klip, vložte ho do poľa „Odkaz na klip z TikToku“ a stlačte „Pridať“.
4. Klip sa objaví v zbierke autora; pod ním môžete napísať poznámku (Enter potvrdí).
5. Kliknutím na klip ho otvoríte v prehrávači; pohybujete sa pomocou ‹ › alebo šípkami na klávesnici a zatvárate pomocou ✕ alebo Escape.
6. Na filtrovanie použite „Hľadať v zbierkach“.
7. „Exportovať (JSON)“ uloží zbierku do súboru; „Importovať“ ju načíta späť; „Vymazať všetko“ zbierku vyprázdni.

## Súkromie a sieť

- Súprava „bez hraníc“ (`fff-kit`, moduly `core, label, bundle, qr`) je vložená do `index.html`: nevykonáva žiadne sieťové požiadavky. Dialóg „Transparentnosť“ (kliknutie na verziu) zobrazuje deklarovanú sieť (0 externých požiadaviek), kľúče `localStorage`, SHA-256 súboru a ponúka zálohovú kópiu `.fff.json` (voliteľne šifrovanú heslom, AES-GCM). Kódy QR sa generujú a čítajú lokálne; čítanie prebieha iba z obrázka, ktorý vyberie používateľ, bez kamery.

- Lokálne: zbierka (odkazy a poznámky) sa uchováva v `localStorage` prehliadača pod kľúčom `cadraj.collection`. Neexistuje žiadny účet ani vlastný server aplikácie; v auditovanom kóde nie sú žiadne volania `fetch`.
- Sieť: aplikácia nie je úplne offline (bez siete zobrazenie ukáže vysvetľujúcu správu). Keď sa klip prezerá, oficiálny prehrávač `https://www.tiktok.com/player/v1/<id>` sa načíta v iframe s `sandbox`, takže TikTok dostane požiadavku (a môže uplatniť vlastné súbory cookie/zásady). Tlačidlo profilu a odkazy na klipy otvárajú `www.tiktok.com`. V kóde nie sú žiadni ďalší cudzí hostitelia.
- Pätička aplikácie teraz výslovne uvádza: „bez účtu · bez telemetrie · bez vlastného servera · prehranie klipu načíta prehrávač TikToku“ (tvrdenie „bez telemetrie“ sa týka samotnej aplikácie, nie prehrávača TikToku v iframe).
- Ochranné známky: TikTok je ochranná známka svojho vlastníka, použitá opisne (aplikácia nie je s TikTokom nijako spojená).

## Spustenie lokálne / offline

Stiahnite `index.html` a otvorte ho v prehliadači. Zbierka a rozhranie fungujú lokálne; na prehrávanie klipov a otváranie profilov je potrebný internet.

## Licencia

MIT pre kód a štruktúru aplikácie — pozri súbor `LICENSE`. Všetky knižnice tretích strán zahrnuté v súbore si zachovávajú vlastné licencie.

## História / Zoznam zmien

- 2.2.0 — 2026-10-27: voliteľné „s poznámkami“ v „Kopírovať odkazy“; test, že poznámky sú v JSON/Markdown/CSV (`tests/copy-notes.test.mjs`). Predtým: v2.1.0.
- 2.1.0 — 2026-10-27: poznámky + export do Markdown/CSV, panel „údaje a TikTok“, dlhší popis, riadky stav/offline, `CHANGELOG.md`. Predtým: v2.0.0.

- 1.2.6 — 2026-10-23: Kľúče úložiska teraz nesú predponu aplikácie (`cadraj.collection`); existujúce údaje (uložená zbierka) sa pri spustení migrujú automaticky a staré kópie `.fff.json` je stále možné importovať. fff-kit 1.2.0: opravené úložisko bez predpony
- 1.2.4 — 2026-10-22: fff-kit 1.1.4: dotykové plochy a minimálna veľkosť textu
- 1.2.3 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iterácií, ochrana proti clickjackingu
- 1.2.1 — 2026-10-22: **oprava**: dokončené maďarské rozhranie (reťazce kódu QR a panel prístupnosti vrátane tipu na klávesy prehrávača).
- 1.1.0 — 2026-10-14: QR kód pre zbierky, režim prístupnosti, prehrávač s uväzneným fokusom, súprava „bez hraníc“. Testy: `tests/fff-r8.test.mjs`.

### 1.2.2 — 2026-10-22
- Blokujúce okná alert()/confirm() boli nahradené: chyby importu sa zobrazujú v stavovom riadku stránky a potvrdenia mazania/vyprázdnenia používajú preložený prístupný dialóg.
- Väčšie dotykové plochy (prepínač jazykov a malé tlačidlá aspoň 32–36 px).
- Mobil: žiadny text pod 12 px a dotykové plochy aspoň 24 px (WCAG 2.5.8).

### 1.0.0 — 2026-10-12
- Verzia a dátum poslednej aktualizácie sa zobrazujú v aplikácii (pätička, v 7 jazykoch).

### 11. októbra 2026 (kolo 7)
- Opravené: otvorenie profilu offline teraz zobrazí správu v aplikácii (7 jazykov), nie chybovú stránku prehliadača.
- Nové: značka „videné“ pri každom zábere, počítadlo na liste a filter „Iba nevidené zábery“ (nový kľúč `seen` v uloženej/exportovanej zbierke).

### 11. októbra 2026 (kolo 6)
- Pridané: hromadné pridávanie odkazov, tlačidlo „Kopírovať odkazy“, tlačový štýl, nové správy v 7 jazykoch.
- Bezpečnosť: CSP so `script-src` podľa hashu (bez `'unsafe-inline'` pre skripty).

### 11. októbra 2026
- Pridané: atribút `sandbox` na iframe prehrávača TikToku a politika CSP (frame-src iba `www.tiktok.com`, bez connect-src).
- Pridané: jasná správa v zobrazení, keď je prehliadač offline (namiesto prázdneho rámca), vo všetkých 7 jazykoch.
- Opravené: obsah stránky je teraz zabalený v `<main>` (0 porušení axe-core pri 1280 a 360 px).

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Zhrnutie

Cadraj je jednosúborový nástroj HTML na vytvorenie osobného kontaktného listu klipov z TikToku, ktoré pridávate ručne pomocou odkazu, zoskupených podľa autora, prehrávaných cez oficiálny vložený prehrávač TikToku, s poznámkami, vyhľadávaním, lightboxom, hromadným vkladaním odkazov, kopírovaním všetkých odkazov a exportom/importom JSON. Údaje zostávajú v localStorage; prehrávanie načíta tiktok.com v iframe, preto je potrebný internet. 8 jazykov rozhrania. Neprehľadáva profily ani nesťahuje videá.

## Audit

Audit: 2026-10-10 — overené: 0 chýb JS, 0 vážnych/kritických problémov axe; jediná externá prevádzka je iframe oficiálneho prehrávača `tiktok.com/player/v1/<id>` (ID prechádza validáciou `\d{5,25}`, import JSON je sanitizovaný, texty sa vkladajú cez `textContent`). Pätička „bez účtu · bez telemetrie · bez servera“ sa týka aplikácie; keď sa prehráva klip z TikToku, TikTok dostane adresu IP a ID klipu (aplikácia to uvádza v paneli „Info“). Aplikácia nie je s TikTokom nijako spojená; dodržiavanie podmienok TikToku pre vložený obsah zostáva zodpovednosťou používateľa.
