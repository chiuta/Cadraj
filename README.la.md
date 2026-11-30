# Cadraj

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

**Versio:** 2.3.3 · **Ultima renovatio:** 22 novembris 2026

**Status:** stabilis · **Sine rete:** collectio, adnotationes et exportationes sine rete operantur; ludere clippa et aperire profila interretem requirunt (lusor TikTok officialis et www.tiktok.com).

Linguae interfaciei: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Cadraj — pro TikTok, sine ratione: "tabula contactuum" personalis pro clippis TikTok manu additis.

**In vivo:** https://chiuta.github.io/Cadraj/

![Imago scaenae](screenshot.en.png)

## Quid sit

Cadraj est applicatio in uno tantum fasciculo HTML, in qua nexus ad clippa TikTok auctoris cuiusdam manu addis, et applicatio ea in collectiones (unam pro quoque auctore) congregat et per lusorem TikTok officialem insertum ostendit, sine ratione et sine fluxu algorithmico. Applicatio aperte declarat quid non faciat: clippa profili non sponte enumerat, tutelas TikTok non circumit et fasciculos video non deponit.

## Facultates

- Clippum per nexum addere (`https://www.tiktok.com/@author/video/...`), cum nuntio status; plures nexus simul inserere licet (spatio, virgula vel nova linea separatos) — summarium dicit quot additi sint, quot iam in collectione fuerint et quot neglecti sint.
- "Nexus transcribere": omnes nexus collectionis, unus per lineam, in tabulam transcriptionis (clipboard).
- Stilus impressionis: tantum index collectionum imprimitur.
- Collectiones per auctores, cum adnotatione textuali pro quoque clippo.
- Profilum TikTok in nova tabella aperire (campus "@author", pulsator "Aperi profilum ↗"); sine rete, pro pagina erroris navigatri nuntius explicativus apparet.
- Quaestio in collectionibus (per auctorem vel verba in adnotationibus) et filtrum "Tantum quadra non visa".
- Nota "Visum" in quoque quadro (pulsator ○/✓; sponte signatur cum quadrum in lusore aperis), cum numeratore "N visa" in tabula; servatur in collectione et in exportatione JSON.
- Aspectus amplificatus (lightbox) cum navigatione ‹ / ›, clavibus Sagitta sinistra / Sagitta dextra et Escape ad claudendum.
- Exportatio et importatio collectionis ut fasciculus JSON; "Omnia dele".
- Interfacies in 8 linguis: RO, EN, FR, IT, ES, PT, DE, HU.
- **Libelli observationis (2.0.0):** collectiones clipporum thematicae cum tabula analyseos (auctor, dies professus, dies ex ID computatus, fons, summarium), indice verificationis (quaestio inversa, contextus, dies) et citationibus ad secundam in clippo ligatis; exportatio/transcriptio in Markdown cum frontmatter. In lusore, "citatio celeris" (secunda manu scribitur; "secundam praesentem adhibe" et "salta ad secundam" nuntiis lusoris TikTok nituntur, pro viribus, non probata cum lusore vivo). Idem clippum in duabus collectionibus esse non potest (clavis = ID).
- **Adnotationes et exportatio (2.1.0):** quodque clippum adnotationem usque ad 140 signa servat (etiam in lusore ostensam). Novi pulsatores: "Adnotationes exporta (Markdown)" (per auctorem: nexus, ✓ visum/○ non visum, dies additionis, adnotatio; cum frontmatter) et "Exporta (CSV)" (`user,id,kind,url,note,seen,added`; UTF-8 cum BOM pro tabulis calculatoriis, cellae a `= + - @` incipientes neutralizantur contra iniectionem formularum). Ambo sunt fasciculi locales; nihil usquam mittitur.
- **Adnotationes in omni exportatione datorum (probatum in 2.2.0):** JSON, Markdown et CSV adnotationem cuiusque clippi iam ferebant; 2.2.0 probationem expressam addit et capsulam optionalem **"cum adnotationibus"** iuxta "Nexus transcribere": cum signata est, quaeque linea transcripta est `nexus<TAB>adnotatio` (adnotationes cum pluribus spatiis vel linearum interruptionibus in unam lineam complanantur; clippa sine adnotatione nexus simplex manent). Codex QR adhuc **nullas adnotationes** fert de industria (magnitudo et secretum). Titulus in 8 linguis (FR/IT/ES/PT/DE/HU machina translati). Limes 140 signorum immutatus est.
- **Data et TikTok (2.1.0):** tabula nova "Quid fit de datis tuis et quid TikTok discit" explicat quid in navigatro maneat, quid TikTok accipiat cum quadrum ludatur (inscriptio IP, data navigatri consueta, identificator clippi, plerumque inscriptio loci hospitantis; cookies suas adhibere potest et te agnoscere si in eodem navigatro in TikTok ingressus es) et quid non accipiat (adnotationes, collectiones, notas, alia clippa). Translationes novorum textuum in FR/IT/ES/PT/DE/HU automaticae sunt et **a nativis loquentibus non verificatae**.

## Novae facultates (v1.1.0)

- **Codex QR pro collectione**: continet tantum nomen usoris et id quadrorum (photographiae nota `p` signatae), non adnotationes nec alias collectiones. Maxime 40 clippa in uno codice, cum nuntio "40 ex N". Lectio ex imagine QR collectionem recreat; secunda lectio non duplicat, QR alienus et nomina usorum invalida (e.g. `__proto__`) reiciuntur, id invalida neglegentur.
- **Modus accessibilitatis**: textus maior (+25%), contrastus altus, sine animationibus; praeferentiae servantur et in exemplar `.fff.json` includuntur.
- **Lusor cum foco captivo**: in apertione, fundus inactivus fit (`inert`), Tab/Shift+Tab lusorem non relinquunt, Home/End/sagittae navigant, Esc claudit et focus ad quadrum unde apertus est redit.
- **Kit**: Perspicuitas et exemplar `.fff.json` (collectiones), `core, label, bundle, qr`.
- **Linguae et translationes**: Novi textus in 8 linguis applicationis sunt (RO, EN, FR, IT, ES, PT, DE, HU). Translationes FR/IT/ES/PT/DE/HU automaticae sunt et **a nativis loquentibus non verificatae**; dialogus kit 8 linguas habet.

## Manuale usus

1. Linguam elige pulsatoribus RO / EN / FR / IT / ES / PT / DE / HU.
2. Si clippa invenire vis, "@author" in campo profili scribe et "Aperi profilum ↗" preme; profilum in TikTok aperitur, in tabella separata.
3. Nexum clippi transcribe, in campum "Nexus clippi TikTok" insere et "Adde" preme.
4. Clippum in collectione auctoris apparet; sub eo adnotationem scribere potes (Enter confirmat).
5. Clippum clica ut in lusore aperiatur; navigas per ‹ › vel sagittis claviaturae, et claudis per ✕ vel Escape.
6. "Quaere in collectionibus" ad filtrandum utere.
7. "Exporta (JSON)" collectionem in fasciculum servat; "Importa" eam rursus onerat; "Omnia dele" collectionem vacuat.

## Secretum et rete

- Kit "sine finibus" (`fff-kit`, moduli `core, label, bundle, qr`) in `index.html` insertum est: nullas petitiones retis facit. Dialogus "Perspicuitas" (clica versionem) declaratum rete ostendit (0 petitiones externae), claves `localStorage`, SHA-256 fasciculi et exemplar subsidiarium `.fff.json` offert (ad libitum verbo tesserae cryptatum, AES-GCM). Codices QR localiter generantur et leguntur; lectio fit tantum ex imagine ab usore electa, sine camera.

- Localiter: collectio (nexus et adnotationes) in `localStorage` navigatri servatur, sub clave `cadraj.collection`. Nulla ratio est nec servitor proprius applicationis; in codice examinato nullae vocationes `fetch` sunt.
- Rete: applicatio non plene sine rete est (sine rete, aspectus nuntium explicativum ostendit). Cum clippum spectatur, lusor officialis `https://www.tiktok.com/player/v1/<id>` in iframe cum `sandbox` oneratur, itaque TikTok petitionem accipit (et cookies/normas suas applicare potest). Pulsator profili et nexus ad clippa `www.tiktok.com` aperiunt. Alii hospites tertiarum partium in codice non sunt.
- Pes paginae applicationis nunc aperte declarat: "sine ratione · sine telemetria · sine servitore proprio · ludere clippum lusorem TikTok onerat" (assertio "sine telemetria" ad ipsam applicationem pertinet, non ad lusorem TikTok in iframe).
- Notae mercatoriae: TikTok nota mercatoria domini sui est, descriptive adhibita (applicatio cum TikTok coniuncta non est).

## Localiter / sine rete currere

`index.html` depone et in navigatro aperi. Collectio et interfacies localiter operantur; ludere clippa et aperire profila interretem requirunt.

## Licentia

MIT pro codice et structura applicationis — vide fasciculum `LICENSE`. Quaelibet bibliotheca tertiae partis in fasciculo inclusa suas licentias proprias servat.

## Historia / Index mutationum

- 2.2.0 — 2026-10-27: optio "cum adnotationibus" in "Nexus transcribere"; probatio adnotationes in JSON/Markdown/CSV esse (`tests/copy-notes.test.mjs`). Antea: v2.1.0.
- 2.1.0 — 2026-10-27: adnotationes + exportatio Markdown/CSV, tabula "data et TikTok", descriptio longior, lineae status/sine rete, `CHANGELOG.md`. Antea: v2.0.0.

- 1.2.6 — 2026-10-23: Claves repositorii nunc praefixum applicationis ferunt (`cadraj.collection`); data exsistentia (collectio servata) in initio sponte migrantur, et exemplaria vetera `.fff.json` adhuc importari possunt. fff-kit 1.2.0: repositorium sine praefixo correctum
- 1.2.4 — 2026-10-22: fff-kit 1.1.4: metae tactus et magnitudo textus minima
- 1.2.3 — 2026-10-22: fff-kit 1.1.2: PBKDF2 cum 600 000 iterationibus, tutela contra clickjacking
- 1.2.1 — 2026-10-22: **correctio**: interfacies Hungarica completa est (series QR codicis et tabulae accessibilitatis, inclusa admonitione de clavibus lusoris).
- 1.1.0 — 2026-10-14: codex QR pro collectionibus, modus accessibilitatis, lusor cum foco captivo, kit "sine finibus". Probationes: `tests/fff-r8.test.mjs`.

### 1.2.2 — 2026-10-22
- Fenestrae obstruentes alert()/confirm() substitutae sunt: errores importationis in linea status paginae apparent, et confirmationes delendi/purgandi dialogo translato et accessibili utuntur.
- Metae tactus maiores (commutator linguae et pulsatores parvi saltem 32–36 px).
- Mobile: nullus textus infra 12 px et metae tactus saltem 24 px (WCAG 2.5.8).

### 1.0.0 — 2026-10-12
- Versio et dies ultimae renovationis in applicatione ostenduntur (pes paginae, in 7 linguis).

### 11 octobris 2026 (circuitus 7)
- Correctum: apertio profili sine rete nunc nuntium in applicatione ostendit (7 linguae), non paginam erroris navigatri.
- Novum: nota "visum" per quadrum, numerator in tabula et filtrum "Tantum quadra non visa" (nova clavis `seen` in collectione servata/exportata).

### 11 octobris 2026 (circuitus 6)
- Additum: additio nexuum in massa, pulsator "Nexus transcribere", stilus impressionis, novi nuntii in 7 linguis.
- Securitas: CSP cum `script-src` per hash (sine `'unsafe-inline'` pro scripto).

### 11 octobris 2026
- Additum: attributum `sandbox` in iframe lusoris TikTok et norma CSP (frame-src tantum `www.tiktok.com`, sine connect-src).
- Additum: nuntius clarus in aspectu cum navigator sine rete est (pro quadro vacuo), in omnibus 7 linguis.
- Correctum: contentum paginae nunc in `<main>` involutum est (0 violationes axe-core ad 1280 et 360 px).

## Auctor

Alexio — Alexandru-Ionuț Chiuță, contactus: alexio@trom.tf

## Summarium

Cadraj est instrumentum in uno fasciculo HTML ad tabulam contactuum personalem clipporum TikTok construendam, quae manu per nexum additis, per auctores congregatis, per lusorem TikTok officialem insertum ludis, cum adnotationibus, quaestione, lightbox, insertione nexuum in massa, transcriptione omnium nexuum et exportatione/importatione JSON. Data in localStorage manent; ludere tiktok.com in iframe onerat, itaque interretem requirit. 8 linguae interfaciei. Profila non radit et video non deponit.

## Recensio

Recensio: 2026-10-10 — verificatum: 0 errores JS, 0 problemata axe gravia/critica; unicum commercium externum est iframe lusoris officialis `tiktok.com/player/v1/<id>` (ID validationem `\d{5,25}` transit, importatio JSON purgatur, textus per `textContent` inseruntur). Pes paginae "sine ratione · sine telemetria · sine servitore" ad applicationem pertinet; cum clippum TikTok ludatur, TikTok inscriptionem IP et ID clippi accipit (applicatio hoc in tabula "Info" dicit). Applicatio cum TikTok coniuncta non est; observantia condicionum TikTok de insertionibus responsabilitas usoris manet.
