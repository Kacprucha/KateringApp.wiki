# Diagramy Klienta
## Zamówienia
### Anulowanie zamówienia (v1.0.0)
![image](https://github.com/user-attachments/assets/75495770-1547-441f-a713-1d67ea45581e)

### Wyświetlenie listy zamówień (v1.0.0)
![image](https://github.com/user-attachments/assets/9bf96c74-e914-4f85-a98a-6afb54d275e2)

### Wyświetlenie szczegółów zamówienia (v1.0.0)
![image](https://github.com/user-attachments/assets/608998c8-086b-44de-8e82-f4259a2c69d6)

### Złożenie zamówienia (v1.0.1)
```mermaid
sequenceDiagram
    participant User as Klient
    participant CockpitUI as Kokpit UI
    participant CartUI as Koszyk UI
    participant OrderUI as Zamówienia UI
    participant LogicController as Kontroler Logiki
    participant OrderManager as Menedżer Zamówień
    participant OrderRepository as Repozytorium Zamówień

    User ->> CockpitUI: onCockpitPageLoad()
    CockpitUI ->> CartUI: showCartButtonClicked()
    CartUI ->> LogicController: requestOrderForm()
    LogicController ->> OrderManager: getOrderFormData()
    OrderManager ->> OrderRepository: fetchOrderFormData()
    OrderRepository -->> OrderManager: OrderFormData
    OrderManager -->> LogicController: OrderFormData
    LogicController -->> OrderUI: OrderFormData
    OrderUI ->> OrderUI: showOrderForm() : Result/Status
```

### Opłacenie zamówienia (v1.0.0)
```mermaid
sequenceDiagram
    participant User as Klient
    participant CockpitUI as Kokpit UI
    participant CartUI as Koszyk UI
    participant OrderUI as Zamówienia UI
    participant PaymentUI as Płatności UI
    participant LogicController as Kontroler Logiki
    participant PaymentProcessor as Procesor Płatności
    participant OrderManager as Menedżer Zamówień
    participant CartManager as Menedżer Koszyka

    User ->> CockpitUI: onCockpitPageLoad()
    CockpitUI ->> CartUI: showCartButtonClicked()
    CartUI ->> OrderUI: clickOrderButton()
    OrderUI ->> LogicController: submitOrder()
    LogicController ->> PaymentUI: showPaymentForm()
    User ->> PaymentUI: clickPayButton()
    PaymentUI ->> LogicController: submitPayment(PaymentDTO)
    LogicController ->> PaymentProcessor: processPayment(PaymentDTO)
    alt Payment Successful
        PaymentProcessor -->> LogicController: PaymentSuccess
        LogicController ->> CartManager: clearCart()
        LogicController ->> OrderManager: updateOrderStatus(Paid)
    else Payment Failed
        PaymentProcessor -->> LogicController: PaymentFailed
        LogicController ->> PaymentUI: showPaymentError()
    end
```

## Koszyk
### Zobaczenie stanu koszyka (v1.0.0)
```mermaid
sequenceDiagram
    participant Client as Klient
    participant CockpitUI as Cockpit UI
    participant CartUI as Koszyk UI
    participant LogicController as Logic Controller
    participant CartManager as Cart Manager
    participant CartRepository as Cart Repository

    Client ->> CockpitUI: onEvent('CartSelected')
    CockpitUI ->> CartUI: showCartWindow()
    CartUI ->> LogicController: getCart()
    LogicController ->> CartManager: getCart()
    CartManager ->> CartRepository: findCart()
    CartRepository -->> CartManager: CartDTO
    CartManager -->> LogicController: CartDTO
    LogicController -->> CartUI: CartDTO
    CartUI ->> CartUI: showWindow() : CartDTO
```

### Zmiana ilości produktów w zamówieniu z poziomu widoku koszyka (v1.0.0)
```mermaid
sequenceDiagram
    participant Client as Klient
    participant CartUI as Koszyk UI
    participant LogicController as Logic Controller
    participant CartManager as Cart Manager
    participant CartRepository as Cart Repository

    Client ->> CartUI: onEvent('IncreaseQuantity')
    CartUI ->> LogicController: updateCartItemQuantity(ItemDTO, +1)
    LogicController ->> CartManager: updateCartItemQuantity(ItemDTO, +1)
    CartManager ->> CartRepository: saveCart(CartDTO)
    CartRepository -->> CartManager: CartDTO
    CartManager -->> LogicController: CartDTO
    LogicController -->> CartUI: CartDTO
    CartUI ->> CartUI: showWindow() : CartDTO

    Client ->> CartUI: onEvent('DecreaseQuantity')
    CartUI ->> LogicController: updateCartItemQuantity(ItemDTO, -1)
    LogicController ->> CartManager: updateCartItemQuantity(ItemDTO, -1)
    CartManager ->> CartRepository: saveCart(CartDTO)
    CartRepository -->> CartManager: CartDTO
    CartManager -->> LogicController: CartDTO
    LogicController -->> CartUI: CartDTO
    CartUI ->> CartUI: showWindow() : CartDTO
```

### Zapisywanie stanu koszyka (v1.0.0)
```mermaid
sequenceDiagram
    participant Client as Klient
    participant CockpitUI as Cockpit UI
    participant CartUI as Koszyk UI
    participant LogicController as Logic Controller
    participant CartManager as Cart Manager
    participant CartRepository as Cart Repository

    Client ->> CockpitUI: onEvent('CartSelected')
    CockpitUI ->> CartUI: showCartWindow()
    CartUI ->> LogicController: getCart()
    LogicController ->> CartManager: getCart()
    CartManager ->> CartRepository: findCart()
    CartRepository -->> CartManager: CartDTO
    CartManager -->> LogicController: CartDTO
    LogicController -->> CartUI: CartDTO
    CartUI ->> CartUI: showWindow() : CartDTO

    Client ->> CockpitUI: onEvent('PageReload')
    CockpitUI ->> CartUI: showCartWindow()
    CartUI ->> LogicController: getCart()
    LogicController ->> CartManager: getCart()
    CartManager ->> CartRepository: findCart()
    CartRepository -->> CartManager: CartDTO
    CartManager -->> LogicController: CartDTO
    LogicController -->> CartUI: CartDTO
    CartUI ->> CartUI: showWindow() : CartDTO
```

### Zmian danych użytkownika (v1.0.0)
```mermaid
sequenceDiagram
    participant Client as Klient
    participant CockpitUI as Cockpit UI
    participant ProfilUI as Profil UI
    participant LogicController as Logic Controller
    participant UserManager as User Manager
    participant UserRepository as User Repository

    Client ->> CockpitUI: onEvent('ProfileSelected')
    CockpitUI ->> ProfilUI: showProfileWindow()
    ProfilUI ->> LogicController: getUser()
    LogicController ->> UserManager: getUser()
    UserManager ->> UserRepository: findUser()
    UserRepository -->> UserManager: UserDTO
    UserManager -->> LogicController: UserDTO
    LogicController -->> ProfilUI: UserDTO
    ProfilUI ->> ProfilUI: showWindow() : UserDTO

    Client ->> ProfilUI: onEvent('ChangeField')
    ProfilUI ->> ProfilUI: updateField()

    Client ->> ProfilUI: onEvent('SaveChanges')
    ProfilUI ->> LogicController: updateUser(UserDTO)
    LogicController ->> UserManager: updateUser(UserDTO)
    UserManager ->> UserRepository: updateUser(UserDTO)
    UserRepository -->> UserManager: result:bool
    UserManager -->> LogicController: result:bool
    LogicController -->> ProfilUI: result:bool
    ProfilUI ->> ProfilUI: showSaveResult()
```


# Diagramy Firmy Kartingowej
## Posiłki
### Wyświetlenie listy posiłków (v1.0.0)
![image](https://github.com/user-attachments/assets/4ed47e8e-7d4d-4f5a-a2e2-11e52d3bb41c)

### Dodanie nowego posiłku (v1.0.0)
![image](https://github.com/user-attachments/assets/82081645-c449-438e-b418-73c150da6295)
![image](https://github.com/user-attachments/assets/9d434680-cd05-463a-90fe-41f8050d8459)

### Edycja istniejącego posiłku (v1.0.0)
![image](https://github.com/user-attachments/assets/bc0fbac6-ae54-4e81-83be-6e2c87f22b00)
![image](https://github.com/user-attachments/assets/93367d78-0f73-46fc-ba26-0b96abf0e265)

### Usunięcie istniejącego posiłku (v1.0.0)
![image](https://github.com/user-attachments/assets/e82eecc9-fb0d-43ac-9f1c-72aa6a4a721a)
![image](https://github.com/user-attachments/assets/6e3a229c-98ed-4e66-9d3f-cc49f9728464)

## Zamówienia
### Wyświetlenie listy zamówień (v1.0.0)
![image](https://github.com/user-attachments/assets/e2caae72-cbb8-4c28-abd1-178c4d193cc9)

### Wyświetlenie szczegółów zamówienia (v1.0.0)
![image](https://github.com/user-attachments/assets/8bbe4d67-7aed-41f7-abab-f5c802cd667c)

### Zmiana statusu zamówienia (v1.0.0)
![image](https://github.com/user-attachments/assets/e6924dab-da90-427c-bc4c-21d3f5671457)

## Statystyki
### Wyświetlenie statystyk firmy (v1.0.0)
```mermaid
sequenceDiagram
    participant FirmaKateringowa as Firma Kateringowa
    participant CockpitUI as Catering Company Cockpit UI
    participant StatisticsUI as Statistics UI
    participant LogicController as Logic Controller
    participant StatisticsManager as Statistics Manager
    participant StatisticsRepository as Statistics Repository

    FirmaKateringowa ->> CockpitUI: onEvent()
    CockpitUI ->> StatisticsUI: showStatisticsButtonClicked()
    StatisticsUI ->> LogicController: getSalesStatistics(DateRange)
    LogicController ->> StatisticsManager: getOrderStatistics(OrderStatisticsCriteria)
    StatisticsManager ->> StatisticsRepository: getOrderStatistics(OrderStatisticsCriteria)
    StatisticsRepository -->> StatisticsManager: OrderStatisticsDTO
    StatisticsManager -->> LogicController: OrderStatisticsDTO
    LogicController -->> StatisticsUI: OrderStatisticsDTO
    StatisticsUI ->> StatisticsUI: showSalesChart() and showSalesSummary()
```

## Zmiana okresu wyświetlania statystyk firmy (v1.0.0)
```mermaid
sequenceDiagram
    participant FirmaKateringowa as Firma Kateringowa
    participant CockpitUI as Catering Company Cockpit UI
    participant StatisticsUI as Statistics UI
    participant LogicController as Logic Controller
    participant StatisticsManager as Statistics Manager
    participant StatisticsRepository as Statistics Repository

    FirmaKateringowa ->> CockpitUI: onEvent()
    CockpitUI ->> StatisticsUI: showStatisticsButtonClicked()
    StatisticsUI ->> StatisticsUI: onDateRangeSelect(DateRange)
    StatisticsUI ->> LogicController: getSalesStatistics(DateRange)
    LogicController ->> StatisticsManager: getOrderStatistics(OrderStatisticsCriteria)
    StatisticsManager ->> StatisticsRepository: getOrderStatistics(OrderStatisticsCriteria)
    StatisticsRepository -->> StatisticsManager: OrderStatisticsDTO
    StatisticsManager -->> LogicController: OrderStatisticsDTO
    LogicController -->> StatisticsUI: OrderStatisticsDTO
    StatisticsUI ->> StatisticsUI: updateSalesChart() and updateSalesSummary()
```



