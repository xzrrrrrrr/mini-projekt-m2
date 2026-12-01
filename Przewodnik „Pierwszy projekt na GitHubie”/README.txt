# Przewodnik „Pierwszy projekt na GitHubie”

**Deividas Dirma · ASD1-M2-12 · Algorytmy i struktury danych I**

Aplikacja pomaga przygotować opis pierwszego projektu na GitHubie. Sprawdza sześć warunków na podstawie danych z formularza i pokazuje, co warto uzupełnić w pierwszej kolejności.

## Uruchomienie

1. Pobierz całe repozytorium i rozpakuj je, jeśli pobrałeś ZIP.
2. Wejdź do podfolderu `Przewodnik „Pierwszy projekt na GitHubie”`.
3. Otwórz `01-APLIKACJA/OTWORZ-APLIKACJE.html` w przeglądarce. Aplikacja działa lokalnie i uruchamia się bez instalacji zależności.

Poniższe polecenia uruchom w podfolderze projektu, w którym jest `package.json`. Wymagają Node.js 20 lub nowszego.

```sh
npm test           # testy automatyczne
npm run benchmark  # pomiary algorytmów
```

## Przykład MojaGra

1. Kliknij **Wczytaj przykład**. Spełnione są trzy warunki, więc wynik to **50%**. Plan pokazuje kolejno R5, R2 i R6.
2. W polu **README: uruchomienie** wpisz `Otwórz plik index.html.` i kliknij **Sprawdź**.
3. Wynik wzrośnie do **66,7%**, a R5 zniknie z listy poprawek.

**Eksport JSON** zapisuje zestaw projektów do pliku, który można później wczytać przez **Import JSON**. Możesz też pobrać szkielet README dla wybranego projektu lub zapisać osobny raport z wynikiem kontroli.

## Co program sprawdza

| Reguła | Warunek | Jeśli brakuje |
|---|---|---|
| R1 | Nazwa projektu jest uzupełniona | Błąd |
| R2 | Opis projektu jest uzupełniony | Ostrzeżenie |
| R3 | Na liście plików jest dokładnie `README.md` | Błąd |
| R4 | Cel w README jest uzupełniony | Ostrzeżenie |
| R5 | Instrukcja uruchomienia w README jest uzupełniona | Błąd |
| R6 | Opis testów w README jest uzupełniony | Ostrzeżenie |

Wynik **100%** oznacza, że dane z formularza spełniają wszystkie sześć warunków. Działanie kodu i zawartość zdalnego repozytorium sprawdza się osobno.

## Algorytmy i pomiary

- **Wyszukiwanie liniowe** sprawdza wpisy na liście plików po kolei i kończy na pierwszym dokładnym dopasowaniu do `README.md`.
- **Sortowanie przez wstawianie** układa wykryte problemy. Błędy są przed ostrzeżeniami. Przy jednakowej ważności decyduje numer reguły.

Do pomiaru służą osobne listy. Liczymy porównania kluczy dla danych uporządkowanych i odwróconych.

| Liczba rekordów | Uporządkowane | Odwrócone |
|---|---:|---:|
| 10 | 9 | 45 |
| 100 | 99 | 4 950 |
| 1000 | 999 | 499 500 |

## Materiały i wkład

- [Sprawozdanie PDF](https://github.com/xzrrrrrrr/mini-projekt-m2/blob/main/Przewodnik%20%E2%80%9EPierwszy%20projekt%20na%20GitHubie%E2%80%9D/DOKUMENTACJA.pdf)
- [Prezentacja PowerPoint](https://github.com/xzrrrrrrr/mini-projekt-m2/blob/main/Przewodnik%20%E2%80%9EPierwszy%20projekt%20na%20GitHubie%E2%80%9D/08-DOKUMENTACJA/PREZENTACJA-AKTUALNA.pptx)
- [Mapa kodu i odpowiedzi](https://github.com/xzrrrrrrr/mini-projekt-m2/blob/main/Przewodnik%20%E2%80%9EPierwszy%20projekt%20na%20GitHubie%E2%80%9D/07-INSTRUKCJE/MAPA-KODU-I-ODPOWIEDZI.md)
- [Specyfikacja ASD1-M2-12](https://github.com/xzrrrrrrr/mini-projekt-m2/blob/main/Przewodnik%20%E2%80%9EPierwszy%20projekt%20na%20GitHubie%E2%80%9D/08-DOKUMENTACJA/zrodla/specyfikacja-wykladowcy.html)

Codex w OpenClaw wspierał pracę nad kodem, interfejsem, testami i dokumentacją. Wkład autora obejmował określenie wymagań, decyzje o wyglądzie, zgłaszanie uwag oraz kierowanie poprawkami.

Źródła techniczne: [MDN: obsługa tekstu w DOM](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent), [Node.js: testy](https://nodejs.org/api/test.html) i [GitHub Docs: pierwsze repozytorium](https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories).
