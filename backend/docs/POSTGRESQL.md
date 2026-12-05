# BIOFER: adaptación a PostgreSQL

## Alcance del cambio

- Se reemplaza el conector JDBC de MySQL por `org.postgresql:postgresql`, con versión administrada por Spring Boot.
- La conexión usa PostgreSQL y variables `DB_*`. Hibernate detecta el dialecto mediante la conexión; no se fija un dialecto MySQL.
- Se conservan las entidades, los repositorios JPA, las transacciones, los bloqueos y las rutas `/api`.
- `OperacionIdempotente.respuesta` pasa de `@Lob` a una columna `text`, para guardar el JSON como texto en PostgreSQL en lugar de un objeto grande identificado por OID.
- Compose utiliza PostgreSQL 17 y un volumen nuevo `postgres_data`. Los datos anteriores de MySQL no se importan ni se borran.
- El perfil de pruebas sigue usando H2 aislado, ahora con `MODE=PostgreSQL`. No demuestra por sí solo compatibilidad completa con PostgreSQL real.
- No se incluyen inserciones de datos comerciales. El arranque existente crea únicamente el usuario administrador y el registro técnico de control cuando faltan.

## Configuración local

El archivo `.env` está en la raíz, junto a `compose.yaml`. Está excluido de Git. En esta adaptación se conservan sus claves de aplicación y se trasladan los valores de conexión a las variables nuevas. Para otra instalación, copiar `.env.example` a `.env` y completar las claves.

| Variable | Uso local |
| --- | --- |
| `DB_HOST` | `localhost` cuando Spring Boot se ejecuta fuera de Docker |
| `DB_PORT` | `5432`, puerto publicado en la máquina |
| `DB_NAME` | `biofer_ventas_db` |
| `DB_USER` | `biofer_app` |
| `DB_PASSWORD` | Contraseña de PostgreSQL; no dejar el ejemplo en una instalación compartida |
| `DB_SSL_MODE` | `disable` para este contenedor local |
| `DB_DDL_AUTO` | `update`, creación y actualización del esquema con Hibernate |
| `BIOFER_ADMIN_USER` | Usuario administrador inicial |
| `BIOFER_ADMIN_PASSWORD` | Contraseña inicial, al menos 12 caracteres |
| `BIOFER_JWT_SECRET` | Secreto JWT existente o uno propio de al menos 32 bytes |
| `BIOFER_CORS_ORIGINS` | `http://localhost:4200` en desarrollo |

Cuando el backend también se ejecuta mediante Compose, la configuración del servicio utiliza `postgres:5432` dentro de la red de Docker, independientemente del puerto publicado en Windows.

Si 5432 ya está ocupado, cambiar `DB_PORT` en `.env`, por ejemplo a 5433, antes de crear el contenedor. No cambiar el 5432 interno del servicio.

Las variables de entorno del proceso tienen prioridad sobre los valores importados de `.env`. Si hay una variable antigua `SPRING_DATASOURCE_URL` definida en la terminal o el sistema, debe actualizarse o quitarse para no seguir conectando a MySQL.

## Ejecuciones que realiza el usuario

No se ejecutaron servicios, compilaciones ni pruebas como parte de esta adaptación.

Primera terminal, con Docker Desktop abierto y el motor listo:

```powershell
cd "D:\Nueva carpeta (2)\biofer-ventas-web-main"
docker compose up -d --wait --wait-timeout 180 postgres
docker compose ps
```

El servicio debe aparecer saludable. Si falla:

```powershell
docker compose logs --tail 100 postgres
```

Segunda terminal:

```powershell
cd "D:\Nueva carpeta (2)\biofer-ventas-web-main\backend"
.\mvnw.cmd spring-boot:run
```

En Codespaces/Linux, el mismo arranque del backend se hace con `bash ./mvnw spring-boot:run` desde `backend/`.

Comprobar en los logs del backend que conecta a PostgreSQL y termina con `Started BackendApplication`. Abrir Swagger en `http://localhost:8080/swagger-ui/index.html`; iniciar sesión por `POST /api/auth/login` con el administrador local. Las listas comerciales estarán vacías hasta que el usuario cargue datos.

Consulta de diagnóstico de solo lectura desde la raíz (adaptar usuario y base si se cambiaron):

```powershell
docker compose exec postgres psql -U biofer_app -d biofer_ventas_db
```

Dentro de `psql`:

```sql
SELECT version(), current_database(), current_user;
SELECT tablename FROM pg_tables WHERE schemaname = 'public' ORDER BY tablename;
```

Escribir `\dt` para listar tablas, `\d operaciones_idempotentes` para revisar su estructura y `\q` para salir. La columna `respuesta` debe ser `text`.

El frontend se inicia en otra terminal con `npm.cmd ci` y `npm.cmd start` desde `frontend/`; continúa comunicándose con el backend mediante HTTP. No accede directamente a PostgreSQL.

Para ejecutar voluntariamente las pruebas aisladas, desde `backend/`:

```powershell
.\mvnw.cmd verify
```

Después de cargar datos de prueba en PostgreSQL real, comprobar el recorrido: producto y presentación, entrada de stock, pedido y reserva, despacho, factura, pago, devolución y repetición de una operación con su misma clave de idempotencia. La validación sobre PostgreSQL real queda pendiente de estas ejecuciones.

## Conservación de datos

`docker compose stop` detiene los servicios y conserva los volúmenes. El volumen de PostgreSQL es diferente del antiguo volumen de MySQL. No ejecutar `docker compose down -v` si se desea conservar los datos.

Las variables `POSTGRES_DB`, `POSTGRES_USER` y `POSTGRES_PASSWORD` inicializan un volumen vacío. Cambiar `.env` después de crear una base no cambia automáticamente usuarios ni contraseñas ya almacenados. En ese caso hay que cambiar la contraseña dentro de PostgreSQL y actualizar la configuración de conexión.

## Qué se utilizará en Render

PostgreSQL sustituye a MySQL. Docker sigue siendo el mecanismo de despliegue del backend Java: Render construye el Dockerfile que ya existe. No se despliega este Compose local como si fuera un solo servicio.

- **Backend:** Web Service conectado a GitHub, Language `Docker`, Root Directory `backend`, Dockerfile Path `./Dockerfile`. `server.port=${PORT:8080}` ya permite el puerto que asigna Render.
- **Base:** servicio administrado Render Postgres, preferiblemente PostgreSQL 17 y en la misma región del backend. No es el contenedor local.
- **Frontend:** Angular puede publicarse como Static Site; su conexión con el backend público se configura en el paso de despliegue del frontend.

En las variables del Web Service poner los valores de la base creada en Render:

```dotenv
DB_HOST=host_interno_de_render
DB_PORT=5432
DB_NAME=nombre_real_de_la_base
DB_USER=usuario_real_de_render
DB_PASSWORD=clave_real_de_render
DB_SSL_MODE=require
DB_DDL_AUTO=update
BIOFER_ADMIN_USER=admin
BIOFER_ADMIN_PASSWORD=clave_propia_de_al_menos_12_caracteres
BIOFER_JWT_SECRET=secreto_propio_de_al_menos_32_bytes
BIOFER_CORS_ORIGINS=https://dominio-real-del-frontend
```

Los valores mostrados son marcadores, no credenciales utilizables. No copiar las claves locales automáticamente a GitHub. `update` conserva el mecanismo académico de creación de tablas existente; no se han añadido migraciones versionadas ni se ha desplegado ningún servicio.

Alternativamente, Render permite definir `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` y `SPRING_DATASOURCE_PASSWORD`, que tienen prioridad sobre las propiedades del archivo. La URL debe ser JDBC:

```text
jdbc:postgresql://HOST:5432/BASE?sslmode=require
```

No pegar una URL `postgres://usuario:clave@host/base` directamente como URL JDBC. Usar un solo conjunto de variables y evitar valores contradictorios.

Antes de publicar falta configurar la URL de API del frontend, CORS para su dominio y almacenamiento persistente de adjuntos. El directorio local de un servicio Render no es almacenamiento persistente por defecto. Esta adaptación no configura cuentas ni recursos de Render.

## Referencias

- [Render: Docker y aplicaciones Java](https://render.com/docs/docker).
- [Render: creación y conexión a PostgreSQL](https://render.com/docs/postgresql-creating-connecting).
- [pgJDBC: configuración de conexión](https://jdbc.postgresql.org/documentation/use/).
- [pgJDBC: SSL](https://jdbc.postgresql.org/documentation/ssl/).
