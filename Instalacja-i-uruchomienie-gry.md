Pomimo tego, że projekt Liternik zakłada możliwość uczestnictwa w grze w ramach różnych lokalizacji fizycznych użytkowników, to na potrzeby prezentacji finalnej projektu i zaliczenia przedmiotu, powstała poniższa instrukcja przedstawiająca sposób instalacji i konfiguracji projektu na pojedynczym urządzeniu docelowym w ramach testowania projektu na systemie operacyjnym Windows.

# Potrzebne narzędzia
* [_MariaDB Server_](https://mariadb.org/download/?t=mariadb&p=mariadb&r=11.3.2&os=windows&cpu=x86_64&pkg=msi&mirror=bme) - Serwer bazodanowy.
* _HeidiSQL_ - Klient do obsługi bazy danych. Docelowo instalowany wraz z MariaDB Server.
* [_Node_](https://nodejs.org/en/download/prebuilt-installer) - Środowisko uruchomieniowe JavaScript dla projektu Liternik.
* _Npm_ - Menadżer pakietów dla aplikacji - docelowo instalowany wraz z Node.

# Proces instalacji
## Instalacja Node
* Pobieramy _Node_ z linka powyżej.

![node](https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/86545780/6dac59d8-58ba-4c66-a0f8-75920e58c102)
* Przechodzimy przez proces instalacji. Zostawiamy zaznaczone opcje jak na zdjęciu powyżej. Instalator automatycznie doda zależności środowiskowe i zainstaluje _NPM_.

## Instalacja MariaDB Server
* Pobieramy Serwer bazodanowy z linka powyżej.
* Przechodzimy przez proces instalacji, uwzględniając dokładnie takie same parametry jak na zdjęciach poniżej.

![123](https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/86545780/308ea838-8142-4f85-a35e-92a48c19f014)

* root password:`ProjektScrabble`

![1234](https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/86545780/d932c849-d807-4e6f-87ac-31604ed95522)

## Pobranie projektu oraz konfiguracja serwera bazodanowego

* Pobieramy projekt [Scrabble_Studia](https://github.com/TryUnder/Projekt_Scrabble_Studia) z GitHub i go wypakowujemy.
* Otwieramy konsolę `Powershell` i sprawdzamy, czy program mysql jest możliwy do wywołania. Jeżeli nie, to dodajemy katalog bin do zmiennych środowiskowych Windowsa w ramach lokalizacji wskazanej podczas procesu instalacji serwera MariaDB.

![112](https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/86545780/8a13182b-a91b-4af6-9444-f6b5396412be)

* Tworzymy bazę danych `projekt_scrabble` poprzez klienta HeidiSQL, lub terminal Powershell.
* Poprzez klienta HeidiSQL: uruchamiamy program HeidiSQL z parametrami podanymi podczas instalacji serwera MariaDB.

![123123](https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/86545780/3a63e2e9-4bef-4fce-8b82-b17ca0857b39)

* Wykonujemy zapytanie do bazy danych: `CREATE DATABASE projekt_scrabble`

![123321](https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/86545780/c3c482ad-1a87-4da6-a0e3-f8fb58aafff6)

* Jeżeli udało nam się utworzyć pustą bazę danych, przechodzimy do konsoli `cmd` i importujemy do nowo utworzonej bazy, strukturę tabel wraz z INSERTAMI.
* Aby tego dokonać, należy zlokalizować backup bazy danych w projekcie `/src/utils/`, a następnie przekopiować go do łatwo dostępnego miejsca na dysku.
* Następnie należy wykonać polecenie `mysql -u root -p projekt_scrabble < "C:\Users\Hubert\Desktop\scrabble_db.sql"`(dostosowując ściężkę do `scrabble_db.sql`), które wczyta nam strukturę tabel i dane do bazy danych.

![db_info](https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/86545780/6be6634b-6a9f-4f3c-a1fd-2dcf31290002)

* Jeżeli `SELECT` zwrócił dane z tabeli, to znaczy że proces importowania danych zakończył się sukcesem.

## Instalacja zależności dla Liternika

Jeżeli wcześniejsze kroki zakończyły się sukcesem, można przejść do instalacji zależności, które wykorzystuje liternik, a następnie uruchomić aplikację.

* Przechodzimy do głównego katalogu projektu, a następnie z jego perspektywy uruchamiamy terminal.
* Instalujemy zależności wykorzystywane w projekcie przy pomocy polecenia `npm install`.

![npm_install](https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/86545780/54b26b50-09db-4858-9266-cebd717a2288)

* Wykonujemy polecenie `npm run build` w celu wygenerowania kodu JavaScript'owego i styli wykorzystywanych przez aplikację.

![npm_run_build](https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/86545780/34e8779c-cf5b-484a-b01d-2d57f3d932bd)

## Uruchomienie Liternika

* W celu uruchomienia liternika, z perspektywy głównego katalogu projektu, włączamy serwer wykorzystywany przez aplikację, wykonując polecenie w Powershell/cmd: `node ./src/server/index.js`.


![uruchomiono_aplikacje](https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/86545780/a9ac0967-9507-404c-b31c-9b02b2c97c45)

* Zostajemy poinformowani, że aplikacja działa pod adresem `http://localhost:3000`. 
* Przechodzimy do okna przeglądarki, wpisujemy jako adres w.w adres, po czym klikamy enter.
* Tak uruchomiona aplikacji jest już gotowa do użycia.

## Testowanie aplikacji

* Serwer bazodanowy zawiera w sobie tabelę ze słowami, która przeszukiwana jest w celu odnalezienia słów ułożonych przez użytkowników.
* Istnieje osobna tabela związana z użytkownikami, do której dodają się poszczególni użytkownicy po pomyślnym przeprowadzeniu procesu rejestracji w serwisie.
* W celu przetestowania aplikacji należy zarejestrować się w serwisie dwoma użytkownikami, a następnie zalogować. Wówczas zostaniemy przeniesieni do widoku `user-profile` w ramach którego wyświetleni zostaną wszyscy zalogowani gracze. Z perspektywy tego widoku, użytkownik będzie miał możliwość wysłania innemu użytkownikowi zaproszenia do gry. Gdy odbiorca potwierdzi chęć rozegrania potyczki, obaj użytkownicy zostaną przeniesieni do widoku `game`, gdzie zostanie przeprowadzony mecz. 
* Do serwisu można zalogować się dwoma predefiniowanymi, wcześniej zarejestrowanymi użytkownikami w bazie danych i wykorzystując dwie przeglądarki, przetestować działanie aplikacji.
 1. _test_
 login:`test`
 hasło:`test`

 2. _hubert_
 login:`hubert`
 hasło:`hubert`
