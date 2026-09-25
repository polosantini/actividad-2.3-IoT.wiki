# Actividad 2.3 — Conectividad en IoT

**Diseño y validación del componente de conectividad para el sistema de monitoreo hídrico de Sabana Centro**

El dispositivo del Challenge se replica como una **red distribuida de nodos de monitoreo del agua** (nivel/caudal y variables meteorológicas) en tres puntos críticos de la región: **Chía, Cajicá y Zipaquirá**. Los nodos publican sus lecturas por **MQTT** hacia una **plataforma IoT en la nube**, a través de un **gateway** por municipio y la red de un ISP. El usuario final consulta los datos desde un **dashboard (HTTP)** y como suscriptor MQTT.

> Nota: la restricción "No MQTT / tablero local en la WLAN" aplica al prototipo del Challenge, no a esta actividad de refuerzo.

## Contenido

1. [Diseño del sistema](Diseno-del-sistema): proceso, tipo de red, ecosistema IoT completo y direccionamiento.
2. [Protocolos y MQTT](Protocolos-y-MQTT): pila de protocolos, por qué MQTT, tópicos y QoS.
3. [Validación en Cisco Packet Tracer](Validacion-en-Packet-Tracer): implementación y pruebas de conectividad.
4. [Retos y troubleshooting](Retos-y-troubleshooting): problemas encontrados y cómo se resolvieron.
5. [Referencias](Referencias)

## Resumen de la solución

| Capa del ecosistema | Implementación |
|---|---|
| Dispositivos | 6 nodos SBC (2 por municipio): `Nodo-Nivel-*` (nivel y caudal) y `Nodo-Meteo-*` (temperatura, humedad, lluvia) |
| Red de sensores (WSN) | WLAN IEEE 802.11 por municipio, un AP por sitio |
| Gateway | Home Gateway por municipio (AP + DHCP + NAT) |
| Conectividad a Internet | POP del ISP por municipio con uplink de fibra monomodo hacia el núcleo del ISP en Bogotá |
| Plataforma IoT (nube) | Broker MQTT (`200.20.0.20:1883`) + servidor web/DNS (`200.20.0.10`) — el dashboard HTTP es una vista estática de referencia con los valores de la prueba MQTT |
| Usuario final | PC con navegador (dashboard HTTP) y cliente MQTT suscrito a `sabana/#` |

Archivo de simulación: `Actividad_2.3_IoT_Hidrico.pkt` (Cisco Packet Tracer 9.0.1).
