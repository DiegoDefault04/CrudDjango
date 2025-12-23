
# CRUD de Usuarios – Django

Prueba técnica para vacante de **Desarrollador Backend**.  
Aplicación web que implementa un CRUD de usuarios usando **Django**, **Python 3**, **SQLite/MySQL**, con validaciones y contraseñas encriptadas.

---

## 🚀 Tecnologías utilizadas
- Python 3.10+
- Django 5.x
- SQLite (por defecto) / MySQL
- Bootstrap (opcional)
- Docker y Docker Compose (opcional)

---

# ▶️ EJECUCIÓN LOCAL (SIN DOCKER)

## 📋 Requisitos
- Python 3.10 o superior
- pip
- Git

---

## ⚙️ Instalación paso a paso

### 1️⃣ Clonar el repositorio
```bash
git clone https://github.com/TU_USUARIO/django-crud-backend.git
cd django-crud-backend
```

### 2️⃣ Crear entorno virtual
```bash
python -m venv venv
```
En Windows:
```bash
venv\Scripts\activate
```
En macOS/Linux:
```bash
source venv/bin/activate
```

### 3️⃣ Instalar dependencias
```bash
pip install -r requirements.txt
```

### 4️⃣ Aplicar migraciones
```bash
python manage.py migrate
```

### 5️⃣ Crear superusuario
```bash
python manage.py createsuperuser
```

### 6️⃣ Ejecutar el servidor
```bash
python manage.py runserver
```

### 7️⃣ Abrir la aplicación
- Admin: http://127.0.0.1:8000/admin
- CRUD de usuarios disponible desde el admin

---

# 🐳 EJECUCIÓN CON DOCKER

## 📋 Requisitos
- Docker Desktop
- Docker Compose

---

## ▶️ Levantar el proyecto con Docker
```bash
docker-compose up --build
```

## 🌐 Acceso
```
http://localhost:8000
```

## 🛑 Detener contenedores
```bash
docker-compose down
```

---

## 🔐 Funcionalidades implementadas
- CRUD completo de usuarios
- ID autoincremental
- Validación de correo electrónico
- Contraseñas encriptadas (hash)
- Uso del admin de Django para gestión rápida

---

## 📌 Notas
Este proyecto fue desarrollado como prueba técnica y se enfoca exclusivamente en cumplir los requerimientos solicitados.
