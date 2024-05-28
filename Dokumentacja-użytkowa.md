# Wprowadzenie

Celem tej dokumentacji jest dostarczenie szczegółowych informacji na temat funkcji, konfiguracji oraz użytkowania naszego narzędzia. Aplikacja "Liternik" to interaktywna gra słowna, opierająca się na istniejącej i dobrze znanej grze Scrabble, która umożliwia graczom rywalizację w układaniu słów na planszy. Głównym celem jest udostępnienie użytkownikom środowiska, w którym będą mogli nie tylko rywalizować między sobą, walcząc o każdy punkt, ale także spędzić miło czas. Gra pozwala nie tylko na zdobywanie punktów, ale także komunikację graczy między sobą. Nadrzędnym, jednak jej założeniem jest wyłonienie zwycięzcy, czyli gracza, który uzyska największą liczbę punktów za umiejętne ułożenie słów z dostępnych liter, w określonym czasie.

Główne funkcjonalności obejmują:
1. Wybór czasu trwania rozgrywki.
2. Panel użytkownika z jego statystykami.
3. User-friendly planszę.
4. Interakcję między graczami w grze - czat.
5. Rozwinięty system punktacji.
6. Leaderboard, czyli tablicę wyników, na której można zobaczyć swoje wyniki.

# Instalacja aplikacji

* Przed rozpoczęciem korzystania z aplikacji należy upewnić się, że na komputerze zainstalowany jest Node.js. W przypadku jego braku - należy go pobrać.

* Następnie, można pobrać projekt _Liternik_ jako plik ZIP i rozpakować go.

* Po pobraniu projektu, należy otworzyć wybrane środowisko programistyczne i uruchomić terminal. W terminalu należy wykonać polecenie `npm install`, które zainstaluje wszystkie wymagane biblioteki oraz inne zależności potrzebne do poprawnego działania aplikacji.

* Zainstalować HeidiSQL w celu konfiguracji i zarządzania bazą danych.

* Uruchomić skrypt.



# Przewodnik po Literniku - krok po kroku

Poniżej przedstawiona została instrukcja, która pomoże Ci rozpocząć grę, zapoznać się z jej funkcjonalnością oraz ją wykorzystać.

## Rejestracja i logowanie

Aby rozpocząć korzystanie z Liternika, musisz najpierw zarejestrować konto:

* Wprowadź swoje dane, takie jak nazwę użytkownika i hasło.
* Kliknij _Zarejestruj_.
* Po rejestracji możesz zalogować się, używając swojego loginu i hasła.

  * Aby się zalogować, wystarczy kliknąć opcję _Posiadasz konto? Zaloguj się!_ i zostaniesz przekierowany na widok logowania.

![image](https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/158187565/38fa710e-9926-4190-8f50-1fd277c31aa2)

## Zasady szczegółowe gry

Szczegółowe zasady, obejmujące informacje na temat przebiegu gry, punktacji, tworzenia słów oraz weryfikacji, są dostępne i zawierają wszystkie niezbędne informacje.

 > Aby przejść do zasad gry, należy wybrać opcję _Wyświetl zasady szczegółowe_ w panelu logowania lub rejestracji. <br />

![image](https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/158187565/f9809944-b827-43a0-bd71-fc2a97cc0dc9)

 > Zasady szczegółowe są dostępne także tutaj: [Zasady gry](https://github.com/TryUnder/Projekt_Scrabble_Studia.wiki.git)

## Panel użytkownika oraz tworzenie rozgrywki

Panel użytkownika to miejsce, w którym zestawione są indywidualne statystyki gracza. Dodatkowo, dostępny jest moduł do tworzenia rozgrywki. W panelu należy wybrać:
* język, 
* rodzaj planszy,
* preferowany czas trwania rozgrywki. 

Liternik jest grą dwuosobową, dlatego **konieczne** jest wybranie z listy dostępnych graczy osoby, z którą chce się rywalizować. Aby poprawnie wysłać zaproszenie do przeciwnika, należy zaznaczyć **wszystkie** opcje wymienione powyżej.

![image](https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/158187565/e617f461-f73c-4752-8a5c-d46e5c336e5c)

**Uwaga:**
 > Przeciwny użytkownik otrzymuje powiadomienie o zaproszeniu do gry: może je zaakceptować bądź odrzucić. <br />
 >  <p align="center">
 >  <img src="https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/158187565/84906178-009c-460b-b109-ed517c6f0955">
 >  </p>

## Rozpoczęcie gry

Rozpoczęcie gry następuje tylko w sytuacji, gdy zaproszony gracz wyrazi chęć do podjęcia wyzwania. Obaj gracze zostają przeniesieni na widok, gdzie znajduje się najważniejsza część aplikacji - plansza i funkcjonalności uatrakcyjniające rozgrywkę.

![image](https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/158187565/03a6e86f-b606-4322-9e09-f8a984473b99)

## Omówienie oferowanych funkcjonalności oraz sposobu prowadzenia rozgrywki

Poniżej znajduje się kompleksowe przedstawienie niezbędnych funkcjonalności, umożliwiających grę. Warto je poznać, aby uniknąć trudności związanych z nieznajomością działania aplikacji.

### Plansza i tworzenie słów

W centralnej części ekranu każdego gracza znajduje się plansza, na której układa się wymyślone słowa. Plansza jest współdzielona między użytkownikami. Litery należy przeciągnąć z pola znajdującego się pod planszą i umieścić na wybranym kafelku.

* Aby zatwierdzić ułożone słowo, należy nacisnąć odpowiedni przycisk 

* Jeśli z jakiegokolwiek powodu nie chcesz wykonać ruchu, możesz skorzystać z opcji _pas_, oddając turę przeciwnikowi.

<p align="center">
  <img src="https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/158187565/be3024d0-be4a-4c6f-a311-c68ad15e9294">
</p>

### Dostępne litery oraz obsługa przycisków

Gracze na początku otrzymują jedynie 7 liter, chociaż pula wszystkich liter jest dużo większa. Opcja wymiany liter jest niezbędna, ponieważ litery, które gracz otrzymał, mogą okazać się niewystarczające do ułożenia słów. Pod planszą znajduje się panel literowy.
<p align="center">
  <img src="https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/158187565/5f85df61-6e83-4eb4-854a-4eda2e3d1633">
</p>

 >  Zatwierdzenie ułożonego słowa następuje poprzez naciśnięcie przycisku zaznaczonego na ilustracji. <br />
 >  <p align="center">
 >  <img src="https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/158187565/0def0ced-da2e-4949-9412-d5ffd46e33d4">
 >  </p>

### Wymiana liter

Wymiana liter umożliwia graczom zamianę liter, które nie są korzystne lub nie pozwalają na ułożenie żadnego słowa. Wymiana jest dostępna tylko w ramach tury dla danego użytkownika. Aby wymienić litery należy:

* Wybrać opcję wymiany klikając w odpowiedni przycisk.
<p align="center">
  <img src="https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/158187565/30cf426b-7d65-4fdc-87f0-7cc6ef8c1456">
</p>

* Zaznaczyć litery przeznaczone do wymiany - zostaną oznaczone kolorem zielonym.
<p align="center">
  <img src="https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/158187565/b3b62503-236f-4adc-8338-c37e52e843af">
</p>

* Potwierdzić chęć wymiany.
<p align="center">
  <img src="https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/158187565/d34a47e5-489d-461b-896e-e4a2b8fd387e">
</p>

**Uwaga:**
 >  Liczba wymian, niezależnie od czasu trwania rozgrywki, wynosi 3. Po wykorzystaniu dostępnych wymian opcja ta zostaje wyłączona. <br />
 >  <p align="center">
 >  <img src="https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/158187565/35b7f6e3-84ff-429e-95c5-8d8cd2dac235">
 >  </p>

### Tablica wyników

Każdy użytkownik ma podgląd swoich indywidualnych wyników punktowych podczas rozgrywki. Suma punktów za całą grę jest wyświetlana obok nazwy użytkownika, natomiast poniżej znajduje się zestawienie punktów (punkty cząstkowe) za poszczególne ruchy, czyli słowa ułożone w danej turze i przyznane za nie punkty. Kolorowe kafelki z premiami punktowymi są uwzględniane w tej punktacji. Każdy użytkownik ma również widoczny podgląd punktacji swojego przeciwnika, co umożliwia bieżące śledzenie jego postępów i różnicy punktowej. Aby odróżnić tablicę gracza od tablicy przeciwnika, zastosowano szare, pogrubione obramowanie, co zapobiega zamieszaniu i niejasnościom dotyczącym wyniku gry.

<p align="center">
  <img src="https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/158187565/36bdedb0-1c87-452c-bb13-5ceac8fe88dc">
</p>

### Czas rozgrywki

Czas trwania jest równoznaczny z tym wybranym podczas tworzenia zaproszenia do gry. 

* Każdy z graczy ma swój indywidualny stoper odmierzający czas.

* Upływ czasu związany jest z turą użytkownika:

  >  Ikona płomyczka znajdująca się obok nazwy użytkownika informuje o aktualnej turze użytkownika. Jeżeli przybrała kolor czarny, to znaczy, że ten konkretny gracz musi wykonać ruch. <br />
  >  <p align="center">
  >  <img src="https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/158187565/3ee6ba35-1bdf-4ddb-a5eb-f63981c4f246">
  >  </p>

* Podczas tury danego użytkownika upływa czas. Warunkiem jego zatrzymania jest wykonanie ruchu: ułożenie słowa na planszy, wymiana liter lub pas. Po wykonaniu którejkolwiek z wyżej wymienionych czynności, tura przechodzi na drugiego użytkownika.

* W przypadku upłynięcia czasu, użytkownikowi zostaje zablokowana możliwość tworzenia słów, wymiany liter i pasowania. Gracz ten musi zaczekać aż czas skończy się również jego przeciwnikowi.

### Czat

Obu graczom został udostępniony czat, który umożliwia swobodną komunikację między sobą podczas trwania rozgrywki. Treść wiadomości zapisuje się w wyznaczonym do tego panelu, a jej wysłanie realizowane jest poprzez kliknięcie przycisku _Wyślij_ lub naciśnięcia klawisza _Enter_ na klawiaturze. Wiadomość wysłana przez użytkownika wyświetlana jest kolorem białym i znajduje się po prawej stronie. Wiadomości napisane przez drugiego użytkownika zostały oznaczone kolorem różowym. 
Pod treścią każdej z wiadomości znajdują się informacje dotyczące nadawcy - jego nazwy użytkownika, data oraz godzina wysłania wiadomości.

<p align="center">
  <img src="https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/158187565/e6bda30c-4db4-4318-af1c-197c4a8c3b19">
</p>

### Zakończenie gry

Wszystko co dobre, kiedyś się kończy. Rozgrywka w Literniku kończy się, gdy upłynie przeznaczony czas gry dla obu graczy. Wówczas oboje otrzymują komunikat informujący o zakończeniu rozgrywki.

* Komunikat - Rozstrzygnięcie (Wygrana / Przegrana)

<p align="center">

  <img src="https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/158187565/9b3378b1-99a2-4a6d-b968-d64b0bc2431c">
</p>

* Komunikat - Remis

<p align="center">

  <img src="https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/158187565/a2bd146a-3021-49d3-b049-ae24d343c2b6">
</p>


**Uwaga:**
 > Indywidualne statystyki graczy są aktualizowane po każdej rozegranej grze, z uwzględnieniem liczby remisów, zwycięstw i porażek. <br />
 >  <p align="center">
 >  <img src="https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/158187565/5821f98e-7b37-4a4f-989a-b0ad0319fc3a">
 >  </p>



