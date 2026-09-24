# Diseño del sistema

## 1. Proceso a monitorear

El Challenge busca **monitorear la disponibilidad y la escasez de agua en puntos críticos de suministro y almacenamiento de Sabana Centro**. Un solo dispositivo solo ve un punto. Con conectividad IoT el mismo dispositivo se convierte en una **red inalámbrica de sensores (WSN)**:

- Varios puntos de medición por municipio (fuente/tanque y estación meteorológica).
- Datos centralizados en una plataforma común: se pueden comparar municipios y detectar tendencias (por ejemplo, lluvia en Zipaquirá contra caída de nivel en Chía).
- Alertas tempranas: el dashboard clasifica cada punto como NORMAL, ALERTA o CRÍTICO según el nivel.

## 2. Tipo de red

| Criterio | Análisis | Decisión |
|---|---|---|
| Cobertura y alcance | Cada punto crítico es un sitio acotado (planta, tanque, bocatoma): decenas de metros entre nodos y gateway. Entre municipios hay kilómetros. | **WLAN** dentro del sitio; **WAN del ISP** (fibra) entre sitios y la nube |
| Consumo de energía | Los nodos están en infraestructura con energía (planta o tanque), con adaptador de energía en la SBC. | Wi-Fi es viable |
| Volumen de datos | Pocas variables numéricas cada pocos segundos o minutos: pocos bytes por mensaje. | MQTT sobre TCP/IP, muy liviano |

**PAN (Bluetooth o Zigbee)** alcanza pocos metros y requiere un gateway adicional. **LPWAN (LoRaWAN o NB-IoT)** sería la opción ideal para nodos a batería dispersos a kilómetros, y es la evolución recomendada para puntos rurales sin energía. Sin embargo, Packet Tracer no simula LoRaWAN, así que la validación se hace con **WLAN 802.11**, la opción disponible que cumple cobertura y volumen para sitios con energía.

## 3. Ecosistema IoT completo

```mermaid
flowchart LR
  subgraph CHIA["Chía (WSN Wi-Fi)"]
    NC1["Nodo-Nivel-Chia<br/>nivel, caudal"]
    NC2["Nodo-Meteo-Chia<br/>temp, humedad, lluvia"]
    GC["GW-Chia<br/>AP + DHCP + NAT"]
    NC1 -. 802.11 .-> GC
    NC2 -. 802.11 .-> GC
  end
  subgraph CAJ["Cajicá (WSN Wi-Fi)"]
    NJ1["Nodo-Nivel-Cajica"]
    NJ2["Nodo-Meteo-Cajica"]
    GJ["GW-Cajica"]
    NJ1 -. 802.11 .-> GJ
    NJ2 -. 802.11 .-> GJ
  end
  subgraph ZIP["Zipaquirá (WSN Wi-Fi)"]
    NZ1["Nodo-Nivel-Zipaquira"]
    NZ2["Nodo-Meteo-Zipaquira"]
    GZ["GW-Zipaquira"]
    NZ1 -. 802.11 .-> GZ
    NZ2 -. 802.11 .-> GZ
  end
  subgraph ISP["ISP / Internet (Bogotá)"]
    PC1["SW-POP-Chia"]
    PJ1["SW-POP-Cajica"]
    PZ1["SW-POP-Zipaquira"]
    CORE["SW-CORE-FIBRA"]
    ACC["SW-ACCESO-ISP"]
    R["R-ISP (2911)<br/>DHCP / enrutamiento"]
    PC1 == fibra SM ==> CORE
    PJ1 == fibra SM ==> CORE
    PZ1 == fibra SM ==> CORE
    CORE --> ACC --> R
  end
  subgraph NUBE["Plataforma IoT (nube)"]
    B["Broker-MQTT<br/>200.20.0.20:1883"]
    W["Plataforma-IoT<br/>HTTP dashboard + DNS<br/>200.20.0.10"]
  end
  U["Usuario-Dashboard<br/>navegador HTTP +<br/>suscriptor MQTT"]
  GC --> PC1
  GJ --> PJ1
  GZ --> PZ1
  R --> B
  R --> W
  R --> U
```

Así interactúan los componentes:

1. **Dispositivos → Gateway:** cada nodo se asocia por Wi-Fi al AP de su municipio y recibe IP privada por DHCP (`192.168.25.0/24`).
2. **Gateway → Internet:** el Home Gateway traduce con NAT hacia su IP pública (`200.10.0.x`, asignada por DHCP del ISP). Sale por el POP del ISP de su municipio, con cobre corto, y de ahí por **fibra monomodo** al núcleo del ISP.
3. **Internet → Plataforma:** el router del ISP enruta hacia la red de la nube (`200.20.0.0/24`), donde está el **broker MQTT**.
4. **Plataforma → Usuario:** el usuario final (`200.30.0.0/24`) abre el dashboard por **HTTP** (`http://plataforma.sabana.iot`, resuelto por el DNS de la plataforma) y además se **suscribe** al broker para recibir los datos en tiempo real.

En la vista física de Packet Tracer cada municipio es una **ciudad independiente** (Zipaquirá al norte, Cajicá, Chía y Bogotá, donde están el ISP y la nube, al sur). Así cada municipio tiene su propio entorno y su propia cobertura Wi-Fi.

## 4. Direccionamiento

| Red | Segmento | Equipos |
|---|---|---|
| WSN por municipio (privada, detrás de NAT) | `192.168.25.0/24`, GW `.1`, DHCP `.100–.149` | Nodos SBC (DHCP) |
| Acceso ISP | `200.10.0.0/24`, GW `200.10.0.1` | WAN de los gateways (DHCP del ISP: `.11–.13`) |
| Nube / Plataforma IoT | `200.20.0.0/24`, GW `200.20.0.1` | `Plataforma-IoT` `.10` (estática), `Broker-MQTT` `.20` (DHCP con exclusión `.1–.19`) |
| Usuario final | `200.30.0.0/24`, GW `200.30.0.1` | `Usuario-Dashboard` `.10` |

| Nombre DNS | IP |
|---|---|
| `plataforma.sabana.iot` | `200.20.0.10` |
| `broker.sabana.iot` | `200.20.0.20` |

Cada municipio reutiliza la misma red privada `192.168.25.0/24`, como en una instalación real: cada sitio está aislado detrás de su propio NAT.
