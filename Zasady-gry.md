# Zasady gry
Liternik został stworzony z myślą o osobach, chcących spędzić miło czas, dobrze się bawiąc. Jest to interaktywna gra słowna dla dwóch osób, opierająca się na istniejącej i wszystkim znanej grze scrabble, która umożliwia graczom rywalizować pomiędzy sobą w układaniu słów na planszy.
Celem nadrzędnym jest maksymalizowanie swojej wypłaty, czyli uzyskanie jak największej liczby punktów, wykorzystując wartości punktowe liter
i premiowane pola.

# Podstawowe reguły - rozpoczęcie gry
Gracze mają do dyspozycji 98 płytek z literami oraz dwie puste, które można zastąpić wybraną literą. Podstawowy rodzaj planszy składa się z 15 kolumn i 15 wierszy rozdzielonych liniami. Grę rozpoczyna jeden z graczy wybrany losowo. Ruch w grze jest rozumiany poprzez:

* Ułożenie słowa
* Wymiana liter
* Opuszczenie kolejki

Wymagane jest, aby pierwsze słowo przechodziło przez wyznaczony kafelek, symbolizujący środek planszy. Słowa tworzy się poprzez przeciąganie liter.
Co ważne, litery znajdujące się na sąsiednich polach, czytane są od lewej do prawej, oraz od góry do dołu. Pierwsze słowo powinno składać się z co najmniej dwóch liter. Na późniejszych etapach gry, może to być jedna lub więcej liter. Istnieje możliwość wymiany liter, jednak skutkuje to utratą kolejki. Wymienione przez gracza płytki, wracają do puli. Nadrzędną zasadą jest, aby wybrane litery zostały umieszczone w tym samym rzędzie, lub kolumnie (niedopuszczalne jest układanie liter po skosie).

# Tworzenie słów
Istnieją zasady, co do sposobu tworzenia nowych słów na planszy.
* Poszerzenie istniejącego już na planszy słowa poprzez dodanie do niego litery na początku lub końcu. <br />

  > ![liternik1](https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/158187565/7a04afec-4d5f-445f-8070-69c50376446b) <br />
W przykładzie dodano literę _Ć_ do słowa _ROBI_ ułożonego w poprzedniej turze. <br /> 

* Utworzenie słowa w pionie lub poziomie poprzez dodanie liter tworzących słowo do istniejącego już wyrazu.

  > ![liternik2](https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/158187565/68c19682-ab43-4d54-bb5e-32a037835eef) <br />
W przykładzie dołożono pionowo litery do poziomego słowa _ROBIĆ_ tym samym uzyskując nowe słowo _PROŚ_. <br /> 

* Równoległe dodanie słowa do istniejącego wyrazu.

  > ![liternik3](https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/158187565/0423dc62-1064-4828-b743-aba2e2078787) <br />
Do istniejących już słów położono trzy litery: _S, J, A_ tym samym uzyskując nowe słowa: _SOJA, OJ, BA_. <br /> 

* "Mostek", czyli dodanie liter, pomiędzy dwiema lub więcej literami tworząc w ten sposób nowe słowo.

  > ![liternik4](https://github.com/TryUnder/Projekt_Scrabble_Studia/assets/158187565/e40dc8e0-cf82-46fb-811a-7cc9d15e9663) <br />
Na planszę dołożono kolejne dwie litery między dwa słowa: _BAT_ i _ĆMO_ tym samym uzyskując nowe słowo: _TŁOK_.

Płytkę pustą (masełko), można wykorzystać do utworzenia nowego słowa, ponieważ umożliwia ona graczowi wybór dowolnej litery.

# Weryfikacja
Utworzone przez gracza słowa, zostają poddane weryfikacji: jeśli nie znajduje się ono w bazie słów dopuszczalnych w grach, to traci on kolejkę i nie zostają mu przyznane żadne punkty. Słowa uznawane za poprawne to te, które występują w słowniku ortograficznym i wszystkie ich odmiany, z wyjątkiem nazw własnych i słów z łącznikiem, lub apostrofem.

# Punktacja

Gracz zostaje nagrodzony za ułożone słowo. Wartość wypłaty jest sumą wartości liter tworzących słowo wraz z uwzględnieniem premii literowych
i słownych. Pola literowe podwajają, lub potrajają wartości położonych na nich liter. Jeśli chociaż jedna litera zostaje umieszczona na polu słownym, to cała wartość wyrazu zostaje odpowiednio podwojona, bądź potrojona.

<div align="center">

| Liczba punktów | Liczba liter |
|:---:|:---:|
| Wymiennie | Masełko (x2) |
| 1 | A (x9), E (x7), I (x8), N (x5), O (x6), R (x4), S (x4), W (x4), Z (x5) |
| 2 | C (x3), D (x3), K (x3), L (x3), M (x3), P (x3), T (x3), Y (x4) |
| 3 | B (x2), G (x2), H (x2), J (x2), Ł (x2), U (x2) |
| 5 | Ą (x1), Ę (x1), F (x1), Ó (x1), Ś (x1), Ż (x1) |
| 6 | Ć (x1) |
| 7 | Ń (x1) |
| 9 | Ź (x1) |

</div>

Masełko położone na którymkolwiek polu premiowym, zostaje wliczone
w punktację, bo ma wartość zależną od wybranej litery. Gracz któremu uda się w jednym ruchu wykorzystać wszystkie siedem płytek, otrzymuje dodatkową premię w wysokości 50 punktów. <br /> Liczba punktów przydzielana za Masełko jest uzależniona od litery, którą użytkownik wybierze.

# Zakończenie gry

Koniec gry następuje gdy wszystkie litery zostaną wykorzystane, jednocześnie jeden z graczy musi pozbyć się wszystkich liter Opuszczenie przez wszystkich graczy dwóch kolejek z rzędu, kończy grę niezależnie od tego, jak wiele liter pozostało. Wynik końcowy każdego z graczy może zostać dodatkowo zmodyfikowany. Jeśli jeden z graczy wykorzystał wszystkie litery, a drugiemu pozostało ich kilka, to pierwszemu zostaje przydzielona dodatkowo równowartość punktów liter pozostałych drugiemu graczowi, któremu zostaje odjęta taka sama liczba punktów.

