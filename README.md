# komputER-forum

Desktopowy system forum internetowego poświęcony nowym technologiom i sprzętowi komputerowemu, zrealizowany w technologii C# .NET Framework (Windows Forms) z lokalną bazą danych MS SQL Server.

**Repozytorium projektu:** [https://github.com/szymekele/komputER-forum](https://github.com/szymekele/komputER-forum)

## Spis treści

* [Informacje ogólne](#informacje-ogólne)
* [Cel i zakres funkcjonalny](#cel-i-zakres-funkcjonalny)
* [Architektura i moduły aplikacji](#architektura-i-moduły-aplikacji)
* [Model danych i bezpieczeństwo](#model-danych-i-bezpieczeństwo)
* [Stos technologiczny](#stos-technologiczny)
* [Struktura repozytorium](#struktura-repozytorium)
* [Kompilacja i uruchomienie](#kompilacja-i-uruchomienie)
* [Instrukcja obsługi](#instrukcja-obsługi)
* [Diagnostyka i rozwiązywanie problemów](#diagnostyka-i-rozwiązywanie-problemów)

## Informacje ogólne

* **Nazwa projektu**: komputER forum
* **Repozytorium**: `https://github.com/szymekele/komputER-forum`
* **Zespół projektowy**: Szymon Elendt, Wiktor Rogowski
* **Platforma docelowa**: .NET Framework 4.8+ / Windows Forms (Windows 10 / Windows 11)
* **Język programowania**: C#
* **Baza danych**: Microsoft SQL Server Express LocalDB (`kforumDB.mdf`)
* **Licencja**: MIT

## Cel i zakres funkcjonalny

Celem projektu jest udostępnienie intuicyjnej aplikacji desktopowej funkcjonującej jako serwis społecznościowy dla pasjonatów technologii i sprzętu komputerowego — umożliwiającej publikowanie wpisów, prowadzenie dyskusji w komentarzach oraz zarządzanie własnymi treściami bez zbędnych rozpraszaczy.

### Główne moduły

* **Ekran startowy i autoryzacja (`home.cs`, `login.cs`, `register.cs`)**: Rejestracja nowych kont z weryfikacją unikalności nazwy użytkownika oraz logowanie do systemu przed uzyskaniem dostępu do funkcji forum.
* **Widok główny forum (`main.cs`)**: Prezentacja strumienia postów, wyświetlanie informacji o zalogowanym użytkowniku, odświeżanie listy wpisów oraz mechanizm automatycznej archiwizacji starszych wątków.
* **Zarządzanie postami (`CreatePost.cs`, `UserPost.cs`)**: Tworzenie, edycja oraz usuwanie własnych wpisów składających się z tytułu i treści.
* **System komentarzy (`CreateComment.cs`, `UserComment.cs`)**: Dodawanie, edytowanie oraz usuwanie odpowiedzi przypisanych do konkretnych postów.

## Architektura i moduły aplikacji

Aplikacja została zaprojektowana w architekturze okienkowej z wyraźnym podziałem na warstwę prezentacji oraz warstwę dostępu do danych:

* **Warstwa interfejsu użytkownika (UI)**:
  * *Formularze okienkowe (`Form`)*: `home`, `login`, `register`, `main`, `CreatePost`, `CreateComment`.
  * *Komponenty widokowe (`UserControl`)*: `UserPost` oraz `UserComment` odpowiadające za spójne renderowanie pojedynczych wpisów i komentarzy na liście dyskusji.
* **Warstwa dostępu do danych (DAL)**:
  * Komunikacja z bazą SQL realizowana przy użyciu zapytań parametryzowanych (`selectQuery`, `insertQuery`, `updateQuery`, `deleteQuery`), typowanego zestawu danych (`kforumDBDataSet`) oraz konfiguracji połączenia z pliku `App.config`.

## Model danych i bezpieczeństwo

Relacyjna baza danych **`kforumDB`** przechowuje powiązania między użytkownikami (`Users`), publikowanymi przez nich postami, komentarzami oraz tabelą archiwum.

* **Wymagana autoryzacja**: Przeglądanie pełnej zawartości forum oraz dodawanie postów i komentarzy wymaga wcześniejszego zalogowania.
* **Kontrola uprawnień autora**: Przyciski akcji (**Edytuj**, **Usuń**) w kontrolkach `UserPost` i `UserComment` są wyświetlane wyłącznie dla zalogowanego autora danego wpisu lub komentarza.
* **Integralność danych relacyjnych**: Zastosowano sekwencyjne zarządzanie powiązaniami (archiwizacja lub usunięcie komentarzy powiązanych z postem przed usunięciem samego posta), co zapobiega błędom naruszenia kluczy obcych.

## Stos technologiczny

* **Język i środowisko**: C#, .NET Framework 4.8+
* **Interfejs graficzny**: Windows Forms (WinForms)
* **Baza danych**: SQL Server Express LocalDB (`kforumDB.mdf`, `kforumDB_log.ldf`)
* **Dostęp do danych**: ADO.NET, Typed DataSet (`kforumDBDataSet.xsd`)
* **Narzędzia budowania**: Visual Studio (`komputerforum.sln`), MSBuild (`komputerforum.csproj`), NuGet (`packages.config`)

## Struktura repozytorium

```text
komputER-forum/
├── komputerforum.sln                  # Rozwiązanie Visual Studio
├── komputerforum.csproj               # Plik projektu C# WinForms
├── App.config                         # Konfiguracja aplikacji i ConnectionString
├── packages.config                    # Zależności NuGet
├── Program.cs                         # Punkt wejścia aplikacji
├── kforumDB.mdf                       # Plik lokalnej bazy danych MS SQL
├── kforumDB_log.ldf                   # Dziennik transakcji bazy danych
├── kforumDBDataSet.xsd                # Schemat typowanego zestawu danych
├── home.cs / home.Designer.cs         # Ekran powitalny
├── login.cs / login.Designer.cs       # Formularz logowania
├── register.cs / register.Designer.cs # Formularz rejestracji
├── main.cs / main.Designer.cs         # Główne okno forum i strumień postów
├── CreatePost.cs                      # Okno tworzenia i edycji posta
├── CreateComment.cs                   # Okno dodawania i edycji komentarza
├── UserPost.cs                        # Kontrolka pojedynczego posta
├── UserComment.cs                     # Kontrolka pojedynczego komentarza
├── Properties/                        # Zasoby i ustawienia zestawu
└── Resources/                         # Zasoby graficzne (logo.png, reload.png)
```

## Kompilacja i uruchomienie

### Wymagania wstępne

* System **Windows 10** lub **Windows 11** (ok. 30–50 MB wolnego miejsca na dysku)
* **Visual Studio 2019 / 2022** z zainstalowanym pakietem *.NET desktop development*
* **SQL Server Express LocalDB** (instalowany domyślnie z obciążeniem desktopowym w Visual Studio)

### Kroki uruchomienia

1. Sklonuj repozytorium z GitHuba:

   ```bash
   git clone https://github.com/szymekele/komputER-forum.git
   cd komputER-forum
   ```

2. Otwórz plik rozwiązania `komputerforum.sln` w programie **Visual Studio**.
3. Przywróć pakiety NuGet z pliku `packages.config` (*Restore NuGet Packages*).
4. Zweryfikuj ciąg połączenia (`ConnectionString`) w pliku `App.config` (domyślnie wskazuje na `(LocalDB)\MSSQLLocalDB` oraz plik `|DataDirectory|\kforumDB.mdf`).
5. Skompiluj projekt skrótem `Ctrl + Shift + B` i uruchom aplikację klawiszem `F5`.

## Instrukcja obsługi

1. **Rejestracja i logowanie**: Na ekranie startowym (`home`) wybierz opcję **ZAREJESTRUJ SIĘ**, podaj unikalną nazwę użytkownika oraz hasło, a następnie zaloguj się do systemu.
2. **Dodawanie posta**: W widoku głównym (`main`) kliknij przycisk **Stwórz post**, uzupełnij **Tytuł** oraz **Treść** w formularzu `CreatePost` i zatwierdź publikację.
3. **Komentowanie**: Pod wybranym postem kliknij **Komentuj**, wpisz treść odpowiedzi w oknie `CreateComment` i zatwierdź.
4. **Edycja i usuwanie**: Przy własnych postach i komentarzach użyj przycisków **Edytuj** lub **Usuń**, aby zaktualizować bądź usunąć wpis z bazy danych.

## Diagnostyka i rozwiązywanie problemów

| Objaw / Komunikat | Możliwa przyczyna | Rozwiązanie |
| :--- | :--- | :--- |
| Błąd połączenia z bazą danych | Nieprawidłowy `ConnectionString` lub nieuruchomiona instancja LocalDB | Sprawdź parametry połączenia w `App.config` oraz status usługi `(LocalDB)\MSSQLLocalDB`. |
| Brak widoczności nowo dodanego posta | Lista w oknie głównym nie odświeżyła się automatycznie | Użyj przycisku odświeżania widoku głównego (`reload`) lub otwórz ponownie okno główne. |
| Komunikat o zajętej nazwie użytkownika | Podany login istnieje już w tabeli `Users` | Wprowadź inną, unikalną nazwę użytkownika podczas rejestracji. |
