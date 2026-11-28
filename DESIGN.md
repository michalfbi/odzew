# Odzew: kierunek projektowy

Strona odzew.tech. Ten plik jest źródłem prawdy dla wyglądu: kod używa nazw z tego pliku (zmienne CSS w `src/index.src.html`), nigdy gołych wartości.

Kierunek nie powstał z porównania z bazą prawdziwych stron (narzędzie UXKIN nie jest podłączone). Wynika z marki i z tematu. Zostają: logo, żółty i grafit marki oraz cała treść.

## Pomysł: „Stoper”

Logo Odzewu to stoper w dymku rozmowy, a produkt sprzedaje jedną rzecz: czas odpowiedzi. Strona ma wyglądać jak plakat firmy, która się nie spóźnia.

- **Motyw przewodni: tarcza stopera z logo.** Powiększona tarcza leży w tle pierwszego ekranu i sekcji audytu, wraca też w monogramie. Na pierwszym ekranie wskazówka robi jeden obrót przy wczytaniu. To jedyny efekt popisowy.
- **Typografia plakatowa.** Nagłówki wąskim, ciężkim krojem i wersalikami, w skali od 40 do 92 px. Numer telefonu, ceny i liczby są największymi elementami swoich sekcji.
- **Naklejki zamiast kart.** Obiekty mają ramę 2 px, twardy cień bez rozmycia i lekki obrót (1–2°). Nakładają się na siebie.
- **Tła z głębią.** Żółty, grafit i beton mają drobny raster i plamę światła. Bez płaskich plam, bez miękkich szarych cieni, bez szkła.
- **Produkt narysowany w kodzie.** Rozmowa, SMS, wpis w lejku i raport to elementy HTML. Bez zdjęć stockowych i emoji.

Rytm sekcji: plakat (pierwszy ekran) → schody w dół (problem) → numer na całą szerokość (przetestuj) → film i sześć obrysowanych cyfr (jak to działa) → dwa panele (kalkulator) → naklejka polecanego pakietu (cennik) → monogram (kto) → lista (pytania) → plakat z formularzem (audyt) → hasło na całą szerokość (stopka).

## Kolory

| Nazwa | Wartość | Rola |
| --- | --- | --- |
| `--sygnal` | `#FFC21A` | Kolor dominujący. Tło pierwszego ekranu i audytu, pakiet polecany, podkreślenie liczb, akcenty na graficie. Nigdy jako tekst na białym. |
| `--sygnal-2` | `#FFDB6E` | Plama światła na żółtym. |
| `--sygnal-3` | `#F2B100` | Raster i tarcza stopera na żółtym (ton w ton). |
| `--sygnal-cien` | `#C99400` | Twardy cień obiektów leżących na żółtym. |
| `--sygnal-jasny` | `#FFF1C2` | Tło aktywnego pola formularza. |
| `--grafit` | `#16181B` | Akcent. Tekst, ramy, przycisk główny, ciemne sekcje. |
| `--grafit-2`, `--grafit-3` | `#22252A`, `#3A3F46` | Powierzchnie i linie na ciemnym tle. |
| `--noc` | `#0B0C0E` | Twardy cień na ciemnym tle. |
| `--papier`, `--beton`, `--linia` | `#FFFFFF`, `#F2F3F0`, `#D9DCD6` | Tła neutralne i ciche linie. |
| `--stal` | `#565B62` | Tekst drugiego planu na jasnym (6,8:1). Nie na żółtym. |
| `--mgla`, `--popiol` | `#C6CACF`, `#9CA2A9` | Tekst drugiego planu i podpisy na graficie (10,8:1 i 6,9:1). |
| `--alarm` | `#B92D1C` | Utracone zlecenie, błędy formularza. Biały tekst na nim ma 6,1:1. |
| `--ok` | `#1B6B36` | Potwierdzenia. |

Zasady: na żółtym tylko grafit. Tekst zawsze co najmniej 4,5:1.

## Typografia

Dwie rodziny z Google Fonts, serwowane z własnego serwera (`/czcionki/`, pliki zmienne, razem ok. 105 kB):

- **Big Shoulders Display** (`--naglowki`): nagłówki, liczby, ceny, godziny. Wywodzi się z szyldów i tablic, pasuje do firm montażowych.
- **Instrument Sans** (`--kroj`): tekst, przyciski, formularz.

| Nazwa | Rozmiar / interlinia | Styl | Użycie |
| --- | --- | --- | --- |
| `--t-h1` | `clamp(2.5rem, 0.4rem + 7vw, 5.75rem)` / 0,92 | 900, wersaliki | Jeden nagłówek na stronie |
| `--t-h2` | `clamp(2.5rem, 1.3rem + 4.6vw, 5.25rem)` / 0,92 | 900, wersaliki | Nagłówki sekcji (w wąskich kolumnach do 4,25rem) |
| `--t-h3` | `1.75rem` / 1,02 | 800 | Nagłówki w sekcjach |
| `--t-lead` | `clamp(1.125rem, 1rem + 0.55vw, 1.375rem)` / 1,5 | 400–500 | Pierwszy akapit sekcji |
| `--t-tekst` | `1.0625rem` (telefon `1rem`) / 1,6 | 400 | Tekst |
| `--t-maly`, `--t-mini` | `0.9375rem`, `0.875rem` | 400–600 | Opisy, podpisy. 14 px to najmniejszy tekst |

Wersaliki ustawia CSS, w kodzie tekst zostaje zwykły. Cyfry popisowe (kroki, wskazówki) mają sam obrys.

Polska typografia: skrypt `src/zbuduj.py` sam wstawia twarde spacje po „w”, „z”, „i”, „a”, „o”, „u” oraz między liczbą a jednostką.

## Odstępy, kształt, głębia

- Skala odstępów: 4, 8, 12, 16, 24, 32, 48, 64, 96 px. Kolumna 1160 px, margines `clamp(20px, 4vw, 40px)`, sekcja `clamp(48px, 7vw, 96px)`.
- Promienie: `--r-1` 10 px (pola), `--r-2` 18 px (karty), `--r-3` 28 px (panele), pigułka (przyciski, nagłówek strony).
- Rama `2px solid var(--grafit)`. Cień twardy, 4–12 px, kolor z `--cien` zależnie od tła.
- Obroty tylko na obiektach popisowych: scena, film, raport, pakiet polecany, monogram. Na telefonie mniejsze albo wyłączone.

## Komponenty

- **Nagłówek strony**: biała pływająca belka w kształcie pigułki, przyklejona u góry. Po przewinięciu lekko maleje. Na telefonie menu rozwija się pod belką.
- **Przycisk główny**: grafitowa pigułka z twardym cieniem. Najechanie: unosi się o 2 px. Wciśnięcie: wciska się w cień. Na graficie żółty.
- **Przycisk drugi**: biały z ramą; wersja telefoniczna ma podpis i numer krojem nagłówków.
- **Scena** (pierwszy ekran): trzy naklejki z godzinami na metkach: rozmowa, SMS, wpis w lejku.
- **Schody** (problem): cztery karty, każda niżej od poprzedniej; ostatnia w `--alarm`.
- **Numer** (przetestuj): na całą szerokość kolumny, w ramie z dwóch linii.
- **Zapis rozmowy**: dymki; asystent z lewej, klient z prawej.
- **Szyna kroków**: sześć obrysowanych cyfr na wspólnej linii.
- **Plan cenowy**: dwa spokojne i jeden polecany (żółty, obrócony, z naklejką).
- **Akordeon pytań**: strzałka w kwadracie po prawej; treść dochodzi przez przenikanie.
- **Suwak**: obszar dotyku 44 px, tor 10 px, uchwyt 32 px.
- **Pole formularza**: 54 px, rama 2 px, aktywne ma żółtawe tło i obrys; błąd pod polem.

## Ruch

- Animowane są tylko `transform` i `opacity`. Rozwijanie zmienia układ od razu, a treść dochodzi przenikaniem.
- Wejście: jedna sekwencja na pierwszym ekranie (belka, nagłówek, tekst, przyciski, scena), gotowa w niecałą sekundę. Włącza ją klasa `start` dodawana w nagłówku strony.
- Efekt popisowy: obrót wskazówki stopera, raz.
- Przewijanie: sekcje pojawiają się raz (0,6 s), listy po kolei.
- Mikrointerakcje: przyciski, uchwyt suwaka, pytania, numer telefonu, cyfry kroków.
- Telefon: krótsza droga i czas, bez opóźnień.
- `prefers-reduced-motion: reduce` wyłącza wszystko. Bez JavaScriptu cała treść jest widoczna. Strona nie przejmuje przewijania. Żadnych bibliotek.

## Słownik

- Produkt: **wirtualny asystent** (nie „sekretarka”, nie „automat”, nie „bot”).
- Asystent na linii Odzewu: **Kamil**, rodzaj męski.
- „Sekretarka”, „Sekretarka + Zapytania”, „Biuro” to wyłącznie nazwy pakietów w cenniku.
- Zwracamy się na „Ty”, wielką literą.
