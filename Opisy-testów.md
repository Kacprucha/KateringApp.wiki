# Iteracaj I
## 1. Rejestracja klienta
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

## 2. Rejestracja firmy kateringowej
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

## 3. Logowanie się na istniejące konto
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

## 4. Wyświetlenie oferty posiłków (klient)
**Opis testu:** Weryfikacja czy system umożliwia klientowi wyświetlenie listy posiłków.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguje się na konto klienta.
  3. Wybierz z kokpitu przycisk oferty posiłków.
  4. Sprawdź czy system przeniósł Cię do widoku listy posiłków.
- **Miara testu:**
  - **Pozytywny wynik:** Użytkownik został przeniesiony do listy posiłków.
  - **Negatywny wynik:** Użytkownik nie został przeniesiony do nowego widoku lub widok nie jest przeznczony dla klienta.

## 5. Wyświetlenie oferty posiłków (firma kateringowa)
**Opis testu:** Weryfikacja czy system umożliwia firmie kateringowawej wyświetlenie listy posiłków.

- **Kroki:**
  1. Wejdź na stronę kokpitu.
  2. Zaloguje się na konto firmy kateringowej.
  3. Wybierz z kokpitu przycisk oferty posiłków.
  4. Sprawdź czy system przeniósł Cię do widoku listy posiłków.
- **Miara testu:**
  - **Pozytywny wynik:** Użytkownik został przeniesiony do listy posiłków.
  - **Negatywny wynik:** Użytkownik nie został przeniesiony do nowego widoku lub widok nie jest przeznczony dla firmy kateringowej.

## 6. Złożenie zamówienia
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
- **Miara testu:**
  - **Pozytywny wynik:** System poprawnie zapisał zamówienie i przetworzył płatność - zamówienie otrzymało status "Złożone"
  - **Negatywny wynik:** Składanie zamówienia lub przetwarzanie płatności zakończyło się błędem
