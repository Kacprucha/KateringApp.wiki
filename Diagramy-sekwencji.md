# Diagramy Klienta
## Zamówienia
### Anulowanie zamówienia (v1.0.0)
![image](https://github.com/user-attachments/assets/75495770-1547-441f-a713-1d67ea45581e)

### Wyświetlenie listy zamówień (v1.0.0)
![image](https://github.com/user-attachments/assets/9bf96c74-e914-4f85-a98a-6afb54d275e2)

### Wyświetlenie szczegółów zamówienia (v1.0.0)
![image](https://github.com/user-attachments/assets/608998c8-086b-44de-8e82-f4259a2c69d6)

### Składanie zamówienia (v.1.0.0)
![image](https://github.com/user-attachments/assets/0da70591-bd5c-4558-8dc0-49e51af680d6)
![image](https://github.com/user-attachments/assets/2f4e6e04-6fd0-4780-866a-68a1ed6c7168)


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

## Koszyk
### Zobaczenie stanu koszyka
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

### Zmiana ilości produktów w zamówieniu z poziomu widoku koszyka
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

### Zapisywanie stanu koszyka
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




