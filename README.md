# Dynamika pacjentów w ośrodkach

Statyczne narzędzie (HTML + JS, bez serwera) serwisu [programylekowe.info.pl](https://programylekowe.info.pl/), dostępne pod adresem `/dynamika/`.

Dla wybranego programu lekowego i kwartału pokazuje, jak zmieniła się liczba pacjentów na terapii w każdym ośrodku względem poprzedniego kwartału:

- wykres słupkowy: jeden słupek na ośrodek, złożony ze zmian na poszczególnych lekach (przyrost w górę, spadek w dół), z zaznaczoną zmianą netto; 10 ośrodków na raz z przewijaniem do kolejnych;
- filtry: program lekowy, produkt / substancja (domyślnie wszystkie leki programu), kwartał (domyślnie ostatni dostępny), opcjonalnie województwo, kolejność ośrodków;
- pełna lista ośrodków pod wykresem (kliknięcie wiersza przenosi do niego wykres);
- eksport pełnej listy do Excela (zmiana dla każdego leku osobno albo dla wybranego produktu, arkusz z opisem wyboru);
- układ na telefony: filtry w kolumnie, lista ośrodków jako karty, szczegóły słupka po dotknięciu.

## Dane

Narzędzie nie ma własnej kopii danych. Korzysta z pliku `data.json` z repozytorium [`tfbaranski/PL-dashboard`](https://github.com/tfbaranski/PL-dashboard) („Pacjenci i wydatki NFZ”), który w serwisie leży pod `/pacjenci/data.json`. Używane są kwartalne liczby pacjentów per ośrodek × program × substancja (`qrec`), skalibrowane do sprawozdań NFZ; metodologia jest opisana w narzędziu „Pacjenci i wydatki NFZ”.

Wygląd (kolory, czcionki IBM Plex, pasek nagłówka) pochodzi ze wspólnego pliku `assets/theme.css` serwisu.

## Struktura

| Ścieżka | Zawartość |
|---|---|
| `index.html` | narzędzie |
| `vendor/xlsx.full.min.js` | SheetJS (licencja Apache 2.0), zapis plików Excel |

## Publikacja

Serwis składa repozytorium `tfbaranski/przegladarka-programow-lekowych` (`scripts/build_site.sh`), które kopiuje to repozytorium do `/dynamika/`. Nowa wersja pojawia się po najbliższym przebudowaniu serwisu (codziennie ok. 6:40 albo ręcznie: Actions → Run workflow w tamtym repozytorium).

## Uruchomienie lokalne

Ułóż katalogi tak jak w serwisie i uruchom serwer w katalogu nadrzędnym:

```
serwis/
  assets/theme.css        # z przegladarka-programow-lekowych
  pacjenci/data.json      # z PL-dashboard
  dynamika/               # to repozytorium
```

```
python3 -m http.server 8000   # http://localhost:8000/dynamika/
```

Gdy `../pacjenci/data.json` nie istnieje, strona próbuje wczytać `data.json` z własnego katalogu.
