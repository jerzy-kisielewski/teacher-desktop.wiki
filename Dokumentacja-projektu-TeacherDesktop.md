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

Kluczowe elementy:
   * start(Stage stage): Metoda ta jest punktem wejścia aplikacji JavaFX. Inicjalizuje główne elementy interfejsu:
   * Topbar - górny pasek narzędzi
   * GroupsSidebar - boczny pasek grup
   * Chat - główny obszar czatu
   * BorderPane layout: Używany do ustawienia rozmieszczenia komponentów w głównym oknie.
   * Scene scene: Tworzy scenę o rozmiarze 800x600, która jest wyświetlana na głównej scenie (stage).

### Chat
Klasa odpowiedzialna za wyświetlanie i zarządzanie wiadomościami w czacie. Wiadomości są ładowane z pliku JSON (messages.json), a następnie wyświetlane po odpowiedniej stronie okna, w zależności od tego, czy wiadomość pochodzi od gospodarza (host) czy od innych użytkowników.

Kluczowe elementy:
   * initHBox(): Inicjalizuje układ HBox z dwoma VBoxami (leftSide i rightSide) do wyświetlania wiadomości.
   * initMessages(): Wczytuje wiadomości z pliku messages.json i dodaje je do odpowiednich VBoxów.
   * showHostMessage(JSONObject message) oraz showMessage(JSONObject message): Metody do wyświetlania wiadomości w odpowiednim stylu, w zależności od tego, czy wiadomość pochodzi od hosta, czy od innych użytkowników.

### Topbar
Klasa odpowiedzialna za górny pasek nawigacyjny, który zawiera menu oraz przyciski do szybkiego dostępu do różnych funkcji aplikacji.

Kluczowe elementy:
   * ImageView dla różnych ikon.
   * MenuButton burger: Menu z opcjami takimi jak "Otwórz", "Zapisz", "Ustawienia", "Drukuj" i "Wyjdź".
   * Button dla poszczególnych funkcji (grupy, czat, vcs).
   * Label chatLabel: Etykieta z napisem "CZAT".
   * Obsługa akcji dla poszczególnych przycisków i elementów menu.

### DataStoreManager
Klasa odpowiedzialna za zarządzanie danymi aplikacji, w tym za pobieranie adresu IP gospodarza oraz zarządzanie listą workspace'ów.

Kluczowe elementy:
   * DataStore: Wewnętrzna klasa statyczna przechowująca listę przestrzeni roboczych i adres IP hosta.
   * saveWorkSpaces(): Metoda zapisująca przestrzenie robocze.
   * setHostIp(): Metoda ustawiająca adres IP hosta na podstawie danych z arp.

### GroupsSidebar
Klasa odpowiedzialna za panel boczny z listą grup. Umożliwia szybki dostęp do różnych grup użytkowników.

### Message
Klasa reprezentująca wiadomość w aplikacji. Zawiera informacje o workspace'ie, treści wiadomości oraz dacie utworzenia.

Kluczowe elementy:
   * Workspace workspace: Przestrzeń robocza, z której pochodzi wiadomość.
   * String message: Treść wiadomości.
   * String created: Data utworzenia wiadomości.

### Workspace
Klasa reprezentująca workspace (środowisko pracy) użytkownika. Zawiera informacje o adresie IP oraz imieniu i nazwisku użytkownika.

Kluczowe elementy:
   * String ip: Adres IP przestrzeni roboczej.
   * String firstName: Imię użytkownika przestrzeni roboczej.
   * String lastName: Nazwisko użytkownika przestrzeni roboczej.

# 4. Instalacja i uruchomienie
1. Do prawidłowego działania aplikacji potrzebny będzie pakiet net-tools. Instalacja na linuksie z rodziny Debian:    
`sudo apt install net-tools`.
2. Klonowanie repozytorium:
`git clone https://github.com/jerzy-kisielewski/teacher-desktop.git`

3. Budowanie projektu:
   * Upewnij się, że masz zainstalowaną Javę oraz Maven/Gradle.
   * W katalogu głównym projektu uruchom: `mvn clean install` lub `gradle build`

4.Uruchamianie aplikacji:
   * W katalogu głównym projektu uruchom: `mvn javafx:run` lub `gradle run`