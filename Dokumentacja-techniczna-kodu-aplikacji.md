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