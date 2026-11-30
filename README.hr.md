# Cadraj

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.3.3 · **Zadnje ažuriranje:** 2026-11-22

**Status:** stabilna · **Izvan mreže:** zbirka, bilješke i izvozi rade izvan mreže; za reprodukciju klipova i otvaranje profila potreban je internet (službeni TikTok player i www.tiktok.com).

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Cadraj — za TikTok, bez računa: osobni „kontaktni list” (contact sheet) TikTok klipova koje dodajete ručno.

**Uživo:** https://chiuta.github.io/Cadraj/

![Snimka zaslona](screenshot.en.png)

## Što je to

Cadraj je aplikacija u jednoj HTML datoteci u koju ručno dodajete poveznice na TikTok klipove nekog autora, a aplikacija ih grupira u zbirke (po jednu za svakog autora) i prikazuje putem službenog TikTokova ugrađenog playera, bez računa i bez algoritamskog feeda. Aplikacija izričito navodi što ne radi: ne ispisuje automatski klipove s profila, ne zaobilazi TikTokove zaštite i ne preuzima videodatoteke.

## Funkcije

- Dodavanje klipa putem poveznice (`https://www.tiktok.com/@author/video/...`), uz statusnu poruku; možete zalijepiti više poveznica odjednom (odvojenih razmakom, zarezom ili novim retkom) — sažetak kaže koliko ih je dodano, koliko ih je već bilo u zbirci i koliko ih je zanemareno.
- „Kopiraj poveznice”: sve poveznice iz zbirke, jedna po retku, u međuspremnik.
- Stil za ispis: ispisuje se samo popis zbirki.
- Zbirke po autoru, s tekstualnom bilješkom uz svaki klip.
- Otvaranje TikTok profila u novoj kartici (polje „@author”, gumb „Otvori profil ↗”); izvan mreže umjesto stranice s pogreškom preglednika prikazuje se objašnjavajuća poruka.
- Pretraživanje zbirki (po autoru ili riječima u bilješkama) i filtar „Samo negledani kadrovi”.
- Oznaka „gledano” na svakom kadru (gumb ○/✓; automatski se označi kad kadar otvorite u playeru), s brojačem „N gledanih” na listu; čuva se u zbirci i u JSON izvozu.
- Povećani prikaz (lightbox) s navigacijom ‹ / ›, tipkama strelica ulijevo / strelica udesno i Escape za zatvaranje.
- Izvoz i uvoz zbirke kao JSON datoteke; „Izbriši sve”.
- Sučelje na 8 jezika: RO, EN, FR, IT, ES, PT, DE, HU.
- **Bilježnice za praćenje (2.0.0):** tematske zbirke klipova s listom za analizu (autor, navedeni datum, datum izračunat iz ID-a, izvor, sažetak), kontrolnim popisom za provjeru (obrnuto pretraživanje, kontekst, datum) i citatima vezanima uz sekundu u klipu; izvoz/kopiranje u Markdown s frontmatterom. U playeru „brzi citat” (sekunda se unosi ručno; „koristi trenutnu sekundu” i „skoči na sekundu” oslanjaju se na poruke TikTok playera, po principu najboljeg pokušaja, nije testirano na živom playeru). Isti klip ne može biti u dvije zbirke (ključ = ID).
- **Bilješke i izvoz (2.1.0):** svaki klip čuva bilješku do 140 znakova (prikazuje se i u playeru). Novi gumbi: „Izvezi bilješke (Markdown)” (po autoru: poveznica, ✓ gledano/○ negledano, datum dodavanja, bilješka; s frontmatterom) i „Izvezi (CSV)” (`user,id,kind,url,note,seen,added`; UTF-8 s BOM-om za proračunske tablice, ćelije koje počinju s `= + - @` neutraliziraju se kao zaštita od ubacivanja formula). Obje su lokalne datoteke; ništa se nikamo ne šalje.
- **Bilješke u svakom izvozu podataka (provjereno u 2.2.0):** JSON, Markdown i CSV već su sadržavali bilješku svakog klipa; verzija 2.2.0 dodaje izričit test i neobvezni potvrdni okvir **„s bilješkama”** pokraj „Kopiraj poveznice”: kad je označen, svaki kopirani redak je `poveznica<TAB>bilješka` (bilješke s više razmaka ili prijeloma redaka spajaju se u jedan redak; klipovi bez bilješke ostaju obična poveznica). QR kod i dalje namjerno **ne sadrži bilješke** (zbog veličine i privatnosti). Oznaka na 8 jezika (FR/IT/ES/PT/DE/HU strojno prevedeno). Ograničenje od 140 znakova ostaje isto.
- **Podaci i TikTok (2.1.0):** novi panel „Što se događa s vašim podacima i što TikTok saznaje” objašnjava što ostaje u pregledniku, što TikTok prima kad se kadar reproducira (IP adresu, uobičajene podatke preglednika, identifikator klipa, obično adresu stranice domaćina; može koristiti vlastite kolačiće i prepoznati vas ako ste u istom pregledniku prijavljeni na TikTok) i što ne prima (bilješke, zbirke, oznake, ostale klipove). Prijevodi novih tekstova na FR/IT/ES/PT/DE/HU automatski su i **nisu provjereni od izvornih govornika**.

## Nove funkcije (v1.1.0)

- **QR kod za zbirku**: sadrži samo korisničko ime i ID-ove kadrova (fotografije su označene s `p`), bez bilješki i bez drugih zbirki. Najviše 40 klipova u jednom kodu, uz poruku „40 od N”. Čitanje sa QR slike ponovno stvara zbirku; drugo čitanje ne stvara duplikate, strani QR i nevažeća korisnička imena (npr. `__proto__`) odbijaju se, nevažeći ID-ovi zanemaruju se.
- **Način pristupačnosti**: veći tekst (+25 %), visok kontrast, bez animacija; postavke se čuvaju i uključene su u kopiju `.fff.json`.
- **Player sa zarobljenim fokusom**: pri otvaranju pozadina postaje neaktivna (`inert`), Tab/Shift+Tab ne napuštaju player, Home/End/strelice služe za navigaciju, Esc zatvara, a fokus se vraća na kadar iz kojeg je player otvoren.
- **Komplet (Kit)**: Transparentnost i kopija `.fff.json` (zbirke), `core, label, bundle, qr`.
- **Jezici i prijevodi**: Novi tekstovi su na 8 jezika aplikacije (RO, EN, FR, IT, ES, PT, DE, HU). Prijevodi na FR/IT/ES/PT/DE/HU automatski su i **nisu provjereni od izvornih govornika**; dijalog kompleta ima 8 jezika.

## Korisnički vodič

1. Odaberite jezik gumbima RO / EN / FR / IT / ES / PT / DE / HU.
2. Ako želite pronaći klipove, upišite „@author” u polje profila i pritisnite „Otvori profil ↗”; profil se otvara na TikToku, u zasebnoj kartici.
3. Kopirajte poveznicu klipa, zalijepite je u polje „Poveznica na TikTok klip” i pritisnite „Dodaj”.
4. Klip se pojavljuje u zbirci autora; ispod njega možete napisati bilješku (Enter potvrđuje).
5. Kliknite klip da ga otvorite u playeru; krećete se s ‹ › ili strelicama na tipkovnici, a zatvarate s ✕ ili Escape.
6. Za filtriranje koristite „Pretraži zbirke”.
7. „Izvezi (JSON)” sprema zbirku u datoteku; „Uvezi” je vraća; „Izbriši sve” prazni zbirku.

## Privatnost i mreža

- Komplet „bez granica” (`fff-kit`, moduli `core, label, bundle, qr`) zalijepljen je u `index.html`: ne šalje nikakve mrežne zahtjeve. Dijalog „Transparentnost” (klik na verziju) prikazuje deklariranu mrežu (0 vanjskih zahtjeva), ključeve `localStorage`, SHA-256 datoteke i nudi sigurnosnu kopiju `.fff.json` (po želji šifriranu lozinkom, AES-GCM). QR kodovi generiraju se i čitaju lokalno; čitanje se obavlja samo sa slike koju odabere korisnik, bez kamere.

- Lokalno: zbirka (poveznice i bilješke) čuva se u `localStorage` preglednika, pod ključem `cadraj.collection`. Nema računa ni vlastitog poslužitelja aplikacije; u pregledanom kodu nema poziva `fetch`.
- Mreža: aplikacija nije potpuno izvan mreže (bez mreže prikaz daje objašnjavajuću poruku). Kad se klip gleda, službeni player `https://www.tiktok.com/player/v1/<id>` učitava se u iframeu sa `sandbox`, pa TikTok prima zahtjev (i može primijeniti vlastite kolačiće/pravila). Gumb profila i poveznice na klipove otvaraju `www.tiktok.com`. U kodu nema drugih vanjskih poslužitelja.
- Podnožje aplikacije sada izričito navodi: „bez računa · bez telemetrije · bez vlastitog poslužitelja · reprodukcija klipa učitava TikTok player” (tvrdnja „bez telemetrije” odnosi se na samu aplikaciju, a ne na TikTok player u iframeu).
- Žigovi: TikTok je žig svog vlasnika, upotrijebljen opisno (aplikacija nije povezana s TikTokom).

## Pokretanje lokalno / izvan mreže

Preuzmite `index.html` i otvorite ga u pregledniku. Zbirka i sučelje rade lokalno; za reprodukciju klipova i otvaranje profila potreban je internet.

## Licencija

MIT za kod i strukturu aplikacije — vidi datoteku `LICENSE`. Sve biblioteke trećih strana uključene u datoteku zadržavaju vlastite licencije.

## Povijest / Dnevnik promjena

- 2.2.0 — 2026-10-27: neobvezno „s bilješkama” u „Kopiraj poveznice”; test da su bilješke u JSON/Markdown/CSV (`tests/copy-notes.test.mjs`). Prethodno: v2.1.0.
- 2.1.0 — 2026-10-27: bilješke + izvoz u Markdown/CSV, panel „podaci i TikTok”, dulji opis, retci status/izvan mreže, `CHANGELOG.md`. Prethodno: v2.0.0.

- 1.2.6 — 2026-10-23: Ključevi pohrane sada nose prefiks aplikacije (`cadraj.collection`); postojeći podaci (spremljena zbirka) automatski se migriraju pri pokretanju, a stare kopije `.fff.json` i dalje se mogu uvesti. fff-kit 1.2.0: ispravljena pohrana bez prefiksa
- 1.2.4 — 2026-10-22: fff-kit 1.1.4: površine za dodir i minimalna veličina teksta
- 1.2.3 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iteracija, zaštita od clickjackinga
- 1.2.1 — 2026-10-22: **ispravak**: dovršeno mađarsko sučelje (nizovi QR koda i panel pristupačnosti, uključujući savjet o tipkama playera).
- 1.1.0 — 2026-10-14: QR kod za zbirke, način pristupačnosti, player sa zarobljenim fokusom, komplet „bez granica”. Testovi: `tests/fff-r8.test.mjs`.

### 1.2.2 — 2026-10-22
- Blokirajući prozori alert()/confirm() zamijenjeni su: pogreške pri uvozu pojavljuju se u statusnom retku stranice, a potvrde brisanja/pražnjenja koriste prevedeni pristupačni dijalog.
- Veće površine za dodir (prekidač jezika i mali gumbi najmanje 32–36 px).
- Mobilno: nema teksta ispod 12 px, a površine za dodir su najmanje 24 px (WCAG 2.5.8).

### 1.0.0 — 2026-10-12
- Verzija i datum zadnjeg ažuriranja prikazuju se u aplikaciji (podnožje, na 7 jezika).

### 11. listopada 2026 (runda 7)
- Ispravljeno: otvaranje profila izvan mreže sada prikazuje poruku u aplikaciji (7 jezika), a ne stranicu s pogreškom preglednika.
- Novo: oznaka „gledano” po kadru, brojač na listu i filtar „Samo negledani kadrovi” (novi ključ `seen` u spremljenoj/izvezenoj zbirci).

### 11. listopada 2026 (runda 6)
- Dodano: skupno dodavanje poveznica, gumb „Kopiraj poveznice”, stil za ispis, nove poruke na 7 jezika.
- Sigurnost: CSP sa `script-src` putem hasha (bez `'unsafe-inline'` za skripte).

### 11. listopada 2026
- Dodano: atribut `sandbox` na iframeu TikTok playera i CSP politika (frame-src samo `www.tiktok.com`, bez connect-src).
- Dodano: jasna poruka u prikazu kad je preglednik izvan mreže (umjesto praznog okvira), na svih 7 jezika.
- Ispravljeno: sadržaj stranice sada je omotan u `<main>` (0 povreda axe-core na 1280 i 360 px).

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Sažetak

Cadraj je alat u jednoj HTML datoteci za izradu osobnog kontaktnog lista TikTok klipova koje ručno dodajete putem poveznice, grupiranih po autoru, reproduciranih putem službenog TikTokova ugrađenog playera, s bilješkama, pretraživanjem, lightboxom, skupnim lijepljenjem poveznica, kopiranjem svih poveznica i JSON izvozom/uvozom. Podaci ostaju u localStorageu; reprodukcija učitava tiktok.com u iframeu, pa je potreban internet. 8 jezika sučelja. Ne prikuplja profile i ne preuzima videozapise.

## Revizija

Revizija: 2026-10-10 — provjereno: 0 JS pogrešaka, 0 ozbiljnih/kritičnih axe problema; jedini vanjski promet je iframe službenog playera `tiktok.com/player/v1/<id>` (ID prolazi validaciju `\d{5,25}`, JSON uvoz je sanitiziran, tekstovi se umeću putem `textContent`). Podnožje „bez računa · bez telemetrije · bez poslužitelja” odnosi se na aplikaciju; kad se reproducira TikTok klip, TikTok prima IP adresu i ID klipa (aplikacija to navodi u panelu „Info”). Aplikacija nije povezana s TikTokom; poštivanje TikTokovih uvjeta za ugradnju ostaje odgovornost korisnika.
