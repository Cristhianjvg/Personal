# 🎓 Casos de uso de la virtualización
---

## 🧠 Notas en tiempo real

### 🔹 Casos de uso de virtualización

| Idea clave | Desarrollo |
|---|---|
| Introducción | La virtualización tiene múltiples aplicaciones en entornos empresariales, educativos y de centros de datos. Permite optimizar recursos físicos, mejorar la administración de servicios y aumentar la disponibilidad de sistemas. |
| Consolidación de servidores | Permite ejecutar múltiples servidores virtuales dentro de un solo servidor físico, reduciendo costos de hardware, energía y mantenimiento. |
| Ambientes de pruebas | Facilita crear entornos de desarrollo y pruebas sin afectar sistemas reales de producción. Las máquinas virtuales pueden eliminarse o restaurarse rápidamente. |
| Recuperación ante desastres | Las máquinas virtuales pueden respaldarse y restaurarse fácilmente, permitiendo implementar mecanismos de failover y recuperación rápida ante fallos. |
| Escalabilidad | Los recursos virtuales pueden ampliarse o reducirse dinámicamente según la demanda del sistema o aplicación. |
| Aislamiento | Cada máquina virtual funciona de forma independiente, evitando que problemas en un sistema afecten a otros entornos virtualizados. |
| Compatibilidad | Permite ejecutar diferentes sistemas operativos y aplicaciones en un mismo hardware físico. |
| Administración centralizada | La infraestructura virtualizada puede administrarse desde una única plataforma de control, simplificando la gestión tecnológica. |
| Cloud Computing | La virtualización es la base de muchos servicios en la nube, permitiendo ofrecer recursos bajo demanda a múltiples usuarios. |
| Edge Computing | Se utiliza para acercar servicios y procesamiento al usuario final, reduciendo latencia y mejorando rendimiento. |
| Scream Test | Técnica utilizada para identificar dependencias o responsables de un servicio. Consiste en desconectar temporalmente un recurso (por ejemplo, la red o una máquina virtual) y observar quién reporta el problema, permitiendo identificar propietarios o sistemas dependientes. |

### 🔹 Imagen explicativa

![[Pasted image 20260515004205.png]]

---

## 🔹 Conclusiones

Los casos de uso de la virtualización muestran por qué es la base de la nube: **consolidar** servidores, crear **entornos de prueba** desechables, habilitar **recuperación ante desastres** (backups y *failover*) y **escalar** recursos bajo demanda, todo con **aislamiento** entre sistemas. El *Scream Test* aparece como técnica práctica para descubrir dependencias apagando un recurso y viendo quién se queja.

---

## ⭐ Puntos importantes

- La virtualización permite optimizar recursos físicos.
- Facilita la consolidación de múltiples servidores.
- Mejora la recuperación ante desastres.
- Permite crear ambientes de prueba aislados.
- El aislamiento evita que fallos afecten otros sistemas.
- Cloud Computing depende ampliamente de tecnologías de virtualización.
- El Scream Test ayuda a identificar dependencias y responsables de servicios.

---

## ❓ Dudas

- ¿En qué se diferencia la recuperación ante desastres con VMs de un backup tradicional?
- ¿El *Scream Test* es seguro en producción o solo en pruebas?
- ¿Cómo se traducen estos casos de uso a contenedores?

---

## 🔗 Conexiones (muy importante)

- **Continúa [[CDC-05 · Tecnologías de virtualización]]** → aquí se aplican los conceptos de virtualización a escenarios reales.
- **Cloud Computing** → estos casos de uso son la base de los servicios bajo demanda → [[CDC-07 · Cloud Computing]].
- **Recuperación ante desastres / disponibilidad** → RTO/RPO, Multi-AZ y *failover* → [[CDC-08 · Discusión sobre Cloud Computing]].
- **Ambientes de prueba** → Vagrant crea/destruye VMs de laboratorio → [[HAD-01 · Entornos de pruebas con Vagrant y WSL]].
- **Aislamiento y escalabilidad** → se retoma con contenedores y orquestación (Herramientas DevOps).
- **Scream Test ↔ análisis de dependencias** → conecta con RCA y observabilidad → [[CDC-12 · Monitorización]].

---

## 🧾 Resumen rápido

En esta clase se analizaron diferentes casos de uso de la virtualización dentro de entornos tecnológicos modernos. Se revisó cómo la virtualización permite consolidar servidores, optimizar recursos y facilitar ambientes de desarrollo y pruebas.

También se estudiaron conceptos relacionados con recuperación ante desastres, administración centralizada y compatibilidad entre sistemas operativos. Finalmente, se explicó el concepto de Scream Test como técnica para identificar dependencias y responsables de servicios dentro de una infraestructura tecnológica.