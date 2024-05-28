Pomimo tego, że projekt Liternik zakłada możliwość uczestnictwa w grze w ramach różnych lokalizacji fizycznych użytkowników, to na potrzeby prezentacji finalnej projektu i zaliczenia przedmiotu, powstała poniższa instrukcja przedstawiająca sposób instalacji i konfiguracji projektu na pojedynczym urządzeniu docelowym w ramach testowania projektu na docelowym urządzeniu z systemem operacyjnym Windows.

# Potrzebne narzędzia
* [_MariaDB Server_](https://mariadb.org/download/?t=mariadb&p=mariadb&r=11.3.2&os=windows&cpu=x86_64&pkg=msi&mirror=bme) - Serwer bazodanowy.
* _HeidiSQL_ - Klient do obsługi bazy danych. Docelowo instalowany wraz z MariaDB Server.
* [_Node_](https://nodejs.org/en/download/prebuilt-installer) - Środowisko uruchomieniowe dla aplikacji.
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

* root password:ProjektScrabble

![1234](https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/86545780/d932c849-d807-4e6f-87ac-31604ed95522)



