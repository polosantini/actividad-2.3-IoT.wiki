# Validación en Cisco Packet Tracer

Herramienta: **Cisco Packet Tracer 9.0.1**. Archivo: `Actividad_2.3_IoT_Hidrico.pkt`.

## 1. Configuración de la simulación

Dispositivos colocados:

| Rol | Equipo PT | Cantidad |
|---|---|---|
| Nodo sensor | SBC-PT con adaptador de energía (`PT-IOT-POWER-ADAPTER`) y Wi-Fi (`PT-IOT-NM-1W-AC`) | 6 |
| Gateway | Home Gateway DLC100 | 3 |
| POP del ISP | Switch-PT con 1 puerto de cobre + 1 de fibra monomodo (`PT-SWITCH-NM-1FGE-SM`) | 3 |
| Núcleo del ISP | Switch-PT con 3 puertos de fibra SM (`SW-CORE-FIBRA`) + 2960 (`SW-ACCESO-ISP`) | 2 |
| Router del ISP | Cisco 2911 (`R-ISP`) | 1 |
| Broker MQTT | SBC-PT con Ethernet (`PT-IOT-NM-1CFE`) y app **MQTT Broker** | 1 |
| Plataforma web + DNS | Server-PT (`Plataforma-IoT`) | 1 |
| Usuario final | PC-PT con app **MQTT Client** y navegador | 1 |

Vista física: una ciudad por municipio (Zipaquirá, Cajicá, Chía) y la ciudad de Bogotá con el ISP y la nube.

## 2. Implementación

**Router del ISP (`R-ISP`)**

```
interface GigabitEthernet0/0
 description Red de acceso ISP (gateways de los sitios)
 ip address 200.10.0.1 255.255.255.0
interface GigabitEthernet0/1
 description Nube - Plataforma IoT
 ip address 200.20.0.1 255.255.255.0
interface GigabitEthernet0/2
 description Red del usuario final
 ip address 200.30.0.1 255.255.255.0
!
ip dhcp excluded-address 200.10.0.1 200.10.0.10
ip dhcp pool ACCESO-GATEWAYS
 network 200.10.0.0 255.255.255.0
 default-router 200.10.0.1
 dns-server 200.20.0.10
ip dhcp excluded-address 200.20.0.1 200.20.0.19
ip dhcp pool NUBE-IOT
 network 200.20.0.0 255.255.255.0
 default-router 200.20.0.1
 dns-server 200.20.0.10
```

**Gateways municipales:** WAN por DHCP del ISP; LAN `192.168.25.0/24` con DHCP y NAT; AP Wi-Fi para los nodos de su sitio.

**Nodos:** Wi-Fi con DHCP y la app *MQTT Client*. Cada nodo se conecta al broker y publica en sus tópicos con QoS 1 (ver [Protocolos y MQTT](Protocolos-y-MQTT)).

**Broker:** app *MQTT Broker* con el servicio activo en TCP 1883.

**Plataforma:** servicio HTTP con el dashboard (`index.html`: tabla por municipio con nivel, caudal, temperatura, humedad, lluvia y estado NORMAL/ALERTA/CRÍTICO) y servicio DNS con los registros `plataforma.sabana.iot` y `broker.sabana.iot`.

**Usuario final:** cliente MQTT suscrito a `sabana/#` y navegador hacia `http://plataforma.sabana.iot`.

## 3. Pruebas de conectividad

### 3.1 Capa 2/3: asociación Wi-Fi y direccionamiento

Cada nodo quedó asociado al AP de **su** municipio (se comprobó la MAC del AP de cada nodo) y recibió IP por DHCP:

| Municipio | WAN del gateway | Nodos |
|---|---|---|
| Chía | 200.10.0.x (DHCP ISP) | `192.168.25.x` asociados a `00E0.F964.9206` (AP de GW-Chia) |
| Cajicá | 200.10.0.x | asociados a `0040.0B98.1D06` (AP de GW-Cajica) |
| Zipaquirá | 200.10.0.x | asociados a `0060.709D.7506` (AP de GW-Zipaquira) |

### 3.2 Extremo a extremo: nodo → NAT → ISP → nube

```
root@SBC:/>ping -n 3 200.20.0.10          (desde Nodo-Nivel-Zipaquira)
Request timed out.
Request timed out.
Reply from 200.20.0.10: bytes=32 time=14ms TTL=126
```

Los dos primeros paquetes se pierden por la resolución ARP inicial en cada salto. El TTL 126 confirma dos saltos enrutados (gateway con NAT y R-ISP).

```
C:\>ping -n 4 200.20.0.20                 (Usuario-Dashboard -> Broker)
Reply from 200.20.0.20: bytes=32 time<1ms TTL=254
Reply from 200.20.0.20: bytes=32 time<1ms TTL=254
Reply from 200.20.0.20: bytes=32 time<1ms TTL=254
Reply from 200.20.0.20: bytes=32 time<1ms TTL=254
```

### 3.3 DNS

```
C:\>nslookup plataforma.sabana.iot
Server: [200.20.0.10]
Non-authoritative answer:
Name:   plataforma.sabana.iot
Address:   200.20.0.10
```

### 3.4 MQTT: publicación y suscripción

Conexión de cada nodo al broker (salida de programación de la SBC):

```
Connection change type: 0
Success: Connected to broker at 200.20.0.20.
Success: Published message '182' to topic 'sabana/chia/nivel' with QoS level 1.
Success: Published message '35.4' to topic 'sabana/chia/caudal' with QoS level 1.
```

El suscriptor `Usuario-Dashboard` (`sabana/#`) recibió las **15 lecturas de los 6 nodos de los 3 municipios**:

```
Success: Subscribed to sabana/#.
Success: Received message '182' from topic 'sabana/chia/nivel'.
Success: Received message '35.4' from topic 'sabana/chia/caudal'.
Success: Received message '14.2' from topic 'sabana/chia/temperatura'.
Success: Received message '78' from topic 'sabana/chia/humedad'.
Success: Received message '2.1' from topic 'sabana/chia/lluvia'.
Success: Received message '96' from topic 'sabana/cajica/nivel'.
Success: Received message '12.8' from topic 'sabana/cajica/caudal'.
Success: Received message '13.6' from topic 'sabana/cajica/temperatura'.
Success: Received message '81' from topic 'sabana/cajica/humedad'.
Success: Received message '0.0' from topic 'sabana/cajica/lluvia'.
Success: Received message '41' from topic 'sabana/zipaquira/nivel'.
Success: Received message '4.3' from topic 'sabana/zipaquira/caudal'.
Success: Received message '12.9' from topic 'sabana/zipaquira/temperatura'.
Success: Received message '85' from topic 'sabana/zipaquira/humedad'.
Success: Received message '5.7' from topic 'sabana/zipaquira/lluvia'.
```

Con estos valores de prueba el dashboard muestra **Chía NORMAL (182 cm)**, **Cajicá ALERTA (96 cm)** y **Zipaquirá CRÍTICO (41 cm)**.

### 3.5 Cómo repetir la demostración

1. Abrir `Actividad_2.3_IoT_Hidrico.pkt` y esperar a que los nodos se asocien (unos 30 s).
2. En `Broker-MQTT`, abrir Desktop → **MQTT Broker**. El servicio queda activo en el puerto 1883.
3. En `Usuario-Dashboard`, abrir Desktop → **MQTT Client**: conectar a `200.20.0.20` y suscribirse a `sabana/#`.
4. En cada nodo, abrir Desktop → **MQTT Client**: conectar a `200.20.0.20` y publicar, por ejemplo, el tópico `sabana/chia/nivel`, payload `182`, QoS `1`.
5. Ver en `Usuario-Dashboard` los mensajes recibidos, y abrir **Web Browser** → `http://plataforma.sabana.iot`.
6. En modo **Simulation**, filtrar por MQTT y TCP para ver los paquetes CONNECT, PUBLISH y PUBACK atravesando gateway, POP, fibra, ISP y broker.

Siguiente paso de las pruebas: por lo que se revisó del entorno simulado, los nodos pueden leer directamente las variables del entorno de su ciudad ("Water Level", "Ambient Temperature", "Humidity", "Rain"). Eso sirve para publicar lecturas que cambian con el clima simulado de cada municipio. Esta publicación desde el entorno todavía no se ha probado.
