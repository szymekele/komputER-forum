# komputER forum – Dokumentacja Projektowa i Instrukcja Obsługi

Desktopowy system forum internetowego poświęcony nowym technologiom i sprzętowi komputerowemu, zrealizowany w technologii C# .NET Framework (Windows Forms) z bazą danych MS SQL.

---

## Spis treści

1. [Informacje ogólne](#1-informacje-ogólne)
2. [Cel i zakres funkcjonalny](#2-cel-i-zakres-funkcjonalny)
3. [Wymagania systemowe i architektura](#3-wymagania-systemowe-i-architektura)
4. [Model danych (Baza SQL)](#4-model-danych-baza-sql)
5. [Diagram klas i struktura kodu](#5-diagram-klas-i-struktura-kodu)
6. [Mechanizmy bezpieczeństwa](#6-mechanizmy-bezpieczeństwa)
7. [Scenariusze testowe](#7-scenariusze-testowe)
8. [Instrukcja kompilacji i uruchomienia](#8-instrukcja-kompilacji-i-uruchomienia)
9. [Instrukcja użytkownika (Obsługa aplikacji)](#9-instrukcja-użytkownika-obsługa-aplikacji)
10. [Diagnostyka i rozwiązywanie problemów](#10-diagnostyka-i-rozwiązywanie-problemów)

---

## 1. Informacje ogólne

* **Nazwa projektu:** komputER forum
* **Skład zespołu:**

  * Szymon Elendt
  * Wiktor Rogowski
* **Platforma docelowa:** .NET Framework / Windows Forms
* **Język programowania:** C#
* **Licencja:** MIT

---

## 2. Cel i zakres funkcjonalny

### Cel

Stworzenie intuicyjnej aplikacji desktopowej funkcjonującej jako serwis społecznościowy, umożliwiającej pasjonatom nowych technologii wymianę doświadczeń, publikację wpisów oraz dyskusję w komentarzach bez zbędnych rozpraszaczy.

### Główne moduły

* **Ekran startowy i autoryzacja (`home.cs`, `login.cs`, `register.cs`):** Moduł rejestracji nowych użytkowników oraz bezpiecznego logowania do systemu.
* **Widok główny forum (`main.cs`):** Przestrzeń prezentująca listę postów, informację o zalogowanym użytkowniku oraz mechanizmy automatycznej archiwizacji starych wątków.
* **Moduł publikacji postów (`CreatePost.cs`, `UserPost.cs`):** Tworzenie, edycja oraz usuwanie własnych wpisów zawierających tytuł i treść.
* **Moduł komentarzy (`CreateComment.cs`, `UserComment.cs`):** Dodawanie, edytowanie i usuwanie odpowiedzi pod postami.

---

## 3. Wymagania systemowe i architektura

### Wymagania systemowe

* **System operacyjny:** Windows 10 lub Windows 11.
* **Środowisko:** .NET Framework 4.8 lub nowszy.
* **Silnik bazy danych:** SQL Server (MSSQL / SQLite / MySQL / LocalDB).
* **Miejsce na dysku:** ok. 30–50 MB wolnej przestrzeni.

### Architektura aplikacji

Aplikacja została zbudowana w architekturze okienkowej z wykorzystaniem biblioteki Windows Forms:

* **Warstwa interfejsu (UI):** Formularze okienkowe (`Home`, `Login`, `Register`, `Main`, `CreatePost`, `CreateComment`) oraz dedykowane komponenty widokowe (`UserPost`, `UserComment`).
* **Warstwa dostępu do danych (DAL):** Komunikacja z bazą danych SQL przy użyciu zapytań parametryzowanych (`insertQuery`, `updateQuery`, `deleteQuery`, `selectQuery`) oraz zmiennych konfiguracyjnych połączenia (`connectionString` / `cs`).

---

## 4. Model danych (Baza SQL)

Relacyjna baza danych (`kforumDB`) przechowuje powiązania między użytkownikami, publikowanymi przez nich postami oraz komentarzami, a także obsługuje tabelę archiwum.

```mermaid
erDiagram
    Users ||--o{ Posts : "tworzy"
    Users ||--o{ Comments : "komentuje"
    Posts ||--o{ Comments : "zawiera"

    Users {
        int userId PK
        string username
        string password
    }

    Posts {
        int postId PK
        int userId FK
        string title
        string content
        datetime date
    }

    Comments {
        int commentId PK
        int postId FK
        int userId FK
        string content
        datetime date
    }
```

---

## 5. Diagram klas i struktura kodu

Poniżej przedstawiono uproszczony diagram klas aplikacji:

```mermaid
classDiagram
    class Home {
        +Form formLogin
        +Form formRegister
    }

    class Login {
        +string connectionString
        +string username
        +string password
        +AuthenticateUser()
    }

    class Register {
        +string username
        +string password
        +RegisterUser()
    }

    class Main {
        +int _currentUserId
        +LoadPosts()
        +CheckAndArchiveContent()
    }

    class CreatePost {
        +int _mode
        +int _userId
        +int _postId
        +SavePost()
    }

    class CreateComment {
        +int _postId
        +int _userId
        +int _commentId
        +SaveComment()
    }

    Home --> Login
    Home --> Register
    Login --> Main
    Main --> CreatePost
    Main --> CreateComment
```

---

## 6. Mechanizmy bezpieczeństwa

1. **Autoryzacja użytkowników:**
   Dostęp do głównych funkcji forum oraz możliwości pisania postów i komentarzy wymaga wcześniejszego zalogowania.

2. **Kontrola uprawnień do edycji/usuwania:**
   Dynamiczne przyciski akcji (*Edytuj*, *Usuń*) są renderowane wyłącznie dla autoryzowanego autora danego wpisu lub komentarza (`UserPost.cs`, `UserComment.cs`).

3. **Integralność danych relacyjnych:**
   Zaimplementowano sekwencyjne zarządzanie powiązaniami, np. archiwizację lub usuwanie komentarzy powiązanych z postem przed usunięciem elementu nadrzędnego, co zapobiega naruszeniom kluczy obcych.

---

## 7. Scenariusze testowe

| **Nr** | **Zakres testu**        | **Działanie testowe**                                       | **Oczekiwany wynik**                                                    |
| ------ | ----------------------- | ----------------------------------------------------------- | ----------------------------------------------------------------------- |
| **T1** | Rejestracja i logowanie | Utworzenie nowego konta i próba logowania poprawnymi danymi | Pomyślne przejście do widoku głównego forum (`Main.cs`)                 |
| **T2** | Tworzenie wpisu         | Wypełnienie formularza nowego posta i publikacja            | Post pojawia się na liście głównej oraz zostaje zapisany w bazie SQL    |
| **T3** | Dodanie komentarza      | Napisanie odpowiedzi pod wybranym postem                    | Komentarz natychmiast wyświetla się pod odpowiednim wpisem              |
| **T4** | Edycja i usuwanie       | Zmiana treści własnego posta lub usunięcie komentarza       | Baza danych uaktualnia się natychmiastowo, widok odświeża się poprawnie |

---

## 8. Instrukcja kompilacji i uruchomienia

### Wymagania wstępne

* Zainstalowane środowisko **Visual Studio** z obsługą platformy .NET / Windows Forms.
* Skonfigurowana baza danych SQL (MSSQL / LocalDB).

### Kroki uruchomienia

1. Sklonuj repozytorium projektu z serwisu GitHub.
2. Otwórz plik rozwiązania `.sln` (np. `komputerforum.sln`) w programie Visual Studio.
3. Skonfiguruj ciąg połączenia z bazą danych (`ConnectionString` / `cs`) w pliku konfiguracyjnym aplikacji (`App.config`).
4. Skompiluj projekt skrótem `Ctrl + Shift + B`.
5. Uruchom aplikację przyciskiem **Start** (`F5`).

---

## 9. Instrukcja użytkownika (Obsługa aplikacji)

### Logowanie i rejestracja

* Po uruchomieniu aplikacji ukaże się ekran początkowy (`home.cs`).
* Kliknij **ZAREJESTRUJ SIĘ**, aby utworzyć nowe konto, podając unikalną nazwę użytkownika oraz hasło.
* Po rejestracji zaloguj się na swoje konto za pomocą formularza logowania.

### Kluczowe operacje w programie

#### Dodanie nowego posta

1. Na ekranie głównym forum kliknij przycisk **Stwórz post**.
2. Wprowadź **Tytuł** oraz **Treść** w odpowiednich polach formularza (`CreatePost.cs`).
3. Zatwierdź publikację, aby wpis pojawił się na liście głównej.

#### Dodanie komentarza

1. Pod wybranym postem na liście kliknij przycisk **Komentuj**.
2. Wprowadź treść swojej wypowiedzi w oknie `CreateComment.cs`.
3. Zatwierdź – komentarz zostanie przypisany do posta.

#### Edycja lub usuwanie treści

* Przy postach i komentarzach, których jesteś autorem, widoczne są przyciski **Edytuj** oraz **Usuń**.
* Kliknięcie **Edytuj** pozwala na modyfikację treści.
* Kliknięcie **Usuń** powoduje usunięcie rekordu z bazy danych.

---

## 10. Diagnostyka i rozwiązywanie problemów

| **Objaw / Komunikat**                                      | **Możliwa przyczyna**                                                     | **Rozwiązanie**                                                                   |
| ---------------------------------------------------------- | ------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Błąd połączenia z bazą danych                              | Błędny ciąg połączeniowy (*connection string*) lub niedostępny serwer SQL | Zweryfikuj parametry połączenia w pliku konfiguracyjnym aplikacji (`App.config`). |
| Brak widoczności nowo dodanego posta                       | Widok nie odświeżył się automatycznie po zamknięciu okna tworzenia        | Użyj mechanizmu odświeżania widoku głównego lub zrestartuj okno aplikacji.        |
| Komunikat o zajętej nazwie użytkownika podczas rejestracji | Podany login już istnieje w tabeli `Users`                                | Wybierz inną, unikalną nazwę użytkownika w formularzu rejestracji.                |
