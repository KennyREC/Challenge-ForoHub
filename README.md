# Foro Hub – API REST (Challenge Alura Latam)

API REST para gestionar **tópicos** de un foro académico. Permite **crear, listar (con paginación), ver detalle, actualizar y eliminar** (borrado lógico) tópicos. Incluye **validaciones**, **persistencia** con **JPA** y **autenticación** básica para operaciones de escritura.

## 🧱 Stack

* Java 17
* Spring Boot (Web, Data JPA, Validation, Security)
* H2 (memoria) para desarrollo / **MySQL** opcional
* Lombok

## 🚀 Arranque rápido

```bash
# 1) Clonar e ingresar
git clone <url-del-repo>
cd foro-hub

# 2) (opcional) configurar Java 17 y Maven/Gradle

# 3) Ejecutar
./mvnw spring-boot:run
```

Por defecto levanta en **[http://localhost:8080](http://localhost:8080)** y usa **H2** en memoria.

### Configuración (`application.properties`)

**H2 (default):**

```properties
spring.datasource.url=jdbc:h2:mem:forohub;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.h2.console.enabled=true
```

**MySQL (opcional):**

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/forohub?useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=tu_clave
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### Credenciales (Basic Auth)

* **Usuario:** `admin`
* **Password:** `alura123`

> Sólo **POST/PUT/DELETE** requieren autenticación. Los **GET** son públicos.

## 📦 Modelo de datos (tabla `topics`)

Campos principales: `id`, `titulo`, `mensaje`, `fechaCreacion`, `status (ABIERTO|CERRADO)`, `autor`, `curso`, `activo` (borrado lógico).

## ✅ Reglas de validación

* `titulo`, `mensaje`, `autor`, `curso` **obligatorios**
* `titulo` máx. 120 caracteres
* **No** se permite crear un tópico con **título duplicado** (case-insensitive)

## 🔐 Seguridad

* Spring Security con **HTTP Basic** en memoria
* Habilitado **H2 Console** en `/h2-console` (solo dev)

## 🛣️ Endpoints

Base URL: `http://localhost:8080`

### 1) Listar tópicos (público)

**GET** `/topicos`

Parámetros de paginación/orden:

* `page` (0..N) – por defecto 0
* `size` – por defecto 10
* `sort` – ej: `fechaCreacion,desc`

Filtro opcional:

* `status=ABIERTO|CERRADO`

**Ejemplo:**

```
curl -X GET "http://localhost:8080/topicos?status=ABIERTO&page=0&size=5&sort=fechaCreacion,desc"
```

### 2) Detalle de un tópico (público)

**GET** `/topicos/{id}`

```
curl -X GET http://localhost:8080/topicos/1
```

### 3) Crear tópico (autenticado)

**POST** `/topicos`

```json
{
  "titulo": "Error validación HTTP",
  "mensaje": "Error al ejecutar una requisición",
  "autor": "Kenny",
  "curso": "Spring"
}
```

**cURL:**

```
curl -u admin:alura123 -H "Content-Type: application/json" \
 -d '{"titulo":"Error validación HTTP","mensaje":"...","autor":"Kenny","curso":"Spring"}' \
 http://localhost:8080/topicos
```

**Respuestas:**

* `201 Created` + cuerpo `TopicResponse`
* `400 Bad Request` si valida mal o título duplicado

### 4) Actualizar tópico (autenticado)

**PUT** `/topicos/{id}`

```json
{
  "titulo": "Error validación HTTP (resuelto)",
  "mensaje": "Faltaba @Valid"
}
```

**cURL:**

```
curl -u admin:alura123 -X PUT -H "Content-Type: application/json" \
 -d '{"titulo":"...","mensaje":"..."}' \
 http://localhost:8080/topicos/1
```

### 5) Eliminar tópico (autenticado)

**DELETE** `/topicos/{id}`

* Borrado **lógico** (`activo=false`)

```
curl -u admin:alura123 -X DELETE http://localhost:8080/topicos/1
```

**Respuesta:** `204 No Content`

## 🧪 Datos de prueba (opcional)

Agregar `src/main/resources/data.sql`:

```sql
INSERT INTO topics (titulo,mensaje,fecha_creacion,status,autor,curso,activo)
VALUES
('Duda 1','No compila', CURRENT_TIMESTAMP, 'ABIERTO', 'Kenny', 'Java', true),
('Duda 2','Tag HTML', CURRENT_TIMESTAMP, 'ABIERTO', 'Lara', 'Spring', true);
```

## 🗂️ Estructura (resumen)

```
src/main/java/com/alura/forohub
 ├─ config/SecurityConfig.java
 ├─ controller/TopicController.java
 ├─ domain/Topic.java
 ├─ domain/TopicStatus.java
 ├─ dto/TopicRequest.java
 ├─ dto/TopicUpdateRequest.java
 ├─ dto/TopicResponse.java
 ├─ mapper/TopicMapper.java
 ├─ repository/TopicRepository.java
 └─ service/TopicService.java
```

## 📚 Documentación interactiva (opcional)

Agregar dependencia `springdoc-openapi-ui` y acceder a:

* `/swagger-ui.html`

**Gradle/Maven (ejemplo Maven):**

```xml
<dependency>
  <groupId>org.springdoc</groupId>
  <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
  <version>2.5.0</version>
</dependency>
```

## ♻️ Buenas prácticas

* Validaciones con `jakarta.validation`
* DTOs para requests/responses
* Paginación y orden en listados
* Manejo de errores claro (`400/404/409`)
* Regla de **título único**

## 🧩 Próximos pasos

* Cambiar Basic Auth por **JWT**
* Crear entidades `Autor` y `Curso` con relaciones
* Tests con `MockMvc`

## 👤 Autor

* Kenny – Challenge Alura Latam

