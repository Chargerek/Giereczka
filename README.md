# LootMaster

Tekstowa aplikacja do zarządzania postacią łowcy potworów. Klimat jest dark fantasy: ciemna księga, stal, mikstury i zlecenia z tablicy. To nie jest pełna gra RPG. Nie ma tu walki turowej ani craftingu. Jest postać, ekwipunek, sklep, wyprawy, historia i bilans zapisany na dysku.

Projekt jest zbudowany tak, żeby logikę dało się później podłączyć pod inny interfejs, na przykład PySide6, bez przepisywania zasad gry. Usługi nie importują Textual.

## Cel

Użytkownik prowadzi jedną postać: nadaje jej imię, wybiera klasę, wydaje punkty rozwoju, kupuje sprzęt, leczy się, przyjmuje zlecenia i ogląda, co z tych decyzji zostało w księdze. Dane zostają w lokalnej bazie po zamknięciu programu.

## Technologie

- Python 3.11 lub nowszy (sprawdzone na 3.14)
- [Textual](https://textual.textualize.io/) — interfejs tekstowy, nawigacja klawiaturą
- SQLite przez bibliotekę `sqlite3`
- pytest
- biblioteka standardowa: `dataclasses`, `pathlib`, `datetime`, `random`, `logging`, `json`

Aplikacja nie łączy się z siecią i nie potrzebuje konta.

## Architektura

Obowiązuje MVC rozszerzone o usługi i repozytoria.

```mermaid
flowchart LR
    View["Widok Textual"] --> Controller["Kontroler"]
    Controller --> Service["Usługa"]
    Service --> Repository["Repozytorium"]
    Repository --> SQLite["SQLite"]
```

| Warstwa | Katalog | Odpowiedzialność |
| --- | --- | --- |
| Model | `models/` | Postać, przedmiot, ekwipunek, zlecenie, wynik wyprawy, osiągnięcie. Bez SQL i bez interfejsu. |
| Widok | `views/` | Ekrany Textual. Pokazują dane i odbierają klawisze. Nie liczą zasad gry. |
| Kontroler | `controllers/` | Zamienia działanie użytkownika na wywołanie usługi i komunikat po polsku. |
| Usługa | `services/` | Zasady: awans, punkty, sklep, mikstura, szansa wyprawy, osiągnięcia, walidacja. |
| Repozytorium | `repositories/` | Jedyna warstwa, która wykonuje SQL. |
| Baza | `database/` | Połączenie, schemat, migracja, dane startowe. |

Składanie tych warstw jest w `bootstrap.py`. `main.py` tylko uruchamia aplikację.

Widok dostaje kontrolery. Kontroler dostaje usługę. Usługa dostaje repozytoria i obiekt `Database`. Dzięki temu test może podstawić własną bazę i własny generator losowy, a widok nie widzi SQLite.

Operacje, które ruszają kilka tabel naraz (zakup, sprzedaż, wyprawa, wyposażenie, wydanie punktu, utworzenie postaci), idą w jednej transakcji. Błąd wycofuje całość.

## Struktura katalogów

```
main.py                 uruchomienie
bootstrap.py            złożenie warstw
config.py               ścieżki i stałe zasad
requirements.txt
pytest.ini
README.md

models/                 obiekty domenowe
views/                  ekrany Textual i styles.tcss
views/components/       pasek stanu, okna dialogowe
controllers/
services/
repositories/
database/schema.sql
database/seed.py
database/migrate.py
tests/
data/                   lootmaster.db powstaje przy pierwszym starcie
data/exports/           karty postaci w JSON
data/backups/           kopie pliku bazy
logs/                   dziennik błędów i zdarzeń
assets/                 opis oprawy, bez cudzych grafik
```

## Moduły

**Postać.** Trzy klasy: Wojownik, Łowca i Wiedźmin. Start: poziom 1, 0 XP, 0 punktów rozwoju, 100 złota, zdrowie równe maksimum. Nowa postać dostaje jedną miksturę leczenia. W księdze jest miejsce na jedną postać. Utworzenie kolejnej, po potwierdzeniu, kasuje poprzednią razem z ekwipunkiem i historią.

**Rozwój.** Awans nie podnosi sam siły, zręczności ani wytrzymałości. Każdy poziom daje 2 punkty rozwoju i 6 punktów maksymalnego zdrowia. Punkt wydaje się na jedną wybraną statystykę. Punkt wytrzymałości dodaje też 5 zdrowia. Punkty widać na karcie postaci.

**Ekwipunek.** Broń, zbroja, hełm, akcesorium, mikstury i materiały. Rzadkości: zwykły, niezwykły, rzadki, epicki, legendarny. Lista filtruje się po kategorii i sortuje po nazwie albo cenie. Na każdy z czterech slotów wchodzi jeden przedmiot. Założenie kolejnego w tym samym slocie zdejmuje poprzedni. Założony przedmiot zostaje w sakwie, ale nie wolno go sprzedać ani wyrzucić. Nie da się założyć czegoś, czego postać nie ma, ani mikstury. Mikstura leczy nie więcej niż brakuje do maksimum i znika o jedną sztukę. Przy pełnym zdrowiu nie jest wypijana.

**Sklep.** Asortyment to broń, zbroje, hełmy, akcesoria i mikstury. Materiały wypadają tylko na wyprawach. Cena sprzedaży to połowa ceny katalogowej, w dół. Brak złota, brak przedmiotu albo sprzedaż założonego sprzętu są odrzucane. Kupno i sprzedaż pytają o potwierdzenie, a dialog trzyma konkretny przedmiot, więc przesunięcie kursora w trakcie nie zmienia transakcji. Każda transakcja ląduje w historii.

**Wyprawy.** Pięć zleceń, od szczurów w piwnicy po demona z puszczy. Mają opis, trudność, wymagany poziom, nagrodę i wynik. Za niski poziom albo zero zdrowia blokuje wyjście. Po powrocie widać podsumowanie, a w księdze zostaje data, szansa, wynik, złoto, doświadczenie, rana i ewentualny łup.

**Historia i statystyki.** Historia trzyma wyprawy i handel. Ekran statystyk liczy z bazy liczbę wypraw, zwycięstwa, porażki, złoto i doświadczenie z wypraw, zdobyte poziomy oraz najtrudniejsze zlecenie ukończone sukcesem. Porażka nie podbija tego progu. Stamtąd można też zapisać kartę do JSON i zrobić kopię pliku bazy.

**Osiągnięcia.** Sześć prostych progów: pierwsza udana wyprawa, pierwsza porażka, pierwszy zakup, poziom 3, co najmniej 250 złota, cztery zajęte sloty. Sprawdzenie następuje po zakupie, sprzedaży, wyposażeniu, wydaniu punktu i wyprawie. Lista jest na ekranie statystyk.

**Zapis.** Każda udana operacja jest zatwierdzana od razu. Pozycja „Zapis i powrót” dodatkowo domyka dziennik WAL i wraca do ekranu tytułowego. Zwykłe uruchomienie nie kasuje istniejącej bazy. Starszy plik dostaje brakujące kolumny i nowy katalog przedmiotów bez usuwania postaci.

## Zasady mechaniki

Stałe leżą w `config.py`. Tu jest sens, w jakim są używane.

**Doświadczenie.** Przejście z poziomu L na L+1 kosztuje `L * 100` XP. Poziom 2 to 100 XP, poziom 3 kolejne 200 XP, poziom 4 kolejne 300 XP. W bazie trzymane jest łączne doświadczenie. Awans wykonuje się tylko wtedy, gdy łączne XP osiągnie próg następnego poziomu, więc ponowne doliczenie zera nie daje punktów drugi raz. Jedna duża nagroda może podnieść kilka poziomów, każdy dokładnie raz.

Przy każdym poziomie postać dostaje 2 punkty rozwoju i +6 do maksymalnego oraz aktualnego zdrowia. Siła, zręczność i wytrzymałość rosną dopiero po wydaniu punktu.

**Statystyki z ekwipunku.** W bazie są statystyki bazowe. Siła, zręczność i wytrzymałość pokazane jako „efektywnie” to baza plus bonusy założonej broni, zbroi, hełmu i akcesorium. Zdjęcie sprzętu cofa bonus.

Wytrzymałość z przedmiotu zmienia też zapisane maksymalne zdrowie: każdy punkt bonusu to +3 HP przy założeniu i −3 przy zdjęciu. Aktualne zdrowie rośnie razem z limitem, a przy zdjęciu nie zostaje powyżej nowego maksimum. Dzięki temu warunek `current_health <= max_health` w bazie zostaje prawdziwy. Zdrowie z ekwipunku nie jest doliczane drugi raz na karcie.

**Szansa wyprawy.** Wszystkie trzy statystyki coś wnoszą, ale nie tak samo:

```
P = 50 + 3 * zręczność + 2 * siła + wytrzymałość // 3 - 10 * trudność
```

Zręczność waży najwięcej przy trafieniu, siła nieco mniej. Wytrzymałość daje skromny przyrost szansy, za to podnosi zdrowie i zmniejsza ranę po porażce. Żadna z trzech nie jest przez to bezużyteczna. Wartości są efektywne, czyli z bonusem ekwipunku. Wynik jest obcinany do zakresu 5–95%. Rzut 1–100. Sukces, gdy rzut jest mniejszy lub równy szansie. Testy podstawiają własny generator rzutów.

**Porażka.** Obrażenia: `max(5, trudność * 15 - wytrzymałość)`, ale nie więcej niż aktualne zdrowie. Wytrzymałość jest efektywna, więc zbroja i hełm zmniejszają ranę. Zdrowie nie schodzi poniżej zera. Przy zerze nie wolno wyruszyć. Ognisko leczy połowę maksimum, mikstura leczy swoją wartość.

**Sukces.** Złoto i doświadczenie ze zlecenia. Dodatkowo 20% szansy na losowy materiał. Materiału nie ma w sklepie, można go sprzedać.

### Klasy startowe

| Klasa | Siła | Zręczność | Wytrzymałość | Zdrowie |
| --- | --- | --- | --- | --- |
| Wojownik | 12 | 7 | 12 | 120 |
| Łowca | 8 | 13 | 9 | 90 |
| Wiedźmin | 10 | 10 | 10 | 100 |

### Zlecenia

| Zlecenie | Trudność | Poziom | Złoto | XP |
| --- | --- | --- | --- | --- |
| Szczury w piwnicy | 1 | 1 | 30 | 25 |
| Ghul na cmentarzu | 2 | 2 | 70 | 50 |
| Bestia z mokradeł | 3 | 3 | 120 | 80 |
| Upiór starego zamku | 4 | 4 | 180 | 120 |
| Demon z przeklętej puszczy | 5 | 5 | 250 | 180 |

## Baza danych

Plik: `data/lootmaster.db`. Katalog powstaje przy pierwszym uruchomieniu. Każde połączenie włącza `PRAGMA foreign_keys = ON` i tryb WAL.

```mermaid
erDiagram
    CHARACTERS ||--o{ INVENTORY : posiada
    ITEMS ||--o{ INVENTORY : "jest w sakwie"
    CHARACTERS }o--o| ITEMS : "zalozona bron"
    CHARACTERS }o--o| ITEMS : "zalozona zbroja"
    CHARACTERS }o--o| ITEMS : "zalozony helm"
    CHARACTERS }o--o| ITEMS : "zalozone akcesorium"
    CHARACTERS ||--o{ EXPEDITION_HISTORY : "wraca z wyprawy"
    QUESTS ||--o{ EXPEDITION_HISTORY : "jest celem"
    ITEMS ||--o{ EXPEDITION_HISTORY : "moze byc lupem"
    CHARACTERS ||--o{ TRANSACTION_HISTORY : handluje
    ITEMS ||--o{ TRANSACTION_HISTORY : "jest towarem"
    CHARACTERS ||--o{ CHARACTER_ACHIEVEMENTS : odblokowuje
    ACHIEVEMENTS ||--o{ CHARACTER_ACHIEVEMENTS : "ma warunek"
```

| Tabela | Znaczenie |
| --- | --- |
| `characters` | Jedna aktywna postać, statystyki bazowe, złoto, punkty, cztery sloty ekwipunku. |
| `items` | Katalog. Nazwa jest unikalna. Kategoria i rzadkość mają ograniczenie CHECK. |
| `inventory` | Para postać–przedmiot i ilość. Ilość większa od zera. |
| `quests` | Zlecenia. |
| `expedition_history` | Wyniki wypraw. |
| `transaction_history` | Kupno i sprzedaż. |
| `achievements` | Katalog osiągnięć. |
| `character_achievements` | Która postać odblokowała które osiągnięcie. |

Klucze obce wiążą ekwipunek, historię i osiągnięcia z postacią. Usunięcie postaci kasuje jej sakwę, historię i odblokowania (`ON DELETE CASCADE`). Indeksy obejmują postać w ekwipunku, wyprawach, transakcjach i osiągnięciach oraz kategorię i ofertę sklepu. Zapytania są parametryzowane. Połączenie jest zamykane po każdej operacji.

Schemat jest w `database/schema.sql`. `database/migrate.py` dopina starszą bazę: dodaje kolumny punktów i nowych slotów, a gdy CHECK przedmiotów nie zna hełmów ani rzadkości „niezwykły”, przebudowuje katalog z zachowaniem identyfikatorów. Seed dopisuje brakujące przedmioty i osiągnięcia po nazwie albo kodzie. Istniejącej postaci nie nadpisuje.

## Instalacja

W katalogu projektu:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

## Uruchomienie

```powershell
python main.py
```

Najwygodniej w Windows Terminal albo innym terminalu z czcionką, która rysuje ramki i klocki `█`.

Sterowanie:

- góra i dół — wybór przycisku albo wiersza; na końcu listy fokus schodzi dalej
- lewo i prawo — to samo między przyciskami; w filtrach zmiana wartości; w sklepie i historii zmiana zakładki
- Enter — zatwierdzenie podświetlonego przycisku
- Escape — powrót (w menu głównym także zapis)

W polu imienia lewo i prawo przesuwają kursor, a góra i dół wychodzą z pola. Tab nie służy do nawigacji.

Ekrany: tytułowy, menu, postać, ekwipunek, sklep, tablica zleceń, podsumowanie wyprawy, historia, statystyki, pomoc. Kupno, sprzedaż, nowa księga i wyprawa pytają o potwierdzenie.

## Testy

```powershell
python -m pytest
```

Testy dostają własny plik bazy w katalogu tymczasowym i nie ruszają `data/lootmaster.db`. Losowe wyprawy używają generatora, który zwraca ustalone rzuty.

Sprawdzane są: klasy i awanse, wydawanie punktów, wpływ wytrzymałości na zdrowie, ekwipunek, cztery sloty, mikstury, sklep (w tym brak złota, brak przedmiotu, sprzedaż założonego sprzętu i wycofanie transakcji), szansa wyprawy z wytrzymałością, blokada poziomu, sukces, porażka, nagrody, blokada przy 0 HP, zapis i odczyt postaci, sakwy i historii, migracja starej bazy, osiągnięcia, eksport JSON i kopia bazy. Osobny test przechodzi przez interfejs: tworzy postać, kupuje łuk, wyposaża, kończy wyprawę, otwiera statystyki, pomoc i historię, a potem sprawdza, że po ponownym otwarciu bazy dane zostały.

Ostatnie uruchomienie tej wersji: 43 testy, wszystkie zaliczone.

## Przykład rozgrywki

1. Nowa postać, imię Rovan, klasa Wiedźmin. W sakwie jest mikstura, w kieszeni 100 złota.
2. W sklepie kupno krótkiego łuku za 35 złota. Potwierdzenie dotyczy właśnie tego przedmiotu.
3. W ekwipunku założenie łuku. Zręczność efektywna rośnie o 2, więc szansa wyprawy też.
4. Zlecenie „Szczury w piwnicy”. Po sukcesie: 30 złota i 25 XP. Czasem kieł ghula. Ekran podsumowania pokazuje wynik.
5. Po zebraniu 100 XP postać wchodzi na poziom 2 i dostaje 2 punkty. Jeden można włożyć w siłę albo zręczność, drugi w wytrzymałość, która podnosi zdrowie.
6. Przy porażce ubywa trochę zdrowia. Przy zerze zostaje ognisko albo mikstura.
7. Historia pokazuje wyprawę i zakup. Statystyki pokazują bilans i osiągnięcia. Po wyjściu i ponownym uruchomieniu Rovan nadal tam jest.

## Ograniczenia

- Jedna postać w księdze. Nowa kasuje starą.
- Interfejs kupuje i sprzedaje po jednej sztuce. Usługa przyjmuje ilość, ale ekran tego nie wystawia.
- Brak craftingu, wagi ekwipunku i walki turowej.
- Brak kont użytkowników i haseł. Baza leży lokalnie, niezaszyfrowana.
- Materiał z wyprawy jest losowany spośród czterech pozycji katalogu, bez stopniowania pod trudność.
- Osiągnięcia są stałą listą sześciu warunków. Nie ma osobnego dziennika poza historią wypraw i transakcji.
- Kopia bazy jest zwykłym plikiem SQLite w `data/backups`. Aplikacja nie przywraca jej sama.

## Dokumentacja techniczna

Nazwy w kodzie są po angielsku, komunikaty dla gracza po polsku. Komentarze są tylko tam, gdzie widać regułę, a nie oczywiste przypisanie.

### `Database` (`database/connection.py`)

- `connect()` otwiera SQLite, ustawia fabrykę wierszy, klucze obce i WAL.
- `initialize()` wykonuje `schema.sql`, potem `migrate()`. Można wołać przy każdym starcie.
- `session()` jest do odczytu i zawsze zamyka połączenie.
- `transaction()` zatwierdza przy sukcesie, przy wyjątku robi `rollback`.
- `checkpoint()` domyka dziennik WAL, gdy gracz wybierze zapis.

### Modele

- `Character` trzyma stan z bazy, w tym punkty i cztery sloty. `CharacterProfile` dokłada statystyki po ekwipunku i postęp XP w obrębie poziomu.
- `ClassPreset` w `models/character.py` jest jedynym miejscem ze startowymi statystykami klas. Przyrost awansu liczy usługa z punktów, nie z ukrytego bonusu klasy.
- `cumulative_xp_for_level(level)` zwraca łączne XP potrzebne, żeby być na danym poziomie.
- `Item`, `InventoryEntry`, `Quest`, `ExpeditionResult`, `ExpeditionRecord`, `TransactionRecord`, `ExpeditionStats`, `Achievement` są zwykłymi danymi przenoszonymi między warstwami.

### `CharacterService`

- `create_character(name, class_name)` sprawdza imię (2–24 znaki, litery, spacje i łączniki) i klasę, w jednej transakcji usuwa poprzednią postać i wstawia nową wraz z miksturą.
- `add_experience(character_id, amount, connection)` dolicza XP i w pętli podnosi poziom, dopóki próg jest osiągnięty. Każdy poziom daje punkty i zdrowie, bez zmiany siły, zręczności i wytrzymałości. Przyjmuje połączenie z zewnątrz, żeby wyprawa mogła dać XP w tej samej transakcji co złoto i historię.
- `grant_experience` robi to samo, ale sama otwiera transakcję. Tego używają testy awansu.
- `spend_point` wydaje jeden punkt na `strength`, `agility` albo `endurance`. Wytrzymałość podnosi też zdrowie.
- `build_profile` liczy bonusy czterech założonych przedmiotów.
- `rest` leczy `int(max_health * 0.5)`, nie przekraczając maksimum. Przy pełnym zdrowiu zwraca zero.

### `InventoryService`

- `list_items` filtruje kategorię i sortuje po nazwie albo cenie już po odczycie z bazy.
- `equip` wymaga posiadania przedmiotu i kategorii broń, zbroja, hełm albo akcesorium. Ten sam slot zastępuje poprzedni przedmiot i koryguje zdrowie o różnicę bonusu wytrzymałości.
- `use_potion` odrzuca pełne zdrowie, inaczej leczy `min(wartość, brak do maksimum)` i zdejmuje jedną sztukę. Przy zerze wiersz ekwipunku znika, więc ilość nie staje się ujemna.

### `ShopService`

- `sell_unit_price` to `cena // 2`.
- `buy` w jednej transakcji: sprawdzenie asortymentu, `UPDATE` złota z warunkiem `gold + delta >= 0`, zwiększenie ilości, wpis `KUPNO`. Gdy złota brak, wyjątek `NotEnoughGoldError` wycofuje transakcję, zanim cokolwiek się zmieni.
- `sell` odmawia, gdy przedmiot jest założony albo go nie ma. Potem zdejmuje sztukę, dodaje złoto i wpisuje `SPRZEDAZ`.

### `ExpeditionService`

- `calculate_success_chance(strength, agility, difficulty, endurance=0)` to wzór szansy z obcięciem do 5–95.
- `calculate_health_loss(difficulty, endurance, current_health)` to obrażenia przy porażce, nigdy większe niż aktualne HP.
- `preview` nie losuje. Mówi, czy zlecenie jest zablokowane i jaka jest szansa.
- `embark` sprawdza życie i poziom, losuje, przyznaje nagrodę albo ranę i zapisuje historię. Generator losowy jest wstrzykiwany, domyślnie `random.Random()`.

### `AchievementService` i `ArchiveService`

- `sync` odblokowuje te osiągnięcia, których warunek jest już spełniony w bazie, i zwraca tylko nowe nazwy.
- `export_character` zapisuje kartę, ekwipunek, bilans wypraw i odblokowane osiągnięcia do JSON.
- `backup_database` kopiuje plik bazy przez `Connection.backup()`.

### Kontrolery

`CharacterController`, `InventoryController`, `ShopController` i `ExpeditionController` łapią `LootMasterError` i zwracają `ActionResult` z polem `ok`, polskim `message` i ewentualnie `payload`. Widok tylko pokazuje ten komunikat. Nieznany błąd nie jest zamieniany na sukces.

### `LootMasterApp`

Ustawia motyw (grafit, ciemna czerwień, przygaszone złoto) i otwiera ekran tytułowy. Ekrany biorą kontrolery z `app.controllers`. Odświeżają pojedyncze widgety: pasek stanu, wiersze tabeli, treść karty. Nie przeładowują całej aplikacji po zakupie czy wyprawie.

Odpowiedzi na pytania:

Framework i działanie?
Projekt używa Pythona i frameworka Textual

MVC - foldery models views controllers
Przepływ jest rozszerzony o dwie warstwy: usługi w services/ realizują reguły gry, a repozytoria w repositories/ wykonują zapytania do SQLite. Przykładowo: widok ekwipunku → kontroler ekwipunku → usługa ekwipunku → repozytorium → baza danych; wynik wraca do widoku. Warstwy są składane w bootstrap.py.

Gdzie przechowywane są dane ?
Dane w tym projekcie są przechowywane lokalnie w bazie SQLite — w pliku data/lootmaster.db
Przy uruchomieniu bootstrap.py tworzy kontekst aplikacji: inicjalizuje bazę, uruchamia migracje i uzupełnia dane startowe.
Schemat bazy w database/schema.sql definiuje tabele,
  
Repozytoria w repositories/ wykonują zapytania SQL. Na przykład CharacterRepository odczytuje i zapisuje postać, a InventoryRepository pobiera i aktualizuje zawartość ekwipunku. Wyniki zapytań są zamieniane na obiekty modeli.
Usługi w services/ stosują reguły gry i korzystają z repozytoriów. Widoki nie wykonują SQL bezpośrednio.