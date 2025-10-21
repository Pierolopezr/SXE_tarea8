# SXE_tarea8

(ARCHIVO .yml EN LA MASTER)

Crear un fichero `docker-compose.yml` con los servicios requeridos.

Por medio de IntelliJ, se crea el archivo `docker-compose.yml` que define los siguientes servicios:

- **wiki_service:** servicio de Wiki.js para documentación colaborativa.

- **postgres_db:** servicio de base de datos PostgreSQL.

- **pgadmin_container:** servicio de pgAdmin para gestionar la base de datos gráficamente.

Dentro del archivo `docker-compose.yml` se colocan los siguientes datos para el funcionamiento de los servicios mencionados. Como lo indica el nivel uno, se colocan usuario y contraseña escritos directamente. Posteriormente, se asignan los puertos 8080 y 8081 para acceder desde el navegador. Cabe resaltar que dichos datos fueron tomados de distintas fuentes y pruebas realizadas durante el desarrollo.

Estructura del fichero
yaml
```
version: '3.3'

services:
  # Servicio de base de datos PostgreSQL
  db:
    image: postgres:15-alpine
    container_name: postgres_db
    environment:
      POSTGRES_DB: sxe_pg_db
      POSTGRES_USER: sxe_user_db
      POSTGRES_PASSWORD: sxe_user_password_db
    restart: unless-stopped
    volumes:
      - db_datos:/var/lib/postgresql/data

  # Servicio de Wiki.js
  wiki:
    image: ghcr.io/requarks/wiki:2
    container_name: wiki_service
    depends_on:
      - db
    environment:
      DB_TYPE: postgres
      DB_HOST: db
      DB_PORT: 5432
      DB_USER: sxe_user_db
      DB_PASS: sxe_user_password_db
      DB_NAME: sxe_pg_db
    ports:
      - "8080:3000"
    restart: unless-stopped

  # Servicio de pgAdmin
  pgadmin:
    image: dpage/pgadmin4:latest
    container_name: pgadmin_container
    environment:
      PGADMIN_DEFAULT_EMAIL: hola@gmail.com
      PGADMIN_DEFAULT_PASSWORD: sxe_user_password_db
    ports:
      - "8081:80"
    depends_on:
      - db
    restart: unless-stopped

volumes:
  db_datos:
```

**Configurar dependencias y variables de entorno**  

Se ha utilizado `depends_on` para asegurar que Wiki.js y pgAdmin no se inicien hasta que la base de datos esté lista. Las variables de entorno **`(POSTGRES_, DB_, PGADMIN_)`** están definidas directamente en el archivo.

Para iniciar todos los servicios, se ejecuta:
`docker-compose up`  
***Se recomienda no usar -d para ver los logs en tiempo real y detectar errores durante el arranque.***

**Wiki.js** — ***Configuración de base de datos***
Se introducen los siguientes datos:  

`Servidor`: db 

`Base de datos`: sxe_pg_db  

`Usuario`: sxe_user_db  

`Contraseña`: sxe_user_password_db  


Una vez completada la instalación, se accede al panel de administración de Wiki.js..

**pgAdmin** — Gestión de la base de datos  

Se accede a http://localhost:8081 con:

`Usuario`: hola@gmail.com  

`Contraseña`: sxe_user_password_db  

Dentro de la base de datos sxe_pg_db, se pueden visualizar las tablas creadas por Wiki.js, como users, pages, sessions, etc.  

**Detalles técnicos del fichero**  

`services`: Define los tres contenedores necesarios.

`image`: Es la imagen oficial usada por cada servicio.

`environment`: Configura las credenciales y parámetros de conexión.

`ports`: Conecta los servicios con el navegador mediante puertos locales.

`volumes`: Garantiza la persistencia de datos aunque se borren los contenedores.

`depends_on`: Establece el orden de arranque entre servicios.

`container_name`: Facilita la identificación de cada contenedor.
