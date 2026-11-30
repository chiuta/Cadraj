# Cadraj

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.3.3 · **Laste ĝisdatigita:** 22 novembro 2026

**Stato:** stabila · **Senrete:** la kolekto, la notoj kaj la elportoj funkcias senrete; ludado de klipoj kaj malfermo de profiloj bezonas interreton (la oficiala ludilo de TikTok kaj www.tiktok.com).

Lingvoj de la interfaco: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Cadraj — por TikTok, sen konto: persona „kontaktfolio” por mane aldonitaj TikTok-klipoj.

**Vive:** https://chiuta.github.io/Cadraj/

![Ekrankopio](screenshot.en.png)

## Kio ĝi estas

Cadraj estas aplikaĵo en unu sola HTML-dosiero, en kiu vi mane aldonas ligilojn al la TikTok-klipoj de aŭtoro, kaj la aplikaĵo grupigas ilin en kolektojn (unu por aŭtoro) kaj montras ilin per la oficiala enigita ludilo de TikTok, sen konto kaj sen algoritma fluo. La aplikaĵo eksplicite deklaras, kion ĝi ne faras: ĝi ne aŭtomate listigas la klipojn de profilo, ĝi ne preteriras la protektojn de TikTok kaj ĝi ne elŝutas videodosierojn.

## Funkcioj

- Aldono de klipo per ligilo (`https://www.tiktok.com/@author/video/...`), kun statmesaĝo; eblas alglui plurajn ligilojn samtempe (apartigitajn per spaceto, komo aŭ novlinio) — la resumo diras kiom estis aldonitaj, kiom jam troviĝis en la kolekto kaj kiom estis ignoritaj.
- „Kopii ligilojn”: ĉiuj ligiloj de la kolekto, unu po linio, al la poŝo (clipboard).
- Presstilo: presiĝas nur la listo de kolektoj.
- Kolektoj laŭ aŭtoro, kun teksta noto por ĉiu klipo.
- Malfermo de TikTok-profilo en nova langeto (kampo „@author”, butono „Malfermi profilon ↗”); senrete aperas klariga mesaĝo anstataŭ la erarpaĝo de la foliumilo.
- Serĉo en kolektoj (laŭ aŭtoro aŭ vortoj en notoj) kaj la filtrilo „Nur nevidataj kadroj”.
- Marko „Vidita” sur ĉiu kadro (butono ○/✓; aŭtomate markita kiam vi malfermas la kadron en la ludilo), kun nombrilo „N viditaj” sur la folio; ĝi estas konservata en la kolekto kaj en la JSON-elporto.
- Pligrandigita vido (lightbox) kun navigado ‹ / ›, klavoj Maldekstra sago / Dekstra sago kaj Escape por fermi.
- Elporto kaj enporto de la kolekto kiel JSON-dosiero; „Forigi ĉion”.
- Interfaco en 8 lingvoj: RO, EN, FR, IT, ES, PT, DE, HU.
- **Observaj kajeroj (2.0.0):** temaj kolektoj de klipoj kun analiza folio (aŭtoro, deklarita dato, dato kalkulita el la ID, fonto, resumo), kontrolisto de kontrolado (inversa serĉo, kunteksto, dato) kaj citaĵoj ligitaj al sekundo en la klipo; Markdown-elporto/kopio kun frontmatter. En la ludilo, „rapida citaĵo” (la sekundo estas tajpata mane; „uzi la nunan sekundon” kaj „salti al sekundo” baziĝas sur mesaĝoj de la TikTok-ludilo, laŭeble, ne provitaj kun la viva ludilo). Sama klipo ne povas aperi en du kolektoj (ŝlosilo = ID).
- **Notoj kaj elporto (2.1.0):** ĉiu klipo konservas noton ĝis 140 signoj (montratan ankaŭ en la ludilo). Novaj butonoj: „Elporti notojn (Markdown)” (laŭ aŭtoro: ligilo, ✓ vidita/○ nevidita, dato de aldono, noto; kun frontmatter) kaj „Elporti (CSV)” (`user,id,kind,url,note,seen,added`; UTF-8 kun BOM por kalkultabeloj, ĉeloj komencantaj per `= + - @` estas neŭtraligitaj kontraŭ formula injekto). Ambaŭ estas lokaj dosieroj; nenio estas sendata ien.
- **Notoj en ĉiu datuma elporto (kontrolite en 2.2.0):** JSON, Markdown kaj CSV jam portis la noton de ĉiu klipo; 2.2.0 aldonas eksplicitan teston kaj nedevigan markobutonon **„kun notoj”** apud „Kopii ligilojn”: kiam ĝi estas markita, ĉiu kopiita linio estas `ligilo<TAB>noto` (notoj kun pluraj spacetoj aŭ liniorompoj estas platigitaj en unu linion; klipoj sen noto restas simpla ligilo). La QR-kodo ankoraŭ portas **neniujn notojn** laŭ desegno (grandeco kaj privateco). Etikedo en 8 lingvoj (FR/IT/ES/PT/DE/HU maŝine tradukitaj). La limo de 140 signoj ne ŝanĝiĝis.
- **Datumoj kaj TikTok (2.1.0):** nova panelo „Kio okazas al viaj datumoj kaj kion TikTok eksciĝas” klarigas kio restas en la foliumilo, kion TikTok ricevas kiam kadro estas ludata (IP-adreso, kutimaj datumoj de la foliumilo, la identigilo de la klipo, kutime la adreso de la gastiga retejo; ĝi povas uzi proprajn kuketojn kaj rekoni vin se vi estas ensalutinta en TikTok en la sama foliumilo) kaj kion ĝi ne ricevas (notojn, kolektojn, markojn, aliajn klipojn). La tradukoj de la novaj tekstoj al FR/IT/ES/PT/DE/HU estas aŭtomataj kaj **ne kontrolitaj de denaskaj parolantoj**.

## Novaj funkcioj (v1.1.0)

- **QR-kodo por kolekto**: ĝi enhavas nur la uzantnomon kaj la id-ojn de la kadroj (fotoj markitaj per `p`), ne la notojn kaj ne aliajn kolektojn. Maksimume 40 klipoj en unu kodo, kun la mesaĝo „40 el N”. Legado el QR-bildo restarigas la kolekton; dua legado ne duobligas, fremda QR kaj malvalidaj uzantnomoj (ekz. `__proto__`) estas malakceptataj, malvalidaj id-oj ignoriĝas.
- **Alirebla reĝimo**: pli granda teksto (+25%), alta kontrasto, sen animacioj; la preferoj estas konservataj kaj inkluzivitaj en la kopio `.fff.json`.
- **Ludilo kun kaptita fokuso**: dum malfermo la fono fariĝas neaktiva (`inert`), Tab/Shift+Tab ne forlasas la ludilon, Home/End/sagoj navigas, Esc fermas kaj la fokuso revenas al la kadro, de kiu ĝi estis malfermita.
- **Ilaro (Kit)**: Travidebleco kaj kopio `.fff.json` (la kolektoj), `core, label, bundle, qr`.
- **Lingvoj kaj tradukoj**: La novaj tekstoj estas en la 8 lingvoj de la aplikaĵo (RO, EN, FR, IT, ES, PT, DE, HU). La tradukoj FR/IT/ES/PT/DE/HU estas aŭtomataj kaj **ne kontrolitaj de denaskaj parolantoj**; la dialogo de la kit havas 8 lingvojn.

## Uzgvidilo

1. Elektu la lingvon per la butonoj RO / EN / FR / IT / ES / PT / DE / HU.
2. Se vi volas trovi klipojn, tajpu „@author” en la profilkampo kaj premu „Malfermi profilon ↗”; la profilo malfermiĝas en TikTok, en aparta langeto.
3. Kopiu la ligilon de klipo, algluu ĝin en la kampon „Ligilo al TikTok-klipo” kaj premu „Aldoni”.
4. La klipo aperas en la kolekto de la aŭtoro; sub ĝi vi povas skribi noton (Enter konfirmas).
5. Klaku klipon por malfermi ĝin en la ludilo; vi navigas per ‹ › aŭ per la sagoj de la klavaro, kaj fermas per ✕ aŭ Escape.
6. Uzu „Serĉi en kolektoj” por filtri.
7. „Elporti (JSON)” konservas la kolekton en dosieron; „Enporti” reŝargas ĝin; „Forigi ĉion” malplenigas la kolekton.

## Privateco kaj reto

- La kit „sen landlimoj” (`fff-kit`, moduloj `core, label, bundle, qr`) estas algluita en `index.html`: ĝi faras neniujn retajn petojn. La dialogo „Travidebleco” (klaku la version) montras la deklaritan reton (0 eksteraj petoj), la ŝlosilojn de `localStorage`, la SHA-256 de la dosiero kaj proponas rezervan kopion `.fff.json` (laŭvole ĉifritan per pasvorto, AES-GCM). QR-kodoj estas generataj kaj legataj loke; legado okazas nur el bildo elektita de la uzanto, sen kamerao.

- Loke: la kolekto (ligiloj kaj notoj) estas konservata en la `localStorage` de la foliumilo, sub la ŝlosilo `cadraj.collection`. Ne ekzistas konto nek propra servilo de la aplikaĵo; en la kontrolita kodo ne ekzistas alvokoj de `fetch`.
- Reto: la aplikaĵo ne estas tute senreta (sen reto la vido montras klarigan mesaĝon). Kiam klipo estas spektata, la oficiala ludilo `https://www.tiktok.com/player/v1/<id>` estas ŝargata en iframe kun `sandbox`, do TikTok ricevas la peton (kaj povas apliki proprajn kuketojn/politikojn). La profilbutono kaj la ligiloj al klipoj malfermas `www.tiktok.com`. Ne ekzistas aliaj triaj gastigantoj en la kodo.
- La piedlinio de la aplikaĵo nun eksplicite deklaras: „sen konto · sen telemetrio · sen propra servilo · ludado de klipo ŝargas la TikTok-ludilon” (la aserto „sen telemetrio” koncernas la aplikaĵon mem, ne la TikTok-ludilon en la iframe).
- Varmarkoj: TikTok estas varmarko de sia posedanto, uzata priskribe (la aplikaĵo ne estas ligita kun TikTok).

## Loka / senreta ruligo

Elŝutu `index.html` kaj malfermu ĝin en foliumilo. La kolekto kaj la interfaco funkcias loke; ludado de klipoj kaj malfermo de profiloj postulas interreton.

## Licenco

MIT por la kodo kaj strukturo de la aplikaĵo — vidu la dosieron `LICENSE`. Ĉiuj triaj bibliotekoj inkluzivitaj en la dosiero konservas siajn proprajn licencojn.

## Historio / Ŝanĝolisto

- 2.2.0 — 2026-10-27: nedeviga „kun notoj” en „Kopii ligilojn”; testo ke la notoj estas en JSON/Markdown/CSV (`tests/copy-notes.test.mjs`). Antaŭe: v2.1.0.
- 2.1.0 — 2026-10-27: notoj + elporto Markdown/CSV, panelo „datumoj kaj TikTok”, pli longa priskribo, linioj status/senrete, `CHANGELOG.md`. Antaŭe: v2.0.0.

- 1.2.6 — 2026-10-23: Konservaj ŝlosiloj nun portas la prefikson de la aplikaĵo (`cadraj.collection`); ekzistantaj datumoj (konservita kolekto) estas aŭtomate migrataj ĉe starto, kaj malnovaj kopioj `.fff.json` ankoraŭ povas esti enportataj. fff-kit 1.2.0: sen-prefiksa konservejo riparita
- 1.2.4 — 2026-10-22: fff-kit 1.1.4: tuŝceloj kaj minimuma grandeco de teksto
- 1.2.3 — 2026-10-22: fff-kit 1.1.2: PBKDF2 kun 600 000 ripetoj, protekto kontraŭ clickjacking
- 1.2.1 — 2026-10-22: **riparo**: la hungara interfaco estis kompletigita (ĉenoj de QR-kodo kaj alirebla panelo, inkluzive de la konsilo pri klavoj de la ludilo).
- 1.1.0 — 2026-10-14: QR-kodo por kolektoj, alirebla reĝimo, ludilo kun kaptita fokuso, kit „sen landlimoj”. Testoj: `tests/fff-r8.test.mjs`.

### 1.2.2 — 2026-10-22
- La blokantaj skatoloj alert()/confirm() estis anstataŭigitaj: enportaj eraroj aperas en la statlinio de la paĝo, kaj la konfirmoj de forigo/malplenigo uzas tradukitan alireblan dialogon.
- Pli grandaj tuŝceloj (lingvoŝaltilo kaj malgrandaj butonoj almenaŭ 32–36 px).
- Poŝtelefone: neniu teksto sub 12 px kaj tuŝceloj de almenaŭ 24 px (WCAG 2.5.8).

### 1.0.0 — 2026-10-12
- La versio kaj la dato de la lasta ĝisdatigo estas montrataj en la aplikaĵo (piedlinio, en 7 lingvoj).

### 11 oktobro 2026 (rondo 7)
- Riparite: malfermo de profilo senrete nun montras mesaĝon en la aplikaĵo (7 lingvoj), ne la erarpaĝon de la foliumilo.
- Nove: marko „vidita” por ĉiu kadro, nombrilo sur la folio kaj la filtrilo „Nur nevidataj kadroj” (nova ŝlosilo `seen` en la konservita/elportita kolekto).

### 11 oktobro 2026 (rondo 6)
- Aldonite: amasa aldono de ligiloj, la butono „Kopii ligilojn”, presstilo, novaj mesaĝoj en 7 lingvoj.
- Sekureco: CSP kun `script-src` laŭ haŝo (sen `'unsafe-inline'` por skripto).

### 11 oktobro 2026
- Aldonite: atributo `sandbox` sur la iframe de la TikTok-ludilo kaj CSP-politiko (frame-src nur `www.tiktok.com`, sen connect-src).
- Aldonite: klara mesaĝo en la vido kiam la foliumilo estas senreta (anstataŭ malplena kadro), en ĉiuj 7 lingvoj.
- Riparite: la enhavo de la paĝo nun estas envolvita en `<main>` (0 malobservoj de axe-core ĉe 1280 kaj 360 px).

## Aŭtoro

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf

## Resumo

Cadraj estas ilo en unu sola HTML-dosiero por konstrui personan kontaktfolion de TikTok-klipoj, kiujn vi mane aldonas per ligilo, grupigitaj laŭ aŭtoro, ludataj per la oficiala enigita ludilo de TikTok, kun notoj, serĉo, lightbox, amasa algluo de ligiloj, kopio de ĉiuj ligiloj kaj JSON-elporto/enporto. La datumoj restas en localStorage; la ludado ŝargas tiktok.com en iframe, do ĝi bezonas interreton. 8 lingvoj de la interfaco. Ĝi ne skrapas profilojn kaj ne elŝutas videojn.

## Revizio

Revizio: 2026-10-10 — kontrolite: 0 JS-eraroj, 0 gravaj/kritikaj problemoj de axe; la sola ekstera trafiko estas la iframe de la oficiala ludilo `tiktok.com/player/v1/<id>` (la ID trapasas validigon `\d{5,25}`, la JSON-enporto estas sanigita, tekstoj estas enmetataj per `textContent`). La piedlinio „sen konto · sen telemetrio · sen servilo” rilatas al la aplikaĵo; kiam TikTok-klipo estas ludata, TikTok ricevas la IP-adreson kaj la ID de la klipo (la aplikaĵo diras tion en la panelo „Info”). La aplikaĵo ne estas ligita kun TikTok; plenumo de la kondiĉoj de TikTok pri enigoj restas respondeco de la uzanto.
