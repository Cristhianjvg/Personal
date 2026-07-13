# 🎓 Firewalls y VPN — aplicación en AWS

> Tema 6: Administracion de redes en Cloud

---

## 🧠 Notas en tiempo real

En esta clase se **aplicó a AWS** lo visto en las partes anteriores sobre firewalls y VPN, sin teoría nueva.

| Concepto (teoría)        | Equivalente en AWS                                                                    |
| ------------------------ | ------------------------------------------------------------------------------------- |
| Firewall / reglas        | **Security Groups** (stateful) y **Network ACLs** (stateless) por subred.              |
| DMZ / segmentación       | **VPC** con subredes **públicas** y **privadas**.                                      |
| VPN / túnel seguro       | **AWS Site-to-Site VPN** / **Client VPN** (IPSec) para conectar la red on-premise.     |
| Router / tabla de rutas  | **Route Tables** e **Internet Gateway** / **NAT Gateway**.                             |

---

## 🔹 Conclusiones

La práctica traslada los conceptos de red y seguridad a la nube: lo que on-premise se hacía con **iptables**, arquitecturas de firewall y VPN IPSec, en AWS se implementa con **Security Groups/NACLs**, **VPC** (subredes públicas/privadas) y **VPN gestionada**. Cambia la herramienta, no el principio: **segmentar**, **filtrar por puerto/IP** y **cifrar el tráfico**.

---

## ⭐ Puntos importantes

- No hay teoría nueva: es la **aplicación en AWS** de firewalls y VPN.
- **Security Group** = firewall stateful a nivel de instancia; **NACL** = stateless a nivel de subred.
- **VPC + subredes pública/privada** = equivalente a DMZ/segmentación.
- **VPN gestionada (IPSec)** conecta la red corporativa con la VPC.

---

## ❓ Dudas

- ¿Cuál es la diferencia práctica entre Security Group y Network ACL?
- ¿Cuándo se necesita un NAT Gateway frente a un Internet Gateway?

---

## 🔗 Conexiones (muy importante)

- **Teoría base** → [[SDR-07 · Firewalls y VPN]] ([[SDR-07 · Firewalls y VPN]]) y [[SDR-08 · Firewalls y VPN]] (iptables/IPSec).
- **Servicios AWS** → VPC, Security Groups, gateways → [[CDC-10 · Introducción a AWS]].
- **Segmentación / red en cloud** → capa de red y subredes → [[SDR-04 · Fundamentos de redes 2]].
- **IaC** → estas redes/reglas se definen como código → [[CDC-11 · Infraestructura como Código]] (CloudFormation), [[HDO-06 · Terraform - infraestructura como código]] (Terraform).

---

## 🧾 Resumen rápido

Clase práctica que aplica en **AWS** los firewalls y VPN estudiados: Security Groups/NACLs como firewall, VPC con subredes públicas/privadas como segmentación/DMZ y VPN IPSec gestionada. Mismo principio (segmentar, filtrar y cifrar), distinta herramienta.
