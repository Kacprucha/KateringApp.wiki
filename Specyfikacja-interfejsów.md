# Model specyfikacji interfejsów
## Frontend (v 1.0.4)

### Kokpit
```mermaid
classDiagram
    %% Cockpit Interfaces
    class ICockpitWindow {
        +showMenu(UserDTO) : void
        +showWindow(string) : void
    }

    class ICockpitLogic {
        +onLoad(string) : void
        +onMenuOptionClick(int) : void
    }

    %% Navigation Interface
    class INavigationLogic {
        +changeWindowForCockpitWindow() : void
        +changeWindowForMealFormWindow(MealDTO) : void
        +changeWindowForMealOfferWindow() : void
        +changeWindowForOrderWindow() : void
    }
```

### Bezpieczeństwo
```mermaid
classDiagram
    class ISecurityUI {
        +showErrors(Errors) : void
        +showLoginForm() : void
        +showRegistrationForm() : void
        +showRemindPasswordForm() : void
    }

    class ISecurityAppLogic {
        +onLoginFormSubmit(LoginDTO) : void
        +onRegisterFormSubmit(RegistrationDTO) : void
        +onRemindPasswordFormSubmit(RemindPasswordDTO) : void
    }
```

### Zamówienia
```mermaid
classDiagram
    %% Orders Interfaces
    class IOrdersWindow {
        +showCreateOrderForm(List~MealDTO~) : void
        +showErrors(Errors) : void
        +showOrder(OrderDTO) : void
        +showOrders(List~OrderDTO~) : void
    }

    class IOrdersLogic {
        +onOrderFormSubmit(OrderDTO) : void
        +onOrderStatusChange(OrderStatus) : void
        +onShowOrder(int) : void
        +onShowOrders() : void
    }
```

### Płatność
```mermaid
classDiagram
    %% Payment Interfaces
    class IPaymentFormWindow {
        +showErrors(Errors) : void
        +showPaymentForm(PaymentDTO) : void
    }

    class IPaymentFormLogic {
        +onPaymentFormSubmit(PaymentDTO) : void
        +onShowPaymentForm(int) : void
    }
```

### Posiłki
```mermaid
classDiagram
    %% Meal Offer Interfaces
    class IMealOfferWindow {
        +showMeal(MealDTO) : void
        +showMealOffer(List~MealDTO~) : void
    }

    class IMealOfferLogic {
        +onShowMeal(int) : void
        +onShowMealOffer(int) : void
    }

    %% Meal Form Interfaces
    class IMealFormWindow {
        +removeMeal(int) : void
        +showErrors(Errors) : void
        +showMealForm(MealDTO) : void
    }

    class IMealFormLogic {
        +onMealFormSubmit(MealDTO) : void
        +onRemoveMeal(int) : void
    }
```

### Koszyk
```mermaid
classDiagram
    %% Cart Interfaces
    class ICartClientWindow {
        +showCart(List~MealDTO~) : void
        +updateCartSummary(float) : void
        +showErrors(Errors) : void
    }

    class ICartClientLogic {
        +onAddToCart(MealDTO) : void
        +onRemoveFromCart(int) : void
        +onCartLoad() : void
    }
```

### Statystyki
```mermaid
classDiagram
    %% Statistics Interfaces
    class IStatisticsWindow {
        +showSalesChart(List~SalesDataDTO~, DateRange) : void
        +showSalesSummary(List~SalesSummaryDTO~, DateRange) : void
        +showErrors(Errors) : void
    }

    class IStatisticsLogic {
        +onDateRangeSelect(DateRange) : void
        +onTimePeriodButtonClick(TimePeriod) : void
        +onSalesDataLoad(DateRange) : void
    }
```


## Backend (v 1.0.2)

### Bezpieczeństwo
```mermaid
classDiagram
    class KeyCloakAPI {
        +authorize(LoginDTO) : String
    }
    
    class IKeyCloak {
        +validateToken(string) : boolean
    }
```

### Użytkownicy
```mermaid
classDiagram
    class IUser {
        +createUser(UserDTO) : UserDTO
        +deleteUser(int) : void
        +getUser(int) : UserDTO
        +getUsers(UserCriteria) : List<UserDTO>
        +updateUser(int, UserDTO) : UserDTO
    }
    
    class IUserRepository {
        +deleteUser(int) : void
        +findUser(int) : UserDTO
        +findUsers(UserCriteria) : List<UserDTO>
        +saveUser(UserDTO) : UserDTO
        +updateUser(int, UserDTO) : UserDTO
    }
```

### Zamówienia
```mermaid
classDiagram
    class IOrders {
        +createOrder(OrderDTO) : OrderDTO
        +deleteOrder(int) : void
        +getOrder(int) : OrderDTO
        +getOrders(OrderCriteria) : List<OrderDTO>
        +updateOrder(int, OrderDTO) : OrderDTO
    }
    
    class IOrdersRepository {
        +deleteOrder(int) : void
        +findOrder(int) : OrderDTO
        +findOrders(OrderCriteria) : List<OrderDTO>
        +saveOrder(OrderDTO) : OrderDTO
        +updateOrder(int, OrderDTO) : OrderDTO
        +getOrderStatistics(OrderStatisticsCriteria) : OrderStatisticsDTO
    }
```

### Płatność
```mermaid
classDiagram
    class PaymentAPI {
        +checkPaymentStatus(int) : PaymentStatus
        +processPayment(PaymentDTO) : PaymentStatus
        +processOrderPayment(int, int) : PaymentStatus
    }
```

### Posiłki
```mermaid
classDiagram
    class IMeals {
        +createMeal(MealDTO) : MealDTO
        +deleteMeal(int) : void
        +getMeal(int) : MealDTO
        +getMeals(MealCriteria) : List<MealDTO>
        +updateMeal(int, MealDTO) : MealDTO
    }
    
    class IMealsRepository {
        +deleteMeal(int) : void
        +findMeal(int) : MealDTO
        +findMeals(MealCriteria) : List<MealDTO>
        +saveMeal(MealDTO) : MealDTO
        +updateMeal(int, MealDTO) : MealDTO
        +getMealStatistics(MealStatisticsCriteria) : MealStatisticsDTO
    }
```

### Statystyki
```mermaid
classDiagram
    class IStatistics {
        +getOrderStatistics(OrderStatisticsCriteria) : OrderStatisticsDTO
        +getMealStatistics(MealStatisticsCriteria) : MealStatisticsDTO
    }
```