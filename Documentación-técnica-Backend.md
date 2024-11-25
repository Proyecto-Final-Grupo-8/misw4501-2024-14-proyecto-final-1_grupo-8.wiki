## 1. Descripción General:
El Backend del proyecto está estructurado en módulos que organizan modelos, rutas, servicios, pruebas y configuraciones. Utiliza Python y Flask para implementar una API RESTful, con soporte para migraciones de bases de datos y pruebas unitarias.

Se crean 3 carpetas principales
1. **Backend:** Contiene el Código general y las funciones empaquetadas como fueron consideradas en la arquitectura, para la lógica y transformación de datos.

2. **Backend_Incidentes:** Contiene el código del microservicio para la gestion y manejo de los incidentes, separado siguiendo el modelo de arquitectura planteado con el propósito principal de reservar 3 instancias gestionadas por un balanceador de carga.

3. **Backend_Mails:** Contiene el código del microservicio para la lectura y manejo de correos electrónicos en una bandeja publica del proyecto, diseñado y establecido en la arquitectura para poder uso de estrategias de escalamiento vertical y horizontal

## 2. Estructura del proyecto:

### 2.1. Backend General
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

### 2.2. Backend Incidentes

```plaintext
Backend_incidentes/
├── .coverage
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
├── run.py
├── app/
│   ├── config.py
│   ├── extensions.py
│   ├── __init__.py
│   ├── models/
│   │   ├── models.py
│   │   ├── __init__.py
│   ├── routes/
│   │   ├── incident_routes.py
│   │   ├── status_routes.py
│   │   ├── __init__.py
│   ├── services/
│   │   ├── incident_service.py
│   │   ├── __init__.py
├── htmlcov/
│   ├── .gitignore
│   ├── class_index.html
│   ├── coverage_html.js
│   ├── coverage_html.css
│   ├── index.html
│   ├── status.json
├── instance/
├── migrations/
├── tests/
│   ├── __init__.py
│   ├── test_log_incidents_routes.py
│   ├── test_status_routes.py
```
### 2.3. Backend Mails

```plaintext
Backend_mails/
├── .coverage
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
├── run.py
├── app/
│   ├── config.py
│   ├── extensions.py
│   ├── __init__.py
│   ├── models/
│   │   ├── models.py
│   │   ├── __init__.py
│   ├── routes/
│   │   ├── mail_routes.py
│   │   ├── status_routes.py
│   │   ├── __init__.py
│   ├── services/
│   │   ├── mail_service.py
│   │   ├── __init__.py
├── tests/
│   ├── test_mail_routes.py
│   ├── test_status_routes.py
│   ├── __init__.py


```

## 3. Instalación del proyecto en Local
Los siguientes pasos le darán un manual para la instalación y pruebas del backend, backend_incidentes y backend_mails en local, debe tener en cuenta que debe posicionarse en el directorio que quiera ejecutar antes de proceder con el paso a paso. Tenga en cuenta que, para hacer llamados a los diferentes endpoints, deberá contar con Postman o una herramienta similar. 

El proyecto cuenta con una biblioteca de llamados que pueden serle útil:

- **Colección de Postman:** [https://www.postman.com/planetary-moon-476982/workspace/proyecto-final/collection/27006702-d1a6ecd0-9b0a-45e0-8297-6b5e6aa78f3e?action=share&creator=27006702](https://www.postman.com/planetary-moon-476982/workspace/proyecto-final/collection/27006702-d1a6ecd0-9b0a-45e0-8297-6b5e6aa78f3e?action=share&creator=27006702)
-  [Archivo JSON](https://github.com/user-attachments/files/17897009/Proyecto.Final.postman_collection.json)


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
### 3.8. Paso 7: Ejecutar Pruebas
```bash
coverage run -m unittest discover
```
### 3.9. Consideraciones:
El Proyecto emplea por seguridad un archivo de secretos donde se aloja las claves y contraseñas de las bases de datos, tokens entre otros datos sensibles para poder acceder a ellos será necesario que instale el CLI de Google y realice login con un usuario valido registrado en el proyecto.

## 4. Despliegue en la nube
El proyecto se encuentra desplegado en la nube en un contenedor de google run, tambien utiliza herramientas de git Actions para el despligue

### 4.1. Paso 1: Creación de una rama feature
Si realiza cambios o modificaciones es necesario que genere una rama a partir de la rama master
 ```git
git branch feature_<Descripción>
```
### 4.2. Paso 2: Guardar cambios
Una vez terminado y testeado el codigo nuevo para integrar debera guardar cambios y relizar el commit utilizando las palabras clave, dependiendo los cambios que quiera subir.
- Las palabras clave para el backend general:  "Despliegue Backend", "Deploy Backend" o "Release Backend"
- Las palabras clave para el backend_incidentes:  "Despliegue Incidentes MC", "Deploy  Incidents MC" o "Release  Incidents MC"
- Las palabras clave para el backend_mails:  "Despliegue Emails MC", "Deploy Emails MC" o "Release Emails MC"

Ejemplo:
 ```git
git add .
git commit -m "Despliegue Backend <Descripcion>"
git push
```

### 4.3. Paso 3: Merge cambios a Main
Ubiquese en la rama principal y haga un merge de la rama con los cambios, este proceso activara el depligue automatico siempre y cuando halla utilizado las palabras clave
 ```git
git checkout master
git merge feature_<Descripción>
git push
```

### 4.4. Paso 4: Validacion de la implementacion
El proceso de despliegue crea una imagen de docker en una biblioteca que luego es utilizada por google run para realizar el despliegue, puede consutarlo en los siguientes links:

#### Backend General
 - [Biblioteca de imagenes](https://console.cloud.google.com/artifacts/docker/proyecto-final-438201/us-central1/backend/backend?authuser=2&project=proyecto-final-438201)
 - [Contenedor de google run](https://console.cloud.google.com/run/detail/us-central1/backend/metrics?authuser=2&project=proyecto-final-438201)
 - [Link del despliegue](https://backend-781163639586.us-central1.run.app)

#### Backend Incidentes
 - [Biblioteca de imagenes](https://console.cloud.google.com/artifacts/docker/proyecto-final-438201/us-central1/bakend-incidents/backendincidentes?authuser=2&project=proyecto-final-438201)
 - [Contenedor de google run](https://console.cloud.google.com/run/detail/us-central1/backend-incidentes/metrics?authuser=2&project=proyecto-final-438201)
 - [Link del despliegue](https://backend-incidentes-781163639586.us-central1.run.app)

#### Backend Mails
 - [Biblioteca de imagenes](https://console.cloud.google.com/artifacts/docker/proyecto-final-438201/us-central1/backend-email/backendemails?authuser=2&project=proyecto-final-438201)
 - [Contenedor de google run](https://console.cloud.google.com/run/detail/us-central1/backend-emails/metrics?authuser=2&project=proyecto-final-438201)
 - [Link del despliegue](https://backend-emails-781163639586.us-central1.run.app)


## 5. Base de Datos, Modelos y Tablas
El proyecto tiene desplegada una base de datos en la nube de google cloud, y las credenciales se encuentran almacenadas en un archivo de secretos en google cloud:

 - Link base de datos: [https://backend-emails-781163639586.us-central1.run.app](https://backend-emails-781163639586.us-central1.run.app) 
 - Link archivo de secretos : [https://console.cloud.google.com/security/secret-manager?referrer=search&authuser=2&project=proyecto-final-438201](https://console.cloud.google.com/security/secret-manager?referrer=search&authuser=2&project=proyecto-final-438201)

### 5.1. Modelo User
**Representa a los usuarios del sistema.**

- **Campos:**
  - `id`: Identificador único del usuario (Clave primaria).
  - `name`: Nombre del usuario.
  - `email`: Correo electrónico (único).
  - `password`: Contraseña encriptada.
  - `role`: Rol del usuario (e.g., Admin, Analista).
- **Relaciones:**
  - Relación uno a muchos con `Incident` (un usuario puede crear múltiples incidentes).

### 5.2. Modelo Company
**Representa a las compañías registradas.**

- **Campos:**
  - `id`: Identificador único de la compañía.
  - `name`: Nombre de la compañía.
  - `industry`: Sector o industria.
  - `created_at`: Fecha de creación.
- **Relaciones:**
  - Relación uno a muchos con `Contract`.

### 5.3. Modelo Contract
**Define los contratos entre compañías.**

- **Campos:**
  - `id`: Identificador único del contrato.
  - `description`: Descripción del contrato.
  - `start_date`: Fecha de inicio.
  - `end_date`: Fecha de finalización.
  - `company_id`: Clave foránea hacia `Company`.
- **Relaciones:**
  - Relación muchos a uno con `Company`.

### 5.4. Modelo Incident
**Gestiona los incidentes reportados.**

- **Campos:**
  - `id`: Identificador único del incidente.
  - `description`: Descripción del incidente.
  - `status`: Estado del incidente (`Abierto`, `En Proceso`, `Cerrado`).
  - `created_at`: Fecha de creación.
  - `user_id`: Clave foránea hacia `User` (usuario creador).
- **Relaciones:**
  - Relación muchos a uno con `User`.

### 5.5. Modelo Rate
**Gestiona las tarifas aplicables.**

- **Campos:**
  - `id`: Identificador único de la tarifa.
  - `name`: Nombre de la tarifa.
  - `value`: Valor o precio asociado.
  - `contract_id`: Clave foránea hacia `Contract`.
- **Relaciones:**
  - Relación muchos a uno con `Contract`.
