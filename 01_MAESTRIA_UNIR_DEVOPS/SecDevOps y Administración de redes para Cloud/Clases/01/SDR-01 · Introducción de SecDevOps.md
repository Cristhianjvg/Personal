# 🎓 Introducción de SecDevOps

---

## 🧠 Notas en tiempo real

### 🔹Protocolos  
  
| Idea clave                      | Desarrollo rápido                                                                                                   |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| concepto                        | conjunto de reglas y estándares que permiten la comunicación y transmisión de información entre dispositivos de red |
| patrones arquitectónicos layers | OSI es más teórico y sirve como modelo de referencia.<br>TCP/IP (DARPA) es más práctico y utilizado actualmente     |
| modelo OSI                      | se divide en 7 capas: física, enlace de datos, red, transporte, sesión, presentación y aplicación                   |
| modelo TCP/IP                   | normalmente se divide en 4 capas: acceso a red, internet, transporte y aplicación                                   |
|                                 | ![[OSI & TCP-IP.png]]                                                                                |
| similitudes                     | ambos modelos trabajan por capas y permiten modularidad, escalabilidad y separación de funciones                    |
| función de las capas            | cada capa cumple tareas específicas y se comunica con la capa superior e inferior                                   |
| encapsulamiento                 | cada capa agrega información de control a los datos antes de enviarlos                                              |
| desencapsulamiento              | el receptor elimina progresivamente la información agregada en cada capa hasta obtener el dato original             |
|                                 |                                                                                                                     |
  
---
### 🔹Topologías de red  
  
| Idea clave | Desarrollo rápido |  
| ---------------- | --------------------------------------------------------------------------------------------------------- |  
| significado | representación de cómo están organizados y conectados los dispositivos dentro de una red |  
| topología física | disposición física real de cables, equipos, dispositivos y medios de interconexión |  
| topología lógica | representación conceptual del flujo de datos y comunicación entre dispositivos |  
| uso común | normalmente se utiliza más la topología lógica para representar redes en diagramas |  
| importancia | permite analizar rendimiento, escalabilidad, tolerancia a fallos y facilidad de mantenimiento |  
  
---
### 🔹Topologías físicas  
  
| Idea clave | Desarrollo rápido |  
| --- | --- |  
| bus | todos los dispositivos comparten un único cable principal |  
| ventajas bus | sencilla y económica en redes pequeñas |  
| desventajas bus | si falla el cable principal, falla toda la red |  
| estrella | existe un nodo central (switch o hub) conectado a todos los dispositivos |  
| ventajas estrella | fácil administración y aislamiento de fallos |  
| desventajas estrella | si falla el nodo central, la red queda inoperativa |  
| anillo | dispositivos conectados en forma circular mediante enlaces punto a punto |  
| árbol | estructura jerárquica formada por varias redes estrella |  
| malla | conexiones punto a punto entre algunos o todos los nodos |  
| ventajas malla | alta redundancia y tolerancia a fallos |  
| desventajas malla | alto costo y complejidad |  
  
---
### 🔹Topologías lógicas  
  
| Idea clave | Desarrollo rápido |  
| ----------------- | --------------------------------------------------------------------------------- |  
| concepto | define cómo circula la información dentro de la red |  
| mixta o irregular | mezcla varias topologías dependiendo de las necesidades |  
| ejemplo | internet utiliza una estructura mixta debido a su gran complejidad |  
| flujo de datos | determina prioridades, rutas y comportamiento de transmisión |  
  
---
### 🔹Clasificación de redes en base a arquitectura

| Idea clave                   | Desarrollo rápido                                                                           |
| ---------------------------- | ------------------------------------------------------------------------------------------- |
| cliente-servidor             | modelo donde uno o varios servidores proporcionan recursos o servicios a múltiples clientes |
| ventajas cliente-servidor    | centralización, mayor control y seguridad                                                   |
| desventajas cliente-servidor | dependencia del servidor principal                                                          |
| P2P (peer to peer)           | todos los dispositivos pueden compartir recursos directamente                               |
| ventajas P2P                 | bajo costo y simplicidad                                                                    |
| desventajas P2P              | menor control y seguridad                                                                   |
| arquitectura actual          | muchas soluciones modernas combinan ambos modelos en arquitecturas híbridas                 |
| nube                         | muchos servicios cloud utilizan principios cliente-servidor distribuidos                    |
|                              | ![[redes en base a su arquitectura.png]]                                                        |

---

### 🔹Clasificación de redes en base a su extensión geografica

| Idea clave | Desarrollo rápido                                                     |
| ---------- | --------------------------------------------------------------------- |
| LAN        | red de área local, utilizada en hogares, oficinas o edificios         |
| MAN        | red de área metropolitana que conecta varias LAN dentro de una ciudad |
| WAN        | red de área extensa que conecta redes a grandes distancias            |
| PAN        | red personal de corto alcance                                         |
| WLAN       | versión inalámbrica de una LAN                                        |
| WMAN       | versión inalámbrica de una MAN                                        |
| WWAN       | redes inalámbricas de gran cobertura como redes móviles               |
| internet   | ejemplo más grande de una WAN global                                  |
|            | ![[redes en base a su extensión geografica.png]]                                  |

---  
  
### 🔹Direcciones IP  
  
| Idea clave | Desarrollo rápido |  
| --- | --- |  
| dirección IP | identificador lógico único de un dispositivo dentro de una red |  
| IPv4 | utiliza 32 bits y se representa en formato decimal |  
| IPv6 | utiliza 128 bits y permite muchas más direcciones |  
| IP pública | visible desde internet |  
| IP privada | utilizada dentro de redes internas |  
| DHCP | protocolo que asigna direcciones IP automáticamente |  
| DNS | traduce nombres de dominio en direcciones IP |

---
### 🔹SecDevOps  
  
| Idea clave | Desarrollo rápido |  
| --- | --- |  
| significado | metodología donde desarrollo, operaciones y seguridad trabajan integrados |  
| objetivo | automatizar procesos y mantener seguridad continua durante todo el ciclo de vida |  
| integración de seguridad | la seguridad se aplica desde el diseño hasta el despliegue |  
| automatización | uso de pipelines CI/CD para pruebas y despliegues automáticos |  
| métricas seguridad | número de incidentes, tiempo de respuesta, vulnerabilidades detectadas |  
| métricas desarrollo | cumplimiento de objetivos, tiempo de entrega, calidad del software |  
| fundamentos | satisfacción del cliente, reducción de riesgos y mejora continua |  
| DevSecOps | evolución del DevOps incorporando seguridad como parte esencial |  
| cultura | fomenta colaboración entre equipos y responsabilidad compartida |  
  
---  
  
## ⭐ Puntos importantes  
  
- El modelo OSI sirve principalmente como referencia teórica.  
- TCP/IP es el modelo práctico utilizado en internet.  
- La topología estrella es la más utilizada actualmente en redes LAN.  
- Un switch trabaja principalmente en redes locales.  
- El router permite conectar diferentes redes.  
- Las direcciones IP identifican dispositivos en la red.  
- SecDevOps integra seguridad desde el inicio del desarrollo.  
- La automatización es fundamental en DevOps y SecDevOps.  
  
---  
  
## ❓ Dudas

- ¿Por qué OSI (7 capas) sigue usándose como referencia si TCP/IP (4) es el práctico?
- ¿Qué topología es la más habitual en LAN modernas y por qué?
- ¿Qué diferencia a SecDevOps (DevSecOps) de DevOps “normal”?

---

## 🔗 Conexiones (muy importante)

- **Modelo por capas** → se desarrolla capa a capa: física/enlace ([[SDR-03 · Fundamentos de redes 1]]), red ([[SDR-04 · Fundamentos de redes 2]]), transporte ([[SDR-05 · Capa de transporte]]), aplicación ([[SDR-06 · Capa de aplicación]]).
- **SecDevOps (DevSecOps)** → seguridad integrada en el ciclo → [[SDR-02 · Seguridad en DevOps (DevSecOps)]]; parte de la cultura DevOps → [[CDC-01 · DevOps]] (Cloud Computing).
- **Cliente-servidor ↔ cloud** → servicios bajo demanda → [[CDC-07 · Cloud Computing]].
- **Direcciones IP / DNS / DHCP** → sostienen el acceso remoto (SSH, RDP) y Active Directory → [[ASC-03 · Administración de servidores Linux]], [[ASC-07 · Administración de servidores Windows]] (Admin. de la Cloud).
- **Métricas de seguridad/desarrollo** → relacionadas con DORA metrics → [[CDC-15 · Repaso general — Cloud Computing, DevOps and DevOps Culture]] (Cloud Computing).
- **Redes privadas/seguridad** → firewalls y VPN → [[SDR-07 · Firewalls y VPN]] ([[SDR-07 · Firewalls y VPN]]).
  
---  
  
## 🧾 Resumen rápido  
  
Las redes permiten la comunicación entre dispositivos mediante protocolos y modelos organizados por capas como OSI y TCP/IP. Las redes pueden clasificarse según su topología, arquitectura y alcance geográfico. Los dispositivos principales son router, switch y access point. Las direcciones IP permiten identificar equipos dentro de la red. SecDevOps integra desarrollo, operaciones y seguridad mediante automatización y colaboración continua.