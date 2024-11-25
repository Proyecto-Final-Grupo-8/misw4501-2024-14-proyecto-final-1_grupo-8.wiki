## 1. Descripción General:
El Backend del proyecto está estructurado en módulos que organizan modelos, rutas, servicios, pruebas y configuraciones. Utiliza Python y Flask para implementar una API RESTful, con soporte para migraciones de bases de datos y pruebas unitarias.

## 2. Estructura del proyecto:

```plaintext
Backend/
├── app/
│   ├── __init__.py
│   ├── config.py
│   ├── extensions.py
│   ├── models/
│   │   ├── __init__.py
│   │   ├── models.py
│   │   ├── schema.py
│   ├── routes/
│   │   ├── __init__.py
│   │   ├── chat_route.py
│   │   ├── company_routes.py
│   │   ├── contract_routes.py
│   │   ├── graphql_routes.py
│   │   ├── incident_routes.py
│   │   ├── rate_routes.py
│   │   ├── status_routes.py
│   │   ├── users_routes.py
│   ├── services/
│       ├── __init__.py
│       ├── chat.py
│       ├── company_service.py
│       ├── contract_service.py
│       ├── rate_service.py
│       ├── users_service.py
├── instance/
│   └── test.db
├── migrations/
│   ├── README
│   ├── alembic.ini
│   ├── env.py
│   ├── script.py.mako
│   └── versions/
│       └── 6aa26f4b676d_carga_inicial_db.py
├── tests/
│   ├── __init__.py
│   ├── test_chat_routes.py
│   ├── test_company_routes.py
│   ├── test_contract_routes.py
│   ├── test_graphQL_routes.py
│   ├── test_incident_routes.py
│   ├── test_log_incidents_routes.py
│   ├── test_rate_routes.py
│   ├── test_status_routes.py
│   └── test_users_routes.py
├── .coverage
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── run.py
```


## 3. Instalación del proyecto en Local
Los siguientes pasos le darán un manual para la instalación y pruebas del backend en local. Tenga en cuenta que, para hacer llamados a los diferentes endpoints, deberá contar con Postman o una herramienta similar. El proyecto cuenta con una biblioteca de llamados que pueden serle útil:

- **Colección de Postman:** [https://www.postman.com/planetary-moon-476982/workspace/proyecto-final/collection/27006702-d1a6ecd0-9b0a-45e0-8297-6b5e6aa78f3e?action=share&creator=27006702](https://www.postman.com/planetary-moon-476982/workspace/proyecto-final/collection/27006702-d1a6ecd0-9b0a-45e0-8297-6b5e6aa78f3e?action=share&creator=27006702)

### 3.1. Requisitos Previos
1. Sistema Operativo: Windows, macOS o Linux.
2. Python: Versión 3.8 o superior.
3. Docker (Opcional): Para ejecutar contenedores.
4. Virtualenv: Recomendado para aislar el entorno Python.
5. Git: Para clonar el repositorio.

### 3.2. Paso 1: Clonar el Repositorio
```bash
git clone https://github.com/Proyecto-Final-Grupo-8/misw4501-2024-14-proyecto-final-1_grupo-8.git
```

### 3.3. Paso 2: Crear un Entorno Virtual
```bash
virtual python3 -m venv venv
source venv/bin/activate
```
### 3.4. Paso 3: Instalar Dependencias
```bash
pip install -r requirements.txt
```
### 3.5. Paso 4: Configurar Variables de Entorno
Crea un archivo .env en la carpeta raíz del proyecto con las variables necesarias:
```plaintext
FLASK_APP=run.py
FLASK_ENV=development
DATABASE_URL=sqlite:///instance/test.db
SECRET_KEY=supersecretkey
```

### 3.6. Paso 5: Inicializar la Base de Datos
```bash
flask db init
flask db migrate
flask db upgrade
```

### 3.7. Paso 6: Ejecutar la Aplicación
```bash
Python run.py
```

# 5. Modelos y Tablas

## 5.1. Modelo User
**Representa a los usuarios del sistema.**

- **Campos:**
  - `id`: Identificador único del usuario (Clave primaria).
  - `name`: Nombre del usuario.
  - `email`: Correo electrónico (único).
  - `password`: Contraseña encriptada.
  - `role`: Rol del usuario (e.g., Admin, Analista).
- **Relaciones:**
  - Relación uno a muchos con `Incident` (un usuario puede crear múltiples incidentes).

---

## 5.2. Modelo Company
**Representa a las compañías registradas.**

- **Campos:**
  - `id`: Identificador único de la compañía.
  - `name`: Nombre de la compañía.
  - `industry`: Sector o industria.
  - `created_at`: Fecha de creación.
- **Relaciones:**
  - Relación uno a muchos con `Contract`.

---

## 5.3. Modelo Contract
**Define los contratos entre compañías.**

- **Campos:**
  - `id`: Identificador único del contrato.
  - `description`: Descripción del contrato.
  - `start_date`: Fecha de inicio.
  - `end_date`: Fecha de finalización.
  - `company_id`: Clave foránea hacia `Company`.
- **Relaciones:**
  - Relación muchos a uno con `Company`.

---

## 5.4. Modelo Incident
**Gestiona los incidentes reportados.**

- **Campos:**
  - `id`: Identificador único del incidente.
  - `description`: Descripción del incidente.
  - `status`: Estado del incidente (`Abierto`, `En Proceso`, `Cerrado`).
  - `created_at`: Fecha de creación.
  - `user_id`: Clave foránea hacia `User` (usuario creador).
- **Relaciones:**
  - Relación muchos a uno con `User`.

---

## 5.5. Modelo Rate
**Gestiona las tarifas aplicables.**

- **Campos:**
  - `id`: Identificador único de la tarifa.
  - `name`: Nombre de la tarifa.
  - `value`: Valor o precio asociado.
  - `contract_id`: Clave foránea hacia `Contract`.
- **Relaciones:**
  - Relación muchos a uno con `Contract`.
