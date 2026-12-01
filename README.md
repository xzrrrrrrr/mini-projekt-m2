# Przewodnik „Pierwszy projekt na GitHubie”

**Autor:** Deividas Dirma  
**Mini-projekt:** ASD1-M2-12 · Algorytmy i struktury danych I

Aplikacja pomaga przygotować opis pierwszego projektu na GitHubie. Sprawdza sześć warunków na podstawie danych z formularza i pokazuje, czego brakuje oraz od czego zacząć poprawki.

## Jak uruchomić

1. Pobierz całe repozytorium i rozpakuj je, jeśli pobrałeś ZIP.
2. Wejdź do folderu `Przewodnik „Pierwszy projekt na GitHubie”`.
3. Otwórz `01-APLIKACJA/OTWORZ-APLIKACJE.html` w przeglądarce. Aplikacja działa lokalnie i uruchamia się bez instalacji zależności.

## Przykład MojaGra

1. Kliknij **Wczytaj przykład**. Zobaczysz **3/6, czyli 50%**, oraz listę braków `R5, R2, R6`.
2. W polu **README: uruchomienie** wpisz `Otwórz plik index.html.` i kliknij **Sprawdź**.
3. Wynik wzrośnie do **4/6, czyli 66,7%**, a R5 zniknie z listy poprawek.

**Eksport JSON** zapisuje dane wszystkich projektów, a **Import JSON** pozwala je później wczytać. Aplikacja może też utworzyć szkielet README i zapisać raport z wynikiem kontroli wybranego projektu.

## Reguły i algorytmy

| Reguła | Co sprawdza | Rodzaj braku |
|---|---|---|
| R1 | Nazwa projektu | Błąd |
| R2 | Opis projektu | Ostrzeżenie |
| R3 | Dokładny wpis `README.md` na liście plików | Błąd |
| R4 | Cel w README | Ostrzeżenie |
| R5 | Instrukcja uruchomienia w README | Błąd |
| R6 | Opis testów w README | Ostrzeżenie |

**Wyszukiwanie liniowe** sprawdza wpisy na liście plików po kolei i kończy na pierwszym `README.md`. **Sortowanie przez wstawianie** układa wykryte problemy. Błędy są pierwsze, a przy tej samej ważności decyduje numer reguły.

Wynik **100%** oznacza, że dane z formularza spełniają wszystkie sześć warunków.

## Testy i pomiary

W folderze zawierającym `package.json` uruchom:

```sh
npm test
npm run benchmark
```

Polecenia wymagają Node.js 20 lub nowszego. W sprawdzonej wersji przeszło **31 z 31 testów**. Pomiar sortowania liczy porównania kluczy:

| Rekordy | Uporządkowane | Odwrócone |
|---:|---:|---:|
| 10 | 9 | 45 |
| 100 | 99 | 4 950 |
| 1000 | 999 | 499 500 |

## Materiały

- [Sprawozdanie PDF](Przewodnik%20%E2%80%9EPierwszy%20projekt%20na%20GitHubie%E2%80%9D/DOKUMENTACJA.pdf)
- [Prezentacja PowerPoint](Przewodnik%20%E2%80%9EPierwszy%20projekt%20na%20GitHubie%E2%80%9D/08-DOKUMENTACJA/PREZENTACJA-AKTUALNA.pptx)
- [Specyfikacja zadania ASD1-M2-12](Przewodnik%20%E2%80%9EPierwszy%20projekt%20na%20GitHubie%E2%80%9D/08-DOKUMENTACJA/zrodla/specyfikacja-wykladowcy.html)

Źródła techniczne: [MDN — wyświetlanie tekstu](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent) i [Node.js — testy](https://nodejs.org/api/test.html).
