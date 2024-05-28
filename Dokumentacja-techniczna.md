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

Tworzy kopię głęboką obiektu przekazanego jako parametr funkcji. Jako parametr przyjmuje obiekt referencyjny.

#### `takeDownLetters`

Funkcja służy do ściągnięcia z planszy liter, które nie zostały zaakceptowane przez algorytm sprawdzający poprawność słów, czyli przetwarza współrzędne słów na planszy, usuwa niezaakceptowane litery z planszy i przywraca poprzednie elementy w ich miejsce (kafelki na przykład z premią punktową), jednocześnie aktualizując stany aplikacji.

#### `calculateNewTurn`

Przyjmuje aktualną turę użytkownika i zmienia ją na przeciwną, uwzględniając sytuację w ramach której czas drugiego użytkownika mógł się skończyć.

#### `handlePassRound`

Obsługuje zdarzenie związane z pominięciem kolejki w grze. Przyjmuje ona jeden parametr event, który jest obiektem zdarzenia.

#### `checkWords`

Weryfikuje poprawność ułożonych słów na planszy, aktualizuje stan gry i komunikację z serwerem oraz obsługuje różne warunki i błędy. Przyjmuje jeden parametr event, który jest obiektem zdarzenia (kliknięcie odpowiedniego przycisku). Funkcja sprawdza:

* czy nie zaszły zmiany na planszy,
* czy jest teraz tura aktualnego gracza,
* czy czas gracza nie skończył się.

Jeśli wszystkie warunki są spełnione, funkcja przetwarza planszę za pomocą `handleBlank`, która obsługuje Masełko. Następnie znajduje słowa na planszy, wywołując `findWords`, która zwraca tablicę słów oraz tablicę obiektów słów. Warunkiem koniecznym do wykonania następnych kroków funkcji jest sprawdzenie, czy centralne pole planszy (7,7) jest zaakceptowane - czy słowo przechodzi przez środek planszy, co jest wymagane wobec pierwszego utworzonego słowa. Jeśli nie, sprawdza, czy nowe słowa są połączone z już istniejącymi słowami za pomocą `checkNeighbourhood`, co oznacza, że mamy do czynienia z kolejnymi dokładanymi na planszę słowami. Jeśli słowa są poprawnie połączone, funkcja ponownie znajduje słowa na planszy, aby odnaleźć te słowa, które zostały ułożone w danej turze (nie interesują nas poprzednie, które znajdują się już na planszy). Następnie obliczane są punkty za powstałe w wyniku dołożenia liter słowa za pomocą `calculatePoints`, co zwraca sumę punktów za słowa (_wordsSum_) oraz sumę punktów za litery (`wordSum`). Przefiltrowane słowa są wysyłane do serwera za pomocą sendWordsToServer w celu weryfikacja ich istnienia w bazie danych słów dopuszczalnych. Jeśli się w niej znajdują, to:

* Następuje aktualizacja właściwości _isAccepted_ dla słów za pomocą `updateAcceptedProperty`,
* aktualizacja punktów gracza za pomocą `updatePoints`,
* wysyła żądanie przyznania nowych liter za pomocą `emitNewLettersRequest`,
* wyznacza nową turę za pomocą `calculateNewTurn` i aktualizuje stan gry, wysyłając dane z planszy za pomocą socketu.

W przeciwnym wypadku, funkcja usuwa litery z planszy za pomocą `takeDownLetters`, wyznacza nową turę za pomocą `calculateNewTurn`, aktualizuje stan gry oraz wysyła informację o nowej turze.

### BoardUtils.jsx

Zajmuje się obsługą logiki gry planszowej, szczególnie związanej z zarządzaniem planszą, literami i mechaniką przeciągania oraz upuszczania kafelków. Całość tych funkcji pozwala na dynamiczne zarządzanie stanem gry planszowej, obsługując zarówno inicjalizację, jak i interakcje użytkownika w trakcie gry.

#### `getTileClass`

Zwraca odpowiednią klasę CSS w zależności od typu pola przekazanego jako parametr type. Dzięki temu jest realizowane dynamiczne przypisywanie klasy CSS do różnych typów pól na planszy w grze.

#### `initializeLetterMap`

Tworzy i zwraca mapę liter z ich ilościami i punktami, która jest używana w grze do zarządzania literami oraz obliczania punktów. Funkcja nie przyjmuje żadnych parametrów.

#### `initializeBoardData`

Tworzy początkowy układ danych planszy, który określa właściwości każdego pola na planszy, takie jak pozycja, typ pola, klasa CSS, litera, gracz i stan akceptacji. Funkcja ta nie przyjmuje żadnych parametrów i zwraca dwuwymiarową tablicę obiektów reprezentujących pola na planszy.

#### `initializeBlockLetters`

Losowo wybiera literę z dostępnych liter i dodaje ją do listy liter, które mogą być użyte w grze np. do przyznania danemu graczowi. Aktualizuje również mapę liter, zmniejszając licznik dostępnych liter dla wybranej litery. Funkcja przyjmuje cztery parametry:

* `wordBlockLetters` : tablica liter, które mogą być używane w grze.
* `letterMap` : mapa liter z ich ilościami i punktami.
* `setWordBlockLetters` : funkcja do ustawiania nowej wartości dla _wordBlockLetters_(litery przyznane użytkownikowi).
* `setLetterMap` : funkcja do ustawiania nowej wartości dla _letterMap_.

#### `handleDrop`

Zarządza operacją przeciągania i upuszczania kafelków na planszy gry, dbając o to, że zmiany są odpowiednio śledzone i stany planszy są aktualizowane. 
Jeśli pole, na które upuszczono kafelek, jest puste, kafelek jest umieszczany na tym polu. Obsługuje przenoszenie kafelka z jednej pozycji na drugą na planszy, przywracając jednocześnie poprzednie pole. Aktualizuje stan planszy i listę dostępnych liter po przeniesieniu kafelka.

#### `handleDragStartMain`

Funkcja odpowiedzialna za rozpoczęcie operacji przeciągania głównego kafelka na planszy gry. Przyjmuje trzy parametry:

* `event` : obiekt zdarzenia przeciągania.
* `x, y` : współrzędne pozycji kafelka na planszy.
* `setDraggedMain` : funkcja do ustawiania stanu _draggedMain_, który przechowuje informacje o przeciąganym kafelku.

### ChatBlock.jsx

Komponent renderuje interfejs czatu, który zawiera historię wiadomości, pole tekstowe do wprowadzania nowych wiadomości oraz przycisk do wysyłania wiadomości. Wykorzystuje obiekt _socket.io_ do komunikacji z serwerem. Przechwytuje i wysyła wiadomości między graczami za pomocą zdarzeń `sendMessage` i `receiveMessage`. Ogólnie rzecz biorąc, jest odpowiedzialny za zapewnienie interaktywnego interfejsu i realizację komunikacji w czasie rzeczywistym między graczami podczas rozgrywki.

### Header.jsx

Prosty komponent, który renderuje górny pasek nagłówka strony gry.

### ScoreBoard.jsx

Renderuje tablicę wyników gry, czyli informacje o wynikach dla każdego gracza, wraz z dodatkowymi stylami wyróżniającymi aktualnego gracza, czyli tego, który ma obecnie turę - ruch.

### ScrabbleAlgorithms.jsx

#### `sendWordsToServer`

Wysyła słowa przeznaczone do weryfikacji na serwer. Przyjmuje jeden parametr: tablicę słów do weryfikacji. Wykorzystuje asynchroniczne wywołanie API HTTP za pomocą biblioteki _Axios_. Wywołanie to jest opakowane w blok _try...catch_ w celu obsługi ewentualnych błędów. Jeśli zapytanie zakończy się sukcesem, funkcja zwraca dane odpowiedzi, które są wynikiem weryfikacji słów na serwerze. W przypadku wystąpienia błędu, funkcja nie zwraca żadnych danych.

#### `checkNeighbourhood`

Sprawdza sąsiedztwo słów na planszy gry, czy nowe słowo na planszy ma sąsiadów z już zaakceptowanymi polami (czyli słowa ułożone w innych, wcześniejszych  turach). Jako parametry przyjmuje tablicę słów, które są sprawdzane pod kątem sąsiedztwa oraz planszę, która zawieraja informacje o literach na każdym polu. Wewnątrz funkcji tworzona jest tablica _acceptedCoords_, która zawiera współrzędne pól na planszy, które są już zaakceptowane (gdzie już znajdują się litery). Dla każdego słowa z tablicy _words_, funkcja sprawdza, czy litery tego słowa sąsiadują z już zaakceptowanymi polami na planszy. Jeśli każda litera słowa ma sąsiada na planszy, zwraca _true_, w przeciwnym razie zwraca _false_. Sąsiedztwo jest wymagane, ponieważ tworzone słowa muszą przylegać do siebie.

#### `validateBlankLeyyer`

Służy do sprawdzania poprawności wprowadzonej wartości litery w grze, w przypadku położenia przez użytkownika Masełka (blanka) na planszy. Jako parametr przyjmuje literę poddawaną weryfikacji. Wewnątrz funkcji tworzony jest wzorzec wyrażenia regularnego, który dopuszcza tylko jedną dużą lub małą literę alfabetu polskiego (łącznie z literami z ogonkami: ĄĆĘŁŃÓŚŹŻ). Na koniec sprawdza, czy wartość litery pasuje do wzorca za pomocą metody _test()_.

#### `handleBlank`

Obsługuje sytuację, gdy na planszy gry położony został pusty kafelek - masełko i wymaga od użytkownika wprowadzenia odpowiedniej litery dla tego kafelka. Parametry funkcji to:

* `boardData` : plansza.
* `setBoardData` : funkcja do aktualizacji danych na planszy.

Iteruje po każdym polu planszy i sprawdza, czy dane pole jest pustym kafelkiem na nie zaakceptowanym polu. Jeśli tak, prosi użytkownika o wprowadzenie litery za pomocą metody _prompt_. Wprowadzona litra jest poddawana weryfikacji za pomocą funkcji `validateBlankLetter`.  Jeśli litera spełnia wymogi, to aktualizowany jest stan planszy, przypisując wprowadzoną literę do pola pustego kafelka.

#### `findWords`

Funkcja analizuje planszę gry w poziomie i pionie w celu znalezienia ułożonych słów. Następnie wewnątrz funkcji tworzona jest lista ułożonych słów oraz tablica obiektów, które reprezentują ułożone słowa, zawierając współrzędne oraz litery. Jako parametry przyjmuje:

* `boardData` : plansza, zawierająca informacje o literach na każdym polu planszy.
* `isAccepted (domyślnie false)` : flaga określająca, czy funkcja ma uwzględniać tylko zaakceptowane słowa. Jeśli _true_, uwzględnia tylko słowa, które zostały już zaakceptowane.

#### `mapWordsToCoords`

Funkcja zwraca przekształconą tablicę obiektów, w której współrzędne x i y zostały zamienione miejscami. Przyjmuje parametr _wordObjArray_, czyli tablicę obiektów reprezentujących ułożone słowa na planszy, zapisujących ich współrzędne x i y oraz litery.

#### `mapToWords`

Funkcja zwraca tablicę, w której każdy element to jedno ułożone słowo na planszy, zapisane jako ciąg liter. Przyjmuje tablicę obiektów _wordObjArrayFull_, gdzie każdy obiekt reprezentuje ułożone słowo, przechowując informacje o jego literach tworzących. Następnie dla stosuje metodę _flatMap_ w celu pobrania liter z obiektów i łączy te litery w jedno słowo za pomocą metody join.

#### `filterWords`

Służy do filtrowania słów na podstawie ich położenia na planszy. Funkcja przyjmuje dwie tablice obiektów wordObjArray i wordObjAcceptedArray, które reprezentują ułożone słowa na planszy: wszystkie oraz te zaakceptowane (ułożone w dotychczasowej rozgrywce). Następnie przekształca je na tablice współrzędnych liter za pomocą funkcji `mapWordsToCoords`. Kolejnym krokiem jest przekształcenie tablicy _wordObjAcceptedArray_ na tablicę współrzędnych i odfiltrowanie słów, które nie zostały zaakceptowane. Wynikiem jest tablica zawierająca współrzędne liter słów, które **nie zostały zaakceptowane**.

#### `calculatePoints`

Służy do obliczania punktów za ułożone słowa. Przyjmuje trzy parametry:

* `wordsCoordsArray` : tablica zawierająca współrzędne liter ułożonych słów. 
* `boardData` : tablica reprezentująca stan planszy. 
* `letterMap` : mapa liter, która przyporządkowuje punkty każdej literze. 

Funkcja wykorzystuje pomocnicze funkcje `getLetterPoints` i `getLetterBonuses` do uzyskania punktów za literę oraz bonusów za pola na planszy. Zwraca obiekt zawierający sumę punktów dla wszystkich słów oraz tablicę sum punktów dla poszczególnych słów.

### Tile.jsx

Ten komponent reprezentuje i renderuje pojedyncze pole - kafelek na planszy gry. Każde pole może być puste lub zawierać literę, a także być przeciągalne (jeśli nie zostało jeszcze zaakceptowane na planszy).

Właściwości:

* `col` : obiekt reprezentujący dane o kafelku na planszy.
* `colIndex` : indeks kolumnowy.
* `rowIndex` : indeks wierszowy.
* `BoardElems` : obiekt zawierający różne funkcje i stany związane z planszą gry.

#### `getPolishTileClass`
 
Konwertuje klasy pól na planszy na polskie nazwy (np. 'TW' na 'POTRÓJNA PREMIA SŁOWNA'). Używa klas CSS zdefiniowanych w pliku _style_main_view.module.css_ do stylizacji.

### UserPanel.jsx

Komponent służy do wyświetlania informacji o graczach oraz odliczania czasu gry dla każdego z nich. Dodatkowo, informuje o aktualnie aktywnym graczu poprzez zmianę koloru ikony ognia.

#### `initializeTime`

Inicjalizuje czas na podstawie przekazanego argumentu _time_. Funkcja używa instrukcji switch do wybrania odpowiedniej opcji. Zwraca obiekt _moment.js_ reprezentujący odpowiednią wartość czasu. Domyślnie, jeśli żadna z opcji nie pasuje, zwracany jest czas 15 minut.

### WordsBlock.jsx

Odpowiada za wyświetlanie liter gracza oraz obsługę podstawowych interakcji z nimi, takich jak przeciąganie, upuszczanie i klikanie.

#### `handleLetterChange`

Zajmuje się zmianą koloru tła elementu div po jego kliknięciu. Jest to prosty mechanizm, który zmienia kolor tła pomiędzy zielonym a żółtym.

## LoginRegister

Komponent ten zawiera kod realizujący obsługę widoków poświęconych logowaniu i rejestracji użytkowników oraz zasad szczegółowych gry.

### ExtendedRules.jsx

Tworzy komponent o nazwie ViewRules, który wyświetla zasady gry Liternik. Komponent zawiera szczegółowe informacje na temat gry, w tym jej cel, podstawowe zasady, sposoby tworzenia słów, punktację oraz zakończenie gry. Wewnątrz znajduje się kilka sekcji, które są odpowiednio sformatowane i zawierają nagłówki, aby ułatwić nawigację. Zasady gry zostały także wzbogacone o obrazy ilustrujące różne sytuacje na planszy, co pomaga lepiej je zrozumieć. 

### LoginRegister.jsx

Realizuje funkcjonalność obsługi logowania i rejestracji użytkowników, przy użyciu komunikacji z backendem za pomocą zapytań HTTP. Dodatkowo, zapewnia wyświetlanie podstawowych, skróconych zasad gry dla użytkowników na panelu logowania/rejestracji.

#### `handleChange`

Aktualizuje stan danych formularza w odpowiedzi na zmiany wprowadzane przez użytkownika w jego polach. Przyjmuje parametr event, który jest przekazywany do funkcji automatycznie przy wywołaniu w momencie zmiany wartości w polu formularza.

#### `validateLogin`

Służy do sprawdzania poprawności formatu wprowadzonej nazwy użytkownika (loginu) - czy jest zgodny z określonymi kryteriami, a mianowicie czy składa się z co najmniej 6 znaków alfanumerycznych. Nie przyjmuje ona żadnych parametrów.

#### `validatePassword`

Służy do sprawdzania poprawności formatu wprowadzonego hasła użytkownika. Podobnie jak funkcja `validateLogin`, nie przyjmuje ona żadnych parametrów. Zaproponowane przez użytkownika hasło musi składać się z co najmniej 6 znaków, zawierać co najmniej jedną małą literę, jedną wielką literę, jedną cyfrę oraz jeden znak specjalny.

#### `handleRegisterSubmit`

Funkcja odpowiedzialna za obsługę logiki rejestracji użytkownika po kliknięciu przycisku "Zarejestruj" w formularzu rejestracji. Najpierw sprawdza poprawność wprowadzonego loginu i hasła. Jeśli dane są poprawne, próbuje wysłać je do serwera poprzez zapytanie HTTP POST. Po pomyślnym zarejestrowaniu użytkownika, czyszczone są pola formularza, a w przypadku błędu wyświetlany jest komunikat o niepowodzeniu.

#### `handleLoginSubmit`

Funkcja ta zajmuje się obsługą procesu logowania użytkownika. Po kliknięciu przycisku "Zaloguj się" w formularzu logowania, funkcja próbuje wysłać dane logowania do serwera. Jeśli dane są poprawne i logowanie przebiega pomyślnie, użytkownik zostaje przekierowany na stronę profilu.

#### `changeLoginState`

Umożliwia dynamiczną zmianę widoku między formularzem rejestracji a formularzem logowania, w zależności od aktualnego stanu strony.

#### `handleDisplayRules`

Jest wywoływana w momencie kliknięcia na link "Wyświetl zasady szczegółowe". Jej działanie polega na przekierowaniu użytkownika na stronę zawierającą szczegółowe zasady gry.

## UserProfile

Odpowiada za wyświetlanie panelu użytkownika, umożliwiającego mu zarządzanie swoim kontem oraz rozpoczynanie nowych gier z innymi graczami, wykorzystując komunikację z serwerem za pomocą API oraz gniazdka socketowego do wymiany danych w czasie rzeczywistym.

### userProfile.jsx

#### `getTokenCookie`

Służy do pobierania wartości ciasteczka zawierającego token autoryzacyjny użytkownika. Nie przyjmuje żadnych parametrów, ponieważ pobiera ciasteczka bezpośrednio z przeglądarki.

#### `getUserIdCookie`

Służy do pobierania identyfikatora użytkownika z ciasteczka zawierającego informacje o użytkowniku. Nie przyjmuje żadnych parametrów.

#### `handleLogout`

Odpowiada za wylogowanie użytkownika z aplikacji poprzez wysłanie żądania wylogowania do serwera, usunięcie tokena autoryzacyjnego z przeglądarki, oraz emisję zdarzenia _userLogout_ przez socket.io.

#### `handleGameStart`

Jest odpowiedzialna za rozpoczęcie nowej gry. Po przechwyceniu zdarzenia przycisku sprawdza, czy wszystkie wymagane opcje (język, czas, plansza i wybrany przeciwnik) zostały wybrane. Jeśli któreś z tych pól nie zostało wybrane, wyświetla się alert. W przeciwnym razie funkcja emituje zdarzenie _gameRequest_ za pomocą socket.io, przekazując wybrane opcje gry oraz login użytkownika, który wysyła żądanie. Funkcja nie przyjmuje żadnych parametrów.

#### `acceptRejectProposal`

Służy do akceptacji lub odrzucenia propozycji rozpoczęcia nowej gry. Gdy zostanie wywołana, sprawdza, czy obiekt zawierający informacje o zalogowanym użytkowniku istnieje. Następnie wyświetla okno dialogowe z pytaniem, czy użytkownik chce rozpocząć grę z danym graczem. Jeśli użytkownik zaakceptuje propozycję, emituje zdarzenie _acceptedProposal_, przekazując informacje o grze. Następnie przekierowuje użytkownika na stronę gry. Funkcja przyjmuje trzy parametry: 

* `receiverPlayer` : -gracz, który otrzymał propozycję gry.
* `senderPlayer` : gracz, który wysłał propozycję gry.
* `time` : czas trwania gry.

#### `senderPlayerNavigate`

Jest odpowiedzialna za przekierowanie użytkownika na stronę gry z określonymi parametrami, takimi jak gracz odbiorca (`receiverPlayer`), gracz wysyłający (`senderPlayer`), czas trwania gry (`time`) oraz login zalogowanego użytkownika (`userInfo.Login`).

# ProtectedRoutes.jsx

Definiuje komponent, który sprawdza ważność _tokena_ uwierzytelniającego i na tej podstawie albo renderuje chronione trasy, albo przekierowuje użytkownika do strony logowania.

# SocketProvider.jsx

Tworzy kontekst _SocketContext_. Komponent _SocketProvider_ tworzy nowe połączenie _socket.io_, jeśli nie istnieje jeszcze aktywne połączenie, a następnie udostępnia ten obiekt socket.io za pomocą utworzonego wcześniej kontekstu.

# Kontrolery - `controllers/:`

## boardController.js

Definiuje funkcje obsługujące żądania klienta dotyczące weryfikacji słów oraz inicjalizacji mapy liter używanych w grze. Przed przetworzeniem żądania,  weryfikują token użytkownika. Po pomyślnym zweryfikowaniu, wykonują odpowiednie operacje i zwracają wyniki jako odpowiedzi HTTP. 

#### `checkWords`

Sprawdza poprawność przesłanych słów.

#### `initializeLetterMap`

Funkcja żądania inicjalizacji mapy liter używanej w grze.

## userController.js

Definiuje funkcje obsługujące operacje związane z użytkownikami w aplikacji m.in takie jak dodawanie nowego użytkownika, logowanie, wylogowywanie, pobieranie danych użytkownika, aktualizację statystyk użytkownika. 

#### `addUser`

#### `loginUser`

#### `logoutUser`

#### `getToken`

#### `getUserData`

#### `updateStatistics`

# Modele - `models/:`

# "Drogi" - `routes/:`

# Serwer - `server/:`

# `App.jsx`

Definiuje główną aplikację z routingiem za pomocą _react-router-dom_. Umożliwia nawigację między różnymi stronami aplikacji, w tym chronionymi trasami, które wymagają uwierzytelnienia.

* **BrowserRouter** - zarządza routowaniem.
* **Routes** - definiuje różne ścieżki URL.
* **ProtectedRoutes** - zabezpiecza dostęp do niektórych tras.
* **MainGamePage** - renderuje główną stronę gry z komponentami Header, Board i ChatBlock.
* **LoginRegister** i **ExtendedRules** - są dostępne dla wszystkich użytkowników.
* **App** - eksportuje główną aplikację.

# `main.jsx`

Tworzy korzeń aplikacji - opakowuje główny komponent **App** w _SocketProvider_ i _React.StrictMode_, a następnie renderuje całą strukturę do elementu DOM o identyfikatorze root. Dzięki temu aplikacja może korzystać z kontekstu socketów do komunikacji w czasie rzeczywistym.

# `VerifyToken.js`

Funkcja `verifyToken` sprawdza, czy w ciasteczkach znajduje się ważny _token_ JWT. Jeśli _token_ jest prawidłowy, przypisuje dekodowane dane do _req.user_ i przechodzi do następnego middleware. Jeśli _token_ jest nieprawidłowy, zwraca błąd 401 z odpowiednim komunikatem.