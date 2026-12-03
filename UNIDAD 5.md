### Red y Host

Toda dirección tiene dos partes: la parte de red, igual para todos los equipos del grupo, y la parte de host, que identifica a cada equipo.

La dirección sola no dice dónde termina una y empieza la otra

### Direcciones publicas 

Las direcciones públicas son únicas en todo Internet y las asigna el proveedor de servicio (ISP).

Un equipo con dirección pública es alcanzable desde Internet; las privadas, no

### Direcciones privadas 

Se usan solo dentro de una red y no se enrutan en Internet: 10.0.0.0/8, 172.16.0.0/12 y 192.168.0.0/16. Para salir a Internet usan NAT.

-Tarea que es nat 3 diapositivas 

### Direcciones Especiales

127.0.0.1 es el loopback (el propio equipo) y 169.254.0.0/16 es la asignación automática (APIPA) cuando falla el DHCP.

0.0.0.0/0 es la ruta predeterminada.

### Direcciones IPv4

Una dirección IPv4 tiene 32 bits escritos en 4 octetos decimales separados por puntos, como 192.168.1.10; una parte identifica la red y la otra el host.

### DHCP

El cliente obtiene su configuración en cuatro pasos, DORA: Discover, Offer, Request y Acknowledge. El primer mensaje es un broadcast.

El servidor entrega IP, máscara, puerta de enlace y DNS

### Para que sirve DHCP

-Dynamic
-Host
-Configuration
-Protocol

DHCP (Protocolo de configuración dinámica de host)

Es un servicio que asigna direcciones IP automáticamente a los equipos de la red.
Evita configurar cada equipo a mano y los conflictos por direcciones duplicadas.

______
1  | Discover        | Cliente (broadcast) |  Busca un servidor DHCP en la red
__________
2  | Offer             | Servidor                   |  Ofrece una direccion IP disponible
________
3  | Request        | Cliente (broadcast)   |  Pide la dirección ofrecida
_______
4 | Acnowledge  | servidor                     |  Confirma y entrega la configuración


### Tiempo de concesión

La dirección se entrega en préstamo por un tiempo de concesión (lease), no de forma permanente.

El cliente renueva a la mitad del tiempo; en Windows, ipconfig /release libera la dirección e ipconfig /renew pide otra.

### El pool de direcciones

El servidor reparte direcciones de un pool (rango) y entrega con ellas la máscara, la puerta de enlace y el DNS.

Las direcciones fijas de servidores, impresoras y routers se excluyen del pool, o se reservan por dirección MAC.

### Puertos y relevo de DHCP

DHCP usa UDP: el servidor escucha en el puerto 67 y el cliente en el 68.

El broadcast no cruza routers: un router con ip helper-address reenvía las solicitudes a un servidor en otra red (relay).


### Act. 3.2 (24/11/26)

### -  Capa 2

Que es?
creo que es la que se encarga de organizar algunos datos y se mandan entre dispositivos

Para que sirve?
sirve para que no se choquen entre si y asi no se confundan

### - Capa 3 

Que es?
este tambien es el encargado de mover los datos pero a distancia mas lejana entre dispositivos igual mediante paquetes

Para que sirve?
Sirve para que llege bien a su destino sin perder la ubicacion hasta el receptor quien lo recibe

### - Capa 4

Que es?
este lo que hace es una organizacion mas detallada como dividirlos 

Para que sirve?
Da ordenes como la capa tres al repartir la entrega completada

### Las capas superiores del modelo OSI
Ya vimos las capas 3 (red) y 4 (transporte); faltan las tres más cercanas al usuario: sesión (5), presentación (6) y aplicación (7), que trabajan con datos, no con paquetes ni rutas.
### Act. 3.3 (1/12/26)
Diferiencias entre TCP y UDP

- **TCP** es como mandar un mensaje por WhatsApp o llamada donde confirmas que sí te escucharon y si se corta algo lo repiten
- **UDP** es como gritar en una reunión o mandar notitas sueltas llega rápido y sin tanto rollo, pero si alguien no oyó o llega revuelto

### Act. 3.4 (1/12/26)
### DNS

### - Definicion
Sistema jerárquico que traduce nombres de dominio legibles (como `google.com`) en direcciones IP numéricas que las computadoras usan para conectarse entre sí

### - Ventajas
- **Usabilidad:** Evita tener que memorizar largas direcciones numéricas IPv4 o IPv6.
    
- **Velocidad mediante caché:** Almacena consultas recientes localmente para acelerar futuras cargas de sitios.
    
- **Flexibilidad de infraestructura:** Permite cambiar la IP de un servidor sin afectar el nombre de dominio que usan los clientes.
    
- **Seguridad y privacidad (en DNS modernos):** Los servidores encriptados bloquean sitios maliciosos y ocultan el historial de navegación al proveedor de internet.

### - Desventajas
- **Punto único de fallo:** Si el servidor DNS cae, los usuarios no pueden acceder a los sitios por su nombre aunque el servidor web funcione.
    
- **Vulnerabilidad a ataques:** El DNS tradicional sin cifrar es susceptible a DNS spoofing y ataques DDoS.
    
- **Latencia inicial:** La primera consulta a un dominio no guardado en caché añade milisegundos extra antes de cargar la página.
    
- **Propagación lenta:** Los cambios en los registros DNS pueden tardar horas en actualizarse en toda la red global.
### HTTP HTTPS
### - Definicion
- **HTTP** (Hypertext Transfer Protocol): Protocolo base de comunicación en la web que define cómo se envían y reciben solicitudes y respuestas (como páginas, imágenes o datos) entre el navegador del usuario y el servidor web, transmitiendo la información en texto plano.
    
- **HTTPS** (Hypertext Transfer Protocol Secure): Versión segura de HTTP que cifra toda la comunicación mediante protocolos TLS respaldados por un certificado digital.
### - Ventajas
- **HTTP:**
    
    - Menor sobrecarga inicial de conexión al no negociar cifrado ni certificados.
        
    - Configuración más simple en entornos locales o pruebas internas sin certificados.
        
- **HTTPS:**
    
    - **Confidencialidad:** Cifra contraseñas, formularios y datos personales para que terceros no puedan leerlos.
        
    - **Integridad y autenticidad:** Verifica que el sitio pertenece al dominio real y evita alteraciones o suplantaciones en tránsito.
### - Desventajas
- **HTTP:**
    
    - **Sin cifrado:** Cualquier intermediario en la red puede interceptar o leer los datos transmitidos.
        
    - **Riesgo de manipulación:** Vulnerable a ataques de intermediario (MitM) e inyección de contenido malicioso.
        
    - Los navegadores modernos advierten que el sitio no es seguro y restringen funciones web avanzadas.
        
- **HTTPS:**
    
    - Requiere obtener, instalar y renovar certificados digitales (aunque existen opciones gratuitas y automatizadas).
        
    - Añade un pequeño paso inicial de negociación criptográfica en conexiones nuevas.
### - Diferencia
| Aspecto         | DNS                                              | HTTP                                     | HTTPS                                               |
| :-------------- | :----------------------------------------------- | :--------------------------------------- | :-------------------------------------------------- |
| **Qué es**      | Traduce dominios a direcciones IP.               | Protocolo web sin cifrar.                | Protocolo web cifrado con TLS.                      |
| **Ventajas**    | Evita recordar IPs y acelera con caché.          | Rápido de configurar en pruebas locales. | Cifra datos y da seguridad/confianza.               |
| **Desventajas** | Falla si cae el servidor; vulnerable sin cifrar. | Datos visibles; inseguro en red.         | Requiere certificados y ligera negociación inicial. |
| **Diferencia**  | Localiza el servidor (IP), no carga la web.      | Envía datos en texto plano (puerto 80).  | Envía datos cifrados (puerto 443).                  |
### Funciones de la capa de sesión

Controla el diálogo (quién habla y cuándo, en half duplex o full duplex), inserta puntos de control para reanudar sin empezar de cero si falla la conexión, y hace el cierre ordenado sin perder datos. La autenticación la suele hacer la aplicacion

### Capa 6: Presentacion

La capa de presentación prepara los datos para que el otro extremo los entienda. Sus tres tareas principales son traducir formatos, comprimir y cifrar

### Traducción, compresión y cifrado

Traducir convertir a un formato común (ASCII, Unicode, JPEG, PNG, MP4, JSON, XML).

Comprimir: enviar menos bits. Cifrar: proteger el contenido; hoy lo hace TLS, el candado de HTTPS

### Capa 7: aplicación

Es la capa con la que interactúa el usuario, pero no es el programa: es el protocolo que el programa usa en la red. El navegador es el programa; HTTP es el protocolo de capa 7.

### Cliente-servidor y punto a punto

En el modelo cliente-servidor el cliente pide y el servidor responde (web, correo, DNS). En el modelo punto a punto (P2P) cada equipo puede ser cliente y servidor a la vez. Cada servicio escucha en un puerto.

### HTTP y HTTPS

Son los protocolos de la web: el cliente envía una solicitud (GET pide un recurso, POST envia datos) y el servidor devuelve una respuesta con un código: 200 correcto, 404 no encontrado, 500 error del servidor. Usan TCP, puerto 80 (HTTP) y 443 (HTTPS)

### DNS

El DNS traduce nombres de dominio a direcciones IP, para no tener que memorizarlas. El equipo pregunta al servidor DNS, este devuelve la IP y el navegador se conecta a ella. Usa el puerto 53, normalmente con UDP