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

## DA-07. Elección de frameworks para microservicios
Contexto: Necesitábamos una arquitectura que permitiera separar la lógica de negocio pesada de la gestión de usuarios y la comunicación en tiempo real.

Justificación:
* Optimización por tipo de carga: Usar Node.js con Express para el servicio de usuarios aprovecha su agilidad en operaciones de I/O y manejo de APIs REST. Por otro lado, usar Rust con Axum para el motor de juego (gamey) garantiza la seguridad de memoria y un altísimo rendimiento en los cálculos pesados de la IA.
* Escalabilidad e interoperabilidad: Esta división permite un escalado independiente de cada servicio según sus necesidades específicas (ej. si hay muchos usuarios registrados pero pocas partidas activas). Como contrapartida asumida, esto nos obliga a definir contratos de datos claros y estrictos (como la YEN Notation) para asegurar una interoperabilidad perfecta entre lenguajes tan distintos.

## DA-08. Diseño de la API de competición (Stateless API)
Contexto: El torneo de bots requiere una interfaz de baja latencia. Además, el profesor enfatizó la importancia de evitar llamadas a la API que modifiquen múltiples estados de forma inconsistente en el backend.
Justificación:
* Endpoint dedicado y stateless: Al implementar un endpoint sin estado mediante el método GET /play expuesto directamente en el puerto 3002, la API simplemente recibe el estado del tablero en formato YEN y devuelve una respuesta inmediata. Al saltar el proxy de Nginx y evitar cualquier acceso a MongoDB, se maximiza el rendimiento y se minimiza el tiempo de respuesta para el script evaluador del torneo.
* Simplicidad y seguridad de estado: Esta decisión sigue estrictamente el principio de responsabilidad única, ya que el endpoint actúa solo como una calculadora y no gestiona la sesión de juego. Al no persistir datos, se elimina por completo el riesgo de "corromper" la base de datos con las simulaciones del torneo, cumpliendo con la directiva de no tener llamadas que modifiquen la información innecesariamente.

## DA-09. Automatización del despliegue (CD)
Contexto: Se requiere asegurar que el entorno de producción en la máquina virtual de Azure esté siempre sincronizado con la rama principal de forma fiable, rápida y sin depender de intervenciones manuales que puedan generar inconsistencias.
Justificación:
* Pipeline automatizado y control de calidad: Utilizar GitHub Actions para gestionar el ciclo de vida completo de la aplicación (Test -> Build -> Publish -> Deploy) garantiza que absolutamente ningún cambio llegue a producción sin haber superado antes toda la batería de pruebas (tests unitarios en Node/Rust y tests E2E).
* Eliminación del error humano y fiabilidad: Al configurar el paso final del despliegue para que se conecte de forma segura mediante SSH a la VM de Azure y ejecute docker compose pull y up automáticamente tras la creación de cada Release, logramos un Despliegue Continuo (CD) real. Esto elimina por completo el riesgo de fallos por ejecución manual de comandos en el servidor y asegura que nuestra infraestructura en la nube siempre ejecute la versión más estable de forma consistente.

## DA-10. Arquitectura del frontend y gestión del estado (React + Custom Hooks)
Contexto: El cliente web (Frontend) necesita gestionar múltiples vistas dinámicas (Lobby, Tablero, Estadísticas) y manejar el estado complejo de la partida en tiempo real sin recargar la página.
Justificación:
* Single Page Application (SPA) con React: Permite renderizar la interfaz de forma declarativa y optimizar las actualizaciones del DOM Virtual, algo crítico para un tablero de juego que cambia constantemente.
* Gestión de estado descentralizada: Se descartó el uso de gestores de estado globales pesados (como Redux) para evitar sobreingeniería. En su lugar, el estado complejo de las partidas y los sockets se encapsuló en Custom Hooks (useTablero, useMultiplayer, useClanChat). Esto promueve el principio de Responsabilidad Única y mantiene los componentes visuales completamente independientes de la lógica de red.
* Context API para internacionalización (i18n): Se implementó un LanguageContext nativo para propagar el idioma por toda la aplicación la necesidad de instalar librerías de terceros, reduciendo así el peso final del bundle.

## DA-11. Autorización Inter-Microservicios (M2M)
Contexto: El microservicio de multijugador (Sockets) necesita registrar las victorias por abandono y guardar los mensajes del chat del clan en la base de datos gestionada por el microservicio de Usuarios. Como esta petición la hace un servidor a otro servidor, no existe un token JWT de cliente válido en ese contexto.
Justificación:
* Bypass Controlado (Cabeceras Internas): Se implementó un patrón de comunicación Machine-to-Machine (M2M) utilizando una cabecera personalizada (x-server-key).
* Aislamiento de red: El middleware del servicio de usuarios detecta esta clave y permite la operación de escritura sin validar un JWT. Esta decisión es segura porque ambos microservicios conviven dentro de la misma red privada de Docker (monitor-net), donde el tráfico no está expuesto a Internet, garantizando transacciones rápidas y fiables entre backend y backend.
