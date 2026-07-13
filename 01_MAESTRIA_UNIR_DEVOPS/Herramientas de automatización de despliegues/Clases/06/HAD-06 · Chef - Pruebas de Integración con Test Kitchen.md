# 🎓 Chef: Pruebas de Integración con Test Kitchen

---

## 🧠 Notas en tiempo real

| Idea clave              | Desarrollo rápido                                                                 |
| ----------------------- | --------------------------------------------------------------------------------- |
| Objetivo de las pruebas | Verificar que un cookbook funcione correctamente en un entorno real o simulado.   |
| Pruebas de integración  | Comprueban el comportamiento completo de la configuración aplicada en un nodo.    |
| Test Kitchen            | Herramienta principal utilizada para pruebas de integración en Chef.              |
| Función de Test Kitchen | Automatizar creación, configuración y destrucción de entornos de prueba.          |
| Validación real         | Ejecuta cookbooks sobre máquinas virtuales o contenedores reales.                 |
| Diferencia con ChefSpec | ChefSpec solo valida lógica; Test Kitchen valida resultados reales.               |
| Automatización          | Evita realizar pruebas manuales repetitivas.                                      |
| Entornos de prueba      | Puede trabajar con Docker, VirtualBox, Vagrant o plataformas cloud.               |
| Flujo básico            | Crear entorno → aplicar cookbook → verificar resultado → destruir entorno.        |
| Verificación            | Permite comprobar instalación de paquetes, servicios, archivos y configuraciones. |
| Ejemplo trabajado       | Cookbook para instalar Vim en Linux y validar su instalación real.                |
| Kitchen.yml             | Archivo principal de configuración de Test Kitchen.                               |
| Suites                  | Definen escenarios de prueba diferentes para un cookbook.                         |
| Drivers                 | Controlan el entorno donde se ejecutarán las pruebas.                             |
| Verifiers               | Herramientas encargadas de validar resultados después de ejecutar el cookbook.    |
| Beneficio principal     | Garantizar que la infraestructura funcione correctamente antes de producción.     |

---

## ⭐ Puntos importantes

- Test Kitchen ejecuta pruebas en entornos reales o virtualizados.
- Las pruebas de integración validan el resultado completo de un cookbook.
- Ayuda a automatizar pruebas y evitar errores manuales.
- Puede integrarse con Docker, Vagrant y VirtualBox.
- Es fundamental en prácticas DevOps y CI/CD.

---

## ❓ Dudas

- ¿Qué diferencias existen entre drivers y verifiers?
- ¿Cuándo conviene usar Docker o VirtualBox para las pruebas?
- ¿Cómo se crean múltiples suites de prueba?
- ¿Cómo se automatizan pruebas Test Kitchen en CI/CD?

---

## 🔗 Conexiones (muy importante)

- **Entornos de prueba: Docker, Vagrant y VirtualBox** → crear/destruir VMs de laboratorio → [[HAD-01 · Entornos de pruebas con Vagrant y WSL]].
- **Test Kitchen (integración) ↔ ChefSpec (unitarias)** → complementarias → [[HAD-05 · Chef - Pruebas Unitarias con ChefSpec]].
- **Crear → aplicar → verificar → destruir** → mismo patrón de entornos desechables que Terraform → [[HDO-06 · Terraform - infraestructura como código]] (Herramientas DevOps).
- **CI/CD** → automatizar pruebas de infraestructura → [[HDO-01 · Ciclo DevOps]] (Ciclo DevOps).
- **Verificación real ↔ inmutabilidad** → probar la imagen/servidor antes de producción → [[ASC-11 · Instalación y administración en cloud]] (Admin. de la Cloud).

---

## 🧾 Resumen rápido (2–3 líneas)

Las pruebas de integración en Chef permiten validar cookbooks en entornos reales mediante Test Kitchen. Estas pruebas verifican que las configuraciones realmente funcionen correctamente antes de desplegarse en producción.