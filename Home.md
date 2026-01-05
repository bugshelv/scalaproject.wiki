## Roadmap

### Scala
- [x] Wyświetl książki
  - [x] Wyświetlaj BookEntries
  - [x] BookEntries wg. usera
  - [x] "Już masz tą książkę"
  - [x] "Ta książka nie istnieje"
- [x] Dodaj książkę
  - [x] Stwórz książkę jak isbn nie jest w OpenLibrary
  - [ ] Dodaj książkę bez ISBN
- [x] Pokaż detale w prawym panelu
- [x] Na gościu nie widać książek
- [x] Dodać edytowanie BookEntry
- [x] Dodać usuwanie BookEntry
- [x] Dodać zapisywanie dla guesta?
- [x] WAŻNE - postarać się usunąć warningi przy sbt clean compile (osobny commit proszę)
- [x] Dodać filtrowanie książek
  - [x] Filtrowanie po statusie
  - [x] Filtrowanie po tytule (keyword search)
  - [x] Filtrowanie po autorze (keyword search)
- [ ] Dodać sortowanie książek
  - [x] Alfabetycznie - autor
  - [x] Alfabetycznie - tytuł
  - [x] Rok wydania
  - [ ] Progress czytania (książki w trakcie)
  - [ ] Najnowsze/najstarsze dodane
- [x] Rejestracja
- [x] Hashowanie haseł

### Frontend
- [x] Dodawanie książki
- [x] Dodać edytowanie BookEntry w prawym panelu
- [x] Dodać usuwanie BookEntry
- [x] Dodać okładki książek
- [x] Dodać logowanie!!!!!!!
- [ ] Wyświetlić wszystkie pola z Book Entry i Book w detalach
  - [x] pagesRead (BookEntry)
  - [x] cover (Book)
  - [ ] match case BookStatus -> na stronie ma być "w trakcie", "przeczytana" itp.
  - [x] match case liczba stron -> na stronie ma być coś typu '-' lub 'brak informacji' gdy pobrane jest 0
- [x] Dodać guzik filtrowanie książek
  - [ ] Zrobić żeby po wybraniu filtra przycisk pokazywał po czym filtruje, a nie pokazywał "Filtruj wg. statusu"
- [x] Dodać guzik sortowanie książek
  - [ ] Zrobić żeby po wybraniu sortowania przycisk pokazywał typ sortowania, a nie pokazywał "Sortuj"
- [ ] Form errors (ujednolicić, sprawić żeby się nie powtarzały itp.)
  - [ ] logowanie
  - [ ] dodawanie książki (sam ISBN)
  - [ ] tworzenie książki
- [x] Rejestracja

### UI
- [ ] guziki edytuj i usuń na stronie głównej
- [ ] okładki na stronie głównej (placement, fixed rozmiar)
- [ ] edytowanie książki na stronie książki
- [ ] form errors

### API
- [x] Wybrać API
- [x] Dodać dodawanie przez API
- [ ] Dodać wyszukiwanie za pomocą tytułu przez API?

### Backend
- [x] DB
- [x] Przerzucić z repositories do DB
- [ ] Sprawdzić czy SQL injection safe
- [ ] Sprawdzić czy user ma dobre permissions

### Testowanie
- [ ] Analiza domeny
  - [ ] Przegląd modeli oraz routingu
  - [ ] Zrozumienie workflow: dodanie książki -> zapis w database -> wyśwetlenie w UI
- [ ] Testy Jednostkowe
  - [ ] Walidacja modeli domenowych i logiki pomocniczej
  - [ ] Sprawdzenie reguł: komunikaty, obsługa statusów BookStatus i liczby storn.
