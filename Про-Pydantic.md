![alt](https://seyf1elislam.netlify.app/_next/image?url=%2Fstatic%2Fpost-images%2Fpydantic-3f38db.jpg&w=750&q=75)

**Pydantic** — это библиотека для Python, предназначенная для валидации и трансформации данных с помощью аннотаций типов. Она помогает разработчикам гарантировать, что входные данные соответствуют установленным правилам и типам, а также обеспечивает их автоматическое преобразование в нужные форматы.

## Функции

- **Автоматическая проверка типов** — Pydantic проверяет типы данных и конвертирует их в указанные типы.
- **Обработка значений по умолчанию** — можно задать значения по умолчанию для полей модели.
- **Обработка ошибок** — Pydantic генерирует детализированные сообщения об ошибках, если данные не соответствуют заданным условиям.
- **Сериализация и десериализация** — модели легко преобразуются в JSON и обратно, что упрощает работу с REST API.
- **Валидация вложенных и сложных структур** — Pydantic работает с вложенными моделями и коллекциями, что упрощает работу с комплексными данными.

# Основы работы

## Создание модели

```
from pydantic import BaseModel

# Создаем модель
class User(BaseModel):
    name: str
    age: int
    email: str
```

## Валидация

Pydantic сам проверяет типы данных и выдаёт понятные сообщения об ошибках

Pydantic пытается сам преобразовать данные к нужному типу

## Field - дополнительные настройки

```
from pydantic import BaseModel, Field
from typing import Optional

class User(BaseModel):
    name: str = Field(
        ...,                    # ... означает обязательное поле
        min_length=2,           # минимум 2 символа
        max_length=50,          # максимум 50 символов
        description="Имя пользователя"
    )
    
    age: int = Field(
        ...,                    # обязательное поле
        ge=0,                   # greater than or equal (>=0)
        le=120,                 # less than or equal (<=120)
        description="Возраст от 0 до 120"
    )
    
    email: str = Field(
        ...,
        pattern=r'^[\w\.-]+@[\w\.-]+\.\w+$'  # регулярное выражение для email
    )
    
    score: float = Field(
        default=0.0,
        ge=0,
        le=100
    )
    
    nickname: Optional[str] = Field(
        None,
        max_length=20
    )
```

## Кастомные валидаторы

```
from pydantic import BaseModel, Field, validator, field_validator
from typing import Optional

class User(BaseModel):
    name: str
    age: int
    password: str
    confirm_password: str
    
    # Валидатор для одного поля
    @field_validator('name')
    def name_must_be_capitalized(cls, v):
        if not v[0].isupper():
            raise ValueError('Имя должно начинаться с заглавной буквы')
        return v
```

## Сложные объекты

```
order = Order(
    order_id=123,
    user_name="Иван",
    shipping_address={
        "city": "Москва",
        "street": "Тверская",
        "zip_code": "123456"
    },
    items=[
        {"product_name": "Книга", "quantity": 2, "price": 500},
        {"product_name": "Ручка", "quantity": 3, "price": 50}
    ]
)
```