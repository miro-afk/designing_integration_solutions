## 📚 Library Management API
FastAPI-based REST API для управления библиотекой с поддержкой книг и авторов. Проект включает версионность API, аутентификацию, rate limiting и идемпотентность.

# 🚀 Быстрый старт

Требования
Python 3.11+

PostgreSQL 15+

Redis 7+

Docker & Docker Compose

# Установка
1. Клонируйте репозиторий
2. Настройте переменные окружения
3. Запустите через Docker:
Docker-compose up

# Документация
📘 Swagger UI: http://localhost:8000/docs

# API Endpoints
### 📌 API v1 (/api/v1/)

## Авторы

GET    /api/v1/authors/           # Список авторов  
GET    /api/v1/authors/{id}       # Получить автора по ID  
POST   /api/v1/authors/           # Создать нового автора  
PUT    /api/v1/authors/{id}       # Обновить автора  
DELETE /api/v1/authors/{id}       # Удалить автора  

## Книги

GET    /api/v1/books/             # Список книг с пагинацией  
GET    /api/v1/books/{id}         # Получить книгу по ID  
POST   /api/v1/books/             # Создать новую книгу  
PUT    /api/v1/books/{id}         # Обновить книгу  
DELETE /api/v1/books/{id}         # Удалить книгу  

#### 📌 API v2 (/api/v2/)
## Все endpoints из v1 плюс:
Книги (расширенные)

GET    /api/v2/books/             # + фильтр по is_available  
PATCH  /api/v2/books/{id}/availability # Изменить доступность книги  
## Новое в v2:

Поле is_available для книг

Фильтрация по доступности

Отдельный endpoint для управления доступностью

API использует простую аутентификацию по API ключу:

curl -H "Authorization: Bearer your-api-key"

# 🔄 Идемпотентность
Для операций POST можно использовать идемпотентность:

curl -X POST \
  -H "Idempotency-Key: unique-request-123" \
  -H "Authorization: Bearer your-api-key" \
  -H "Content-Type: application/json" \
  -d '{"name": "Лев Толстой", "nationality": "Русский"}' \
  http://localhost:8000/api/v1/authors/  
Повторный запрос с тем же Idempotency-Key вернет тот же результат без создания дубликата.

# Rate Limiting
API имеет ограничения на частоту запросов:

Лимиты по умолчанию:
GET запросы: 100 запросов в минуту

POST запросы: 30 запросов в минуту

PUT/PATCH запросы: 60 запросов в минуту

DELETE запросы: 30 запросов в минуту

# 📊 Модели данных
Автор (Author)

{  
  "id": 1,  
  "name": "Лев Толстой",  
  "bio": "Русский писатель...",  
  "birth_date": "1828-09-09",  
  "nationality": "Русский",  
  "created_at": "2024-01-01T12:00:00Z",  
  "updated_at": "2024-01-01T12:00:00Z",  
  "books_count": 10  
}  
# Книга (Book) - v1

{
  "id": 1,  
  "title": "Война и мир",  
  "isbn": "9785171201234",  
  "description": "Роман-эпопея...",  
  "year_published": 1869,  
  "publisher": "Русский вестник",  
  "pages": 1225,  
  "language": "ru",  
  "author_id": 1,  
  "created_at": "2024-01-01T12:00:00Z",  
  "updated_at": "2024-01-01T12:00:00Z"  
}  
# Книга (Book) - v2 (дополнительно)

{  
  ... все поля из v1 ...  
  "is_available": true  # Новое поле в v2  
}  

# Краткое описание нововведений:
Исправлена функция sqlalchemy_to_dict - теперь корректно извлекает значения полей из SQLAlchemy моделей

Исправлена логика добавления в списки - используется .append() вместо += для добавления словарей в список

Добавлена поддержка опциональных полей через параметр fields в query string

Примеры использования опциональных полей:
Теперь можно делать такие запросы:

# Для авторов:

Только ID и имена  
GET /api/v1/authors/?fields=id,name

Только имена  
GET /api/v1/authors/?fields=name

ID, имя и национальность  
GET /api/v1/authors/?fields=id,name,nationality

С автором книги (вложенные поля)  
GET /api/v1/books/?fields=id,title,author.name  
Для книг:

Основная информация  
GET /api/v1/books/?fields=id,title,isbn

С доступностью (v2)  
GET /api/v2/books/?fields=id,title,is_available

С автором  
GET /api/v1/books/?fields=id,title,author.name,author.nationality  
Внутреннее API:
Также добавлено внутреннее API для мониторинга с простой аутентификацией:

bash
Подробная проверка здоровья
GET /internal/health/detailed?token=internal-secret-token  

Метрики использования
GET /internal/metrics/usage?token=internal-secret-token  

Сервисные операции
POST /internal/maintenance/cleanup?token=internal-secret-token&days_old=30  

# Преимущества реализации:
Гибкость API - клиенты получают только нужные данные

Экономия трафика - уменьшение размера ответов

Улучшение производительности - меньше данных для сериализации

Внутренний мониторинг - инструменты для обслуживания системы

Совместимость - обратная совместимость сохраняется
