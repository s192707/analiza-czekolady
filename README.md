# Co sprawia, że czekolada jest dobra? Analiza ocen 2530 tabliczek (2006-2021)

Projekt zespołowy z przedmiotu **Analiza danych w Pythonie** (Politechnika Gdańska, Analityka gospodarcza).

Sprawdzamy, od czego zależy ocena czekolady typu bean-to-bar: zawartości kakao, składu, kraju pochodzenia ziarna, kraju producenta i roku recenzji. Analizujemy też słownictwo opisów smaku.

## Zespół

| Osoba | Nr indeksu | GitHub |
|---|---|---|
| Aleksandra Jakóbiak | 192707 | [s192707](https://github.com/s192707) |
| Dominik Bartosiak | 195483 | [Dominocoder67](https://github.com/Dominocoder67) |

## Dane

**Flavors of Cacao** - baza recenzji czekolad ([flavorsofcacao.com](http://flavorsofcacao.com/chocolate_database.html)), wersja z projektu [TidyTuesday 2022-01-18](https://github.com/rfordatascience/tidytuesday/tree/master/data/2022/2022-01-18). 2530 tabliczek, 10 zmiennych: producent i jego kraj, rok recenzji, kraj pochodzenia ziarna, zawartość kakao, skład, opis smaku, ocena 1-4.

## Struktura repozytorium

```
├── data/
│   ├── raw/chocolate.csv              # dane surowe
│   └── processed/czekolady_czyste.csv # dane po czyszczeniu, tworzone przez notebook
├── notebooks/
│   └── analiza_czekolady.ipynb        # główny notebook projektu
├── requirements.txt
└── README.md
```

## Jak uruchomić

```bash
git clone https://github.com/s192707/analiza-czekolady.git
cd analiza-czekolady
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Następnie należy otworzyć `notebooks/analiza_czekolady.ipynb` w VS Code, wybrać jądro z `.venv` i uruchomić wszystkie komórki (**Run All**). Notebook sam odnajduje folder `data/`, niezależnie od tego, czy jest uruchamiany z głównego folderu, czy z `notebooks/`.

## Zasady pracy w zespole

1. Nie pracujemy bezpośrednio na `main`, każda osoba tworzy własną gałąź.
2. Robimy małe, częste commity z opisem po polsku.
3. Zmiany wysyłamy przez Pull Request, druga osoba przegląda je i scala.
4. Nie usuwamy gałęzi, repozytorium ani historii commitów.
5. Przed rozpoczęciem pracy pobieramy aktualną wersję (`git pull`).
