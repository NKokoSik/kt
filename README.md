# Easy Tasks API

Небольшое API для списка дел

Можно зарегистрировать пользователя и создавать свои задачи через запросы к серверу

## Что есть в проекте

- Регистрация пользователя
- Хранение данных в PostgreSQL
- Хэширование пароля через bcrypt
- DTO и проверка входящих данных
- Swagger документация
- CRUD для задач
- Сервер запускается на порту 6969

## Что использовано

- NestJS
- PostgreSQL
- TypeORM
- class-validator
- Swagger
- bcrypt

## Как запустить

### 1. Установить зависимости

Открыть папку проекта в терминале и выполнить

```bash
npm install
```

### 2. Создать файл настроек

Скопировать `.env.example` и назвать копию `.env`

Для Windows PowerShell

```powershell
Copy-Item .env.example .env
```

Для Windows CMD

```cmd
copy .env.example .env
```

Если пароль PostgreSQL отличается от `postgres`, поменять `DATABASE_PASSWORD` в `.env`

### 3. Запустить PostgreSQL

Если установлен Docker, выполнить команду

```bash
docker compose up -d
```

После запуска база `easy_tasks` будет создана автоматически

Если PostgreSQL уже установлен на компьютере, можно использовать его вместо Docker
В этом случае нужно указать свои данные подключения в `.env`

### 4. Запустить сервер

```bash
npm run start:dev
```

Сервер будет доступен по адресу

`http://localhost:6969`

Документация Swagger

`http://localhost:6969/docs`

## Запросы

Все запросы можно проверить прямо в Swagger на странице `/docs`

### Регистрация пользователя

`POST /users/register`

Пример тела запроса

```json
{
  "email": "test@mail.com",
  "password": "123456"
}
```

Пароль сохраняется в базе в виде хэша

### Получить все задачи

`GET /tasks`

### Получить одну задачу

`GET /tasks/{id}`

### Создать задачу

`POST /tasks`

```json
{
  "title": "Сделать домашнее задание",
  "description": "Закончить проект по Backend"
}
```

### Изменить задачу

`PATCH /tasks/{id}`

```json
{
  "title": "Доделать проект",
  "isCompleted": true
}
```

### Удалить задачу

`DELETE /tasks/{id}`

## Проверка

1. Запустить PostgreSQL
2. Запустить сервер
3. Открыть `http://localhost:6969/docs`
4. Создать пользователя через `POST /users/register`
5. Создать задачу через `POST /tasks`
6. Получить список через `GET /tasks`
7. Открыть одну задачу через `GET /tasks/{id}`
8. Изменить её через `PATCH /tasks/{id}`
9. Удалить её через `DELETE /tasks/{id}`

## Структура

```text
src
├── app.module.ts
├── main.ts
├── users
│   ├── dto
│   │   └── register-user.dto.ts
│   ├── user.entity.ts
│   ├── users.controller.ts
│   ├── users.module.ts
│   └── users.service.ts
└── tasks
    ├── dto
    │   ├── create-task.dto.ts
    │   └── update-task.dto.ts
    ├── task.entity.ts
    ├── tasks.controller.ts
    ├── tasks.module.ts
    └── tasks.service.ts
```

## GitHub

Создать пустой репозиторий на GitHub, затем выполнить команды в папке проекта

```bash
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin ССЫЛКА_НА_СВОЙ_РЕПОЗИТОРИЙ
git push -u origin main
```

Перед отправкой проекта проверить, что файл `.env` не попал в репозиторий
