# Co sprawia, że czekolada jest dobra? Analiza ocen 2530 tabliczek (2006-2021)

Projekt zespołowy z przedmiotu **Analiza danych w Pythonie** (Politechnika Gdańska, Analityka gospodarcza).

Sprawdzamy, od czego zależy ocena czekolady typu bean-to-bar: zawartości kakao, składu, kraju pochodzenia ziarna, kraju producenta i roku recenzji. Analizujemy też słownictwo opisów smaku.

## Zespół

| Osoba | GitHub | Zakres pracy |
|---|---|---|
| Aleksandra Jakóbiak | s192707 | szkielet projektu, czyszczenie danych |
| _(imię i nazwisko)_ | _(login)_ | _(np. analiza opisowa)_ |
| _(imię i nazwisko)_ | _(login)_ | _(np. wizualizacje)_ |

## Dane

**Flavors of Cacao** - baza recenzji czekolad ([flavorsofcacao.com](http://flavorsofcacao.com/chocolate_database.html)), wersja z projektu [TidyTuesday 2022-01-18](https://github.com/rfordatascience/tidytuesday/tree/master/data/2022/2022-01-18). 2530 tabliczek, 10 zmiennych: producent i jego kraj, rok recenzji, kraj pochodzenia ziarna, zawartość kakao, skład, opis smaku, ocena 1-4.

## Struktura repozytorium

```
├── data/
│   ├── raw/chocolate.csv              # dane surowe (nie edytujemy ręcznie)
│   └── processed/czekolady_czyste.csv # dane po czyszczeniu (tworzy notebook)
├── notebooks/
│   └── analiza_czekolady.ipynb        # główny notebook projektu
├── requirements.txt
└── README.md
```

## Jak uruchomić

```bash
git clone <adres-repozytorium>
cd <nazwa-repozytorium>
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Potem otwórz `notebooks/analiza_czekolady.ipynb` w VS Code, wybierz jądro z `.venv` i uruchom wszystkie komórki (**Run All**). Notebook sam znajduje folder `data/`, niezależnie od tego, czy uruchamiasz go z głównego folderu, czy z `notebooks/`.

## Zasady pracy w zespole

1. Nie pracujemy bezpośrednio na `main`. Każda osoba tworzy własną gałąź:
   `git checkout -b nazwisko-zakres` (np. `kowalski-wizualizacje`).
2. Małe, częste commity z opisem po polsku, np. `Dodaj wykres ocen w czasie`.
3. Zmiany wysyłamy przez `git push` i **Pull Request** na GitHubie. Druga osoba przegląda i scala.
4. **Nie kasujemy** gałęzi z historią, repozytorium ani commitów (`--force`) - za to jest 0 pkt za pracę zespołową.
5. Przed pracą zawsze `git pull`, żeby mieć aktualną wersję.

## Kryteria oceny (15 pkt, zaliczenie od 10 pkt)

| Kryterium | Pkt | Gdzie w notebooku |
|---|---|---|
| Praca zespołowa | 0-3 | historia commitów, gałęzie, Pull Requesty |
| Estetyka, dokument Markdown, komentarze, wnioski | 0-3 | cały notebook, sekcja 6 |
| Porządkowanie i czyszczenie danych | 0-3 | sekcja 3 |
| Wizualizacja danych | 0-3 | sekcja 5 |
| Analiza opisowa | 0-3 | sekcja 4 |

Termin oddania: **27.01.2027, 23:59** (link do repozytorium w eNauczaniu).
