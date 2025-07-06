Witamy w oficjalnej dokumentacji technicznej aplikacji **Cytaty2App**.


---

# Spis treści

1. [Główne funkcje aplikacji](#1-główne-funkcje-aplikacji)  
   1.1 [Cel aplikacji](#11-cel-aplikacji)  
   1.2 [Grupa docelowa](#12-grupa-docelowa)  
   1.3 [Główne funkcjonalności](#13-główne-funkcjonalności)

2. [Struktura projektu](#2-struktura-projektu)  
   2.1 [Organizacja folderów](#21-organizacja-folderów)  
   2.2 [Konwencje nazewnictwa](#22-konwencje-nazewnictwa)

3. [Główne widoki i ich role](#3-główne-widoki-i-ich-role)  
   3.1 [Widoki książek](#31-widoki-książek)  
   3.2 [Widoki cytatów](#32-widoki-cytatów)  
   3.3 [Widoki nawigacji i ustawień](#33-widoki-nawigacji-i-ustawień)

4. [Użyte frameworki i zależności](#4-użyte-frameworki-i-zależności)  
   4.1 [Frameworki systemowe](#41-frameworki-systemowe)  
   4.2 [Zależności zewnętrzne](#42-zależności-zewnętrzne)  
   4.3 [Wersje systemowe](#43-wersje-systemowe)

5. [Architektura aplikacji](#5-architektura-aplikacji)  
   5.1 [Wzorzec architektury](#51-wzorzec-architektury)  
   5.2 [Separacja odpowiedzialności](#52-separacja-odpowiedzialności)  
   5.3 [Wzorzec Dependency Injection](#53-wzorzec-dependency-injection)

6. [Zarządzanie stanem](#6-zarządzanie-stanem)  
   6.1 [Właściwości reaktywne](#61-właściwości-reaktywne)  
   6.2 [Przepływ danych](#62-przepływ-danych)

7. [Komunikacja między komponentami](#7-komunikacja-między-komponentami)  
   7.1 [Mechanizmy komunikacji](#71-mechanizmy-komunikacji)  
   7.2 [Przykład komunikacji](#72-przykład-komunikacji)

8. [Dane i ich przechowywanie](#8-dane-i-ich-przechowywanie)  
   8.1 [Struktura danych](#81-struktura-danych)  
   8.2 [Przechowywanie danych](#82-przechowywanie-danych)  
   8.3 [StorageService](#83-storageservice)

9. [Lokalizacja i internacjonalizacja](#9-lokalizacja-i-internacjonalizacja)  
   9.1 [Aktualny stan](#91-aktualny-stan)  
   9.2 [Struktury do internacjonalizacji](#92-struktury-do-internacjonalizacji)

10. [Specjalne mechanizmy](#10-specjalne-mechanizmy)  
    10.1 [System schematów kolorów](#101-system-schematów-kolorów)  
    10.2 [Dostępne schematy](#102-dostępne-schematy)  
    10.3 [Obsługa okładek książek](#103-obsługa-okładek-książek)  
    10.4 [Wyszukiwanie online](#104-wyszukiwanie-online)

11. [Przykładowy przepływ użytkownika](#11-przykładowy-przepływ-użytkownika)  
    11.1 [Dodawanie nowej książki z cytatem](#111-dodawanie-nowej-książki-z-cytatem)  
    11.2 [Zmiana schematu kolorów](#112-zmiana-schematu-kolorów)

12. [Potencjalne punkty do rozwoju](#12-potencjalne-punkty-do-rozwoju)  
    12.1 [Funkcjonalności (TODO)](#121-funkcjonalności-todo)  
    12.2 [Techniczne usprawnienia](#122-techniczne-usprawnienia)  
    12.3 [Architektura](#123-architektura)  
    12.4 [Bezpieczeństwo i prywatność](#124-bezpieczeństwo-i-prywatność)

13. [Kontakt i dokumentacja](#13-kontakt-i-dokumentacja)

---


## 1. Główne funkcje aplikacji


### 1.1 Cel aplikacji

Cytaty2App to aplikacja iOS przeznaczona do zarządzania cytatami z książek. Umożliwia użytkownikom tworzenie biblioteki książek, dodawanie cytatów z każdej książki oraz organizowanie ich przy pomocy tagów i notatek.

### 1.2 Grupa docelowa

Aplikacja skierowana jest do czytelników, którzy chcą gromadzić i organizować ulubione cytaty z przeczytanych książek. Szczególnie użyteczna dla studentów, badaczy, pisarzy oraz entuzjastów literatury.

### 1.3 Główne funkcjonalności

*   Dodawanie książek do biblioteki poprzez wyszukiwanie online
*   Zarządzanie cytatami z każdej książki
*   Organizowanie cytatów przy pomocy tagów
*   Dodawanie notatek do cytatów
*   Wyszukiwanie w bibliotece i cytatach
*   Eksport i import danych
*   Konfigurowalny system schematów kolorów

## 2. Struktura projektu


### 2.1 Organizacja folderów


```
Cytaty2App/
├── Cytaty2App/
│   ├── App.swift                     # Główny punkt wejścia aplikacji
│   ├── ContentView.swift
│
│   ├── Views/
│   │   ├── Book/
│   │   │   ├── BookListView.swift
│   │   │   ├── BookDetailView.swift
│   │   │   ├── AddEditBookView.swift
│   │   │   └── SearchBooksView.swift
│   │   ├── Quote/
│   │   │   ├── QuoteDetailView.swift
│   │   │   ├── QuoteRowView.swift
│   │   │   ├── AddQuoteView.swift
│   │   │   ├── EditQuoteView.swift
│   │   │   └── AllQuotesView.swift
│   │   ├── Settings/
│   │   │   ├── SettingsView.swift
│   │   │   └── ColorSchemeSelectionView.swift
│   │   ├── Components/
│   │   │   ├── SearchBar.swift
│   │   │   ├── ExportView.swift
│   │   │   └── ImportView.swift
│   │   └── RootView.swift
│
│   ├── Models/
│   │   ├── Book.swift
│   │   ├── Quote.swift
│   │   └── ColorScheme.swift
│
│   ├── ViewModels/
│   │   └── QuoteViewModel.swift
│
│   ├── Services/
│   │   ├── StorageService.swift
│   │   ├── NetworkService.swift
│   │   └── ColorSchemeService.swift
│
│   └── Utils/
│       ├── ColorEnvironment.swift
│       ├── ColorMapping.swift
│       ├── GlobalColorModifiers.swift
│       └── ViewColorExtensions.swift
│
└── Packages/
    └── (zależności Swift Package Manager)
```


### 2.2 Konwencje nazewnictwa

*   Widoki SwiftUI: końcówka `View` (np. `BookListView`)
*   Modele danych: rzeczowniki w liczbie pojedynczej (np. `Book`, `Quote`)
*   Serwisy: końcówka `Service` (np. `StorageService`)
*   ViewModele: końcówka `ViewModel` (np. `QuoteViewModel`)

## 3. Główne widoki i ich role


### 3.1 Widoki książek

| **Widok**         | **Odpowiedzialność**                  | **Kluczowe funkcje**                                    |
| ----------------- | ------------------------------------- | ------------------------------------------------------- |
| `BookListView`    | Lista wszystkich książek w bibliotece | Wyświetlanie, wyszukiwanie, dodawanie nowych książek    |
| `BookDetailView`  | Szczegóły książki i lista cytatów     | Wyświetlanie informacji o książce, zarządzanie cytatami |
| `AddEditBookView` | Dodawanie/edycja książki              | Formularz do wprowadzania danych książki                |
| `SearchBooksView` | Wyszukiwanie książek online           | Integracja z API do wyszukiwania książek                |


### 3.2 Widoki cytatów

| **Widok**         | **Odpowiedzialność**          | **Kluczowe funkcje**                         |
| ----------------- | ----------------------------- | -------------------------------------------- |
| `QuoteDetailView` | Szczegóły pojedynczego cytatu | Wyświetlanie pełnego tekstu cytatu i notatek |
| `QuoteRowView`    | Wiersz cytatu na liście       | Kompaktowe wyświetlanie cytatu               |
| `AddQuoteView`    | Dodawanie nowego cytatu       | Formularz do wprowadzania cytatu             |
| `EditQuoteView`   | Edycja istniejącego cytatu    | Formularz do modyfikacji cytatu              |
| `AllQuotesView`   | Lista wszystkich cytatów      | Wyświetlanie cytatów z wszystkich książek    |


### 3.3 Widoki nawigacji i ustawień

| **Widok**                  | **Odpowiedzialność**        | **Kluczowe funkcje**                                  |
| -------------------------- | --------------------------- | ----------------------------------------------------- |
| `RootView`                 | Główny kontener z `TabView` | Nawigacja między sekcjami aplikacji                   |
| `SettingsView`             | Ustawienia aplikacji        | Zarządzanie schematami kolorów, eksport/import danych |
| `ColorSchemeSelectionView` | Wybór schematu kolorów      | Prezentacja i wybór różnych schematów kolorów         |


## 4. Użyte frameworki i zależności


### 4.1 Frameworki systemowe

*   **SwiftUI** - główny framework do budowy interfejsu użytkownika
*   **Combine** - reaktywne programowanie, obsługa asynchronicznych operacji
*   **Foundation** - podstawowe klasy i struktury danych
*   **UIKit** - integracja z UIKit (głównie UIImage)

### 4.2 Zależności zewnętrzne

Aplikacja wykorzystuje Swift Package Manager do zarządzania zależnościami. Aktualnie nie używa zewnętrznych bibliotek, wszystkie funkcjonalności są implementowane natywnie.

### 4.3 Wersje systemowe

*   Minimalna wersja iOS: 15.0
*   Wersja Swift: 5.9+
*   Wersja Xcode: 15.0+

## 5. Architektura aplikacji


### 5.1 Wzorzec architektury

Aplikacja wykorzystuje architekturę MVVM (Model-View-ViewModel) z niektórymi elementami Clean Architecture:

*   **Model** - struktury danych (Book, Quote, AppColorScheme)
*   **View** - widoki SwiftUI
*   **ViewModel** - logika biznesowa i stan aplikacji (QuoteViewModel)
*   **Services** - warstwa serwisów (StorageService, NetworkService)

### 5.2 Separacja odpowiedzialności

*   **Models** - definicje struktur danych bez logiki biznesowej
*   **ViewModels** - zarządzanie stanem, logika biznesowa
*   **Views** - prezentacja danych i obsługa interakcji użytkownika
*   **Services** - operacje na danych (zapis, odczyt, sieć)

### 5.3 Wzorzec Dependency Injection

Serwisy są wstrzykiwane do ViewModeli przez konstruktor, umożliwiając łatwe testowanie i wymianę implementacji.

## 6. Zarządzanie stanem


### 6.1 Właściwości reaktywne

| **Wrapper**          | **Zastosowanie**                           | **Przykład**                                |
| -------------------- | ------------------------------------------ | ------------------------------------------- |
| `@StateObject`       | Tworzenie instancji `ObservableObject`     | `QuoteViewModel` w głównej aplikacji        |
| `@EnvironmentObject` | Przekazywanie wspólnych obiektów           | `QuoteViewModel` w widokach potomnych       |
| `@Published`         | Reaktywne właściwości w `ObservableObject` | `books`, `searchResults` w `QuoteViewModel` |
| `@State`             | Lokalny stan widoku                        | `showingAddBook`, `searchText`              |
| `@Environment`       | Dostęp do środowiska systemu               | `appColors`, `dismiss`                      |
| `@AppStorage`        | Trwały zapis ustawień                      | `selectedColorSchemeName`                   |


### 6.2 Przepływ danych

Aplikacja wykorzystuje jednokierunkowy przepływ danych: akcje użytkownika → ViewModel → aktualizacja stanu → odświeżenie widoku.

## 7. Komunikacja między komponentami


### 7.1 Mechanizmy komunikacji

*   **@EnvironmentObject** - główny mechanizm przekazywania ViewModeli
*   **NotificationCenter** - komunikacja między zakładkami (np. NavigateToQuotesWithTag)
*   **Combine Subjects** - TabSelectSubject do obsługi podwójnego tapnięcia w zakładki
*   **Closures** - callback'i w formularzach (onSave, onUpdate)

### 7.2 Przykład komunikacji

```swift
// Nawigacja do cytatów z konkretnym tagiem
 NotificationCenter.default.post( name: Notification.Name("NavigateToQuotesWithTag"), object: tagName ) 

// Odbieranie w RootView
 .onReceive(NotificationCenter.default.publisher( for: Notification.Name("NavigateToQuotesWithTag") )) { notification in if let tag = notification.object as? String { tagToFilter = tag selectedTab = 1 } }
```

## 8. Dane i ich przechowywanie


### 8.1 Struktura danych

#### Model Book

```swift
public struct Book: Identifiable, Codable, Equatable { public var id: String public var title: String public var author: String public var coverURL: String? public var isbn: String? public var publishYear: Int? public var addedDate: Date public var quotes: \[Quote\] }
```

#### Model Quote

```swift
public struct Quote: Identifiable, Codable, Equatable { public var id: String public var content: String public var page: Int? public var chapter: String? public var addedDate: Date public var tags: \[String\] public var note: String? }
```

### 8.2 Przechowywanie danych

*   **JSON** - główny format zapisu danych książek i cytatów
*   **Documents Directory** - lokalizacja plików danych
*   **UserDefaults** - ustawienia aplikacji (@AppStorage)
*   **Lokalne pliki** - okładki książek pobrane z internetu

### 8.3 StorageService

Abstrakcja warstwy przechowywania danych z protokołem i domyślną implementacją. Obsługuje operacje asynchroniczne przy użyciu async/await.

## 9. Lokalizacja i internacjonalizacja


### 9.1 Aktualny stan

Aplikacja jest obecnie w języku polskim z hardkodowanymi tekstami w kodzie. Nie wykorzystuje systemu lokalizacji iOS.

### 9.2 Struktury do internacjonalizacji

Wszystkie teksty wyświetlane użytkownikowi są umieszczone bezpośrednio w kodzie SwiftUI. Aby dodać obsługę wielu języków, należy:

*   Utworzyć pliki Localizable.strings
*   Zastąpić hardkodowane teksty kluczami NSLocalizedString
*   Dodać obsługę formatowania dat i liczb

## 10. Specjalne mechanizmy


### 10.1 System schematów kolorów

Aplikacja posiada zaawansowany system zarządzania schematami kolorów:

*   **ColorSchemeService** - zarządzanie aktualnymi schematami
*   **AppColorScheme** - definicje schematów kolorów
*   **Environment injection** - przekazywanie kolorów do widoków
*   **Globalne mapowanie** - automatyczne zastępowanie systemowych kolorów

### 10.2 Dostępne schematy

*   Graphite (jasny/ciemny)
*   Solarized (jasny/ciemny)
*   Red Ochre (jasny/ciemny)
*   Midnight Blue (jasny/ciemny)
*   Forest Green (jasny/ciemny)
*   Sand Dune (jasny/ciemny)
*   Mauve Twilight (jasny/ciemny)
*   Nord (jasny/ciemny)

### 10.3 Obsługa okładek książek

*   Pobieranie okładek z internetu
*   Lokalne cache'owanie okładek
*   Automatyczne usuwanie przy usuwaniu książek
*   Obsługa AsyncImage dla wyświetlania

### 10.4 Wyszukiwanie online

Aplikacja integruje się z zewnętrznym API do wyszukiwania książek online (implementacja w NetworkService).

## 11. Przykładowy przepływ użytkownika


### 11.1 Dodawanie nowej książki z cytatem

1.  Użytkownik otwiera aplikację → RootView z TabView
2.  Przechodzi do zakładki "Książki" → BookListView
3.  Kliknie przycisk "+" → otwiera się SearchBooksView
4.  Wpisuje tytuł książki → NetworkService wyszukuje online
5.  Wybiera książkę z listy → QuoteViewModel.addBook()
6.  Książka zostaje dodana i pobrana okładka
7.  Użytkownik klika na książkę → BookDetailView
8.  Klika menu "..." → wybiera "Dodaj cytat"
9.  Otwiera się AddQuoteView → wprowadza tekst cytatu
10.  Zapisuje cytat → QuoteViewModel.addQuote()
11.  Cytat pojawia się na liście w BookDetailView

### 11.2 Zmiana schematu kolorów

1.  Użytkownik przechodzi do zakładki "Ustawienia"
2.  Klika "Schemat kolorów" → otwiera się ColorSchemeSelectionView
3.  Wybiera nowy schemat → ColorSchemeService.selectScheme()
4.  Cała aplikacja automatycznie zmienia kolory
5.  Ustawienia są zapisywane w UserDefaults

## 12. Potencjalne punkty do rozwoju


### 12.1 Funkcjonalności (TODO)

*   Synchronizacja danych z chmurą (iCloud, CloudKit)
*   Eksport cytatów do różnych formatów (PDF, EPUB)
*   Udostępnianie cytatów w mediach społecznościowych
*   Zaawansowane filtrowanie i sortowanie
*   Statystyki czytania
*   Grupowanie książek w kolekcje
*   Oceny i recenzje książek
*   Integracja z Goodreads API

### 12.2 Techniczne usprawnienia

*   Kompletna internacjonalizacja (i18n)
*   Testy jednostkowe i UI
*   Obsługa VoiceOver (accessibility)
*   Optymalizacja wydajności dla dużych bibliotek
*   Obsługa iPad (adaptive layout)
*   Dark Mode dla wszystkich widoków
*   Animacje przejść między widokami
*   Gesture recognizers dla szybkich akcji

### 12.3 Architektura

*   Wprowadzenie Repository Pattern
*   Dependency Injection Container
*   Coordinator Pattern dla nawigacji
*   Error Handling Strategy
*   Logging System
*   Configuration Management

### 12.4 Bezpieczeństwo i prywatność

*   Szyfrowanie lokalnych danych
*   Backup i recovery mechanizmy
*   Privacy Policy implementation
*   GDPR compliance

> ⚠️ **Uwaga:** Aplikacja znajduje się w fazie rozwoju. Aktualnie system schematów kolorów jest implementowany stopniowo – działa w pełni w `SettingsView`, częściowo w innych widokach. Zaleca się dokończenie implementacji kolorów we wszystkich widokach według wzorca z `SettingsView`.


## 13. Kontakt i dokumentacja


Kod źródłowy aplikacji dostępny jest w repozytorium GitHub: `https://github.com/ofmcap/Cytaty2App`

Dokumentacja została przygotowana w dniu: **29 czerwca 2025**

Wersja aplikacji: **1.0.0 (development)**