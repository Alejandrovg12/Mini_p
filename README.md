## Mini_P - Plataforma de Reportes para Animales

Mini_P es una plataforma web desarrollada con Flask y MySQL que permite registrar reportes sobre animales en situación de calle, publicar comentarios y visualizar fundaciones de apoyo animal.

## Descripción del Proyecto

El sistema fue creado con el objetivo de brindar una herramienta sencilla y accesible para que la comunidad pueda reportar casos de animales abandonados o en riesgo, promoviendo la interacción entre usuarios y fundaciones de apoyo animal.

## Requisitos

Antes de ejecutar el proyecto, es necesario tener instalado:

- Python 3
- MySQL Workbench
- MySQL Server
- Visual Studio Code (opcional)

## Tecnologías Utilizadas

- Python
- Flask
- MySQL
- HTML5
- CSS3
- Bootstrap

## Estructura del Proyecto

```text
Mini_P/
│
├── static/
├── templates/
├── uploads/
├── app.py
├── README.md
└── requirements.txt
```

## Configuración de la Base de Datos

### 1. Abrir MySQL Workbench

Ingresar a MySQL Workbench y conectarse al servidor local.

---

### 2. Importar la base de datos

El proyecto incluye un archivo `.sql` con toda la estructura de la base de datos.

Para importarlo:

- Ir  a:

```text
Server > Data Import
```

- Seleccionar:

```text
Import from Self-Contained File
```

- Buscar el archivo `.sql` del proyecto.
- Crear o seleccionar la base de datos `mini_p`.
- Presionar:

```text
Start Import
```

## Configuración del archivo app.py

Después de importar la base de datos, es necesario configurar las credenciales de MySQL en el archivo `app.py`.

Buscar las siguientes líneas:

```python
app.config['MYSQL_HOST'] = 'localhost'
app.config['MYSQL_USER'] = 'root'
app.config['MYSQL_PASSWORD'] = ''
app.config['MYSQL_DB'] = 'mini_p'
app.config['MYSQL_PORT'] = 3306
```

Modificar:

- `MYSQL_PASSWORD` por la contraseña configurada en MySQL.
- `MYSQL_PORT` por el puerto utilizado en MySQL Workbench.

Ejemplo:

```python
app.config['MYSQL_PASSWORD'] = '12345'
app.config['MYSQL_PORT'] = 3306
```

## Instalación de Dependencias

### 1. Abrir CMD en la carpeta del proyecto

Dentro de la carpeta del proyecto:

- Presionar `Shift + Click Derecho`
- Seleccionar:

```text
Abrir terminal aquí
```

### 2. Instalar las librerías necesarias

Ejecutar:

```bash
pip install -r requirements.txt
```

## Ejecución del Proyecto

Después de instalar las dependencias, ejecutar:

```bash
python app.py
```

## Acceso a la Plataforma

Cuando Flask inicie correctamente, aparecerá una dirección similar a esta:

```text
http://127.0.0.1:5000
```

Abrir esa dirección en el navegador para acceder al sistema.

## Funcionalidades

- Registro de usuarios
- Inicio de sesión
- Publicación de reportes
- Subida de imágenes
- Comentarios en publicaciones
- Edición y eliminación de reportes
- Visualización de fundaciones

## Objetivo del Proyecto

Desarrollar una plataforma web funcional que permita gestionar reportes de animales en situación de calle y facilitar el contacto con fundaciones de apoyo animal.

## Autor

Alejandro Vargas, Alexis Rodriguez y Kevin Rojas
Proyecto académico desarrollado con fines educativos.ME.md…]()
