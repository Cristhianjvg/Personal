# 🎓 DevOps

> Tema 1 · Qué es DevOps, su ciclo y sus principios

---

## 🧠 Notas en tiempo real

### 🔹 DevOps

| Idea clave          | Desarrollo rápido                                                                                                                                                                    |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| qué es              | Administración de sistemas **ágil**. Se centra en el trabajo y la **colaboración** de los equipos de **Desarrollo (Dev)** y **Operaciones (Ops)**, uniendo lo que antes eran silos. |
| ciclo               | plan → code → build → test → package → release → deploy → operate → monitor (bucle continuo).<br>![[Ciclo devops.png]]                                                              |
| principios básicos  | - Fomentar un ambiente de trabajo colaborativo.<br>- Responsabilidad de extremo a extremo (*you build it, you run it*).<br>- Mejora continua.<br>- Automatización.<br>- Prioridad a las necesidades del cliente.<br>- Aceptar el fracaso y aprender de él.<br>- Formar equipos multifuncionales. |
| metodología         | Integración continua (**CI**), entrega continua (**CD**), despliegue continuo, gestión de la configuración y **monitorización** continua.                                           |
| beneficios          | Entregas más rápidas y frecuentes, mayor calidad y estabilidad, y recuperación más ágil ante fallos.<br>![[beneficios devops.png]]                                                  |

---

## 🔹 Conclusiones

DevOps no es una herramienta, sino una **cultura y metodología** que rompe la barrera entre Desarrollo y Operaciones. Su ciclo continuo (de *plan* a *monitor*) y sus principios —colaboración, responsabilidad de extremo a extremo, automatización y mejora continua— buscan entregar valor al cliente de forma rápida, frecuente y fiable. La **automatización** y la **monitorización** son los pilares que sostienen ese ciclo.

---

## ⭐ Puntos importantes

- DevOps une los equipos de **Desarrollo** y **Operaciones** en una misma cultura.
- Su flujo es un **bucle continuo** que empieza en *plan* y termina en *monitor* (y vuelve a empezar).
- Los pilares metodológicos son **CI/CD**, gestión de la configuración y monitorización.
- La **automatización** y la **mejora continua** son principios centrales.

---

## ❓ Dudas

- ¿En qué se diferencia DevOps de las metodologías ágiles (Scrum/Kanban)?
- ¿Qué separa la *entrega continua* del *despliegue continuo*?
- ¿Cómo se mide si una organización “hace bien” DevOps? (→ DORA metrics)

---

## 🔗 Conexiones (muy importante)

- **Colaboración y equipos DevOps** → se desarrolla en [[CDC-02 · Cultura de la colaboración]] (cultura, KPIs, pipeline).
- **Dojos DevOps** → cómo se aprende y adopta esta cultura → [[CDC-03 · DevOps dojos]] ([[CDC-03 · DevOps dojos]]).
- **CI/CD y automatización** → se materializa con las herramientas de Herramientas DevOps y con IaC → [[CDC-11 · Infraestructura como Código]] (CloudFormation), [[HDO-06 · Terraform - infraestructura como código]] (Terraform/Ansible).
- **Monitorización** → cierra el ciclo DevOps → [[CDC-12 · Monitorización]] (monitorización/observabilidad) y [[CDC-13 · Visualización y Alarmas]] (visualización y alarmas).
- **Administración ágil de sistemas** → conecta con el rol moderno del administrador en [[CDC-01 · DevOps]] (Admin. de Sistemas de la Cloud).

---

## 🧾 Resumen rápido

DevOps es una cultura y metodología que integra Desarrollo y Operaciones para entregar software de forma continua. Se apoya en un ciclo (plan → … → monitor), en principios de colaboración y responsabilidad de extremo a extremo, y sobre todo en la **automatización** (CI/CD, IaC) y la **monitorización** constante.
