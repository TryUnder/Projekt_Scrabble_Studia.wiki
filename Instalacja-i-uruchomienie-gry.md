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