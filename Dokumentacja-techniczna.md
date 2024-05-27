Niniejsza dokumentacja techniczna opisuje strukturę projektu aplikacji webowej bazującej na popularnej grze Scrabble. Projekt został stworzony przy użyciu technologii Node.js oraz React, łącząc logikę serwera i klienta w jednolitą i łatwą do zarządzania strukturę. Celem aplikacji jest umożliwienie użytkownikom gry w Scrabble online, z pełnym wsparciem dla interaktywnej planszy, zarządzania użytkownikami oraz komunikacji w czasie rzeczywistym.

# Struktura Katalogów

Projekt jest podzielony na kilka głównych katalogów, z których każdy pełni określoną rolę:

* `dist/:` Katalog zawierający pliki wynikowe generowane podczas procesu budowania aplikacji. Zawiera zasoby statyczne i główny plik HTML aplikacji. <br />

* `node_modules/:` Katalog zawierający wszystkie zainstalowane zależności Node.js wymagane do uruchomienia projektu.<br />

* `src/: `Główny katalog źródłowy, w którym znajdują się wszystkie pliki z kodem aplikacji. Jest podzielony na kilka podkatalogów, w tym:<br />

   *  `components/:` Zawiera kontrolery, style CSS oraz komponenty React podzielone na moduły.<br />

   *   `models/:` Modele danych używane w aplikacji do zarządzania logiką biznesową.<br />

   *  `routes/:` Definicje tras serwera, które określają, jak aplikacja reaguje na różne zapytania HTTP.<br />

   *  `server/:` Pliki związane z konfiguracją i logiką serwera, w tym zarządzanie stanem gry oraz komunikacja przez WebSocket.<br />

   *  `utils/:` Dodatkowe pliki i skrypty pomocnicze używane w aplikacji.<br />

* `.gitignore:` Plik określający, które pliki i katalogi mają być ignorowane przez system kontroli wersji Git.<br />

* `package.json:` Plik konfiguracyjny npm zawierający informacje o projekcie, jego zależnościach oraz skryptach do uruchamiania różnych zadań.<br />

* `README.md:` Główny plik dokumentacji projektu, zawierający podstawowe informacje dotyczące uruchamiania i używania aplikacji.<br />

# Komponenty - `components/:`

## Board


### Board.jsx




