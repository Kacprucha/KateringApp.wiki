# Iteracja I
## Testy dla roli klienta
### 1. Rejestracja klienta
**Opis testu:** Weryfikacja czy system umożliwia rejestrację nowego użytkownika typu klient.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Wciśnij przycisk logowania.
  3. Wybierz opcję rejestracja.
  4. Dokonaj wyboru konta na klienta.
  5. Wypełnij formularz danymi.
  6. Kliknij przycisk zarejestruj.
  7. Sprawdź czy jesteś zalogowany z pozycji kokpitu.
- **Miara testu:**
  - **Pozytywny wynik:** Użytkownik utworzył nowe konto klienckie i jest na nie zalogowany.
  - **Negatywny wynik:** Nowe konto nie zostało utworzone lub użytkownik nie został zalogowane na nie po rejestracji.

### 2. Logowanie się na istniejące konto
**Opis testu:** Weryfikacja czy system umożliwia zalogowanie się na istniejące konto.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Wciśnij przycisk logowania.
  3. Wybierz opcję logowanie.
  4. Wypełnij formularz danymi.
  5. Kliknij przycisk zaloguj.
  6. Sprawdź czy jesteś zalogowany z pozycji kokpitu.
- **Miara testu:**
  - **Pozytywny wynik:** Użytkownik pomyślnie zalogował się na wybrane konto.
  - **Negatywny wynik:** Użytkownik nie został zalogowany lub został zalogowany na inne konto.

### 3. Wyświetlenie oferty posiłków (klient)
**Opis testu:** Weryfikacja czy system umożliwia klientowi wyświetlenie listy posiłków.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguje się na konto klienta.
  3. Wybierz z kokpitu przycisk oferty posiłków.
  4. Sprawdź czy system przeniósł Cię do widoku listy posiłków.
- **Miara testu:**
  - **Pozytywny wynik:** Użytkownik został przeniesiony do listy posiłków.
  - **Negatywny wynik:** Użytkownik nie został przeniesiony do nowego widoku lub widok nie jest przeznczony dla klienta.

### 4. Złożenie zamówienia
**Opis testu:** Weryfikacja czy system umożliwia złożenie zamówienia przez klienta.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguje się na konto klienta.
  3. Przejdź do listy posiłków.
  4. Wybierz posiłek z listy.
  5. Kliknij przycisk złóż zamówienie.
  6. Uzupełnij formularz zamówienia.
  7. Kliknij przycisk złóż zamówienie.
  8. Uzupełnij formularz płatności
  9. Kliknij przycisk "Opłać zamówienie"
  10. Sprawdź status zamówienia
- **Miara testu:**
  - **Pozytywny wynik:** System poprawnie zapisał zamówienie i przetworzył płatność - zamówienie otrzymało status "Złożone"
  - **Negatywny wynik:** Składanie zamówienia lub przetwarzanie płatności zakończyło się błędem

### 5. Wyświetlenie listy zamówień klienta
**Opis testu:** Weryfikacja czy system umożliwia klientowi wyświetlenie listy swoich zamówień.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguj się na konto klienta.
  3. Wybierz z kokpitu przycisk "Moje zamówienia".
  4. Sprawdź, czy system przeniósł Cię do widoku listy twoich zamówień.

- **Miara testu:**
  - **Pozytywny wynik:** Użytkownik został przeniesiony do listy swoich zamówień i widzi poprawnie wyświetlone zamówienia.
  - **Negatywny wynik:** Użytkownik nie został przeniesiony do nowego widoku, widok jest pusty pomimo istniejących zamówień, lub widok zawiera zamówienia innych użytkowników.

### 6. Wyświetlenie szczegółów zamówienia klienta
**Opis testu:** Weryfikacja czy system umożliwia użytkownikowi wyświetlenie szczegółów wybranego zamówienia.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguj się na konto klienta.
  3. Przejdź do listy zamówień.
  4. Wybierz zamówienie z listy.
  5. Sprawdź, czy system wyświetlił szczegóły odpowiedniego zamówienia.

- **Miara testu:**
  - **Pozytywny wynik:** Użytkownik został przeniesiony do widoku szczegółów zamówienia i widzi poprawnie wyświetlone informacje dotyczące wybranego zamówienia.
  - **Negatywny wynik:** Użytkownik nie został przeniesiony do nowego widoku, szczegóły zamówienia są niepoprawne, lub widok zawiera dane innego zamówienia.

### 7. Anulowanie zamówienia
**Opis testu:** Weryfikacja czy system umożliwia klientowi anulowanie wybranego zamówienia.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguj się na konto klienta.
  3. Przejdź do listy zamówień.
  4. Wybierz zamówienie z listy.
  5. Kliknij przycisk "Anuluj zamówienie".
  6. Potwierdź anulowanie zamówienia.
  7. Sprawdź, czy system poprawnie zmienił status zamówienia na "Anulowane".

- **Miara testu:**
  - **Pozytywny wynik:** System poprawnie zmienił status zamówienia na "Anulowane" i zmiana jest widoczna na liście zamówień.
  - **Negatywny wynik:** System nie zmienił statusu zamówienia lub zmiana jest niewidoczna/niespójna w systemie.

- **Miara testu:**
  - **Pozytywny wynik:** System poprawnie zaktualizował status zamówienia i zmiana jest widoczna na liście zamówień.
  - **Negatywny wynik:** System nie zmienił statusu zamówienia lub zmiana jest niewidoczna/niespójna w systemie.
	

## Testy dla roli firmy kateringowej
### 1. Rejestracja firmy kateringowej
**Opis testu:** Weryfikacja czy system umożliwia rejestrację nowego użytkownika typu firma kateringowa.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Wciśnij przycisk logowania.
  3. Wybierz opcję rejestracja.
  4. Dokonaj wyboru konta na firma kateringowa.
  5. Wypełnij formularz danymi.
  6. Kliknij przycisk zarejestruj.
  7. Sprawdź czy jesteś zalogowany z pozycji kokpitu.
- **Miara testu:**
  - **Pozytywny wynik:** Użytkownik utworzył nowe konto firmy kateringowej i jest na nie zalogowany.
  - **Negatywny wynik:** Nowe konto nie zostało utworzone lub użytkownik nie został zalogowane na nie po rejestracji.

### 2. Wyświetlenie oferty posiłków
**Opis testu:** Weryfikacja czy system umożliwia firmie kateringowawej wyświetlenie listy posiłków.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguje się na konto firmy kateringowej.
  3. Wybierz z kokpitu przycisk oferty posiłków.
  4. Sprawdź czy system przeniósł Cię do widoku listy posiłków.
- **Miara testu:**
  - **Pozytywny wynik:** Użytkownik został przeniesiony do listy posiłków.
  - **Negatywny wynik:** Użytkownik nie został przeniesiony do nowego widoku lub widok nie jest przeznczony dla firmy kateringowej.

### 3. Dodanie oferty posiłków 
**Opis testu:** Weryfikacja czy system umożliwia firmie kateringowawej dodanie nowego posiłku.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguje się na konto firmy kateringowej.
  3. Wybierz z kokpitu przycisk oferty posiłków.
  4. Wciśnij przycisk dodania nowego posiłku.
  5. Uzupełnienie formularza posiłku.
  6. Wciśnięcie przycisku zapisu posiłki.
  7. Sprawdzenie czy na liście posiłków znajduje się stworzony posiłek.
- **Miara testu:**
  - **Pozytywny wynik:** Nowy posiłek prawidłowo wyświetla się na liście posiłków.
  - **Negatywny wynik:** Posiłek nie został utworzony lub został utworzony z błędnymi danymi.

### 4. Modyfikacja oferty posiłków 
**Opis testu:** Weryfikacja czy system umożliwia firmie kateringowawej modyfikowanie posiłku.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguje się na konto firmy kateringowej.
  3. Wybierz z kokpitu przycisk oferty posiłków.
  4. Wciśnij przycisk modyfikacji posiłku.
  5. Zmień pola w formularza posiłku.
  6. Wciśnięcie przycisku zapisu posiłki.
  7. Sprawdzenie czy na liście posiłków znajduje się zmodyfikowany posiłek.
- **Miara testu:**
  - **Pozytywny wynik:** Modyfikowany posiłek prawidłowo wyświetla się na liście posiłków.
  - **Negatywny wynik:** Posiłek nie został zmodyfikowany lub został zmodyfikowane o błędne dane.

### 5. Usunięcie oferty posiłków 
**Opis testu:** Weryfikacja czy system umożliwia firmie kateringowawej usunięcie posiłku.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguje się na konto firmy kateringowej.
  3. Wybierz z kokpitu przycisk oferty posiłków.
  4. Wciśnij przycisk usunięcia posiłku.
  5. Potwierdź swoją decyzję.
  6. Sprawdzenie czy na liście posiłków nie znajduje się usunięty posiłek.
- **Miara testu:**
  - **Pozytywny wynik:** Usunięty posiłek nie wyświetla się na liście posiłków.
  - **Negatywny wynik:** Usunięty Posiłek pozostał na liście lub został usunięty inny posiłek.

### 6. Wyświetlenie listy zamówień firmy kateringowej
**Opis testu:** Weryfikacja czy system umożliwia klientowi wyświetlenie listy swoich zamówień.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguj się na konto firmy kateringowej.
  3. Wybierz z kokpitu przycisk "Moje zamówienia".
  4. Sprawdź, czy system przeniósł Cię do widoku listy twoich zamówień.

- **Miara testu:**
  - **Pozytywny wynik:** Użytkownik został przeniesiony do listy swoich zamówień i widzi poprawnie wyświetlone zamówienia.
  - **Negatywny wynik:** Użytkownik nie został przeniesiony do nowego widoku, widok jest pusty pomimo istniejących zamówień, lub widok zawiera zamówienia innych użytkowników.

### 7. Wyświetlenie szczegółów zamówienia firmy kateringowej
**Opis testu:** Weryfikacja czy system umożliwia użytkownikowi wyświetlenie szczegółów wybranego zamówienia.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguj się na konto firmy kateringowej.
  3. Przejdź do listy zamówień.
  4. Wybierz zamówienie z listy.
  5. Sprawdź, czy system wyświetlił szczegóły odpowiedniego zamówienia.

- **Miara testu:**
  - **Pozytywny wynik:** Użytkownik został przeniesiony do widoku szczegółów zamówienia i widzi poprawnie wyświetlone informacje dotyczące wybranego zamówienia.
  - **Negatywny wynik:** Użytkownik nie został przeniesiony do nowego widoku, szczegóły zamówienia są niepoprawne, lub widok zawiera dane innego zamówienia.

### 8. Zmiana statusu zamówienia
**Opis testu:** Weryfikacja czy system umożliwia firmie kateringowej zmianę statusu wybranego zamówienia.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguj się na konto firmy kateringowej.
  3. Przejdź do listy zamówień.
  4. Wybierz zamówienie z listy.
  5. Zmień status zamówienia na dostępne opcje (np. "W realizacji", "Zrealizowane").
  6. Zapisz zmiany.
  7. Sprawdź, czy system poprawnie zaktualizował status zamówienia.
