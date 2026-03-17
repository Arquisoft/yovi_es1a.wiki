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

## DA-03. JSON Web Tokens (JWT) para Autenticación
Contexto: Nuestra aplicación consta de un frontend desacoplado (React) y una API REST en el backend que requiere proteger ciertas rutas (ej: guardar estadísticas o consultar historiales). Necesitábamos un mecanismo de seguridad que mantuviera la filosofía "Stateless" (sin estado) de REST, evitando sobrecargar la memoria del servidor con sesiones tradicionales basadas en cookies. Por ello, hemos decidido implementar JWT, delegando la validación a un auth-middleware específico.

Justificación:
* Escalabilidad (Stateless): El backend no almacena el estado de la sesión. El propio token contiene la información necesaria para que el middleware verifique la identidad del usuario sin depender de un almacenamiento centralizado.
* Rendimiento Optimizado: Al validar la firma criptográfica del token en memoria directamente en el middleware, evitamos hacer consultas redundantes a MongoDB en cada petición protegida solo para identificar al usuario.
* Flexibilidad y Estandarización: JWT es el estándar de facto para Single Page Applications (SPA). Además, facilita la evolución arquitectónica: si en el futuro separamos la API en múltiples microservicios, todos podrán validar el mismo token de forma independiente sin necesidad de compartir una base de datos de sesiones.