# Диаграммы классов

## Описание
Диаграмма классов (Class Diagram) отображает структуру системы, классы системы, их атрибуты, методы и взаимосвязи между ними. Это основной строительный блок в объектно-ориентированном моделировании, который используется для отображения статической структуры приложения.

## Диаграмма

```mermaid
classDiagram
    class User {
        +int id
        +String username
        +String password
        +String role
        +authenticate()
        +logout()
    }
    
    class Product {
        +int id
        +String name
        +int quantity
        +float netPrice
        +float grossPrice
        +Date manufacturingDate
        +String manufacturer
        +String manufacturerPhone
        +create()
        +read()
        +update()
        +delete()
    }
    
    class Address {
        +String postalCode
        +String country
        +String region
        +String district
        +String city
        +String street
        +String house
        +String office
        +toString()
    }
    
    class ProductService {
        +createProduct()
        +getProduct()
        +updateProduct()
        +deleteProduct()
        +searchProducts()
    }
    
    class ReportService {
        +generateReport()
    }
    
    class AuthService {
        +login()
        +logout()
        +getCurrentUser()
    }
    
    Product "1" --> "1" Address : has
    ProductService --> Product : manages
    User --> AuthService : uses
    ProductService --> User : accessed by
    ReportService --> Product : uses
```

### Описание диаграммы классов
Диаграмма классов представляет основные сущности системы и их взаимосвязи:

1. **User** - представляет пользователя системы с атрибутами id, username, password, role и методами для аутентификации.

2. **Product** - центральный класс системы, содержащий все характеристики товара (id, название, количество, цены, дату изготовления, информацию о производителе) и методы для управления товарами.

3. **Address** - класс, представляющий адрес изготовителя с соответствующими полями.

4. **Сервисные классы**:
   - **ProductService** - отвечает за CRUD-операции с товарами
   - **ReportService** - обеспечивает формирование отчетов
   - **AuthService** - управляет аутентификацией пользователей

5. **Взаимосвязи между классами**:
   - Товар содержит адрес (композиция)
   - Сервисы работают с сущностями и управляют ими
   - Пользователи взаимодействуют с сервисами для выполнения операций