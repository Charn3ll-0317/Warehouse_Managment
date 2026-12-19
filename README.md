# System zarządzania magazynem — Microsoft Excel

Projekt edukacyjny prezentujący praktyczne wykorzystanie **Microsoft Excel** do ewidencji stanów magazynowych, kontroli zapasów, planowania uzupełnień i raportowania.

Skoroszyt zawiera **15 przykładowych produktów** i **4 fikcyjnych dostawców**. Wszystkie dane są demonstracyjne — projekt nie korzysta z danych rzeczywistej firmy.

> **Cel projektu:** stworzenie czytelnego narzędzia magazynowego, które automatyzuje powtarzalne obliczenia oraz ułatwia analizę zapasów. Jest to projekt ćwiczeniowy.

## Podgląd

### Raport magazynowy
![Raport kategorii, statusy i wykresy](screenshots/raport.png)

### Ewidencja magazynowa
![Tabela magazynowa z obliczeniami, dostawcami i statusami](screenshots/magazyn.png)

### Wyszukiwarka produktów
![Wyszukiwanie produktu według kodu](screenshots/wyszukiwarka.png)

### Tabela przestawna
![Analiza kategorii i dostawców w tabeli przestawnej](screenshots/raport-przestawny.png)

## Funkcjonalności

| Arkusz | Zastosowanie |
| --- | --- |
| **Magazyn** | Ewidencja produktów, stanów, minimalnych poziomów zapasu, cen netto/brutto i dostawców. Automatyczne wyliczanie wartości zapasów, statusów (`OK`, `ZAMÓW`, `BRAK TOWARU`), ilości i kosztu uzupełnienia. Edytowalna stawka VAT, filtrowanie, formatowanie warunkowe oraz kontrola poprawności wybranych danych. |
| **Wyszukiwarka** | Wyszukiwanie po kodzie produktu z wykorzystaniem `XLOOKUP`. Wyświetlanie podstawowych informacji, statusu i proponowanej ilości zamówienia. Komunikaty dla pustego i nieistniejącego kodu. |
| **Dostawcy** | Lista kodów dostawców, nazw i czasów dostawy. Dane referencyjne używane w arkuszu magazynowym i liście rozwijanej. |
| **Raport** | Podsumowanie według kategorii i statusu, liczba produktów, suma sztuk, wartość netto i koszt uzupełnienia. Raport kategorii budowany formułami dynamicznymi `LET`, `UNIQUE`, `HSTACK`, `VSTACK`, `COUNTIF`, `SUMIF`, uzupełniony o wykres kolumnowy i pierścieniowy. |
| **Raport Przestawny** | Alternatywna analiza zapasów i kosztów z grupowaniem według kategorii oraz dostawców, przygotowana w tabeli przestawnej. |

## Wykorzystane narzędzia

- **Tabele Excela i odwołania strukturalne** — czytelniejsze formuły i możliwość rozbudowy danych.
- **IF / IFS, XLOOKUP, SUMIF, COUNTIF, SUBTOTAL** — logika, wyszukiwanie i agregacja.
- **LET, UNIQUE, HSTACK, VSTACK** — dynamiczny raport i wiersz podsumowania.
- **Data Validation** — lista kodów dostawców i ograniczenie stanu do nieujemnych liczb całkowitych.
- **Conditional Formatting** — wizualne oznaczanie braków magazynowych i statusów.
- **PivotTable i wykresy** — raportowanie wartości zapasów.

## Uruchomienie

1. Pobierz plik [`Warehouse_Management.xlsx`](Warehouse_Management.xlsx).
2. Otwórz go w **Microsoft Excel dla Microsoft 365 lub Excel 2024** (wymagane wsparcie dynamicznych tablic i wymienionych funkcji).
3. W arkuszu **Magazyn** możesz przeglądać i filtrować produkty oraz testować zmiany stanów.
4. W arkuszu **Wyszukiwarka** wpisz kod produktu, np. `M002` lub `M008`.
5. W arkuszu **Raport Przestawny** użyj **Refresh** po zmianach w źródłowej tabeli.

## Ograniczenia i założenia

- Dane są fikcyjne, a zastosowane reguły zamówień to uproszczony model dydaktyczny.
- Jest to samodzielny skoroszyt `.xlsx`, bez makr, połączenia z bazą danych ani integracji z zewnętrznym systemem WMS/ERP.
- Standardowa tabela przestawna może wymagać ręcznego odświeżenia po zmianie danych.
- Walidacja danych pomaga przy ręcznym wpisywaniu, ale nie jest ochroną przed wszystkimi sposobami wklejania lub importu danych.

## O projekcie

Skoroszyt powstał w ramach praktycznej nauki Excela. Poszczególne rozwiązania były implementowane i testowane podczas ćwiczeń, z wykorzystaniem dokumentacji. Projekt służy prezentacji umiejętności organizacji danych, budowania formuł, raportowania i weryfikacji wyników.
