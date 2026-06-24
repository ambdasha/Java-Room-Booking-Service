# Room Booking Service

Backend-сервис для бронирования комнат, аудиторий и переговорных. Проект реализован на Spring Boot и предоставляет REST API для работы с пользователями, комнатами, оборудованием, расписанием доступности, бронированиями и блокировками комнат.

## Возможности

- JWT-аутентификация пользователей.
- Роли пользователей: `USER`, `ADMIN`.
- CRUD для комнат.
- Поиск комнат по статусу, вместимости и локации.
- CRUD для оборудования.
- Привязка оборудования к комнате.
- CRUD для расписания доступности комнат.
- Создание бронирований.
- Поиск бронирований по статусу, комнате и временному диапазону.
- Отмена бронирования.
- Перенос бронирования.
- Подтверждение бронирования администратором.
- Блокировка комнаты администратором на заданный период.
- Проверка пересечений бронирований по времени.
- Автоматическое завершение прошедших подтверждённых бронирований через scheduler.
- Сохранение уведомлений о действиях с бронированиями.
- Swagger/OpenAPI документация.
- Flyway-миграции базы данных.
- Actuator endpoint для проверки состояния приложения.

## Технологии

- Java 17
- Spring Boot 3.3.5
- Spring Web
- Spring Data JPA
- Spring Security
- Spring Validation
- Spring Cache
- Spring Actuator
- Spring Scheduling
- PostgreSQL
- Flyway
- JWT через `jjwt`
- Lombok
- Springdoc OpenAPI / Swagger UI
- Maven

## Структура проекта

```text
src/main/java/com/example/roombooking
├── config          # Конфигурация Security и OpenAPI
├── controller      # REST-контроллеры
├── dto             # DTO и request/response record-классы
├── entity          # JPA-сущности
├── enums           # Enum-статусы и роли
├── exception       # Исключения и глобальный обработчик ошибок
├── mapper          # Мапперы entity <-> DTO
├── repository      # Spring Data JPA репозитории
├── scheduler       # Планировщик завершения бронирований
├── security        # JWT, фильтр авторизации, UserDetailsService
└── service         # Бизнес-логика
```

```text
src/main/resources
├── application.yml
└── db/migration
    ├── V1__init.sql
    └── V2__seed.sql
```


## Требования для запуска

- Java 17+
- Maven 3.9+
- PostgreSQL 14+

## Настройка базы данных

По умолчанию приложение ожидает PostgreSQL по адресу:

```text
jdbc:postgresql://localhost:5432/room_booking
```

Пользователь по умолчанию:

```text
room_user
```

Пароль по умолчанию:

```text
room_password
```

Пример создания базы данных:

```sql
CREATE DATABASE room_booking;
CREATE USER room_user WITH PASSWORD 'room_password';
GRANT ALL PRIVILEGES ON DATABASE room_booking TO room_user;
```

После запуска приложения Flyway автоматически применит миграции из папки:

```text
src/main/resources/db/migration
```

## Запуск проекта

Сначала нужно убедиться, что PostgreSQL запущен и база данных создана.

Затем выполнить:

```bash
mvn clean package
```

Запуск приложения:

```bash
mvn spring-boot:run
```

Или запуск собранного jar-файла:

```bash
java -jar target/room-booking-service-1.0.0.jar
```

Приложение будет доступно по адресу:

```text
http://localhost:8080
```

## Swagger UI

После запуска документация API доступна по адресу:

```text
http://localhost:8080/swagger-ui.html
```

OpenAPI JSON:

```text
http://localhost:8080/v3/api-docs
```

## Health check

Проверка состояния приложения:

```text
GET /actuator/health
```

Полный URL:

```text
http://localhost:8080/actuator/health
```

## Аутентификация

Для входа используется endpoint:

```text
POST /api/v1/auth/login
```

Пример тела запроса:

```json
{
  "email": "admin@example.com",
  "password": "your_password"
}
```

Пример ответа:

```json
{
  "token": "jwt-token"
}
```

## Основные API endpoints

### Auth

| Метод | URL | Доступ | Описание |
|---|---|---|---|
| `POST` | `/api/v1/auth/login` | Public | Получение JWT-токена |

### Rooms

| Метод | URL | Доступ | Описание |
|---|---|---|---|
| `POST` | `/api/v1/rooms` | `ADMIN` | Создать комнату |
| `GET` | `/api/v1/rooms/{id}` | Authenticated | Получить комнату по ID |
| `GET` | `/api/v1/rooms` | Authenticated | Поиск комнат |
| `PUT` | `/api/v1/rooms/{id}` | `ADMIN` | Обновить комнату |
| `DELETE` | `/api/v1/rooms/{id}` | `ADMIN` | Удалить комнату |

Параметры поиска комнат:

- `status`
- `minCapacity`
- `location`

Пример:

```text
GET /api/v1/rooms?status=AVAILABLE&minCapacity=10&location=Building
```

### Equipment

| Метод | URL | Доступ | Описание |
|---|---|---|---|
| `POST` | `/api/v1/equipment` | `ADMIN` | Создать оборудование |
| `GET` | `/api/v1/equipment/{id}` | Authenticated | Получить оборудование по ID |
| `GET` | `/api/v1/equipment` | Authenticated | Получить список оборудования |
| `PUT` | `/api/v1/equipment/{id}` | `ADMIN` | Обновить оборудование |
| `DELETE` | `/api/v1/equipment/{id}` | `ADMIN` | Удалить оборудование |

### Schedules

| Метод | URL | Доступ | Описание |
|---|---|---|---|
| `POST` | `/api/v1/schedules` | `ADMIN` | Создать расписание доступности комнаты |
| `GET` | `/api/v1/schedules/{id}` | Authenticated | Получить расписание по ID |
| `GET` | `/api/v1/schedules` | Authenticated | Получить список расписаний |
| `PUT` | `/api/v1/schedules/{id}` | `ADMIN` | Обновить расписание |
| `DELETE` | `/api/v1/schedules/{id}` | `ADMIN` | Удалить расписание |

### Bookings

| Метод | URL | Доступ | Описание |
|---|---|---|---|
| `POST` | `/api/v1/bookings` | Authenticated | Создать бронирование |
| `GET` | `/api/v1/bookings` | Authenticated | Поиск бронирований |
| `POST` | `/api/v1/bookings/{id}/cancel` | Authenticated | Отменить бронирование |
| `POST` | `/api/v1/bookings/{id}/reschedule` | Authenticated | Перенести бронирование |
| `POST` | `/api/v1/bookings/{id}/confirm` | `ADMIN` | Подтвердить бронирование |
| `POST` | `/api/v1/bookings/assign-equipment` | `ADMIN` | Назначить оборудование комнате |
| `POST` | `/api/v1/bookings/block-room` | `ADMIN` | Заблокировать комнату |

Параметры поиска бронирований:

- `status`
- `roomId`
- `from`
- `to`

Пример:

```text
GET /api/v1/bookings?status=CONFIRMED&roomId=1&from=2026-06-25T10:00:00&to=2026-06-25T18:00:00
```


## Бизнес-логика бронирования

При создании бронирования сервис проверяет:

1. Время начала должно быть раньше времени окончания.
2. Комната должна существовать.
3. Комната должна иметь статус `AVAILABLE`.
4. Пользователь должен существовать.
5. У комнаты не должно быть активного пересекающегося бронирования.
6. Комната не должна быть заблокирована на выбранное время.

Активными считаются бронирования со статусами:

- `PENDING`
- `CONFIRMED`

Пересечение интервалов проверяется условием:

```text
existing.startTime < newEndTime AND existing.endTime > newStartTime
```
