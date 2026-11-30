# Cadraj

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.3.3 · **Përditësuar së fundi:** 22 nëntor 2026

**Statusi:** i qëndrueshëm · **Jashtë linje:** koleksioni, shënimet dhe eksportet funksionojnë pa internet; luajtja e klipeve dhe hapja e profileve kërkojnë internet (luajtësi zyrtar i TikTok dhe www.tiktok.com).

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Cadraj — për TikTok, pa llogari: një "fletë kontakti" personale për klipet e TikTok të shtuara me dorë.

**Drejtpërdrejt:** https://chiuta.github.io/Cadraj/

![Pamje ekrani](screenshot.en.png)

## Çfarë është

Cadraj është një aplikacion me një skedar të vetëm HTML, në të cilin shtoni me dorë lidhje te klipet e një autori në TikTok, dhe aplikacioni i grupon ato në koleksione (një për secilin autor) dhe i shfaq përmes luajtësit zyrtar të integruar të TikTok, pa llogari dhe pa rrjedhë algoritmike. Aplikacioni deklaron shprehimisht atë që nuk bën: nuk liston automatikisht klipet e një profili, nuk anashkalon mbrojtjet e TikTok dhe nuk shkarkon skedarë video.

## Veçoritë

- Shtimi i një klipi përmes lidhjes (`https://www.tiktok.com/@author/video/...`), me mesazh gjendjeje; mund të ngjitni disa lidhje njëherësh (të ndara me hapësirë, presje ose rresht të ri) — përmbledhja tregon sa u shtuan, sa ishin tashmë në koleksion dhe sa u shpërfillën.
- "Kopjo lidhjet": të gjitha lidhjet e koleksionit, një për rresht, në kujtesën e fragmenteve (clipboard).
- Stili i printimit: printohet vetëm lista e koleksioneve.
- Koleksione sipas autorit, me një shënim tekstual për çdo klip.
- Hapja e një profili TikTok në një skedë të re (fusha "@author", butoni "Hap profilin ↗"); jashtë linje, në vend të faqes së gabimit të shfletuesit shfaqet një mesazh shpjegues.
- Kërkim në koleksione (sipas autorit ose fjalëve në shënime) dhe filtri "Vetëm kuadrot e pa parë".
- Shenja "E parë" në çdo kuadër (butoni ○/✓; shënohet automatikisht kur hapni kuadrin në luajtës), me një numërues "N të parë" në fletë; ruhet në koleksion dhe në eksportin JSON.
- Pamja e zmadhuar (lightbox) me navigim ‹ / ›, tastet Shigjeta majtas / Shigjeta djathtas dhe Escape për mbyllje.
- Eksport dhe import i koleksionit si skedar JSON; "Fshi gjithçka".
- Ndërfaqe në 8 gjuhë: RO, EN, FR, IT, ES, PT, DE, HU.
- **Fletoret e monitorimit (2.0.0):** koleksione tematike klipesh me një fletë analize (autori, data e deklaruar, data e llogaritur nga ID-ja, burimi, përmbledhja), një listë kontrolli verifikimi (kërkim i kundërt, konteksti, data) dhe citate të lidhura me sekondën në klip; eksport/kopjim në Markdown me frontmatter. Në luajtës, një "citat i shpejtë" (sekonda shkruhet me dorë; "përdor sekondën aktuale" dhe "shko te sekonda" mbështeten te mesazhet e luajtësit të TikTok, me përpjekjen më të mirë, të patestuara me luajtësin e drejtpërdrejtë). I njëjti klip nuk mund të jetë në dy koleksione (çelësi = ID).
- **Shënime dhe eksport (2.1.0):** çdo klip ruan një shënim deri në 140 karaktere (shfaqet edhe në luajtës). Butona të rinj: "Eksporto shënimet (Markdown)" (sipas autorit: lidhja, ✓ e parë/○ e pa parë, data e shtimit, shënimi; me frontmatter) dhe "Eksporto (CSV)" (`user,id,kind,url,note,seen,added`; UTF-8 me BOM për fletëllogaritëse, qelizat që fillojnë me `= + - @` neutralizohen kundër injektimit të formulave). Të dyja janë skedarë lokalë; asgjë nuk dërgohet askund.
- **Shënimet në çdo eksport të të dhënave (verifikuar në 2.2.0):** JSON, Markdown dhe CSV e përmbanin tashmë shënimin e çdo klipi; 2.2.0 shton një test të shprehur dhe një kuti opsionale **"me shënime"** pranë "Kopjo lidhjet": kur është e shënuar, çdo rresht i kopjuar është `lidhja<TAB>shënimi` (shënimet me shumë hapësira ose ndarje rreshtash sheshohen në një rresht; klipet pa shënim mbeten një lidhje e thjeshtë). Kodi QR **nuk bart shënime** sipas dizajnit (për shkak të madhësisë dhe privatësisë). Etiketa në 8 gjuhë (FR/IT/ES/PT/DE/HU të përkthyera me makinë). Kufiri prej 140 karakteresh nuk ndryshon.
- **Të dhënat dhe TikTok (2.1.0):** një panel i ri "Çfarë ndodh me të dhënat tuaja dhe çfarë mëson TikTok" shpjegon çfarë mbetet në shfletues, çfarë merr TikTok kur luhet një kuadër (adresa IP, të dhënat e zakonshme të shfletuesit, identifikuesi i klipit, zakonisht adresa e faqes pritëse; mund të përdorë cookie-t e veta dhe t'ju njohë nëse jeni i identifikuar në TikTok në të njëjtin shfletues) dhe çfarë nuk merr (shënimet, koleksionet, shenjat, klipet e tjera). Përkthimet e teksteve të reja në FR/IT/ES/PT/DE/HU janë automatike dhe **nuk janë verifikuar nga folës amtarë**.

## Veçori të reja (v1.1.0)

- **Kod QR për një koleksion**: përmban vetëm emrin e përdoruesit dhe id-të e kuadrove (fotot e shënuara me `p`), jo shënimet dhe jo koleksione të tjera. Më së shumti 40 klipe në një kod, me mesazhin "40 nga N". Leximi nga një imazh QR rikrijon koleksionin; leximi i dytë nuk dyfishon, një QR i huaj dhe emrat e pavlefshëm të përdoruesve (p.sh. `__proto__`) refuzohen, id-të e pavlefshme shpërfillen.
- **Modaliteti i qasshmërisë**: tekst më i madh (+25%), kontrast i lartë, pa animacione; preferencat ruhen dhe përfshihen në kopjen `.fff.json`.
- **Luajtës me fokus të bllokuar**: kur hapet, sfondi bëhet joaktiv (`inert`), Tab/Shift+Tab nuk dalin nga luajtësi, Home/End/shigjetat navigojnë, Esc mbyll dhe fokusi kthehet te kuadri nga ku u hap.
- **Kit**: Transparenca dhe kopja `.fff.json` (koleksionet), `core, label, bundle, qr`.
- **Gjuhët dhe përkthimet**: Tekstet e reja janë në 8 gjuhët e aplikacionit (RO, EN, FR, IT, ES, PT, DE, HU). Përkthimet FR/IT/ES/PT/DE/HU janë automatike dhe **nuk janë verifikuar nga folës amtarë**; dialogu i kit-it ka 8 gjuhë.

## Udhëzues përdorimi

1. Zgjidhni gjuhën nga butonat RO / EN / FR / IT / ES / PT / DE / HU.
2. Nëse doni të gjeni klipe, shkruani "@author" në fushën e profilit dhe shtypni "Hap profilin ↗"; profili hapet në TikTok, në një skedë të veçantë.
3. Kopjoni lidhjen e një klipi, ngjiteni në fushën "Lidhja e një klipi TikTok" dhe shtypni "Shto".
4. Klipi shfaqet në koleksionin e autorit; mund të shkruani një shënim nën të (Enter e konfirmon).
5. Klikoni një klip për ta hapur në luajtës; navigoni me ‹ › ose me shigjetat e tastierës dhe mbyllni me ✕ ose Escape.
6. Përdorni "Kërko në koleksione" për të filtruar.
7. "Eksporto (JSON)" e ruan koleksionin në një skedar; "Importo" e ngarkon përsëri; "Fshi gjithçka" e boshatis koleksionin.

## Privatësia dhe rrjeti

- Kit-i "pa kufij" (`fff-kit`, modulet `core, label, bundle, qr`) është ngjitur në `index.html`: nuk bën asnjë kërkesë rrjeti. Dialogu "Transparenca" (klikim te versioni) shfaq rrjetin e deklaruar (0 kërkesa të jashtme), çelësat `localStorage`, SHA-256 të skedarit dhe ofron një kopje rezervë `.fff.json` (opsionalisht e enkriptuar me fjalëkalim, AES-GCM). Kodet QR gjenerohen dhe lexohen lokalisht; leximi bëhet vetëm nga një imazh i zgjedhur nga përdoruesi, pa kamerë.

- Lokalisht: koleksioni (lidhjet dhe shënimet) ruhet në `localStorage` të shfletuesit, nën çelësin `cadraj.collection`. Nuk ka llogari dhe as server të vetin të aplikacionit; në kodin e audituar nuk ka thirrje `fetch`.
- Rrjeti: aplikacioni nuk është plotësisht jashtë linje (pa rrjet, pamja shfaq një mesazh shpjegues). Kur shikohet një klip, luajtësi zyrtar `https://www.tiktok.com/player/v1/<id>` ngarkohet në një iframe me `sandbox`, kështu që TikTok merr kërkesën (dhe mund të zbatojë cookie-t/politikat e veta). Butoni i profilit dhe lidhjet te klipet hapin `www.tiktok.com`. Nuk ka host të tjerë të palëve të treta në kod.
- Fundfaqja e aplikacionit tani deklaron shprehimisht: "pa llogari · pa telemetri · pa server të vetin · luajtja e një klipi ngarkon luajtësin e TikTok" (pohimi "pa telemetri" i referohet vetë aplikacionit, jo luajtësit të TikTok në iframe).
- Markat tregtare: TikTok është markë tregtare e pronarit të vet, e përdorur përshkruese (aplikacioni nuk është i lidhur me TikTok).

## Ekzekutimi lokal / jashtë linje

Shkarkoni `index.html` dhe hapeni në një shfletues. Koleksioni dhe ndërfaqja funksionojnë lokalisht; luajtja e klipeve dhe hapja e profileve kërkojnë internet.

## Licenca

MIT për kodin dhe strukturën e aplikacionit — shihni skedarin `LICENSE`. Çdo bibliotekë e palës së tretë e përfshirë në skedar ruan licencat e veta.

## Historiku / Regjistri i ndryshimeve

- 2.2.0 — 2026-10-27: "me shënime" opsionale te "Kopjo lidhjet"; test që shënimet janë në JSON/Markdown/CSV (`tests/copy-notes.test.mjs`). Më parë: v2.1.0.
- 2.1.0 — 2026-10-27: shënime + eksport Markdown/CSV, paneli "të dhënat dhe TikTok", përshkrim më i gjatë, rreshtat status/jashtë linje, `CHANGELOG.md`. Më parë: v2.0.0.

- 1.2.6 — 2026-10-23: Çelësat e ruajtjes tani mbajnë parashtesën e aplikacionit (`cadraj.collection`); të dhënat ekzistuese (koleksioni i ruajtur) migrohen automatikisht në nisje, dhe kopjet e vjetra `.fff.json` mund të importohen ende. fff-kit 1.2.0: ruajtja pa parashtesë u rregullua
- 1.2.4 — 2026-10-22: fff-kit 1.1.4: objektivat e prekjes dhe madhësia minimale e tekstit
- 1.2.3 — 2026-10-22: fff-kit 1.1.2: PBKDF2 me 600 000 përsëritje, mbrojtje kundër clickjacking
- 1.2.1 — 2026-10-22: **rregullim**: ndërfaqja hungareze u plotësua (vargjet e kodit QR dhe paneli i qasshmërisë, përfshirë këshillën për tastet e luajtësit).
- 1.1.0 — 2026-10-14: kod QR për koleksionet, modaliteti i qasshmërisë, luajtës me fokus të bllokuar, kit-i "pa kufij". Teste: `tests/fff-r8.test.mjs`.

### 1.2.2 — 2026-10-22
- Kutitë bllokuese alert()/confirm() u zëvendësuan: gabimet e importit shfaqen në rreshtin e gjendjes së faqes, dhe konfirmimet e fshirjes/pastrimit përdorin një dialog të përkthyer dhe të qasshëm.
- Objektiva prekjeje më të mëdha (ndërruesi i gjuhës dhe butonat e vegjël të paktën 32–36 px).
- Celular: asnjë tekst nën 12 px dhe objektiva prekjeje të paktën 24 px (WCAG 2.5.8).

### 1.0.0 — 2026-10-12
- Versioni dhe data e përditësimit të fundit shfaqen në aplikacion (fundfaqja, në 7 gjuhë).

### 11 tetor 2026 (raundi 7)
- Rregulluar: hapja e një profili jashtë linje tani shfaq një mesazh në aplikacion (7 gjuhë), jo faqen e gabimit të shfletuesit.
- E re: shenja "e parë" për çdo kuadër, numëruesi në fletë dhe filtri "Vetëm kuadrot e pa parë" (çelës i ri `seen` në koleksionin e ruajtur/eksportuar).

### 11 tetor 2026 (raundi 6)
- Shtuar: shtim në masë i lidhjeve, butoni "Kopjo lidhjet", stili i printimit, mesazhe të reja në 7 gjuhë.
- Siguria: CSP me `script-src` sipas hash-it (pa `'unsafe-inline'` për skriptin).

### 11 tetor 2026
- Shtuar: atributi `sandbox` në iframe-in e luajtësit të TikTok dhe politika CSP (frame-src vetëm `www.tiktok.com`, pa connect-src).
- Shtuar: mesazh i qartë në pamje kur shfletuesi është jashtë linje (në vend të një kuadri bosh), në të 7 gjuhët.
- Rregulluar: përmbajtja e faqes tani është e mbështjellë në `<main>` (0 shkelje axe-core në 1280 dhe 360 px).

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Përmbledhje

Cadraj është një mjet me një skedar të vetëm HTML për ndërtimin e një flete kontakti personale me klipe TikTok që i shtoni me dorë përmes lidhjes, të grupuara sipas autorit, të luajtura përmes luajtësit zyrtar të integruar të TikTok, me shënime, kërkim, lightbox, ngjitje në masë të lidhjeve, kopjim të të gjitha lidhjeve dhe eksport/import JSON. Të dhënat mbeten në localStorage; luajtja ngarkon tiktok.com në një iframe, prandaj kërkon internet. 8 gjuhë të ndërfaqes. Nuk bën scrape të profileve dhe nuk shkarkon video.

## Audit

Audit: 2026-10-10 — verifikuar: 0 gabime JS, 0 probleme axe serioze/kritike; i vetmi trafik i jashtëm është iframe-i i luajtësit zyrtar `tiktok.com/player/v1/<id>` (ID-ja kalon validimin `\d{5,25}`, importi JSON pastrohet, tekstet futen me `textContent`). Fundfaqja "pa llogari · pa telemetri · pa server" i referohet aplikacionit; kur luhet një klip TikTok, TikTok merr adresën IP dhe ID-në e klipit (aplikacioni e thotë këtë në panelin "Info"). Aplikacioni nuk është i lidhur me TikTok; përputhshmëria me kushtet e TikTok për integrimet mbetet përgjegjësi e përdoruesit.
