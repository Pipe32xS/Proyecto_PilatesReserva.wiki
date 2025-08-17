PilatesReserva es una plataforma web desarrollada con Django que facilita la gestión de reservas, asistencia y administración de clases en centros de Pilates, 
ofreciendo a los clientes un sistema ágil para organizar sus clases y a los administradores un panel de control completo para gestionar usuarios, programar actividades y monitorear la asistencia; todo ello en una solución moderna, segura y escalable que contribuye a la transformación digital de los centros de Pilates.

## 📌 Información General
 - Nombre del proyecto: PilatesReserva  
 - Descripción breve:Plataforma que permite a los clientes reservar clases de Pilates y a los administradores gestionar usuarios, 
 - reservas y reportes.  
   - Tecnologías principales: 
   - Django (Python)  
   - SQLite / PostgreSQL  
   - HTML, CSS, JavaScript  
   - Bootstrap + Crispy Forms 

## Requisitos Previos

Antes de comenzar, asegúrate de tener instalado:

  - [Python 3.10+](https://www.python.org/downloads/)
  - [Git](https://git-scm.com/downloads)
   - pip (incluido en Python)
   - venv (incluido en Python)

Opcional:
PostgreSQL si decides usar BD en producción.

## ⚙️ Instalación y Configuración

1️⃣ Clonar el repositorio
```bash
git clone https://github.com/tu_usuario/PilatesReserva.git
cd PilatesReserva.
```

2️⃣ Crear entorno virtual y activarlo

Windows (PowerShell)
```bash
python -m venv myvenv
myvenv\Scripts\Activate
```

Windows (Git Bash)
```bash
python -m venv myvenv
source myvenv/Scripts/activate
```

Linux/Mac
```bash
python3 -m venv myvenv
source myvenv/bin/activate
```

3️⃣ Instalar dependencias
```bash
pip install -r requirements.txt
```

4️⃣Configuración del entorno
```bash
DEBUG=True
SECRET_KEY=👉AQUÍ_COMPLETAR_SECRET_KEY
ALLOWED_HOSTS=127.0.0.1,localhost
```

5️⃣ Migraciones y base de datos
```bash
python manage.py makemigrations
python manage.py migrate
```

6️⃣ Crear superusuario
```bash
python manage.py createsuperuser
```
Completa usuario, email y contraseña.
Accede luego a 👉 http://127.0.0.1:8000/admin/ con esas credenciales.

7️⃣ Ejecutar servidor
```bash
python manage.py runserver
```

## 📂Este proyecto tiene la siguiente estructura
```bash
Proyecto_PilatesReserva/
│── administrador/    # Módulo admin (gestión de usuarios, clases, reservas)
│── login/            # Autenticación
│── usuarios/         # Gestión de perfiles de clientes
│── static/           # Archivos estáticos (CSS, JS, imágenes)
│── Pilatesreserva/   # Configuración principal (settings.py, urls.py, wsgi.py)
│── manage.py         # Entrada principal de Django
│── requirements.txt  # Dependencias
│── README.md         # Documentación
```

## 🚀 Funcionalidades

- Registro e inicio de sesión de usuarios (clientes).
- Gestión de clases y reservas.
- Panel de administración con control de usuarios, clases y reportes.
- Roles diferenciados: Admin y Cliente.
- Posibilidad de extensión con reportes PDF e integración con CRM.


## 🤝 Contribución
  - Haz un fork del repositorio.
  - Crea una rama de desarrollo:
```bash
git checkout -b feature/nueva-funcionalidad
```
 - Realiza commits claros:
```bash
git commit -m "Agrego nueva funcionalidad X"
```
- Sube tus cambios:
```bash
git push origin feature/nueva-funcionalidad
```
- Crea un Pull Request en GitHub.

## 📦 Despliegue (Producción)
- Configurar .env con DEBUG=False.
- Establecer ALLOWED_HOSTS con el dominio o IP.
- Ejecutar migraciones y recopilar archivos estáticos:
```bash
python manage.py migrate
python manage.py collectstatic
```
- Configurar servidor web (Gunicorn + Nginx / Heroku / VPS).

## 👤 Autores
- Felipe Vallade (Desarrollador principal)
