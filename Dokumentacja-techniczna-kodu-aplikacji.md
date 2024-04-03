# dataSources.py
Plik dataSources.py zawiera definicje klas odpowiedzialnych za obsługę różnych źródeł
danych w aplikacji MailBuddy. Jego główne zadanie to dostarczenie interfejsu IDataSource
oraz konkretnych implementacji tego interfejsu dla obsługi bazy danych, plików XLSX oraz
plików CSV. Ten plik jest kluczowy dla funkcjonowania aplikacji, ponieważ definiuje sposób,
w jaki aplikacja będzie pobierała dane z różnych źródeł do dalszego przetwarzania i
wysyłania spersonalizowanych wiadomości e-mail.
- Klasa abstrakcyjna IDataSource jest interfejsem, który definiuje podstawową metodę
GetData, odpowiedzialną za pobieranie danych z różnych źródeł. Jest to ogólny szkielet,
który będzie wykorzystywany do obsługi różnych typów danych.
- Klasa DatabaseHandler jest klasą reprezentującą obsługę bazy danych jako źródła danych.
Nie wymaga konstruktora, ponieważ obsługa bazy danych nie wymaga dodatkowych
parametrów. Implementuje metodę GetData, jednakże nie wykonuje żadnych operacji w jej
ciele, gdyż to konkretne źródło danych nie jest jeszcze obsługiwane.
- Klasa XLSXHandler odpowiada za obsługę plików XLSX jako źródła danych. Posiada
konstruktor, który przyjmuje ścieżkę do pliku XLSX. Metoda GetData tej klasy otwiera i
wczytuje dane z pliku XLSX za pomocą biblioteki pandas. W przypadku wystąpienia błędu
podczas wczytywania pliku, zwraca None i wyświetla komunikat o błędzie.
- Klasa CSVXHandler reprezentuje obsługę plików CSV jako źródła danych. Posiada
konstruktor przyjmujący ścieżkę do pliku CSV. Metoda GetData tej klasy otwiera i wczytuje
dane z pliku CSV za pomocą biblioteki pandas. Podobnie jak w przypadku klasy obsługującej
pliki XLSX, w przypadku wystąpienia błędu podczas wczytywania pliku, zwraca None i
wyświetla komunikat o błędzie.
- Te klasy tworzą podstawę dla obsługi różnych typów źródeł danych w aplikacji MailBuddy.
Dzięki zastosowaniu abstrakcji, możliwe jest łatwe dodawanie nowych źródeł danych
poprzez implementację nowych klas obsługujących te źródła.
# interface.py
Plik interface.py zawiera kod interfejsu użytkownika aplikacji MailBuddy napisanej w
Tkinterze. Plik ten tworzy interfejs użytkownika aplikacji MailBuddy, umożliwiając
użytkownikowi manipulowanie grupami mailowymi, tworzenie szablonów wiadomości oraz
wysyłanie wiadomości e-mail. Interfejs został zaimplementowany w bibliotece Tkinter dla
języka Python.
- Funkcja usun_tekst():
Ta funkcja jest wywoływana po kliknięciu przycisku "Usuń". Jej celem jest wyczyszczenie
pola tekstowego, w którym wprowadzany jest tekst wiadomości. Wewnątrz tej funkcji
wywoływana jest metoda delete() na obiekcie pola tekstowego (entry_text), aby usunąć cały
tekst od pierwszego do ostatniego znaku.
- Funkcja wyslij_mail():
Ta funkcja jest powiązana z przyciskiem "Wyślij". Jej zadaniem jest pobranie adresata oraz
treści wiadomości z odpowiednich pól interfejsu użytkownika. Następnie wyświetla
informacje o wysłaniu wiadomości, ale w rzeczywistości tylko drukuje te informacje na
konsoli.
- Funkcja utworz_grupe():
Po kliknięciu przycisku "Grupy", ta funkcja pozwala użytkownikowi na utworzenie nowej
grupy mailowej. Poprzez dialogi simpledialog, użytkownik wprowadza nazwę grupy oraz
adresy email oddzielone przecinkami. Te informacje są następnie zapisywane w słowniku
grupy.
- Funkcja zapisz_grupy():
Ta funkcja zapisuje utworzone grupy emailowe do pliku tekstowego o nazwie "grupy.txt". W
pętli iteruje po elementach słownika grupy, gdzie kluczami są nazwy grup, a wartościami
listy adresów email należących do danej grupy. Następnie zapisuje te informacje w formacie
"nazwa_grupy:adresy_email" w pliku.
- Funkcja update_grupy():
Jest to funkcja aktualizująca wyświetlaną listę grup mailowych w interfejsie graficznym.
Najpierw włącza przycisk "Zapisz", który jest wyłączony domyślnie, a następnie czyszczone
jest okno listy grupy_listbox. Następnie, dla każdej grupy mailowej w słowniku grupy,
dodawany jest jej klucz do listy grupy_listbox.
- Funkcja edytuj_grupe():
Ta funkcja umożliwia edycję wybranej grupy mailowej. Jeśli użytkownik wybierze grupę z
listy i poda nowe adresy email, to zostaną one zaktualizowane w słowniku grupy, a
następnie lista grup zostanie zaktualizowana za pomocą funkcji update_grupy().
- Funkcja dodaj_szablon():
Ta funkcja służy do dodawania nowych szablonów wiadomości email. Poprzez dialog
simpledialog, użytkownik może wprowadzić treść nowego szablonu. Ta treść jest następnie
dodawana do listy szablony, ale w kodzie brakuje fragmentu odpowiedzialnego za
aktualizację widoku listy szablonów w interfejsie.


# ConfigExporter_test.py
Plik ConfigExporter_test.py zawiera zestaw testów jednostkowych napisanych w frameworku pytest dla klasy ConfigExporter oraz związanych funkcji. Testy te sprawdzają różne aspekty zachowania klasy ConfigExporter oraz jej metod.

- test_to_database: Jest to test sprawdzający, czy obiekt ConfigExporter utworzony za pomocą metody ToDatabase posiada oczekiwane właściwości, takie jak odpowiedni typ oraz czy właściwość export i location są ustawione odpowiednio.

- test_json_exporter_factory: Ten test sprawdza poprawność działania metody fabrycznej ToJSON w klasie ConfigExporter. Sprawdzane jest, czy obiekt ConfigExporter utworzony za pomocą tej metody posiada właściwe atrybuty oraz czy typ eksportu oraz lokalizacja są ustawione poprawnie.

- test_export_to_database: Ten test ma na celu przetestowanie eksportu konfiguracji do bazy danych. Obecnie jest wyłączony (przez brak implementacji). Zawiera zakomentowany kod, który sugeruje wykorzystanie ConfigExporter do eksportu danych do bazy danych.

- test_export_to_json: Ten test sprawdza poprawność eksportu konfiguracji do pliku JSON. Tworzony jest plik tymczasowy, a następnie sprawdzane jest czy plik został utworzony oraz czy jego zawartość jest poprawna (jest typu string).

# SQLite_operations_test.py
Plik SQLite_operations_test.py zawiera zestaw testów jednostkowych napisanych w frameworku pytest dla operacji na bazie danych SQLite. Testy te sprawdzają poprawność działania operacji wstawiania danych do bazy danych SQLite oraz inne aspekty związane z manipulacją danymi.

- contact1: Jest to fixture, która zwraca przykładowy obiekt typu Contact. Fixture ta może być wykorzystywana w testach do przygotowania danych testowych.

- sqliteConnection: Fixture ta tworzy i zwraca połączenie do bazy danych SQLite. Jest to użyteczne w celu testowania operacji na bazie danych.

- dropDatabase: Jest to fixture, która usuwa plik bazy danych SQLite jeśli istnieje.

- createDatabase: Ta fixture tworzy nową bazę danych SQLite oraz tabelę Contacts w tej bazie danych.

- recreateDatabase: Jest to fixture, która wykorzystuje wcześniejsze fixtury dropDatabase i createDatabase do ponownego utworzenia bazy danych przed wykonaniem testów.

- test_contact_sqlite_insertable: Jest to test sprawdzający, czy dane mogą być poprawnie wstawiane do bazy danych SQLite. Test ten wykonuje operację wstawiania danych do bazy danych, a następnie sprawdza czy dane zostały poprawnie wstawione poprzez wykonanie zapytania SQL i porównanie wyników z oczekiwaniami.

# models.py
Plik models.py definiuje różne modele danych wykorzystywane w aplikacji.

- IModel: Jest to klasa abstrakcyjna definiująca interfejs dla wszystkich modeli danych. Zawiera metody abstrakcyjne, takie jak __init__, getCreateTableString, getTableName, getFromDatasource, postToDatasource, które muszą być zaimplementowane przez klasy dziedziczące.

- Template: Klasa reprezentująca szablon wiadomości. Przechowuje tytuł i zawartość szablonu, oraz dostarcza metody do pobierania nazwy tabeli (getTableName) i tworzenia zapytania tworzącego tabelę w bazie danych (getCreateTableString).

- Attachment: Klasa reprezentująca załącznik do wiadomości. Przechowuje ścieżkę do pliku, jego typ oraz dostarcza metodę do przygotowania załącznika do wysłania.

- Contact: Klasa reprezentująca kontakt. Przechowuje imię, nazwisko i adres email kontaktu oraz dostarcza metody do pobierania nazwy tabeli (getTableName) i tworzenia zapytania tworzącego tabelę w bazie danych (getCreateTableString).

- User: Klasa reprezentująca użytkownika. Składa się z obiektu klasy Contact oraz hasła.

- Message: Klasa reprezentująca wiadomość email. Rozszerza klasę MIMEMultipart, co pozwala na tworzenie wieloczęściowych wiadomości email. Przechowuje informacje o odbiorcy oraz ewentualnych załącznikach. Dostarcza metody do pobierania nazwy tabeli (getTableName) i tworzenia zapytania tworzącego tabelę w bazie danych (getCreateTableString).

# test_samples.py
plik test_samples.py zawiera testy jednostkowe napisane z użyciem frameworka Pytest.
- os: Moduł Pythona zapewniający funkcje do interakcji z systemem operacyjnym, w tym manipulację ścieżkami i innymi operacjami na plikach.
- sqlite3: Moduł Pythona, który pozwala na interakcję z bazami danych SQLite, w tym wykonywanie poleceń SQL i zarządzanie transakcjami.
- testSamplesPath: Ścieżka do katalogu z przykładowymi danymi testowymi.
- getTemplate: Funkcja w formie fixture, która zwraca obiekt Template na podstawie parametrów zdefiniowanych w pliku testowym.
- test_samples_exist(getTemplate): Sprawdza, czy każdy plik szablonu istnieje i czy nie jest pusty.
- test_template_sqlite_insertable(recreateDatabase, sqliteConnection, getTemplate): Testuje, czy szablony można wstawić do bazy danych SQLite. Wstawia dane do bazy, pobiera wstawione dane
- test_template_sqlite_insertable(recreateDatabase, sqliteConnection, getTemplate): Testuje, czy szablony można wstawić do bazy danych SQLite. Wstawia dane do bazy, pobiera wstawione dane i sprawdza, czy są zgodne z oczekiwanymi. Używa fixture createDatabase do utworzenia struktury bazy danych i getTemplate do uzyskania danych testowych.