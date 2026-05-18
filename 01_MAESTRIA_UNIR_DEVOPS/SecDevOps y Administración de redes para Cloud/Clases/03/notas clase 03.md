 # 🎓 Fundamentos de redes 1

---

## 🧠 Notas en tiempo real

### 🔹Modelo OSI :: DARPA tcp/ip

| Idea clave           | Desarrollo rápido                                                                     |     |
| -------------------- | ------------------------------------------------------------------------------------- | --- |
| modelos              | son arquitecturas en capas que permiten organizar la comunicación de redes            |     |
| modelo OSI           | modelo teórico de 7 capas utilizado como referencia para entender redes               |     |
| modelo TCP/IP        | modelo práctico utilizado en internet y redes modernas                                |     |
| similitudes          | ambos separan funciones de comunicación en capas                                      |     |
| diferencia principal | OSI es más conceptual y detallado, mientras TCP/IP es más implementado en la práctica |     |
| capas OSI            | física, enlace, red, transporte, sesión, presentación y aplicación                    |     |
| capas TCP/IP         | acceso a red, internet, transporte y aplicación                                       |     |
| función              | facilitar interoperabilidad, modularidad y mantenimiento                              |     |
| encapsulamiento      | cada capa agrega información de control a los datos                                   |     |
| desencapsulamiento   | el receptor elimina progresivamente las cabeceras hasta obtener el mensaje original   |     |
| esquema              | ![[Pasted image 20260511031118.png]]                                                  |     |

### 🔹Capa física
| Idea clave               | Desarrollo rápido                                                                                                 |     |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------- | --- |
| función                  | encargada de transmitir bits a través del medio físico                                                            |     |
| conversión de señales    | cable de cobre → pulsos eléctricos<br>red inalámbrica → señales electromagnéticas<br>fibra óptica → pulsos de luz |     |
| medios guiados           | utilizan un medio físico como cable de cobre o fibra óptica                                                       |     |
| medios no guiados        | transmisión sin cable mediante ondas electromagnéticas                                                            |     |
| deterioro de señal       | durante la transmisión la señal puede degradarse                                                                  |     |
| atenuación               | pérdida gradual de potencia de la señal                                                                           |     |
| dispersión               | deformación o solapamiento de frecuencias                                                                         |     |
| retardo                  | diferencia de tiempo causada por hardware y distancia                                                             |     |
| ruido                    | perturbaciones aleatorias que alteran la señal                                                                    |     |
| ancho de banda           | capacidad máxima de transmisión de datos                                                                          |     |
| velocidad de transmisión | cantidad de bits enviados por segundo                                                                             |     |
| sincronización           | emisor y receptor deben trabajar coordinadamente                                                                  |     |
| dispositivos asociados   | repetidores, hubs, cables, conectores y medios físicos                                                            |     |

### 🔹Conmutaciones
| Idea clave           | Desarrollo rápido                                                               |     |
| -------------------- | ------------------------------------------------------------------------------- | --- |
| concepto             | permite la comunicación entre dispositivos que no están conectados directamente |     |
| objetivo             | optimizar el uso de recursos y rutas de comunicación                            |     |
| tipos                | conmutación orientada a conexión y sin conexión                                 |     |
| sin conexión         | no existe enlace previo entre dispositivos                                      |     |
| orientada a conexión | se establece un circuito antes de transmitir                                    |     |
| importancia          | fundamental para redes telefónicas e internet                                   |     |

---  
  
### 🔹Tipos de conmutación  
  
| Idea clave | Desarrollo rápido |  
| ---------- | ----------------- |  
| conmutación de circuitos | establece un canal exclusivo antes de transmitir datos |  
| característica | el canal permanece reservado durante toda la comunicación |  
| ejemplo | telefonía analógica tradicional |  
| ventaja | comunicación estable y continua |  
| desventaja | desperdicio de recursos cuando no hay transmisión |  
| conmutación de paquetes | divide la información en pequeños paquetes independientes |  
| funcionamiento | cada paquete puede seguir rutas diferentes |  
| ejemplo paquetes | internet y redes IP |  
| ventaja paquetes | uso eficiente del ancho de banda |  
| desventaja paquetes | posibles retrasos y pérdida de paquetes |  
| conmutación de mensajes | se transmite el mensaje completo nodo a nodo |  
| característica mensajes | cada nodo almacena y reenvía el mensaje |  
  
---  
  
### 🔹Capa de enlace de datos  
  
| Idea clave | Desarrollo rápido |  
| ---------- | ----------------- |  
| función | garantiza transmisión confiable entre dispositivos conectados directamente |  
| encapsulamiento | agrega cabecera y tráiler formando tramas |  
| trama | unidad de datos manejada en esta capa |  
| control de errores | detecta errores de transmisión |  
| control de flujo | regula velocidad de envío entre dispositivos |  
| dirección MAC | identificador físico único de cada tarjeta de red |  
| acceso al medio | controla cómo varios dispositivos usan el mismo medio físico |  
| CSMA/CD | método utilizado en Ethernet para evitar colisiones |  
| CSMA/CA | método usado en redes inalámbricas para prevenir colisiones |  
| dispositivos asociados | switches y tarjetas de red |  
  
---  
  
### 🔹Ethernet  
  
| Idea clave | Desarrollo rápido |  
| ---------- | ----------------- |  
| concepto | tecnología más utilizada en redes LAN cableadas |  
| estándar | definido por IEEE 802.3 |  
| funcionamiento | utiliza tramas y direcciones MAC |  
| velocidad | puede trabajar desde Mbps hasta Gbps |  
| ventaja | alta velocidad y bajo costo |

---  
## ⭐ Puntos importantes  
  
- El modelo OSI es una referencia teórica.  
- TCP/IP es el modelo práctico utilizado en internet.  
- La capa física transmite bits mediante señales.  
- La señal puede deteriorarse por ruido, atenuación y dispersión.  
- Internet utiliza principalmente conmutación de paquetes.  
- La capa de enlace trabaja con tramas y direcciones MAC.  
- Ethernet es la tecnología LAN más utilizada.  
- CSMA/CD ayuda a evitar colisiones en Ethernet.  
  
---  
  
## 🔗 Conexiones  
  
- Modelo OSI → Organización de redes  
- TCP/IP → Internet  
- Capa física → Medios de transmisión  
- Conmutación → Comunicación de datos  
- Ethernet → Redes LAN  
- MAC → Identificación física de dispositivos  
- Capa de enlace → Control de errores y acceso al medio  
  
---  
  
## 🧾 Resumen rápido  
  
Los fundamentos de redes se basan en modelos organizados por capas como OSI y TCP/IP. La capa física transmite bits mediante señales eléctricas, electromagnéticas u ópticas. La conmutación permite la comunicación entre dispositivos mediante circuitos, mensajes o paquetes, siendo esta última la más utilizada en internet. La capa de enlace de datos garantiza una transmisión confiable utilizando tramas, direcciones MAC y mecanismos de control de acceso al medio como CSMA/CD.