# El Pájaro Verde — Backend

API del sistema de gestión de la casa rural "El Pájaro Verde".

## Por qué existe este proyecto

La casa se alquila completa y su gestión diaria (reservas, consultas, contactos)
se hacía de forma manual: llamadas, mensajes sueltos y hojas de cálculo. Eso
facilita errores como reservas duplicadas, pérdida de consultas y falta de
trazabilidad de los cambios.

Este backend centraliza toda esa información en un único punto de verdad:
disponibilidad, reservas, usuarios, mensajes, auditoría y configuración.

## Tecnología

Java 21 + Spring Boot 4 sobre MySQL. El panel privado se protege con una sesión
por token.

## Puesta en marcha

### 1. Requisitos

- JDK 21
- Docker (recomendado) o MySQL 8 en local

### 2. Base de datos

Levanta MySQL con la base de datos ya creada:

```bash
docker compose up -d
```

Queda disponible en `localhost:3306`, con usuario `root` y contraseña `root`.

### 3. Configuración (opcional)

La aplicación funciona con valores por defecto. Si necesitas cambiarlos, usa
variables de entorno:

| Variable | Valor por defecto | Uso |
|---|---|---|
| `DB_URL` | `jdbc:mysql://localhost:3306/elpajaroverde` | Conexión a la base de datos |
| `DB_USERNAME` | `root` | Usuario de la base de datos |
| `DB_PASSWORD` | `root` | Contraseña de la base de datos |
| `JWT_SECRET` | vacío | Clave de firma de las sesiones |
| `APP_BASE_URL` | `http://localhost:8080` | URL base de la aplicación |

> En producción define siempre `JWT_SECRET`. Si se deja vacío, la clave se genera
> al azar en cada arranque y todas las sesiones anteriores dejan de ser válidas.

### 4. Arrancar la aplicación

```bash
./mvnw spring-boot:run
```

Las tablas se crean automáticamente en el primer arranque. La API queda
disponible en `http://localhost:8080`.

### 5. Crear el administrador inicial

No existe registro público de administradores: el primero debe crearse a mano en
la base de datos, con la contraseña ya cifrada con BCrypt.

Genera el hash BCrypt de la contraseña que quieras usar y ejecuta:

```sql
INSERT INTO administradores (nombre_usuario, contrasena, correo)
VALUES ('admin', '<hash_bcrypt>', 'admin@example.com');
```

Sustituye `<hash_bcrypt>` por el hash generado. Con ese usuario y contraseña ya
se puede iniciar sesión en `POST /api/v1/sesion` y acceder al panel privado.

### 6. Detener la aplicación

Detén la aplicación con `Ctrl+C` y la base de datos con:

```bash
docker compose down
```

## Tests

```bash
./mvnw test
```

## Alcance

Este backend no gestiona pagos, no envía correos electrónicos, no administra
habitaciones individuales (la casa se alquila completa), no tiene roles
diferenciados y no permite borrar datos físicamente: solo ocultarlos.

## Más información

- Reglas de negocio y funcionalidades: `specs/`
- Principios de arquitectura, calidad y seguridad: `docs/constitution.md`
