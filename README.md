# WebNews — новостной API и веб‑приложение

Полноценный учебно‑прикладной проект: REST API на **Flask (Python)** + клиент на **React**, с ролевой моделью доступа (Publisher / Moderator / Administrator), модерацией публикаций, архивом и «корзиной», загрузкой изображений и хранением данных в **SQLite**. Проект создавался как выпускная квалификационная работа (бакалавриат).

> Проект завершён как учебный. Репозиторий оформлен так, чтобы его было удобно запустить локально и показать работодателю.

---

## ✨ Ключевые возможности

- JWT‑аутентификация и разграничение прав доступа по ролям  
- Создание/редактирование новостей, подтверждение/отклонение модератором  
- Категории, архив и «корзина» с восстановлением и полным удалением  
- Загрузка и просмотр изображений, удобные уведомления на фронтенде  
- Индексы и триггеры в БД; готовность к миграции на PostgreSQL

---

## 🧱 Технологический стек

**Backend:** Python 3.10+, Flask, SQLite, JWT  
**Frontend:** React, Vite, Jodit (WYSIWYG), Flatpickr (даты), React‑Toastify (уведомления), Lightbox  
**Протокол:** HTTP(S) + JSON  
**Файлы:** локальная папка `/uploads`

---

## 📁 Структура репозитория

```
.
├── backend/           # Flask API (+ БД, инициализация, загрузка файлов)
├── frontend/          # React‑клиент (Vite)
├── docs/              # Материалы ВКР (PDF и проч.)
└── README.md
```

> Если у вас сейчас два архива `WebBack.zip` и `WebFront.zip`, распакуйте их в `backend/` и `frontend/` соответственно.

---

## 🚀 Быстрый старт (локально)

### 1) Подготовка окружения
- Python 3.10+  
- Node.js 18+  
- Git

### 2) Запуск backend (Flask)

```bash
cd backend

# (опционально) создать и активировать виртуальное окружение
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate

pip install -r requirements.txt

# создать .env (пример ниже) и запустить
# Вариант А (CLI):
flask --app main run -h 0.0.0.0 -p 5000
# Вариант Б (через python):
python main.py
```

**.env (пример):**
```
FLASK_ENV=development
SECRET_KEY=change_me
DATABASE_PATH=database/webnews.db
UPLOADS_DIR=uploads
JWT_ALGO=HS256
CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
```

> При первом запуске БД и таблицы создаются автоматически (индексы и триггеры инициализируются стартовым кодом).

### 3) Запуск frontend (React)

```bash
cd frontend
npm install
```

Создайте файл `.env.local`:

```
VITE_API_BASE=http://localhost:5000/api
VITE_UPLOADS_BASE=http://localhost:5000/uploads
```

Запустите dev‑сервер:

```bash
npm run dev
```

Откройте: <http://localhost:5173>

---

## 🔐 Роли и доступ (коротко)

- **Publisher** — создаёт/редактирует свои публикации, отправляет на модерацию.  
- **Moderator** — подтверждает/отклоняет, архивирует, управляет «корзиной».  
- **Administrator** — управление пользователями и ролями, доступ ко всем разделам.

---

## 🔗 Основные REST‑маршруты (сводка)

| Группа | Метод и путь | Назначение |
|---|---|---|
| Auth | `POST /api/auth/register` | Регистрация |
|     | `POST /api/auth/login` | Вход (JWT) |
|     | `POST /api/auth/logout` | Выход |
| News | `GET /api/news` | Список опубликованных |
|      | `POST /api/news` | Создать новость (Publisher) |
|      | `GET /api/news/{id}` | Получить новость |
|      | `PUT /api/news/{id}` | Обновить / утвердить (Moderator) |
|      | `DELETE /api/news/{id}` | Мягкое удаление в «корзину» |
| Moderation | `GET /api/admin/pending-news` | На модерации |
|           | `POST /api/admin/moderate-news/{id}` | Утвердить / отклонить |
| Archive | `GET /api/admin/archived-news` | Просмотр архива |
|         | `POST /api/admin/archived-news/{id}/restore` | Восстановить |
|         | `POST /api/admin/archived-news/{id}/restore-edit` | Восстановить для правки |
| Trash | `GET /api/admin/trash` | Просмотр «корзины» |
|       | `POST /api/admin/trash/{id}/restore` | Восстановить из «корзины» |
|       | `DELETE /api/admin/trash/{id}/purge` | Полное удаление |
| Categories | `GET /api/categories` | Список категорий |
|           | `POST /api/categories` | Создать (Moderator) |
|           | `PUT /api/categories/{id}` | Изменить (Moderator) |
|           | `DELETE /api/categories/{id}` | Удалить (Moderator) |
| Users (admin) | `GET /api/admin/users` | Список пользователей |
|               | `PUT /api/admin/users/{id}` | Изменить пользователя |
|               | `DELETE /api/admin/users/{id}` | Удалить пользователя |
| Files | `POST /api/files/{filename}` | Загрузка файла |
| Health | `GET /api/ping` | Проверка API |
| Uploads | `GET /uploads/{filename}` | Получение загруженного файла |

> Полный жизненный цикл статусов: `Pending → Approved/Rejected → Archived`; «корзина» и очистка реализованы на стороне бэкенда.

---

## 🧪 Демо‑данные и нагрузочные проверки

Есть скрипты и/или функции генерации тестовых пользователей, категорий и новостей (Faker), а также сценарии для массовых вставок и замеров, включая режим WAL для SQLite. Рекомендуется вынести в каталог `scripts/` и документировать результаты.

---

## 🏗️ Архитектура (схема)

Классическая клиент–серверная архитектура: React (SPA) ⇄ Flask (REST API) ⇄ SQLite (+ файловое хранилище изображений).  
Обмен данными — JSON по HTTP(S). Авторизация — JWT в заголовке `Authorization: Bearer <token>`.

```
[React UI] <—HTTP+JWT—> [Flask API] <—SQL—> [SQLite] + [/uploads]
```

---

## 📦 Сборка на прод

- **Backend**: `FLASK_ENV=production`, раздельный конфиг; за reverse‑proxy (Nginx/Apache) отдать `/uploads` как статический каталог.  
- **Frontend**: `npm run build` → отдавать сборку статикой (например, Nginx); `VITE_API_BASE` указывать на публичный URL API.  
- **БД**: регулярные бэкапы; при росте нагрузки рассмотреть миграцию на PostgreSQL.

---

## 🛡️ Безопасность и валидация

- Централизованная обработка ошибок на сервере, без утечек внутренних деталей  
- Валидация входящих данных и фильтрация недопустимых полей  
- Ограничение доступа декораторами по ролям + защита маршрутов на клиенте

---

## 🗺️ Дорожная карта

- Перенос БД на PostgreSQL  
- Docker‑compose для dev/prod  
- Резервное копирование `/uploads` и БД  
- Автотесты (pytest, React Testing Library)  
- CI для линтинга и тестов

---

## 📄 Лицензия

MIT