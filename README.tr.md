# Cadraj

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.3.3 · **Son güncelleme:** 2026-11-22

**Durum:** kararlı · **Çevrimdışı:** koleksiyon, notlar ve dışa aktarmalar çevrimdışı çalışır; klipleri oynatmak ve profilleri açmak için internet gerekir (resmî TikTok oynatıcısı ve www.tiktok.com).

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Cadraj — TikTok için, hesapsız: elle eklenen TikTok klipleri için kişisel bir "kontakt sayfası".

**Canlı:** https://chiuta.github.io/Cadraj/

![Ekran görüntüsü](screenshot.en.png)

## Nedir

Cadraj, bir yazarın TikTok kliplerine ait bağlantıları elle eklediğiniz tek HTML dosyalık bir uygulamadır; uygulama bunları koleksiyonlar hâlinde gruplar (her yazar için bir tane) ve TikTok'un resmî gömülü oynatıcısıyla gösterir; hesap ve algoritmik akış yoktur. Uygulama yapmadıklarını açıkça belirtir: bir profilin kliplerini otomatik olarak listelemez, TikTok'un korumalarını aşmaz ve video dosyalarını indirmez.

## Özellikler

- Bağlantıyla klip ekleme (`https://www.tiktok.com/@author/video/...`), durum iletisiyle birlikte; aynı anda birkaç bağlantı yapıştırabilirsiniz (boşluk, virgül veya yeni satırla ayrılmış) — özet kaç tanesinin eklendiğini, kaç tanesinin koleksiyonda zaten bulunduğunu ve kaç tanesinin yok sayıldığını belirtir.
- "Bağlantıları kopyala": koleksiyondaki tüm bağlantılar, her satırda bir tane, panoya.
- Yazdırma stili: yalnızca koleksiyon listesi yazdırılır.
- Yazara göre koleksiyonlar, her klip için bir metin notuyla.
- Bir TikTok profilini yeni sekmede açma ("@author" alanı, "Profili aç ↗" düğmesi); çevrimdışıyken tarayıcının hata sayfası yerine açıklayıcı bir ileti görünür.
- Koleksiyonlarda arama (yazara veya notlardaki sözcüklere göre) ve "Yalnızca görülmemiş kareler" süzgeci.
- Her karede "Görüldü" işareti (○/✓ düğmesi; kareyi oynatıcıda açtığınızda otomatik olarak işaretlenir), sayfada "N görüldü" sayacıyla; koleksiyonda ve JSON dışa aktarmada saklanır.
- ‹ / › gezintisi, Sol ok / Sağ ok tuşları ve kapatmak için Escape ile büyütülmüş görünüm (ışık kutusu).
- Koleksiyonun JSON dosyası olarak dışa ve içe aktarılması; "Tümünü sil".
- 8 dilde arayüz: RO, EN, FR, IT, ES, PT, DE, HU.
- **İzleme defterleri (2.0.0):** bir analiz kartı (yazar, bildirilen tarih, kimlikten hesaplanan tarih, kaynak, özet), bir doğrulama denetim listesi (ters arama, bağlam, tarih) ve kliptaki saniyeye bağlı alıntılarla tematik klip koleksiyonları; frontmatter'lı Markdown dışa aktarma/kopyalama. Oynatıcıda bir "hızlı alıntı" (saniye elle yazılır; "geçerli saniyeyi kullan" ve "saniyeye atla" TikTok oynatıcı iletilerine dayanır, elinden geldiğince, canlı oynatıcıya karşı sınanmadı). Aynı klip iki koleksiyonda bulunamaz (anahtar = kimlik).
- **Notlar ve dışa aktarma (2.1.0):** her klip en çok 140 karakterlik bir not tutar (oynatıcıda da gösterilir). Yeni düğmeler: "Notları dışa aktar (Markdown)" (yazara göre: bağlantı, ✓ görüldü/○ görülmedi, eklenme tarihi, not; frontmatter'lı) ve "Dışa aktar (CSV)" (`user,id,kind,url,note,seen,added`; elektronik tablolar için BOM'lu UTF-8, `= + - @` ile başlayan hücreler formül enjeksiyonuna karşı etkisizleştirilir). Her iki dosya da yereldir; hiçbir yere hiçbir şey gönderilmez.
- **Her veri dışa aktarmasında notlar (2.2.0'da doğrulandı):** JSON, Markdown ve CSV her klibin notunu zaten taşıyordu; 2.2.0 açık bir sınama ve "Bağlantıları kopyala"nın yanına isteğe bağlı bir **"notlarla"** onay kutusu ekler: işaretlendiğinde kopyalanan her satır `bağlantı<TAB>not` biçimindedir (birden çok boşluk veya satır sonu içeren notlar tek satıra indirilir; notsuz klipler düz bağlantı olarak kalır). QR kodu tasarım gereği yine **not taşımaz** (boyut ve gizlilik). Etiket 8 dilde (FR/IT/ES/PT/DE/HU makine çevirisi). 140 karakter sınırı değişmedi.
- **Veriler ve TikTok (2.1.0):** yeni bir "Verilerinize ne olur ve TikTok neyi öğrenir" paneli, tarayıcıda nelerin kaldığını, bir kare oynatıldığında TikTok'un nelerin eriştiğini (IP adresi, olağan tarayıcı verileri, klip tanımlayıcısı, genellikle barındıran sitenin adresi; kendi çerezlerini kullanabilir ve aynı tarayıcıda TikTok'ta oturum açmışsanız sizi tanıyabilir) ve nelerin ulaşmadığını (notlar, koleksiyonlar, işaretler, diğer klipler) açıkça belirtir. Yeni metinlerin FR/IT/ES/PT/DE/HU çevirileri otomatiktir ve **ana dili konuşanlarca doğrulanmamıştır**.

## Yeni özellikler (v1.1.0)

- **Bir koleksiyon için QR kodu**: yalnızca kullanıcı adını ve kare kimliklerini (fotoğraflar `p` ile işaretlenir) içerir; notları ve diğer koleksiyonları içermez. Tek kodda en çok 40 klip, "40 / N" iletisiyle. Bir QR görüntüsünden okuma koleksiyonu yeniden oluşturur; ikinci okuma kopya oluşturmaz, yabancı bir QR ve geçersiz kullanıcı adları (ör. `__proto__`) reddedilir, geçersiz kimlikler yok sayılır.
- **Erişilebilirlik kipi**: daha büyük metin (+%25), yüksek karşıtlık, animasyonsuz; tercihler saklanır ve `.fff.json` kopyasına dâhil edilir.
- **Odağı tutan oynatıcı**: açılışta arka plan etkisizleşir (`inert`), Tab/Shift+Tab oynatıcıdan çıkmaz, Home/End/oklar gezinir, Esc kapatır ve odak, oynatıcının açıldığı kareye döner.
- **Takım**: Şeffaflık ve `.fff.json` kopyası (koleksiyonlar), `core, label, bundle, qr`.
- **Diller ve çeviriler**: Yeni metinler uygulamanın 8 dilinde mevcuttur (RO, EN, FR, IT, ES, PT, DE, HU). FR/IT/ES/PT/DE/HU çevirileri otomatiktir ve **ana dili konuşanlarca doğrulanmamıştır**; takım iletişim kutusu 8 dillidir.

## Kullanım kılavuzu

1. Dili RO / EN / FR / IT / ES / PT / DE / HU düğmelerinden seçin.
2. Klip bulmak istiyorsanız profil alanına "@author" yazın ve "Profili aç ↗" düğmesine basın; profil TikTok'ta, ayrı bir sekmede açılır.
3. Bir klibin bağlantısını kopyalayın, "TikTok klibine bağlantı" alanına yapıştırın ve "Ekle"ye basın.
4. Klip yazarın koleksiyonunda görünür; altına bir not yazabilirsiniz (Enter onaylar).
5. Bir klibi oynatıcıda açmak için üzerine tıklayın; ‹ › ile veya klavye okları ile gezinirsiniz, ✕ veya Escape ile kapatırsınız.
6. Süzmek için "Koleksiyonlarda ara"yı kullanın.
7. "Dışa aktar (JSON)" koleksiyonu bir dosyaya kaydeder; "İçe aktar" geri yükler; "Tümünü sil" koleksiyonu boşaltır.

## Gizlilik ve ağ

- "Sınırsız" takım (`fff-kit`, modüller `core, label, bundle, qr`) `index.html` içine yapıştırılmıştır: ağ istekleri yapmaz. "Şeffaflık" iletişim kutusu (sürüme tıklayın) bildirilen ağı (0 harici istek), `localStorage` anahtarlarını, dosyanın SHA-256 değerini gösterir ve bir `.fff.json` yedek kopyası sunar (isteğe bağlı olarak parolayla şifrelenmiş, AES-GCM). QR kodları yerel olarak üretilir ve okunur; okuma yalnızca kullanıcının seçtiği bir görüntüden yapılır, kamera kullanılmaz.

- Yerel: koleksiyon (bağlantılar ve notlar) tarayıcının `localStorage` alanında, `cadraj.collection` anahtarıyla saklanır. Hesap ve uygulamanın kendi sunucusu yoktur; denetlenen kodda `fetch` çağrısı yoktur.
- Ağ: uygulama tamamen çevrimdışı değildir (ağ yokken görünüm açıklayıcı bir ileti gösterir). Bir klip görüntülendiğinde resmî oynatıcı `https://www.tiktok.com/player/v1/<id>`, `sandbox`'lı bir iframe içinde yüklenir; böylece TikTok isteği alır (ve kendi çerezlerini/ilkelerini uygulayabilir). Profil düğmesi ve kliplerin bağlantıları `www.tiktok.com` adresini açar. Kodda başka üçüncü taraf ana makine yoktur.
- Uygulamanın alt bilgisi artık açıkça şunu belirtir: "hesap yok · telemetri yok · kendi sunucusu yok · bir klibi oynatmak TikTok oynatıcısını yükler" ("telemetri yok" iddiası uygulamanın kendisiyle ilgilidir, iframe içindeki TikTok oynatıcısıyla değil).
- Ticari markalar: TikTok, sahibinin ticari markasıdır ve betimleyici olarak kullanılmıştır (uygulamanın TikTok ile bir bağlantısı yoktur).

## Yerel / çevrimdışı çalıştırma

`index.html` dosyasını indirin ve bir tarayıcıda açın. Koleksiyon ve arayüz yerel olarak çalışır; klipleri oynatmak ve profilleri açmak için internet gerekir.

## Lisans

Uygulamanın kodu ve yapısı için MIT — `LICENSE` dosyasına bakın. Dosyaya dâhil edilen üçüncü taraf kitaplıkları kendi lisanslarını korur.

## Geçmiş / Değişiklik günlüğü

- 2.2.0 — 2026-10-27: "Bağlantıları kopyala" içinde isteğe bağlı "notlarla"; notların JSON/Markdown/CSV içinde olduğunu doğrulayan sınama (`tests/copy-notes.test.mjs`). Önceki: v2.1.0.
- 2.1.0 — 2026-10-27: notlar + Markdown/CSV dışa aktarma, "veriler ve TikTok" paneli, daha uzun açıklama, durum/çevrimdışı satırları, `CHANGELOG.md`. Önceki: v2.0.0.

- 1.2.6 — 2026-10-23: Depolama anahtarları artık uygulama önekini taşır (`cadraj.collection`); mevcut veriler (kaydedilmiş koleksiyon) açılışta otomatik olarak taşınır ve eski `.fff.json` kopyaları hâlâ içe aktarılabilir. fff-kit 1.2.0: önekisiz depolama düzeltildi
- 1.2.4 — 2026-10-22: fff-kit 1.1.4: dokunma hedefleri ve en küçük metin boyutu
- 1.2.3 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600.000 yineleme, tıklama kaçırma (clickjacking) koruması
- 1.2.1 — 2026-10-22: **düzeltme**: Macarca arayüz tamamlandı (QR kodu dizgeleri ve erişilebilirlik paneli, oynatıcı tuşları ipucu dâhil).
- 1.1.0 — 2026-10-14: koleksiyonlar için QR kodu, erişilebilirlik kipi, odağı tutan oynatıcı, "sınırsız" takım. Sınamalar: `tests/fff-r8.test.mjs`.

### 1.2.2 — 2026-10-22
- Engelleyen alert()/confirm() kutuları değiştirildi: içe aktarma hataları sayfanın durum satırında görünür, silme/temizleme onayları çevrilmiş erişilebilir bir iletişim kutusu kullanır.
- Daha büyük dokunma hedefleri (dil değiştirici ve küçük düğmeler en az 32–36 px).
- Mobil: 12 px altında metin yok ve dokunma hedefleri en az 24 px (WCAG 2.5.8).

### 1.0.0 — 2026-10-12
- Sürüm ve son güncelleme tarihi uygulamada gösterilir (alt bilgi, 7 dilde).

### 11 Ekim 2026 (tur 7)
- Düzeltildi: bir profili çevrimdışı açmak artık tarayıcının hata sayfası yerine uygulamada bir ileti gösterir (7 dilde).
- Yeni: kare başına "görüldü" işareti, sayfada sayaç ve "Yalnızca görülmemiş kareler" süzgeci (kaydedilen/dışa aktarılan koleksiyonda yeni `seen` anahtarı).

### 11 Ekim 2026 (tur 6)
- Eklendi: toplu bağlantı ekleme, "Bağlantıları kopyala" düğmesi, yazdırma stili, 7 dilde yeni iletiler.
- Güvenlik: `script-src` özetle (hash) belirlenen CSP (betikler için `'unsafe-inline'` yok).

### 11 Ekim 2026
- Eklendi: TikTok oynatıcı iframe'inde `sandbox` özniteliği ve CSP ilkesi (frame-src yalnızca `www.tiktok.com`, connect-src yok).
- Eklendi: tarayıcı çevrimdışıyken görünümde (boş bir çerçeve yerine) açık bir ileti, 7 dilin tümünde.
- Düzeltildi: sayfa içeriği artık `<main>` içine alınmıştır (1280 ve 360 px'de 0 axe-core ihlali).

## Yazar

Alexio — Alexandru-Ionuț Chiuță, iletişim: alexio@trom.tf

## Özet

Cadraj, bağlantıyla elle eklediğiniz, yazara göre gruplanmış ve TikTok'un resmî gömülü oynatıcısıyla oynatılan TikTok klipleri için; notlar, arama, ışık kutusu, toplu bağlantı yapıştırma, tüm bağlantıları kopyalama ve JSON dışa/içe aktarma ile kişisel bir kontakt sayfası oluşturmaya yarayan tek dosyalık bir HTML aracıdır. Veriler localStorage içinde kalır; oynatma bir iframe içinde tiktok.com'u yüklediği için internet gerektirir. 8 arayüz dili. Profilleri kazımaz ve video indirmez.

## Denetim

Denetim: 2026-10-10 — doğrulandı: 0 JS hatası, 0 ciddi/kritik axe sorunu; tek harici trafik resmî oynatıcı iframe'i `tiktok.com/player/v1/<id>` (kimlik `\d{5,25}` doğrulamasından geçer, JSON içe aktarma temizlenir, metinler `textContent` ile eklenir). Alt bilgideki "hesap yok · telemetri yok · sunucu yok" ifadesi uygulamayı ifade eder; bir TikTok klibi oynatıldığında TikTok IP adresini ve klip kimliğini alır (uygulama bunu "Bilgi" panelinde belirtir). Uygulamanın TikTok ile bir bağlantısı yoktur; TikTok'un gömme koşullarına uyum kullanıcının sorumluluğunda kalır.
