# Cadraj

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiya:** 2.3.3 · **Soñki yañartma:** 2026-11-22

**Telküv:** muqayyet · **Offlayn:** kollektsiya, notlar ve eksportlar offlayn çalışa; klipler oynatmaq ve profillerni açmaq içün internet kerek (resmiy TikTok oynatıcısı ve www.tiktok.com).

Interfeys tilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Cadraj — TikTok içün, hesapsız: qolnen ekleñen TikTok klipleri içün şahsiy "kontakt saifesi".

**Canlı:** https://chiuta.github.io/Cadraj/

![Ekran körüniş](screenshot.en.png)

## Bu nedir

Cadraj — bir müellifniñ TikTok klipleriniñ bağlantılarını qolnen ekleğen bir HTML-fayllı ilâve; ilâve olarnı kollektsiyalarğa topla (her müellif içün bir) ve TikTok'nıñ resmiy ornaştırılğan oynatıcısı ile köstere, hesapsız ve algoritmik lentasız. İlâve neni yapmağanını açıq ayta: profilniñ kliplerini avtomatik cedvelleştirmey, TikTok'nıñ qorçalavlarını aşmay ve video fayllarını yükletmey.

## İmkânlar

- Bağlantı ile klip ekleme (`https://www.tiktok.com/@author/video/...`), vaziyet haberi ile; bir keç bağlantını bir kerede yapıştırabilirsiñiz (boşluq, vergül yaki yañı satır ile ayırılğan) — hulâsa neçesiniñ ekleñgenini, neçesiniñ kollektsiyada evelden olğanını ve neçesiniñ itibarğa alınmağanını ayta.
- "Bağlantılarnı kopiyala": kollektsiyadaki bütün bağlantılar, her satırda bir, panoğa.
- Basma üslübi: yalnız kollektsiyalar cedveli basıla.
- Müellif boyunca kollektsiyalar, her klip içün metin notı ile.
- TikTok profilini yañı sekmede açmaq ("@author" saası, "Profilni aç ↗" töymesi); offlayn olğanda brauzerniñ hata saifesi yerine añlatıcı haber peyda ola.
- Kollektsiyalarda qıdırma (müellif yaki notlardaki sözler boyunca) ve "Yalnız körülmegen kadrlar" süzgeci.
- Her kadrda "Körüldi" nişanı (○/✓ töyme; kadrnı oynatıcıda açqanıñızda avtomatik işaretlene), saifede "N körüldi" sayğıcı ile; kollektsiyada ve JSON eksportında saqlana.
- ‹ / › ile yürüv, Sol ok / Sağ ok tuşları ve yapmaq içün Escape ile büyütilgen körüniş (lightbox).
- Kollektsiyanıñ JSON fayl olaraq eksportı ve importı; "Episini sil".
- 8 tilde interfeys: RO, EN, FR, IT, ES, PT, DE, HU.
- **Közetüv defterleri (2.0.0):** tahlil kartı (müellif, bildirilgen sane, ID'den esaplanğan sane, menba, hulâsa), tekşerüv cedveli (kerü qıdırma, bağlam, sane) ve klipniñ saniyesine bağlı alıntılarnen mevzuğa ait klip kollektsiyaları; frontmatter ile Markdown eksport/kopiyalav. Oynatıcıda "tez alıntı" (saniye qolnen yazıla; "cari saniyeni qullan" ve "saniyege atla" TikTok oynatıcısınıñ haberlerine dayana, imkân oldığı qadar, canlı oynatıcıda sınalmadı). Aynı klip eki kollektsiyada ola bilmey (açar = ID).
- **Notlar ve eksport (2.1.0):** her klip 140 işaretke qadar not saqlay (oynatıcıda da kösterile). Yañı töymeler: "Notlarnı eksport et (Markdown)" (müellif boyunca: bağlantı, ✓ körüldi/○ körülmedi, ekleme sanesi, not; frontmatter ile) ve "Eksport et (CSV)" (`user,id,kind,url,note,seen,added`; elektron cedveller içün BOM ile UTF-8, `= + - @` ile başlağan hücreler formula inyektsiyasına qarşı zararsızlandırıla). Eki fayl da yerlidir; hiç bir yerge hiç bir şey yibermeyler.
- **Her malümat eksportında notlar (2.2.0'de tekşerildi):** JSON, Markdown ve CSV her klipniñ notını evelden alıp bara edi; 2.2.0 açıq sınav ve "Bağlantılarnı kopiyala" yanında ihtiyariy **"notlar ile"** işaret kutusı qoşa: işaretlengende her kopiyalanğan satır `bağlantı<TAB>not` körünişinde ola (bir keç boşluqlı yaki satır keçirmeli notlar bir satırğa indirile; notsız klipler addiy bağlantı olaraq qala). QR kod loyiha boyunca yine **not taşımay** (ölçü ve mahremiyet). Etiket 8 tilde (FR/IT/ES/PT/DE/HU maşina tercimesi). 140 işaret çegi deñişmedi.
- **Malümat ve TikTok (2.1.0):** yañı "Malümatıñızğa ne ola ve TikTok ne öyrene" paneli brauzerde neniñ qalğanını, kadr oynatılğanda TikTok'nıñ neni alğanını (IP adres, adetiy brauzer malümatı, klip belgilevcisi, ekseriyetle ilâvenen barındıran saytnıñ adresi; öz cookie'lerini qullanabilir ve aynı brauzerde TikTok'ta kirgen olsañız sizni tanıyabilir) ve neni almağanını (notlar, kollektsiyalar, işaretler, diger klipler) açıq añlata. Yañı metinlerniñ FR/IT/ES/PT/DE/HU tercimeleri avtomatik ve **ana tilli söylevciler tarafından tekşerilmegen**.

## Yañı imkânlar (v1.1.0)

- **Kollektsiya içün QR kod**: yalnız qullanıcı adını ve kadr ID'lerini (fotolar `p` ile işaretlene) ihtiva ete, notlarnı ve diger kollektsiyalarnı ihtiva etmey. Bir kodda eñ çoq 40 klip, "40 / N" haberi ile. QR resimden oqumaq kollektsiyanı kerü yarata; ekinci oquv dublikat yaratmay, yabancı QR ve yaramaz qullanıcı adları (meselâ, `__proto__`) reddetile, yaramaz ID'ler itibarğa alınmay.
- **Erişilebilirlik rejimi**: büyükçe metin (+25%), yüksek qontrast, animatsiyasız; tercihler saqlana ve `.fff.json` kopiyasına kire.
- **Fokusnı tutqan oynatıcı**: açılğanda arqa fon faalsız ola (`inert`), Tab/Shift+Tab oynatıcıdan çıqmay, Home/End/oqlar yürüte, Esc yapa ve fokus oynatıcı açılğan kadrğa qayta.
- **Kit**: Şeffaflıq ve `.fff.json` kopiyası (kollektsiyalar), `core, label, bundle, qr`.
- **Tiller ve tercimeler**: Yañı metinler ilâvenin 8 tilinde bar (RO, EN, FR, IT, ES, PT, DE, HU). FR/IT/ES/PT/DE/HU tercimeleri avtomatik ve **ana tilli söylevciler tarafından tekşerilmegen**; kit diyalogı 8 tillidir.

## Qullanıcı rehberi

1. Tilni RO / EN / FR / IT / ES / PT / DE / HU töymelerinden saylañ.
2. Klipler tapmaq isteseñiz, profil saasına "@author" yazıñ ve "Profilni aç ↗" töymesine basıñ; profil TikTok'ta, ayrı sekmede açıla.
3. Klipniñ bağlantısını kopiyalañ, "TikTok klipine bağlantı" saasına yapıştırıñ ve "Ekle"ge basıñ.
4. Klip müellifniñ kollektsiyasında peyda ola; onıñ astına not yazabilirsiñiz (Enter tasdıqlay).
5. Klipni oynatıcıda açmaq içün üstüne basıñ; ‹ › ile yaki klaviatura oqları ile yürirsiñiz, ✕ yaki Escape ile yaparsıñız.
6. Süzmek içün "Kollektsiyalarda qıdır"nı qullanıñ.
7. "Eksport et (JSON)" kollektsiyanı faylğa saqlay; "Import et" onı kerü yükley; "Episini sil" kollektsiyanı boşata.

## Mahremiyet ve ağ

- "Sıñırsız" kit (`fff-kit`, `core, label, bundle, qr` modulleri) `index.html` içine yapıştırılğan: ağ talaplarını yapmay. "Şeffaflıq" diyalogı (versiyağa basıñ) bildirilgen ağnı (0 haricî talap), `localStorage` açarlarını, faylnıñ SHA-256'sını köstere ve `.fff.json` zapas kopiyasını teklif ete (ihtiyariy parol ile şifrelengen, AES-GCM). QR kodlar yerli yaratıla ve oqula; oqumaq yalnız qullanıcı sayğan resimden yapıla, kamerasız.

- Yerli: kollektsiya (bağlantılar ve notlar) brauzerniñ `localStorage`'ında, `cadraj.collection` açarı ile saqlana. Hesap ve ilâvenin öz serveri yoq; tekşerilgen kodda `fetch` çağırmaları yoq.
- Ağ: ilâve tamamen offlayn degil (ağsız körüniş añlatıcı haber köstere). Klip körülgende resmiy oynatıcı `https://www.tiktok.com/player/v1/<id>` `sandbox`lı iframe içinde yüklene, şuña köre TikTok talapnı ala (ve öz cookie'lerini/siyasetini tatbiq etebilir). Profil töymesi ve klip bağlantıları `www.tiktok.com`nı aça. Kodda diger üçünci taraf hostlar yoq.
- İlâvenin ayaq yazısı endi açıq ayta: "hesap yoq · telemetriya yoq · öz serveri yoq · klipni oynatmaq TikTok oynatıcısını yükley" ("telemetriya yoq" iddiası ilâvenin özüne ait, iframe'deki TikTok oynatıcısına degil).
- Ticaret markaları: TikTok — onıñ sahibiniñ ticaret markası, tasvirleyici olaraq qullanıla (ilâve TikTok ile bağlı degil).

## Yerlide / offlayn çalıştırmaq

`index.html` yükletip brauzerde açıñ. Kollektsiya ve interfeys yerlide çalışa; klipler oynatmaq ve profillerni açmaq içün internet kerek.

## Litsenziya

İlâvenin kodu ve yapısı içün MIT — `LICENSE` faylına baqıñ. Faylğa kirgen üçünci taraf kitaphaneleri öz litsenziyalarını saqlay.

## Tarih / Deñişiklikler jurnalı

- 2.2.0 — 2026-10-27: "Bağlantılarnı kopiyala"da ihtiyariy "notlar ile"; notlarnıñ JSON/Markdown/CSV'de olğanını tasdıqlağan sınav (`tests/copy-notes.test.mjs`). Evelki: v2.1.0.
- 2.1.0 — 2026-10-27: notlar + Markdown/CSV eksport, "malümat ve TikTok" paneli, uzunçı tasvir, vaziyet/offlayn satırları, `CHANGELOG.md`. Evelki: v2.0.0.

- 1.2.6 — 2026-10-23: Saqlav açarları endi ilâve öneki ile (`cadraj.collection`); bar olğan malümat (saqlanğan kollektsiya) açılğanda avtomatik köçürile, eski `.fff.json` kopiyaları ise yine import etilebile. fff-kit 1.2.0: önekisiz saqlav tüzetildi
- 1.2.4 — 2026-10-22: fff-kit 1.1.4: tuqunuv nişanları ve eñ az metin ölçüsi
- 1.2.3 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iteratsiya, clickjacking'ge qarşı qorçalav
- 1.2.1 — 2026-10-22: **tüzetme**: Macar tilli interfeys tamamlandı (QR kod satırları ve erişilebilirlik paneli, oynatıcı tuşları ipucı ile bile).
- 1.1.0 — 2026-10-14: kollektsiyalar içün QR kod, erişilebilirlik rejimi, fokusnı tutqan oynatıcı, "sıñırsız" kit. Sınavlar: `tests/fff-r8.test.mjs`.

### 1.2.2 — 2026-10-22
- Bloklayıcı alert()/confirm() qutuları deñiştirildi: import hataları saifeniñ vaziyet satırında peyda ola, silmek/temizlemek tasdıqları tercime etilgen erişilebilir diyalog qullana.
- Büyükçe tuqunuv nişanları (til deñiştirici ve kiçik töymeler eñ az 32–36 px).
- Mobil: 12 px'ten küçük metin yoq ve tuqunuv nişanları eñ az 24 px (WCAG 2.5.8).

### 1.0.0 — 2026-10-12
- Versiya ve soñki yañartma sanesi ilâvede kösterile (ayaq yazısı, 7 tilde).

### 2026 senesi 11 oktyabr (7-nci devir)
- Tüzetildi: profilni offlayn açmaq endi brauzerniñ hata saifesi yerine ilâvede haber köstere (7 tilde).
- Yañı: kadr başına "körüldi" nişanı, saifede sayğıç ve "Yalnız körülmegen kadrlar" süzgeci (saqlanğan/eksport etilgen kollektsiyada yañı `seen` açarı).

### 2026 senesi 11 oktyabr (6-ncı devir)
- Eklendi: toplu bağlantı ekleme, "Bağlantılarnı kopiyala" töymesi, basma üslübi, 7 tilde yañı haberler.
- Emniyet: `script-src` heş boyunca CSP (skriptler içün `'unsafe-inline'` yoq).

### 2026 senesi 11 oktyabr
- Eklendi: TikTok oynatıcı iframe'inde `sandbox` atributı ve CSP siyaseti (frame-src yalnız `www.tiktok.com`, connect-src yoq).
- Eklendi: brauzer offlayn olğanda körünişte (boş kadr yerine) açıq haber, 7 tilniñ episinde.
- Tüzetildi: saife mazmunı endi `<main>` içine alındı (1280 ve 360 px'te 0 axe-core bozuv).

## Müellif

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Hulâsa

Cadraj — bağlantı ile qolnen ekleñgen, müellif boyunca topalanğan ve TikTok'nıñ resmiy ornaştırılğan oynatıcısı ile oynatılğan TikTok klipleriniñ şahsiy kontakt saifesini yaratmaq içün bir faylnıñ HTML aracı; notlar, qıdırma, lightbox, toplu bağlantı yapıştırma, bütün bağlantılarnı kopiyalav ve JSON eksport/import ile. Malümat localStorage'da qala; oynatuv iframe içinde tiktok.com yükley, onıñ içün internet kerek. 8 interfeys tili. Profillerni qazımay ve video yükletmey.

## Denetim

Denetim: 2026-10-10 — tekşerildi: 0 JS hatası, 0 ağır/tenqıdiy axe meselesi; yegane haricî trafik resmiy oynatıcı iframe'i `tiktok.com/player/v1/<id>` (ID `\d{5,25}` tekşerüvinden keçe, JSON import temizlene, metinler `textContent` ile eklene). Ayaq yazısındaki "hesap yoq · telemetriya yoq · server yoq" ilâveye ait; TikTok klipi oynatılğanda TikTok IP adresini ve klip ID'sini ala (ilâve bunı "Malümat" panelinde ayta). İlâve TikTok ile bağlı degil; TikTok'nıñ ornaştırmaq şartlarına uyuv qullanıcınıñ mesuliyetinde qala.
