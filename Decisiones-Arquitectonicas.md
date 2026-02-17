# Decisiones Arquitectonicas
## DA-01. Base de Datos NoSQL (MongoDB)
Contexto: Necesitamos persistencia para el microservicio de usuarios (users) en un entorno Node.js contenerizado.

Justificación:

* Integración Nativa JSON: Al usar Node.js (Backend) y React (Frontend), todo el flujo de datos es JSON. MongoDB almacena BSON, eliminando la necesidad de mapeos complejos y acelerando el desarrollo.

* Flexibilidad de Esquema: Al ser Schema-less, permite añadir nuevos campos al perfil del usuario rápidamente sin necesidad de migraciones rígidas de SQL.

* Microservicios y Docker: Es una base de datos ligera, fácil de desplegar en contenedores independientes y escala horizontalmente sin fricción en la nube (Azure).

## DA-02. Mongoose
Contexto: MongoDB ofrece flexibilidad total al no forzar esquemas, pero esto conlleva el riesgo de inconsistencia de datos (ej: usuarios sin email, o con formatos dispares) y delega la validación excesiva al controlador.Por lo tanto, hemos decidido utilizar Mongoose como capa de abstracción (ODM) sobre el driver nativo de MongoDB.

Justificación:

* Integridad de Datos (Schemas): Aunque la BD es NoSQL, la aplicación requiere una estructura predecible. Mongoose nos permite definir tipos fuertes (String, Date) y reglas (required: true, unique: true) en un solo lugar (el Modelo).

* Validación Centralizada: Evitamos duplicar lógica de validación en cada endpoint. Si el dato no cumple el esquema, Mongoose impide que llegue a la base de datos (patrón Fail Fast).

* Abstracción y Productividad: Nos provee de una API simplificada para operaciones CRUD (.save(), .findOne()) y gestión de conexiones, acelerando el desarrollo frente al uso de queries nativas "crudas".