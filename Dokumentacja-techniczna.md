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

Komponent odpowiadający za obsługę oraz renderowanie: kafelków, planszy oraz litery umiejscowione pod planszą. Znajdują się w nim m. in. funkcje odpowiedzialne za aktualizację punktów, wymianę liter, obsługę przeciągania liter na planszę. Jest to jeden z ważniejszych komponentów projektu.

### Board.jsx

#### `updateStatistics`

Funkcja asynchroniczna wysyłająca żądanie aktualizacji statystyk gracza na serwer. Przyjmuje jako parametry nazwę użytkownika oraz informację o wyniku gry: wygrana, przegrana lub remis. Funkcja używa tokenu do weryfikacji, a następnie przekierowuje użytkownika na widok Panelu Gracza. Wywoływana jest po zakończeniu rozgrywki między graczami.

#### `updatePoints`

Funkcja aktualizująca punkty graczy i przesyłająca je do serwera za pomocą socketów. Modyfikuje stan punktów gracza po wykonaniu nowego ruchu: zarówno sumę punktów, jak i mapę punktów dla poszczególnych słów. Jako parametry przyjmuje:
* `newPoints` : Liczba punktów, którą należy dodać do aktualnej sumy punktów gracza.
* `wordSum` : Tablica zawierająca sumy punktów dla każdego słowa, które zostało ułożone.
* `words` : Tablica słów, które zostały ułożone w aktualnym ruchu.

Tworzy nową mapę _wordsPointsMap_, gdzie kluczami są obiekty zawierające słowo i liczbę jego wystąpień, a wartościami są odpowiednie sumy punktów dla tych słów. Dla każdego słowa w tablicy _words_, oblicza liczbę jego wystąpień i dodaje je do mapy z odpowiednią sumą punktów. Jeśli zalogowany gracz jest odbiorcą (_receiverPlayer_), funkcja aktualizuje stan punktów dla _firstUserPoints_. Jeśli zalogowany gracz jest nadawcą (_senderPlayer_), funkcja aktualizuje stan punktów dla _secondUserPoints_. Emituje zdarzenie, aby poinformować serwer o nowych punktach gracza i zaktualizowanej mapie punktów.

#### `updateAcceptedProperty`

Funkcja aktualizująca stan planszy. Parametrem wywołania jest tablica słów, które mają zostać zaakceptowane na planszy. Na wstępnie w funkcji tworzona jest kopia tablicy _boardData_ , a następnie zapisywana do _boardDataCopy_. Iteruje przez każde słowo w tablicy _words_ i każdą literę w słowie. Przekształca tablicę _boardDataCopy_ w jednowymiarową tablicę, a następnie sprawdza każdą komórkę - czy jej właściwość _letter.value_ jest równa aktualnej literze. Jeśli tak, ustawia właściwość _isAccepted_ tej komórki na _true_. Aktualizuje stan _boardData_ za pomocą funkcji `setBoardData`, przekazując zmodyfikowaną kopię _boardDataCopy_.

#### `handleChangeLetters`

Obsługuje proces wymiany liter przez gracza. Sprawdza różne warunki, takie jak czy jest tura gracza, czy nie ma już liter na planszy oraz czy limit wymian nie został przekroczony. Następnie wymienia litery zaznaczone przez gracza na nowe. Jako parametr przyjmuje _event_, czyli obiekt zdarzenia wywołanego przez interakcję użytkownika - w tym przypadku kliknięcie przycisku odpowiedzialnego za wymianę liter. Na wstępie jest wykonywane sprawdzenie:
* czy na planszy istnieją litery, które nie zostały jeszcze zaakceptowane za pomocą funkcji `ifIsAcceptedFalseExist`. 
* czy obecnie jest tura gracza. Jeśli nie jest, informuje użytkownika o niemożności wymiany liter
* czy liczba wymian liter przez gracza nie przekroczyła limitu (3 wymiany).

Przechodzi przez litery gracza i sprawdza tło odpowiadających im elementów DOM, aby znaleźć zaznaczone litery. Jeśli litera jest zaznaczona, czyli tło ma kolor zielony, to jej zawartość dodawana jest do tablicy, a kolor tła jest resetowany. Jeśli jest pusta, oznacza to, że nie wybrano żadnych liter do wymiany. Dokonywana jest filtracja liter użytkownika w celu usunięcia z niej przeznaczonych do wymiany. Wysyłane jest żądanie przydzielenia nowych liter oraz o zwiększenie licznika wymiany liter. Po wymianie liter aktualizowana jest tura za pomocą funkcji `calculateNewTurn`. Na koniec emituje się nową turę z jej nową wartością.

#### `ifIsAcceptedFalseExist` 

Bezparametrowa funkcja weryfikująca, czy na planszy znajdują się litery, które nie zostały jeszcze zaakceptowane. Przeszukuje planszę, aby znaleźć **pierwszą** niezaakceptowaną literę. Jeśli taka litera zostanie znaleziona, funkcja ją zwraca. Jeśli nie, zwraca undefined.

#### `modifyPreviousBoardElements`

Funkcja pomocnicza używana w celu zapisywania poprzednich ruchów na planszy, co umożliwia późniejszy dostęp do nich. Parametrem wywołania są x i y reprezentujące współrzędne kafelka na planszy. Funkcja pobiera współrzędne upuszczonego kafelka i przechowuje go w zmiennej _droppedTile_. Dodaje sklonowany kafelek do listy poprzednich elementów planszy i aktualizuje stan _previousBoardElements_ za pomocą funkcji `setPreviousBoardElements`, ustawiając go na nową zaktualizowaną listę zawierającą dodany kafelek.

#### `setPointerEvents`

Ustawia punkty zdarzeń podczas przeciągania. Jako parametr przyjmuje event. Jeśli element docelowy zdarzenia przynależy do klasy _words-block_, ustawia go jako przeciągany - **dragged**.

#### `renderBoardTiles`

Bezparametrowa funkcja, która korzysta z właściwości dostępnych w komponencie Board. Używana do wygenerowania listy liter, które gracz może przeciągnąć i upuścić na planszę. Każda litera jest reprezentowana przez osobny komponent `WordBlockLetters`.

#### `handleDropMain`

Funkcja odpowiedzialna za obsługę zdarzenia _onDrop_ dla kafelków reprezentujących litery użytkownika.

#### `structuredClone`

* `obj`: Obiekt referencyjny

Tworzy kopię głęboką obiektu przekazanego jako parametr funkcji.

### `takeDownLetters`

Funkcja służy do ściągnięcia z planszy liter, które nie zostały zaakceptowane przez algorytm sprawdzający poprawność słów.

### `calculateNewTurn`

* `turn`: Aktualna tura

Przyjmuje aktualną turę użytkownika i zmienia ją na przeciwną, uwzględniając sytuację w ramach której czas drugiego użytkownika mógł się skończyć.





