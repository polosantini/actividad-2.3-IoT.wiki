# Protocolos y MQTT

## Pila de protocolos

| Capa | Protocolo | Dónde |
|---|---|---|
| Aplicación | **MQTT 3.1.1** (puerto 1883) | Nodos → broker → suscriptores |
| Aplicación | **HTTP** | Usuario → dashboard web de la plataforma |
| Aplicación | **DNS**, **DHCP** | Resolución de nombres de la plataforma; direccionamiento de nodos, gateways y broker |
| Transporte | TCP | Sesiones MQTT y HTTP |
| Red | IPv4 + **NAT** | NAT en cada gateway municipal |
| Enlace (WSN) | **IEEE 802.11** (Wi-Fi) | Nodos ↔ gateway |
| Enlace (WAN) | Ethernet sobre cobre y **fibra monomodo** | Gateway → POP → núcleo del ISP |

Otros protocolos IoT considerados: **CoAP** (UDP, request/response, útil en dispositivos muy limitados), **HTTP/REST** (simple pero pesado y sin push), **LoRaWAN** / **NB-IoT** (LPWAN para largo alcance a batería) y **Zigbee** / **BLE** (PAN de corto alcance).

## ¿Por qué MQTT?

- **Publicador/suscriptor desacoplado.** Los nodos no necesitan conocer a los consumidores. Se pueden agregar dashboards, alarmas o bases de datos sin tocar los nodos.
- **Liviano.** La cabecera fija es de 2 bytes y la conexión TCP es persistente, adecuado para muchos nodos con poco ancho de banda.
- **QoS configurable.** Se usa **QoS 1** (al menos una vez) para no perder lecturas de nivel, que son críticas para las alertas de escasez.
- **Atraviesa NAT.** El nodo inicia la conexión saliente hacia el broker en la nube, así que no hace falta abrir puertos en los gateways de los municipios.
- **Tópicos jerárquicos y comodines.** Una sola suscripción `sabana/#` recibe toda la región, y `sabana/+/nivel` solo los niveles.

## Roles

| Rol | Equipo |
|---|---|
| Publicadores | 6 nodos SBC (`Nodo-Nivel-*`, `Nodo-Meteo-*`) |
| Broker | `Broker-MQTT` (200.20.0.20:1883) en la nube |
| Suscriptores | `Usuario-Dashboard` (cliente MQTT, suscrito a `sabana/#`, recibe los 15 mensajes en vivo). La `Plataforma-IoT` expone un dashboard HTTP con los mismos valores como vista de referencia del diseño — el Server-PT de Packet Tracer no soporta un cliente MQTT propio; en una implementación real correría un backend suscrito al broker que actualiza la página dinámicamente y persiste el histórico. |

## Tópicos (por punto de monitoreo y variable)

Formato: `sabana/<municipio>/<variable>`

| Tópico | Publicador | Unidad |
|---|---|---|
| `sabana/<municipio>/nivel` | `Nodo-Nivel-<Municipio>` | cm |
| `sabana/<municipio>/caudal` | `Nodo-Nivel-<Municipio>` | L/s |
| `sabana/<municipio>/temperatura` | `Nodo-Meteo-<Municipio>` | °C |
| `sabana/<municipio>/humedad` | `Nodo-Meteo-<Municipio>` | % |
| `sabana/<municipio>/lluvia` | `Nodo-Meteo-<Municipio>` | mm/h |

`<municipio>` puede ser `chia`, `cajica` o `zipaquira`. Suscripciones útiles:

| Suscripción | Recibe |
|---|---|
| `sabana/#` | Toda la región |
| `sabana/chia/#` | Solo Chía |
| `sabana/+/nivel` | El nivel de todos los municipios (para alertas de escasez) |

## Umbrales del dashboard

| Estado | Nivel |
|---|---|
| NORMAL | ≥ 120 cm |
| ALERTA | 60 – 119 cm |
| CRÍTICO | < 60 cm |

Consideración de seguridad: esta validación usa MQTT sobre TCP 1883 sin cifrado ni autenticación, ya que Packet Tracer no simula MQTT sobre TLS. En una implementación real se recomendaría MQTT sobre TLS (puerto 8883) con autenticación por usuario/contraseña o certificados por nodo, y ACLs en el broker para restringir qué tópicos puede publicar/suscribir cada dispositivo.
