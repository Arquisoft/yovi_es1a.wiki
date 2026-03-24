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

## DA-04. Comunicación Bidireccional con WebSockets (Socket.io)
Contexto:
El núcleo de la aplicación es un juego de tablero competitivo (YEN) que requiere una experiencia de usuario fluida y reactiva. Las interacciones tradicionales basadas en HTTP generarían una latencia inaceptable para un juego 1vs1, además de sobrecargar el servidor con peticiones innecesarias para comprobar si el oponente ha movido ficha. Necesitábamos un canal de comunicación constante y de baja latencia entre los clientes y un microservicio dedicado.

Justificación:

* Baja Latencia y Tiempo Real: A diferencia de las peticiones REST, los WebSockets mantienen una única conexión TCP abierta. Esto permite que el servidor "empuje" (push) el movimiento del jugador A al jugador B de forma instantánea (en milisegundos), algo crítico para la jugabilidad y el feedback visual.

* Abstracción y Fiabilidad (Socket.io): Hemos optado por Socket.io sobre el estándar nativo de WebSockets porque gestiona automáticamente la reconexión, el fallback a HTTP Long-Polling (en redes restrictivas) y, lo más importante, ofrece el concepto de "Rooms" (Salas) de forma nativa. Esto simplifica drásticamente la lógica de emparejamiento de jugadores mediante códigos de sala.

* Microservicio Desacoplado: La lógica de multijugador se ha implementado como un microservicio independiente (multiplayer). Esto permite escalar la infraestructura de sockets (que consume mucha memoria por mantener conexiones abiertas) de forma separada a la API de usuarios o al motor de lógica en Rust, siguiendo los principios de una arquitectura de microservicios limpia.

* Eficiencia en el Tráfico de Red: Una vez establecido el handshake inicial, las cabeceras de los paquetes de datos son mínimas en comparación con HTTP. Esto reduce el consumo de ancho de banda y la carga de procesamiento tanto en el cliente (React) como en el servidor (Node.js).

## DA-05. Proxy inverso y puerta de enlace (API Gateway) con Nginx

Contexto: La arquitectura del proyecto consta de múltiples contenedores independientes (Frontend estático, API en Node.js, Motor en Rust y servidor de WebSockets). Exponer los puertos de cada servicio individualmente al exterior genera problemas de seguridad, conflictos de políticas de mismo origen (CORS) en el navegador y dificulta el despliegue en entornos Cloud.

Justificación: 
* Punto de entrada único: Nginx actúa como un proxy inverso que unifica todos los microservicios bajo un mismo dominio e IP. El frontend y los clientes solo interactúan con el puerto 443.

* Enrutamiento basado en rutas (Path-based Routing): Permite derivar el tráfico al contenedor correspondiente según la URL (ej. /api/gamey/ hacia Rust, /socket.io/ hacia el servicio multijugador), abstrayendo la topología interna de la red de Docker.

* Seguridad y aislamiento: Los microservicios operan exclusivamente dentro de una red privada virtual de Docker (monitor-net). Ningún puerto de backend está expuesto a Internet directamente, reduciendo drásticamente la superficie de ataque.

## DA-06. Terminación SSL/TLS y paridad de entornos (HTTPS Local)

Contexto: Las características modernas de los navegadores web, así como la conexión segura de WebSockets (wss://), requieren que la aplicación se sirva a través de HTTPS. Desarrollar en local usando HTTP plano genera errores de "Mixed Content" y discrepancias de comportamiento entre el entorno de desarrollo y el de producción (Azure).

Justificación:

* Paridad Dev/Prod: Al generar certificados autofirmados como Autoridad Certificadora (CA) local mediante mkcert, replicamos el entorno de producción de Azure en las máquinas de los desarrolladores. Esto garantiza que si la seguridad de la red y las rutas funcionan en local, funcionarán en la nube.

* Delegación de carga: Nginx se encarga exclusivamente de cifrar y descifrar el tráfico SSL (Terminación SSL). Esto libera a los microservicios (Node, Rust) de la carga computacional de gestionar certificados, permitiéndoles comunicarse en texto plano de forma eficiente dentro de la red privada segura de Docker.