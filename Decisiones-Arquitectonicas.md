# Decisiones Arquitectonicas
## DA-01. Base de Datos NoSQL (MongoDB)
Contexto: Necesitamos persistencia para el microservicio de usuarios (users) en un entorno Node.js contenerizado.

Justificación:

* Integración Nativa JSON: Al usar Node.js y React, todo el flujo de datos es JSON. MongoDB almacena BSON, eliminando la necesidad de mapeos complejos y acelerando el desarrollo.

* Flexibilidad de Esquema: Al ser Schema-less, permite añadir nuevos campos al perfil del usuario rápidamente sin necesidad de migraciones rígidas de SQL.

* Microservicios y Docker: Es una base de datos ligera, fácil de desplegar en contenedores independientes y escala horizontalmente sin fricción en la nube (Azure).

## DA-02. Mongoose
Contexto: MongoDB ofrece flexibilidad total al no forzar esquemas, pero esto conlleva el riesgo de inconsistencia de datos (ej: usuarios sin email, o con formatos dispares) y delega la validación excesiva al controlador.Por lo tanto, hemos decidido utilizar Mongoose como capa de abstracción (ODM) sobre el driver nativo de MongoDB.

Justificación:

* Integridad de Datos (Schemas): Aunque la BD es NoSQL, la aplicación requiere una estructura predecible. Mongoose nos permite definir tipos fuertes (String, Date) y reglas (required: true, unique: true) en un solo lugar (el Modelo).

* Validación Centralizada: Evitamos duplicar lógica de validación en cada endpoint. Si el dato no cumple el esquema, Mongoose impide que llegue a la base de datos (patrón Fail Fast).

* Abstracción y Productividad: Nos provee de una API simplificada para operaciones CRUD (.save(), .findOne()) y gestión de conexiones, acelerando el desarrollo frente al uso de queries nativas "crudas".

## DA-03. Uso de JSON Web Tokens (JWT) para la Autenticación
## 1. Contexto y Problema
Nuestra aplicación consta de un frontend desacoplado (React) y una API REST en el backend (Node.js/Express) que gestiona usuarios, partidas y estadísticas. Necesitábamos un mecanismo seguro, eficiente y escalable para identificar qué usuario está realizando las peticiones a la API protegida (por ejemplo, al guardar el resultado de una partida o consultar el historial).

El problema principal era elegir un sistema de autenticación que encajara bien con la filosofía "Stateless" (sin estado) de las APIs REST, evitando sobrecargar la memoria del servidor.

## 2. Alternativas Consideradas
1. **Sesiones Tradicionales con Cookies (Stateful):** El servidor guarda un ID de sesión en memoria o en base de datos y envía una cookie al cliente.
   * *Pros:* Fácil de invalidar (logout instantáneo).
   * *Contras:* Rompe el principio *stateless* de REST. Si el backend escala a múltiples servidores, obliga a usar bases de datos en memoria (como Redis) para compartir las sesiones, añadiendo complejidad.
2. **JSON Web Tokens (JWT) (Stateless):** El servidor genera un token firmado criptográficamente que contiene la información básica del usuario y se envía en la cabecera `Authorization: Bearer <token>`.
## 3. Decisión
Hemos decidido implementar **JWT (JSON Web Tokens)** para la autenticación y autorización entre el cliente y la API.

**Justificación:**
* **Escalabilidad (Stateless):** El backend no necesita almacenar el estado de la sesión. El propio token contiene todo lo necesario para verificar la identidad del usuario en nuestro `auth-middleware`.
* **Rendimiento:** Al validar la firma del token criptográficamente en el middleware, nos ahorramos tener que hacer una consulta a la base de datos (MongoDB) en cada petición protegida solo para saber quién es el usuario.
* **Flexibilidad:** Es el estándar de facto para aplicaciones modernas (SPA) y nos permite en un futuro separar la API en microservicios sin preocuparnos de compartir la sesión.

## 4. Consecuencias
* Reducción de la carga en la base de datos.
* Backend completamente *stateless*, facilitando despliegues y pruebas.
* Autenticación fluida y fácil de testear (como demostramos en nuestros tests de integración).