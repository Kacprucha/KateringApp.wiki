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

### 4. Wyświetlenie listy zamówień klienta
**Opis testu:** Weryfikacja czy system umożliwia klientowi wyświetlenie listy swoich zamówień.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguj się na konto klienta.
  3. Wybierz z kokpitu przycisk "Moje zamówienia".
  4. Sprawdź, czy system przeniósł Cię do widoku listy twoich zamówień.

- **Miara testu:**
  - **Pozytywny wynik:** Użytkownik został przeniesiony do listy swoich zamówień i widzi poprawnie wyświetlone zamówienia.
  - **Negatywny wynik:** Użytkownik nie został przeniesiony do nowego widoku, widok jest pusty pomimo istniejących zamówień, lub widok zawiera zamówienia innych użytkowników.	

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

# Iteracja II
## Testy dla roli klienta
### 1. Uzupełnienie danych klienta
**Opis testu:** Weryfikacja czy system pozwala na uzupełnienie danych klienta.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguje się na konto klienta.
  3. Z paska menu wybierz opcje 'Profile'.
  4. Uzupełnij interesujące pola.
  5. Wciśnij przycisk zapisz.
  6. Przeładuj stronę.
  7. Sprawdź czy system wyświetlił widok profilu z wpisanymi danymi.
- **Miara testu:**
  - **Pozytywny wynik:** System po przeładowaniu strony wyświetla formularz profilu z wprowadzonymi przez użytkownika danymi.
  - **Negatywny wynik:** System wyświetla pusty formularz lub wyświetla dane nie zgodne z podanymi przez użytkownika.

### 2. Zobaczenie stanu koszyka
**Opis testu:** Weryfikacja czy system umożliwia wyświetlenie koszyka klienta.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguje się na konto klienta.
  3. Wybierz z panelu górnego przycisk koszyka.
  4. Sprawdź czy system prawidłowo wyświetlił koszyk zamówień.
- **Miara testu:**
  - **Pozytywny wynik:** Użytkownik wyświetlił koszyk ze swoimi zamówieniami.
  - **Negatywny wynik:** Koszyk nie został wyświetlony lub widok pokazuje dane nie powiązane z tym klientem.

### 3. Zmiana ilości produktów w zamówieniu z poziomu widoku koszyka
**Opis testu:** Weryfikacja czy system umożliwia zmianę liczbę ilości zamówionych posiłków przez użytkownika z poziomu widoku koszyka.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguje się na konto klienta.
  3. Wybierz z panelu górnego przycisk koszyka.
  4. Wciśnij przycisk '+' przy wybranym posiłku.
  5. Wciśnij przycisk '-' przy wybranym posiłku.
  6. Sprawdź czy system prawidłowo zmodyfikował ilość posiłków w koszyku.
- **Miara testu:**
  - **Pozytywny wynik:** System prawidłowo zmodyfikował ilość wybranych produktów.
  - **Negatywny wynik:** System nie zmodyfikował wartości, zmodyfikował wartość złego produktu, zmodyfikował wartość o nie właściwą ilość.

### 4. Zapisywanie stanu koszyka
**Opis testu:** Weryfikacja czy system zapisuje stan koszyka po stronie przeglądarki.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguje się na konto klienta.
  3. Wybierz z panelu górnego przycisk koszyka.
  4. Załaduj ponownie stronę.
  5. Wybierz z panelu górnego przycisk koszyka.
  6. Sprawdź czy system wyświetlił stan koszyka taki jak poprzednio.
- **Miara testu:**
  - **Pozytywny wynik:** System po załadowaniu strony wyświetla ten sam stan koszyka co przed załadowaniem.
  - **Negatywny wynik:** System wyświetla niezgodny stan koszyka z pierwotnym stanem.

### 5. Złożenie zamówienia
**Opis testu:** Weryfikacja czy system pozwala na złożenie zamówienia.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguje się na konto klienta.
  3. Wybierz z panelu górnego przycisk koszyka.
  4. Wciśnij przycisk 'Order'.
  5. Sprawdź czy system wyświetlił formularz składania zamówienia.
- **Miara testu:**
  - **Pozytywny wynik:** System wyświetla formularz składania zamówienia z uzupełnionymi polami wedle wypełnionych danych.
  - **Negatywny wynik:** System nie wyświetla formularza lub nie uzupełnia danych klienta.

### 6. Opłacenie zamówienia
**Opis testu:** Weryfikacja czy system pozwala na opłacenie zamówienia.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguje się na konto klienta.
  3. Złóż zamówienia.
  4. Wciśnij przycisk 'Go to summary' 
  5. W formularzu płatności wciśnij przycisk 'Proceed to Checkout'
- **Miara testu:**
  - **Pozytywny wynik:** W przypadku gdy płatność powiedzie się koszyk powinien być pusty a status zamówienia powinien się odpowiednio zmienić. W przypadku nie powodzenia płatności użytkownik ma możliwość ponownie opłacić zamówienia. 
  - **Negatywny wynik:** System po prawidłowej płatności dalej wyświetla zawartość koszyka lub status zamówienia zmienił się na nie prawidłowy, a w przypadku nie właściwej płatności nie pozwala na powtórzenie płatności.

## Testy dla roli firmy kateringowej
### 1. Wyświetlenie zamówień przypisanych do firmy kateringowej
**Opis testu:** Weryfikacja czy system pozwala na wyświetlenie zamówień powiązanych z firmą kateringową.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguje się na konto firmy.
  3. Wybierz z panelu górnego przycisk zamówień.
  4. Sprawdź czy system wyświetlił prawidłowe zamówienia.
- **Miara testu:**
  - **Pozytywny wynik:** System wyświetla zamówienia powiązane z daną firmą.
  - **Negatywny wynik:** System nie wyświetla żadnych zamówień lub zamówienia nie powiązane z firmą.

### 2. Zmiana statusu zamówienia
**Opis testu:** Weryfikacja czy system pozwala na zmianę statusu zamówienia zgodnie z maszyną stanów.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguje się na konto firmy.
  3. Wybierz z panelu górnego przycisk zamówień.
  4. Zmień status zamówienia.
- **Miara testu:**
  - **Pozytywny wynik:** System zmienia stany zamówień wedle maszyny stanów.
  - **Negatywny wynik:** System nie zmienia stanów zamówień lub nie stosuje się do maszyny stanów.

### 3. Wyświetlenie statystyk firmy
**Opis testu:** Weryfikacja czy system pozwala na wyświetlenie widoku statystyk.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguje się na konto firmy.
  3. Wybierz z panelu górnego przycisk statystyk sprzedaży.
- **Miara testu:**
  - **Pozytywny wynik:** System wyświetla widok statystyk sprzedaży zawierający wykres wartości sprzedaży oraz zestawienie posiłków.
  - **Negatywny wynik:** System wyświetla widoku lub brakuje jednego lub obydwu komponentów.

### 4. Zmiana okresu wyświetlania statystyk firmy
**Opis testu:** Weryfikacja czy system pozwala na zmianę okresu w jakim mają się pokazać statystyki.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguje się na konto firmy.
  3. Wybierz z panelu górnego przycisk statystyk sprzedaży.
  4. Zmień okres wyświetlania statystyk
- **Miara testu:**
  - **Pozytywny wynik:** System wyświetla widok statystyk w odpowiednim przedziale czasu.
  - **Negatywny wynik:** Wyświetlany widok nie uległ zmianie lub wyświetlany okres nie zgadza się z wybranym przez użytkownika.