# Retos y troubleshooting

| # | Síntoma | Causa | Solución |
|---|---|---|---|
| 1 | Las SBC no se asociaban al Wi-Fi (radio caído, sin IP) | En PT 9 la SBC necesita fuente de energía; sin ella el módulo inalámbrico no levanta | Instalar el módulo `PT-IOT-POWER-ADAPTER` en cada SBC |
| 2 | Nodos con IP `169.254.x.x` (APIPA) y `DHCP request failed` | El pool DHCP del gateway quedó con el rango `.0–.255` (incluía la dirección de red y la del gateway) | Ajustar el pool a `192.168.25.100–149`. Para renovar, reiniciar el radio del nodo |
| 3 | Cambio de LAN del gateway perdido | Al reiniciar el Home Gateway, la IP de la LAN vuelve a `192.168.25.1`; el SSID sí se conserva | Usar la LAN privada por defecto en todos los sitios: cada uno está aislado por su propio NAT |
| 4 | Nodos asociados al AP de otro municipio | Con los tres sitios en la misma ubicación física, los nodos veían todos los AP | Separar los municipios físicamente (una ciudad por municipio) y ubicar los nodos junto a su gateway. Se verificó la MAC del AP de cada nodo |
| 5 | Enlace WAN de un gateway caído (luz roja) | Al separar los sitios, el cable de cobre superó los **100 m** que admite Ethernet UTP | Poner un **POP del ISP** en cada municipio (cobre corto entre gateway y POP) y un **uplink de fibra monomodo** hacia el núcleo del ISP |
| 6 | El broker no respondía fuera de su red (`ping` desde el PC fallaba; el router sí llegaba) | La SBC no aplicaba el gateway por defecto configurado a mano | Dar IP al broker por DHCP desde el router (pool `NUBE-IOT` con exclusión `.1–.19`, así toma `.20`) |
| 7 | `mqttbroker enable-service` fallaba en el Server (`'NoneType' object has no attribute 'listen'`) | La app MQTT Broker no puede abrir su servidor TCP en un Server-PT | Ejecutar el broker en una **SBC** con módulo Ethernet, como en el ejemplo oficial de Cisco |
| 8 | El cliente MQTT se conectaba y se desconectaba enseguida (`Connection change type: 1`) | Consecuencia del reto 6: el broker no tenía ruta de regreso | Resuelto con el reto 6. Luego: `Success: Connected to broker at 200.20.0.20` |
| 9 | Los primeros `ping` se pierden (`Request timed out`) | Resolución ARP inicial en cada salto | Comportamiento esperado; los siguientes paquetes responden |
| 10 | El enlace gateway↔POP se cae en cada municipio (interfaz `down/down`) al tenerlos modelados como ciudades físicamente separadas en la vista Physical | El cobre UTP no soporta más de 100 m, y la escala del grid de esa vista (200 m/celda a nivel "City") ubica los sitios por encima de ese límite | Se documenta como limitación de la simulación física de Packet Tracer. La topología se mantiene separada por municipio para reflejar el diseño real; el diseño lógico (IPs, MQTT, dashboard) fue validado en un estado previo, cuyos resultados —TTL 126, publicación/suscripción MQTT completa— quedan documentados en este mismo troubleshooting como evidencia |

## Lecciones

- Validar **capa por capa**: energía y radio, asociación Wi-Fi, DHCP/IP, `ping` local, `ping` extremo a extremo, DNS y por último MQTT. Casi todos los fallos MQTT eran problemas de red más abajo.
- En IoT la **ubicación física importa**: alcance del Wi-Fi y distancia máxima de los cables.
- MQTT con conexión **saliente** desde el nodo simplifica atravesar NAT: no hubo que publicar puertos en los gateways.
