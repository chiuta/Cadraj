# Cadraj

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versia:** 2.3.3 · **Ultimo neveripe:** 2026-11-22

**Status:** stabilo · **Offline:** o kolekcia, e notitse thaj e eksporturi kerén buti offline; te khelés e klipuri thaj te putres e profilurja trubul internet (o oficialo TikTok player thaj www.tiktok.com).

Čhiba e interfaceske: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Cadraj — le TikTok-eske, bi akaunteski: ek personalo "kontakt-lil" le TikTok klipurjenge, ankerde vasteha.

**Živo:** https://chiuta.github.io/Cadraj/

![Fotografia le ekranosqi](screenshot.en.png)

## So si

Cadraj si ek aplikacia ano jekh HTML-fajlo, ande savi ankeres vasteha e linkuri le klipurjenge ek TikTok-autoreski; i aplikacia lengi ćhidel ande kolekcie (jekh pe sako autori) thaj dikhavel len prekal o oficialo embed player le TikTok-oski, bi akaunteski thaj bi algoritmikone liniaqi. I aplikacia phenel putardes so naj kerel: na kerel automat lista le klipurjenge ek profilesqi, na nakhavel e arakhimata le TikTok-oske thaj na ćhivel tele e videofajluri.

## Šajipena

- Ankeripe ek kliposki prekal link (`https://www.tiktok.com/@author/video/...`), le mesajo le statusosko; šaj čipines maj but linkuri pe jekh data (ažukerde le spaciosa, le virgulaha vaj nevi rinda) — o rezumato phenel sode si ankerde, sode sas dojenca ande kolekcia thaj sode sas ignorime.
- "Kopiin e linkuri": sa e linkuri andar i kolekcia, jekh pe sako rindo, ando clipboard.
- Stilo le printiskoro: printil pe numa i lista le kolekcienqi.
- Kolekcie pe autori, le jekhe teksto-noticeha pe sako klip.
- Putaripe le TikTok profilesqo ande nevi tab (o ćhamp "@author", o buton "Putar o profil ↗"); offline, ando than le sayfa le errorosqi le browseroski ikljol ek mesajo so eksplikinel.
- Rodipe ande kolekcie (pe autori vaj pe lava ande notitse) thaj o filtro "Numa e na-dikhle kadruri".
- Semno "Dikhlo" pe sako kadro (o buton ○/✓; markime automat kana putres o kadro ando player), le contor-eha "N dikhle" pe lil; si ćhido ande kolekcia thaj ando JSON export.
- Bari dikhli (lightbox) le navigaciaha ‹ / ›, le tastenca Zera Kali / Zera Parno thaj Escape te phandes.
- Export thaj import le kolekciako sar JSON-fajlo; "Mudar sa".
- Interfaca pe 8 čhiba: RO, EN, FR, IT, ES, PT, DE, HU.
- **Bloknotura le monitorizarikere (2.0.0):** tematike kolekcie le klipurjenge le ek lil analizako (autori, phendi data, data kalkulime andar o ID, sursa, rezumato), ek lista verifikaciako (rodipe palal, kontekst, data) thaj citate phandle le sekundaha ando klip; export/kopiipe Markdown le frontmatter-eha. Ando player, ek "citato lokho" (i sekunda si rinďi vasteha; "ushtar i akanutni sekunda" thaj "źa ki sekunda" pe mesajurja le TikTok player-eske, sar šaj, na probime pe o živo player). O isto klip na šaj si ande duj kolekcie (ključ = ID).
- **Notitse thaj export (2.1.0):** sako klip rakhel ek notica ji ki 140 karakterura (dikhlol vi ando player). Nevi butonura: "Eksportin e notitse (Markdown)" (pe autori: link, ✓ dikhlo/○ na-dikhlo, data ankeripeski, notica; le frontmatter-eha) thaj "Eksportin (CSV)" (`user,id,kind,url,note,seen,added`; UTF-8 le BOM-eha pe tabele, e kelije save dźan le `= + - @` si neutralizime anglal formula injection). Le duje fajlurja si lokale; ništo na bičhalel khanci khatě.
- **Notitse ande sako export le datenqo (kontrolime ande 2.2.0):** JSON, Markdown thaj CSV usi ginenas e notitsa sakone kliposki; 2.2.0 ankeril ek testo putardo thaj ek kutija opcionalo **"le notitsenca"** paš o "Kopiin e linkuri": kana si markime, sako kopiime rindo si `link<TAB>notica` (e notitse le but spaciosa vaj nevi rinda si čhide pe jekh rindo; e klipuri bi notica ačhon sade link). O QR kodo uči rakhel **bi notitse** sar kerdo (baripe thaj privatnost). I etiketa pe 8 čhiba (FR/IT/ES/PT/DE/HU mašinaki traducia). O limit le 140 karakterengo na ćhindilo.
- **Date thaj TikTok (2.1.0):** ek nevo panel "So pasarel le datenca tumare thaj so šunel o TikTok" phenel putardes so ačhol ando browser, so lel o TikTok kana khelel jekh kadro (IP adresa, e uzuale date le browseroske, o identifikatori le kliposki, uzo i adresa le sajtoski kaj si o hosting; šaj dulel pe lesko cookie thaj te prindźarel tut te sal ankerdo ando TikTok ando isto browser) thaj so na lel (notitse, kolekcie, semne, aver klipuri). E traducie le neve tekstenqe ande FR/IT/ES/PT/DE/HU si automatike thaj **na si verificime katar manuša so phenen e čhiba sar dajaki čhib**.

## Neve šajipena (v1.1.0)

- **QR kodo le kolekciake**: ikal numa o nav le userosko thaj e ID-urja le kadrenqe (e fotografie si markime le `p`), na e notitse thaj na aver kolekcie. Maj but 40 klipuri ande jekh kodo, le mesajeha "40 andar N". O genipe andar ek QR-fotografia kerel pale i kolekcia; o dujto genipe na kerel dublikaturi, ek avrilo QR thaj nav userosqe nalačhe (sar `__proto__`) si čhide avri, nalačhe ID-urja si ignorime.
- **Režimo le accesibilitateski**: maj baro teksto (+25%), kontrasto baro, bi animacie; e preferintse si rakhle thaj si ande kopia `.fff.json`.
- **Player le fokuseha phandlo**: kana putrel, o fondo ačhel inaktivo (`inert`), Tab/Shift+Tab na ikalen avri o fokus andar o player, Home/End/e zere phirnen, Esc phandel thaj o fokus boldel pe o kadro katar kaj sas putardo.
- **Kit**: Transparenca thaj kopia `.fff.json` (e kolekcie), `core, label, bundle, qr`.
- **Čhiba thaj traducie**: E neve teksturja si ande 8 čhiba le aplikaciake (RO, EN, FR, IT, ES, PT, DE, HU). E traducie FR/IT/ES/PT/DE/HU si automatike thaj **na si verificime katar manuša so phenen e čhiba sar dajaki čhib**; o dialogo le kit-oski si pe 8 čhiba.

## Ghid le userose

1. Alosar i čhib e butonenca RO / EN / FR / IT / ES / PT / DE / HU.
2. Te kames te arakhes klipuri, rin "@author" ando ćhamp le profilosko thaj dep "Putar o profil ↗"; o profil putrel ando TikTok, ande avri tab.
3. Kopiin o link le kliposkoro, čipin les ando ćhamp "Link ko TikTok klip" thaj dep "Ankeri".
4. O klip ikljol ando kolekcia le autoreski; tele leste šaj rines ek notica (Enter konfirmil).
5. Kliknin pe ek klip te putres les ando player; phires le ‹ › vaj le zerenca le tastaturaki, thaj phandes le ✕ vaj Escape.
6. Ker use "Rodipe ande kolekcie" te filtrines.
7. "Eksportin (JSON)" rakhel i kolekcia ande fajlo; "Importin" ankeril la palpale; "Mudar sa" khalavel i kolekcia.

## Privatnost thaj rețea

- O kit "bi granice" (`fff-kit`, modulurja `core, label, bundle, qr`) si čipime ando `index.html`: na kerel rețea-cerere. O dialogo "Transparenca" (kliknin pe versia) dikhavel i rețea phendi (0 avrutne cereri), e ključuri `localStorage`, o SHA-256 le fajloskoro thaj del ek kopia backup `.fff.json` (opcional šifrime le parolaha, AES-GCM). E QR kodurja si kerde thaj genile lokal; o genipe kerdol numa andar ek fotografia aloso le userosqo, bi kamera.

- Lokal: i kolekcia (linkuri thaj notitse) si rakhli ando `localStorage` le browseroskoro, tele o ključ `cadraj.collection`. Naj akaunt thaj naj serveri le aplikaciako; ando kodo auditime naj `fetch` apeluri.
- Rețea: i aplikacia na si sa offline (bi rețea, i dikhli sikavel ek mesajo so eksplikinel). Kana dikhlol ek klip, o oficialo player `https://www.tiktok.com/player/v1/<id>` si zumavdo ande ek iframe le `sandbox`-eha, kodolestar o TikTok lel i cerere (thaj šaj lagavel pe lesko cookie/politike). O buton le profilosko thaj e linkuri le klipurjenge putaren `www.tiktok.com`. Naj aver hosturi le trito ando kodo.
- O footer le aplikaciako phenel akana putardes: "bi akaunt · bi telemetria · bi serveri pesko · kana khelel ek klip zumavel o TikTok player" (o phiripe "bi telemetria" si pal i aplikacia korkori, na pal o TikTok player ando iframe).
- Marke komerciale: TikTok si marka komerciala le patronosqi, phendi sar deskripcia (i aplikacia na si phandli le TikTok-eha).

## Lokalo / offline te kerel buti

Ciin tele `index.html` thaj putar les ande ek browser. I kolekcia thaj i interfaca kerén buti lokal; te khelés klipuri thaj te putres profilurja trubul internet.

## Licenca

MIT le kodoske thaj le strukturake le aplikaciako — dikh o fajlo `LICENSE`. Sa e biblioteke le tritone so si ando fajlo rakhen penge licence.

## Istoria / Changelog

- 2.2.0 — 2026-10-27: opcional "le notitsenca" ando "Kopiin e linkuri"; testo so dikhavel so e notitse si ande JSON/Markdown/CSV (`tests/copy-notes.test.mjs`). Anglal: v2.1.0.
- 2.1.0 — 2026-10-27: notitse + export Markdown/CSV, panel "date thaj TikTok", maj bari deskripcia, rindurja le statusosqe/offline-eske, `CHANGELOG.md`. Anglal: v2.0.0.

- 1.2.6 — 2026-10-23: E ključuri le storage-eske si akana le prefikso le aplikaciako (`cadraj.collection`); e date so si (i kolekcia rakhli) si miglime automat kana lal, thaj e purane kopie `.fff.json` šaj si importime vi akana. fff-kit 1.2.0: storage bi prefikso ushtardo
- 1.2.4 — 2026-10-22: fff-kit 1.1.4: zonurja le atingeripeske thaj minimo baripe le tekstoskoro
- 1.2.3 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600.000 iteracie, protekcia anglal clickjacking
- 1.2.1 — 2026-10-22: **ushtaripe**: i interfaca ungrika si kompletime (stringurja le QR kodoske thaj panel le accesibilitateski, vi o hint le tastenqo le player-oskoro).
- 1.1.0 — 2026-10-14: QR kodo le kolekcienge, režimo le accesibilitateski, player le fokuseha phandlo, kit "bi granice". Testurja: `tests/fff-r8.test.mjs`.

### 1.2.2 — 2026-10-22
- E kutije blokinde alert()/confirm() si schimbime: e errorura le importoskere ikljon ando rindo le statusosqo le sayfaki, thaj e konfirmacie le ščhidipeske/khalavipeske lagaven ek dialogo traducime thaj accesibilo.
- Maj bare zonurja le atingeripeske (o switch le čhibako thaj e cine butonura sas 32–36 px).
- Mobilo: naj teksto tele 12 px thaj e zonurja le atingeripeske si minimo 24 px (WCAG 2.5.8).

### 1.0.0 — 2026-10-12
- I versia thaj i data le ultime neveripeski si dikhline ando aplikacia (footer, pe 7 čhiba).

### 11 oktombre 2026 (runda 7)
- Ushtardo: o putaripe le profilosko offline akana dikhavel ek mesajo ando aplikacia (pe 7 čhiba), na i sayfa le errorosqi le browseroski.
- Nevo: semno "dikhlo" pe sako kadro, contor pe lil thaj o filtro "Numa e na-dikhle kadruri" (nevo ključ `seen` ando kolekcia rakhli/eksportime).

### 11 oktombre 2026 (runda 6)
- Ankerdo: ankeripe le but linkurjengo pe jekh data, o buton "Kopiin e linkuri", stilo le printiskoro, neve mesajurja pe 7 čhiba.
- Sigurancia: CSP le `script-src` pe hash (bi `'unsafe-inline'` le scriptenqe).

### 11 oktombre 2026
- Ankerdo: atributo `sandbox` ko iframe le TikTok player-oskoro thaj politika CSP (frame-src numa `www.tiktok.com`, bi connect-src).
- Ankerdo: mesajo putardo ande i dikhli kana o browser si offline (ando than le kadroskoro khalavdo), pe sa e 7 čhiba.
- Ushtardo: o kontinuto le sayfaki si akana phandlo ando `<main>` (0 nalačhimata axe-core pe 1280 thaj 360 px).

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Rezumato

Cadraj si ek instrumento HTML ando jekh fajlo te kerel ek kontakt-lil personalo le TikTok klipurjenge so ankeres vasteha prekal link, ćhidine pe autori, khelde prekal o oficialo embed player le TikTok-oski, le notiticenca, rodipe, lightbox, čipipe le but linkurjengo, kopiipe le sa linkurjengo thaj export/import JSON. E date ačhon ando localStorage; o khelipe zumavel tiktok.com ande iframe, kodolestar trubul internet. 8 čhiba le interfacako. Na skrapil profilurja thaj na ćhivel tele videouri.

## Audit

Audit: 2026-10-10 — verificime: 0 errorura JS, 0 problemuri axe bare/kritike; o jekhutno avrutno trafiko si o iframe le oficialo player-oskoro `tiktok.com/player/v1/<id>` (o ID perel prekal validacia `\d{5,25}`, o import JSON si curaćardo, e teksturja si ankerde le `textContent`-eha). O footer "bi akaunt · bi telemetria · bi serveri" dikhel pe i aplikacia; kana khelel ek TikTok klip, o TikTok lel i adresa IP thaj o ID le kliposkoro (i aplikacia phenel kadaia ando panel "Info"). I aplikacia na si phandli le TikTok-eha; o respektiripe le kondicienqo le TikTok pe embed-uri ačhol e userosqi responsabilitate.
