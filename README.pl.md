# Cadraj

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.3.3 · **Ostatnia aktualizacja:** 22 listopada 2026

**Status:** stabilna · **Offline:** kolekcja, notatki i eksporty działają offline; odtwarzanie klipów i otwieranie profili wymagają internetu (oficjalny odtwarzacz TikToka i www.tiktok.com).

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Cadraj — dla TikToka, bez konta: osobista „karta kontaktowa” klipów TikToka dodawanych ręcznie.

**Na żywo:** https://chiuta.github.io/Cadraj/

![Zrzut ekranu](screenshot.en.png)

## Czym jest

Cadraj to aplikacja w jednym pliku HTML, w której ręcznie dodajesz linki do klipów danego autora z TikToka, a aplikacja grupuje je w kolekcje (po jednej na autora) i wyświetla za pomocą oficjalnego odtwarzacza osadzonego TikToka, bez konta i bez algorytmicznego kanału. Aplikacja wprost wskazuje, czego nie robi: nie wyświetla automatycznie listy klipów z profilu, nie omija zabezpieczeń TikToka i nie pobiera plików wideo.

## Funkcje

- Dodawanie klipu przez link (`https://www.tiktok.com/@author/video/...`), z komunikatem o stanie; można wkleić kilka linków naraz (oddzielonych spacją, przecinkiem lub nową linią) — podsumowanie mówi, ile dodano, ile już było w kolekcji i ile zignorowano.
- „Kopiuj linki”: wszystkie linki z kolekcji, po jednym w wierszu, do schowka.
- Styl wydruku: drukowana jest tylko lista kolekcji.
- Kolekcje według autorów, z notatką tekstową do każdego klipu.
- Otwieranie profilu TikTok w nowej karcie (pole „@author”, przycisk „Otwórz profil ↗”); offline zamiast strony błędu przeglądarki pojawia się komunikat wyjaśniający.
- Wyszukiwanie w kolekcjach (według autora lub słów w notatkach) oraz filtr „Tylko nieobejrzane kadry”.
- Znacznik „Obejrzane” przy każdym kadrze (przycisk ○/✓; zaznaczany automatycznie po otwarciu kadru w odtwarzaczu), z licznikiem „N obejrzanych” na karcie; jest zachowywany w kolekcji i w eksporcie JSON.
- Widok powiększony (lightbox) z nawigacją ‹ / ›, klawiszami Strzałka w lewo / Strzałka w prawo oraz Escape do zamknięcia.
- Eksport i import kolekcji jako plik JSON; „Usuń wszystko”.
- Interfejs w 8 językach: RO, EN, FR, IT, ES, PT, DE, HU.
- **Zeszyty monitoringu (2.0.0):** tematyczne kolekcje klipów z kartą analizy (autor, deklarowana data, data obliczona z ID, źródło, streszczenie), listą kontrolną weryfikacji (wyszukiwanie odwrotne, kontekst, data) oraz cytatami powiązanymi z sekundą klipu; eksport/kopiowanie do Markdown z frontmatter. W odtwarzaczu „szybki cytat” (sekunda wpisywana ręcznie; „użyj bieżącej sekundy” i „przejdź do sekundy” opierają się na komunikatach odtwarzacza TikToka, w miarę możliwości, nie testowane z odtwarzaczem na żywo). Ten sam klip nie może znaleźć się w dwóch kolekcjach (klucz = ID).
- **Notatki i eksport (2.1.0):** każdy klip przechowuje notatkę do 140 znaków (widoczną także w odtwarzaczu). Nowe przyciski: „Eksportuj notatki (Markdown)” (według autora: link, ✓ obejrzane/○ nieobejrzane, data dodania, notatka; z frontmatter) oraz „Eksportuj (CSV)” (`user,id,kind,url,note,seen,added`; UTF-8 z BOM dla arkuszy kalkulacyjnych, komórki zaczynające się od `= + - @` są neutralizowane w celu ochrony przed wstrzyknięciem formuł). Oba są plikami lokalnymi; nic nie jest nigdzie wysyłane.
- **Notatki w każdym eksporcie danych (sprawdzone w 2.2.0):** JSON, Markdown i CSV zawierały już notatkę każdego klipu; wersja 2.2.0 dodaje jawny test oraz opcjonalne pole wyboru **„z notatkami”** obok „Kopiuj linki”: po zaznaczeniu każdy skopiowany wiersz ma postać `link<TAB>notatka` (notatki z wieloma spacjami lub podziałami wierszy są spłaszczane do jednego wiersza; klipy bez notatki pozostają zwykłym linkiem). Kod QR nadal **nie zawiera notatek** — z założenia (rozmiar i prywatność). Etykieta w 8 językach (FR/IT/ES/PT/DE/HU tłumaczone maszynowo). Limit 140 znaków pozostaje bez zmian.
- **Dane i TikTok (2.1.0):** nowy panel „Co dzieje się z Twoimi danymi i czego dowiaduje się TikTok” wyjaśnia, co zostaje w przeglądarce, co otrzymuje TikTok podczas odtwarzania kadru (adres IP, zwykłe dane przeglądarki, identyfikator klipu, zazwyczaj adres strony hostującej; może używać własnych plików cookie i rozpoznać Cię, jeśli jesteś zalogowany w TikToku w tej samej przeglądarce) oraz czego nie otrzymuje (notatek, kolekcji, znaczników, innych klipów). Tłumaczenia nowych tekstów na FR/IT/ES/PT/DE/HU są automatyczne i **nie zostały zweryfikowane przez native speakerów**.

## Nowe funkcje (v1.1.0)

- **Kod QR dla kolekcji**: zawiera tylko nazwę użytkownika i identyfikatory kadrów (zdjęcia oznaczone `p`), bez notatek i bez innych kolekcji. Maksymalnie 40 klipów w jednym kodzie, z komunikatem „40 z N”. Odczyt z obrazu QR odtwarza kolekcję; drugi odczyt nie tworzy duplikatów, obcy QR i nieprawidłowe nazwy użytkowników (np. `__proto__`) są odrzucane, nieprawidłowe identyfikatory ignorowane.
- **Tryb dostępności**: większy tekst (+25%), wysoki kontrast, brak animacji; preferencje są zapamiętywane i wchodzą do kopii `.fff.json`.
- **Odtwarzacz z uwięzionym fokusem**: po otwarciu tło staje się nieaktywne (`inert`), Tab/Shift+Tab nie opuszczają odtwarzacza, Home/End/strzałki nawigują, Esc zamyka, a fokus wraca na kadr, z którego odtwarzacz otwarto.
- **Zestaw (Kit)**: Przejrzystość i kopia `.fff.json` (kolekcje), `core, label, bundle, qr`.
- **Języki i tłumaczenia**: Nowe teksty są w 8 językach aplikacji (RO, EN, FR, IT, ES, PT, DE, HU). Tłumaczenia FR/IT/ES/PT/DE/HU są automatyczne i **nie zostały zweryfikowane przez native speakerów**; okno zestawu ma 8 języków.

## Instrukcja obsługi

1. Wybierz język przyciskami RO / EN / FR / IT / ES / PT / DE / HU.
2. Jeśli chcesz znaleźć klipy, wpisz „@author” w polu profilu i naciśnij „Otwórz profil ↗”; profil otworzy się w TikToku, w osobnej karcie.
3. Skopiuj link do klipu, wklej go w pole „Link do klipu TikTok” i naciśnij „Dodaj”.
4. Klip pojawia się w kolekcji autora; pod nim możesz napisać notatkę (Enter zatwierdza).
5. Kliknij klip, aby otworzyć go w odtwarzaczu; nawigujesz za pomocą ‹ › lub strzałek na klawiaturze, a zamykasz za pomocą ✕ lub Escape.
6. Użyj „Szukaj w kolekcjach”, aby filtrować.
7. „Eksportuj (JSON)” zapisuje kolekcję do pliku; „Importuj” wczytuje ją z powrotem; „Usuń wszystko” opróżnia kolekcję.

## Prywatność i sieć

- Zestaw „bez granic” (`fff-kit`, moduły `core, label, bundle, qr`) jest wklejony do `index.html`: nie wykonuje żadnych żądań sieciowych. Okno „Przejrzystość” (kliknięcie na wersję) pokazuje zadeklarowaną sieć (0 żądań zewnętrznych), klucze `localStorage`, SHA-256 pliku i oferuje kopię zapasową `.fff.json` (opcjonalnie szyfrowaną hasłem, AES-GCM). Kody QR są generowane i odczytywane lokalnie; odczyt odbywa się wyłącznie z obrazu wybranego przez użytkownika, bez aparatu.

- Lokalnie: kolekcja (linki i notatki) jest przechowywana w `localStorage` przeglądarki, pod kluczem `cadraj.collection`. Nie ma konta ani własnego serwera aplikacji; w zbadanym kodzie nie ma wywołań `fetch`.
- Sieć: aplikacja nie jest w pełni offline (bez sieci widok pokazuje komunikat wyjaśniający). Podczas oglądania klipu oficjalny odtwarzacz `https://www.tiktok.com/player/v1/<id>` jest ładowany w iframe z `sandbox`, więc TikTok otrzymuje żądanie (i może stosować własne pliki cookie/zasady). Przycisk profilu i linki do klipów otwierają `www.tiktok.com`. W kodzie nie ma innych zewnętrznych hostów.
- Stopka aplikacji wyraźnie stwierdza teraz: „brak konta · brak telemetrii · brak własnego serwera · odtwarzanie klipu ładuje odtwarzacz TikToka” (twierdzenie „brak telemetrii” dotyczy samej aplikacji, a nie odtwarzacza TikToka w iframe).
- Znaki towarowe: TikTok jest znakiem towarowym swojego właściciela, użytym opisowo (aplikacja nie jest powiązana z TikTokiem).

## Uruchamianie lokalne / offline

Pobierz `index.html` i otwórz go w przeglądarce. Kolekcja i interfejs działają lokalnie; odtwarzanie klipów i otwieranie profili wymagają internetu.

## Licencja

MIT dla kodu i struktury aplikacji — zob. plik `LICENSE`. Wszelkie biblioteki zewnętrzne zawarte w pliku zachowują własne licencje.

## Historia / Dziennik zmian

- 2.2.0 — 2026-10-27: opcjonalne „z notatkami” w „Kopiuj linki”; test, że notatki są w JSON/Markdown/CSV (`tests/copy-notes.test.mjs`). Wcześniej: v2.1.0.
- 2.1.0 — 2026-10-27: notatki + eksport Markdown/CSV, panel „dane i TikTok”, dłuższy opis, linie status/offline, `CHANGELOG.md`. Wcześniej: v2.0.0.

- 1.2.6 — 2026-10-23: Klucze magazynu mają teraz prefiks aplikacji (`cadraj.collection`); istniejące dane (zapisana kolekcja) są automatycznie migrowane przy uruchomieniu, a stare kopie `.fff.json` można nadal importować. fff-kit 1.2.0: naprawiono magazyn bez prefiksu
- 1.2.4 — 2026-10-22: fff-kit 1.1.4: cele dotykowe i minimalny rozmiar tekstu
- 1.2.3 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iteracji, ochrona przed clickjackingiem
- 1.2.1 — 2026-10-22: **poprawka**: uzupełniono interfejs węgierski (teksty kodu QR i panelu dostępności, w tym wskazówka o klawiszach odtwarzacza).
- 1.1.0 — 2026-10-14: kod QR dla kolekcji, tryb dostępności, odtwarzacz z uwięzionym fokusem, zestaw „bez granic”. Testy: `tests/fff-r8.test.mjs`.

### 1.2.2 — 2026-10-22
- Blokujące okna alert()/confirm() zostały zastąpione: błędy importu pojawiają się w wierszu stanu strony, a potwierdzenia usuwania/czyszczenia używają przetłumaczonego, dostępnego okna dialogowego.
- Większe cele dotykowe (przełącznik języka i małe przyciski co najmniej 32–36 px).
- Mobilnie: żadnego tekstu poniżej 12 px i cele dotykowe co najmniej 24 px (WCAG 2.5.8).

### 1.0.0 — 2026-10-12
- Wersja i data ostatniej aktualizacji są wyświetlane w aplikacji (stopka, w 7 językach).

### 11 października 2026 (runda 7)
- Naprawiono: otwarcie profilu offline wyświetla teraz komunikat w aplikacji (7 języków), a nie stronę błędu przeglądarki.
- Nowe: znacznik „obejrzane” dla każdego kadru, licznik na karcie i filtr „Tylko nieobejrzane kadry” (nowy klucz `seen` w zapisanej/eksportowanej kolekcji).

### 11 października 2026 (runda 6)
- Dodano: masowe dodawanie linków, przycisk „Kopiuj linki”, styl wydruku, nowe komunikaty w 7 językach.
- Bezpieczeństwo: CSP z `script-src` według skrótu (bez `'unsafe-inline'` dla skryptów).

### 11 października 2026
- Dodano: atrybut `sandbox` w iframe odtwarzacza TikToka oraz polityka CSP (frame-src tylko `www.tiktok.com`, bez connect-src).
- Dodano: wyraźny komunikat w widoku, gdy przeglądarka jest offline (zamiast pustej ramki), we wszystkich 7 językach.
- Naprawiono: zawartość strony jest teraz opakowana w `<main>` (0 naruszeń axe-core przy 1280 i 360 px).

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Podsumowanie

Cadraj to narzędzie w jednym pliku HTML do budowania osobistej karty kontaktowej klipów TikToka dodawanych ręcznie przez link, pogrupowanych według autorów, odtwarzanych przez oficjalny odtwarzacz osadzony TikToka, z notatkami, wyszukiwaniem, lightboxem, masowym wklejaniem linków, kopiowaniem wszystkich linków oraz eksportem/importem JSON. Dane pozostają w localStorage; odtwarzanie ładuje tiktok.com w iframe, więc wymaga internetu. 8 języków interfejsu. Nie scrapuje profili ani nie pobiera wideo.

## Audyt

Audyt: 2026-10-10 — zweryfikowano: 0 błędów JS, 0 poważnych/krytycznych problemów axe; jedyny ruch zewnętrzny to iframe oficjalnego odtwarzacza `tiktok.com/player/v1/<id>` (ID przechodzi walidację `\d{5,25}`, import JSON jest oczyszczany, teksty są wstawiane przez `textContent`). Stopka „brak konta · brak telemetrii · brak serwera” dotyczy aplikacji; gdy odtwarzany jest klip TikToka, TikTok otrzymuje adres IP i ID klipu (aplikacja informuje o tym w panelu „Info”). Aplikacja nie jest powiązana z TikTokiem; zgodność z warunkami TikToka dotyczącymi osadzania pozostaje odpowiedzialnością użytkownika.
