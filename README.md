# 📝 Task Manager API

Professional darajadagi **Django Rest Framework** asosida yozilgan **Task Manager Backend API**.

Bu loyiha Django Backend kursini tugatgan dasturchi uchun **real-world backend arxitektura**, **toza kod**, va **best practice** larni mustahkamlashga mo‘ljallangan.

---

## 🚀 Project Maqsadi

Foydalanuvchi:

* ro‘yxatdan o‘tishi
* tizimga login qilishi
* o‘ziga tegishli task (vazifa) larni yaratishi
* tasklarni yangilashi va o‘chirishi
* task holatini boshqarishi (pending / completed)

⚠️ Muhim: **har bir foydalanuvchi faqat o‘z tasklarini ko‘ra oladi**

---

## 🛠 Texnologiyalar

* Python 3.11+
* Django 5.x
* Django Rest Framework
* Simple JWT (Authentication)
* PostgreSQL
* drf-spectacular (API Docs)

---

## 📁 Project Structure (TO‘LIQ)

```
backend/
│
├── manage.py
│
├── core/
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── apps/
│   ├── __init__.py
│   │
│   ├── users/
│   │   ├── __init__.py
│   │   ├── admin.py
│   │   ├── apps.py
│   │   ├── models.py
│   │   ├── serializers.py
│   │   ├── views.py
│   │   ├── urls.py
│   │   └── migrations/
│   │
│   └── tasks/
│       ├── __init__.py
│       ├── admin.py
│       ├── apps.py
│       ├── models.py
│       ├── serializers.py
│       ├── permissions.py
│       ├── views.py
│       ├── urls.py
│       └── migrations/
│
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

---

## ⚙️ Environment sozlash (.env)

```
DEBUG=True
SECRET_KEY=your-secret-key

DB_NAME=task_manager
DB_USER=postgres
DB_PASSWORD=postgres
DB_HOST=localhost
DB_PORT=5432

ACCESS_TOKEN_LIFETIME=60
REFRESH_TOKEN_LIFETIME=1440
```

---

## 📦 O‘rnatish (Installation)

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

pip install -r requirements.txt

python manage.py makemigrations
python manage.py migrate

python manage.py createsuperuser
python manage.py runserver
```

---

## 🔐 Authentication

* JWT Authentication ishlatiladi
* Token orqali himoyalangan endpointlar

### Token olish

```
POST /api/auth/login/
```

### Token yangilash

```
POST /api/auth/token/refresh/
```

---

## 👤 Users App

### User Model

Django default `AbstractUser` ishlatiladi.

Foydalanuvchi:

* username
* email
* password

### Endpointlar

| Method | URL                      | Description       |
| ------ | ------------------------ | ----------------- |
| POST   | /api/auth/register/      | Ro‘yxatdan o‘tish |
| POST   | /api/auth/login/         | Login             |
| POST   | /api/auth/token/refresh/ | Token yangilash   |

---

## ✅ Tasks App

### Task Model

| Field       | Type        | Description         |
| ----------- | ----------- | ------------------- |
| id          | UUID        | Primary key         |
| user        | FK          | Task egasi          |
| title       | CharField   | Task sarlavhasi     |
| description | TextField   | Task tavsifi        |
| status      | ChoiceField | pending / completed |
| created_at  | DateTime    | Yaratilgan vaqti    |
| updated_at  | DateTime    | Yangilangan vaqti   |

---

### Permissions

* Foydalanuvchi **faqat o‘z tasklarini** ko‘ra oladi
* Admin barcha tasklarni ko‘ra oladi

Custom permission:

* `IsOwner`

---

### Task Endpointlar

| Method | URL              | Description      |
| ------ | ---------------- | ---------------- |
| GET    | /api/tasks/      | Tasklar ro‘yxati |
| POST   | /api/tasks/      | Task yaratish    |
| GET    | /api/tasks/{id}/ | Bitta task       |
| PUT    | /api/tasks/{id}/ | Task yangilash   |
| DELETE | /api/tasks/{id}/ | Task o‘chirish   |

---

## 📄 API Documentation

* Swagger UI: `/api/docs/`
* Schema: `/api/schema/`

---

## 🧠 Arxitektura Prinsiplari

* Fat models, thin views
* Business logic model ichida
* Serializer validation
* Permissions alohida faylda
* Clean folder structure

---

## 🧪 Test qilish (Keyingi bosqich)

* Unit test
* API test
* Pytest

---

## 📌 Keyingi Rivojlanish Bosqichlari

* Task priority
* Deadline
* Task sharing
* Celery bilan reminder
* Docker

---

## 👨‍💻 Author

Muhammad Rizo
Django Backend Developer

---

✅ Ushbu loyiha **real backend developer** darajasida yozish uchun ideal template hisoblanadi.
