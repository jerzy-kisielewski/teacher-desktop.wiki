# Spis treści
1. Opis projektu

2. Struktura projektu

3. Opis działania

4. Opis klas
   * MainApplication
   * Chat
   * Topbar
   * DataStoreManager
   * GroupsSidebar
   * Message
   * Workspace

5. Instalacja i uruchomienie


# 1. Opis projektu
TeacherDesktop to aplikacja desktopowa napisana w języku Java z wykorzystaniem JavaFX, której celem jest ułatwienie pracy nauczycielom poprzez oferowanie narzędzi do zarządzania grupami, komunikacji oraz innych funkcji przydatnych w codziennej pracy.

# 2. Struktura projektu
* MainApplication.java
* Chat.java
* Topbar.java
* DataStoreManager.java
* GroupsSidebar.java
* Folder entities:
   * Message.java
   * Workspace.java

# 3. Opis działania
Aplikacja uruchamia główne okno (Stage) z trzema głównymi komponentami:
1. Górny pasek nawigacyjny (Topbar).
2. Panel boczny z listą grup (GroupsSidebar).
3. Główny panel czatu (Chat).

### MainApplication
Główna klasa aplikacji odpowiedzialna za uruchomienie i inicjalizację okna głównego.

### Chat
Klasa odpowiedzialna za wyświetlanie i zarządzanie wiadomościami w czacie. Wiadomości są ładowane z pliku JSON (messages.json), a następnie wyświetlane po odpowiedniej stronie okna, w zależności od tego, czy wiadomość pochodzi od gospodarza (host) czy od innych użytkowników.

### Topbar
Klasa odpowiedzialna za górny pasek nawigacyjny, który zawiera menu oraz przyciski do szybkiego dostępu do różnych funkcji aplikacji.

### DataStoreManager
Klasa odpowiedzialna za zarządzanie danymi aplikacji, w tym za pobieranie adresu IP gospodarza oraz zarządzanie listą workspace'ów.

### GroupsSidebar
Klasa odpowiedzialna za panel boczny z listą grup. Umożliwia szybki dostęp do różnych grup użytkowników.

### Message
Klasa reprezentująca wiadomość w aplikacji. Zawiera informacje o workspace'ie, treści wiadomości oraz dacie utworzenia.

### Workspace
Klasa reprezentująca workspace (środowisko pracy) użytkownika. Zawiera informacje o adresie IP oraz imieniu i nazwisku użytkownika.

# 4. Instalacja i uruchomienie
1. Klonowanie repozytorium:
`git clone <URL_REPOZYTORIUM>`

2. Budowanie projektu:
   * Upewnij się, że masz zainstalowaną Javę oraz Maven/Gradle.
   * W katalogu głównym projektu uruchom: `mvn clean install` lub `gradle build`

3.Uruchamianie aplikacji:
   * W katalogu głównym projektu uruchom: `mvn javafx:run` lub `gradle run`