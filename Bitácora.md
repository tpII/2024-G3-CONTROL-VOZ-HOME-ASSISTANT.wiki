# **Bitácora**
Referencia de formato:
**[Área]** _Breve descripción de la tarea._ | Nombre integrante.

Ejemplo:
**[Dashboard]** _Creación del repositorio._ | Lautaro López.

## **Sprint 1**
* **[Dashboard]** _Creación del repositorio._ | Lautaro López.
* **[Dashboard]** _Inicialización de la aplicación con NextJs, Shadcn._ | Lautaro López.
* **[WemosD1]** _Test conexión Wifi, WebSocket envio de datos binario, lectura ADC._ | Nicolas Pacheco.
* **[Periféricos]** _Test conexiones, calibración micrófono._ | Nicolas Pacheco.
* **[Periféricos]** _Implementación fallida pre-amplificador micrófono._ | Nicolas Pacheco.
* **[WemosD1]** _Inestable. Conexión servidor Websocket local._ | Nicolas Pacheco.
* **[Server]**  _Test server websocket, test cliente websocket, con NodeJs, Html._ | Nicolas Pacheco.
* **[Whisper]**  Armado del server de Whisper como servicio. Pruebas iniciales de decodificacion de audio a texto | Augusto Borromeo.
* **[Whisper]**  Refinamiento en el tiempo de ejecucion de la decodificacion del audio | Augusto Borromeo.
* **[Whisper]**  PoC de Home Assistant y definicion del front | Augusto Borromeo.
* **[DevOps]**   Armado y configuracion inical del docker-compose. Dockerizacion de whisper-server | Augusto Borromeo.
* **[WebServer]** Creación del servidor usando Rails-api para | Emilio Ballardini
* **[WebServer]** Implementación de registro, login y logout para usuarios usando la Dashboard| Emilio Ballardini
* **[WebServer]** Implementación (base) de la comunicación Wemos <-> Server (<-> ¿Dashboard?) <-> Whisper | Emilio Ballardini
* **[Dashboard]** _Añadida pantalla sin conexión._ | Lautaro López.
* **[Dashboard]** _Migración de nextPWA a Serwist._ | Lautaro López.
* **[Dashboard]** _Creación de Dockerfile para el dashboard._ | Lautaro López.

## **Sprint 2**
* **[WemosD1]**   _Test nuevas librerías de Websocket en WemosD1 como server, envio y recepción de datos._ | Nicolas Pacheco.
* **[Dashboard]** _Añadida UI de Login y Registro._ | Lautaro López.
* **[WebServer]**    Finalización de login, register y delete de usuarios | Emilio Ballardini
* **[WebServer]**    Inicio de implementación de WebSockets para comunicación con la Dashboard | Emilio Ballardini
* **[UDPServer]**    Implementación de script UDP para comunicación con Wemos D1 | Emilio Ballardini
* **[Whisper]**   Deteccion de la palabra clave y envio del comando especifico | Augusto Borromeo
* **[Whisper]**   Implementacion API Rest del whisper-server. Implementacion del method GET decode | Augusto Borromeo
* **[Whisper]**   Implementacion de test de host, conexion y envio de request de whisper | Augusto Borromeo
* **[Whisper]**   Dockerizacion de whipser y optimizacion del contenedor | Augusto Borromeo
* **[Dashboard]** _Implementación de autenticación con middleware._ | Lautaro López.
* **[Dashboard]** _Implementación de conexión con el servidor vía websocket._ | Lautaro López.
* **[UDPServer]**  Saco el servidor UDP a otro servicio aparte del docker-compose. Corre en Python | Emilio Ballardini
* **[UDPServer|WebServer]**  Pasarela por WebSocket de los comandos de la Dashboard hacia la Wemos a través de UDP | Emilio Ballardini
