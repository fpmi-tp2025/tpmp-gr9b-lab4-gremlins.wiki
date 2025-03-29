# Диаграмма классов для системы управления базой данных "Товар"

```mermaid
classDiagram
    class User {
        -id: int
        -username: String
        -password: String
        -role: String
        +login(username, password): boolean
        +logout(): void
    }
    
    class Product {
        -id: int
        -name: String
        -cost: double
        -storagePeriod: int
        -grade: String
        -productionDate: Date
        -expirationDate: Date
        -categoryId: int
        +isExpiring(): boolean
    }
    
    class Category {
        -id: int
        -catName: String
        -catDescription: String
    }
    
    class ProductController {
        +createProduct(Product): boolean
        +getProduct(id): Product
        +updateProduct(Product): boolean
        +deleteProduct(id): boolean
        +getAllProducts(): List~Product~
        +getExpiringProducts(): List~Product~
    }
    
    class CategoryController {
        +createCategory(Category): boolean
        +getCategory(id): Category
        +updateCategory(Category): boolean
        +deleteCategory(id): boolean
        +getAllCategories(): List~Category~
    }
    
    class DatabaseManager {
        +executeQuery(String sql): ResultSet
        +executeUpdate(String sql): int
        +exportToSQL(String fileName): boolean
        +exportToCSV(String fileName): boolean
    }
    
    class ReportGenerator {
        +createExpiringProductsReport(): String
        +createProductCategoryReport(): String
    }
    
    Product "many" --> "1" Category: belongs to
    ProductController --> Product: manages
    CategoryController --> Category: manages
    ProductController --> DatabaseManager: uses
    CategoryController --> DatabaseManager: uses
    ReportGenerator --> ProductController: uses
    ReportGenerator --> CategoryController: uses
```

## Описание упрощенной диаграммы классов

Это упрощенная версия диаграммы классов для системы управления базой данных "Товар", которая содержит только основные классы, их наиболее важные атрибуты и методы, а также основные взаимосвязи между классами.

### Основные классы системы:

1. **User (Пользователь)** - класс, представляющий пользователя системы.
   - Атрибуты: id, username (имя пользователя), password (пароль), role (роль).
   - Методы: login (вход в систему), logout (выход из системы).
   
2. **Product (Товар)** - основная сущность системы, представляющая товар.
   - Атрибуты: id, name (наименование), cost (стоимость), storagePeriod (срок хранения), grade (сорт), productionDate (дата выпуска), expirationDate (срок годности), categoryId (идентификатор категории).
   - Методы: isExpiring (проверка истекающего срока годности).
   
3. **Category (Категория)** - класс, представляющий категорию товаров.
   - Атрибуты: id, catName (название категории), catDescription (описание категории).
   
4. **ProductController (Контроллер товаров)** - класс для управления операциями с товарами.
   - Методы: createProduct (создание товара), getProduct (получение товара), updateProduct (обновление товара), deleteProduct (удаление товара), getAllProducts (получение всех товаров), getExpiringProducts (получение товаров с истекающим сроком годности).
   
5. **CategoryController (Контроллер категорий)** - класс для управления операциями с категориями.
   - Методы: createCategory (создание категории), getCategory (получение категории), updateCategory (обновление категории), deleteCategory (удаление категории), getAllCategories (получение всех категорий).
   
6. **DatabaseManager (Менеджер базы данных)** - класс для работы с базой данных.
   - Методы: executeQuery (выполнение запроса), executeUpdate (выполнение обновления), exportToSQL (экспорт в SQL), exportToCSV (экспорт в CSV).
   
7. **ReportGenerator (Генератор отчётов)** - класс для создания отчётов.
   - Методы: createExpiringProductsReport (создание отчёта об истекающих товарах), createProductCategoryReport (создание отчёта о товарах по категориям).

### Взаимосвязи между классами:

1. **Product "many" --> "1" Category: belongs to** - связь "многие к одному", указывающая, что множество товаров может принадлежать одной категории.

2. **ProductController --> Product: manages** - связь "управляет", показывающая, что ProductController управляет объектами Product.

3. **CategoryController --> Category: manages** - связь "управляет", показывающая, что CategoryController управляет объектами Category.

4. **ProductController --> DatabaseManager: uses** - связь "использует", показывающая, что ProductController использует DatabaseManager для доступа к базе данных.

5. **CategoryController --> DatabaseManager: uses** - связь "использует", показывающая, что CategoryController использует DatabaseManager для доступа к базе данных.

6. **ReportGenerator --> ProductController: uses** и **ReportGenerator --> CategoryController: uses** - связи "использует", показывающие, что ReportGenerator использует ProductController и CategoryController для создания отчётов.

Эта упрощенная диаграмма классов сохраняет основную структуру системы и показывает ключевые взаимодействия между классами, при этом исключая лишние детали, что делает её более понятной и легкой для восприятия.
