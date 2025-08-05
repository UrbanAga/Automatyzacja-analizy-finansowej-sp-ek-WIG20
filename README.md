Automatyzacja analizy finansowej spółek z indeksu WIG20

Program służy do automatycznego pobierania, analizy oraz wizualizacji wskaźników finansowych (C/Z, ROA, ROE) spółek z indeksu WIG20 na podstawie danych ze strony BiznesRadar. Dane są zapisywane w bazie SQLite, a wyniki prezentowane w formie wykresów.


## Wymagania

- Python 3.8 lub nowszy
- Pakiety: `aiohttp`, `nest_asyncio`, `pandas`, `matplotlib`, `seaborn`, `beautifulsoup4`
- Połączenie z Internetem (do pobierania danych)
- System operacyjny: dowolny (Windows/Linux/Mac)

Instalacja wymaganych pakietów:
```bash
pip install aiohttp nest_asyncio pandas matplotlib seaborn beautifulsoup4
```

## Uruchomienie programu

1. Pobierz plik źródłowy z repozytorium.
2. Upewnij się, że masz zainstalowane wymagane biblioteki.
3. Uruchom główny plik programu:
   ```bash
   python main.py
   ```
4. Program pobierze dane dla zdefiniowanych spółek, zapisze je w bazie `wig20_finanse.db`, a następnie wygeneruje wykresy porównawcze wskaźników.


## Struktura projektu

- `main.py` – główny plik uruchamiający analizę
- `classes.py` – definicje klas: Spolka, FinancialData, DBManager
- `requirements.txt` – lista wymaganych bibliotek
- `wig20_finanse.db` – plik bazy danych SQLite (tworzy się automatycznie)
- `README.md` – instrukcja obsługi


## Przykład działania

Po uruchomieniu programu na ekranie pojawią się statystyki opisowe oraz trzy wykresy:
- Wskaźnik C/Z (P/E) dla spółek WIG20
- Wskaźnik ROA dla spółek WIG20
- Wskaźnik ROE dla spółek WIG20

Dane są pobierane na bieżąco z internetu i zapisywane w bazie danych.


## Rozszerzenia

- Możesz dodać nowe spółki do listy `COMPANIES` w pliku `main.py`.
- Kod można łatwo zaadaptować do pobierania innych wskaźników lub dla innych indeksów giełdowych.
- Wyniki można eksportować do plików CSV/XLSX lub generować raporty PDF.


## Licencja

Projekt udostępniany jest na licencji MIT. Kod można wykorzystywać do celów edukacyjnych i naukowych.
