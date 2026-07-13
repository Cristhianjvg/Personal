# 🎓 Chef: Pruebas Unitarias con ChefSpec

---

## 🧠 Notas en tiempo real

| Idea clave | Desarrollo rápido |
| ---------- | ----------------- |
| Objetivo de las pruebas | Verificar que la infraestructura como código funcione correctamente antes de aplicarse. |
| Buenas prácticas | Mantener cookbooks versionados mediante Git y acompañados de pruebas automatizadas. |
| ChefSpec | Herramienta utilizada para realizar pruebas unitarias en Chef. |
| Base de ChefSpec | Está construido sobre **RSpec** (framework de testing de Ruby). |
| Pruebas unitarias | Validan recetas y recursos sin ejecutar cambios reales en el sistema operativo. |
| Infraestructura como código | Chef permite validar configuraciones igual que se prueba software tradicional. |
| Cookbook | Se trabajó con un cookbook para instalar Vim en Linux. |
| Recursos evaluados | Instalación de paquetes, creación de archivos, servicios y configuraciones. |
| Automatización | Chef puede generar automáticamente archivos iniciales de pruebas. |
| Validación | Las pruebas comprueban si una receta contiene los recursos esperados. |
| Ventaja principal | Detectar errores antes del despliegue en servidores reales. |
| Flujo básico | Crear cookbook → escribir recipe → crear pruebas unitarias → ejecutar ChefSpec. |
| Resultado esperado | Confirmar que la receta define correctamente los recursos necesarios. |

---

## ⭐ Puntos importantes

- ChefSpec permite probar recetas sin modificar el sistema real.
- Las pruebas unitarias ayudan a detectar errores tempranamente.
- Chef utiliza pruebas similares a las del desarrollo de software tradicional.
- RSpec es la base sobre la cual funciona ChefSpec.
- Los cookbooks deben mantenerse organizados y versionados.

---

## ❓ Dudas

- ¿Cómo se ejecutan pruebas ChefSpec desde consola?
- ¿Qué tipos de recursos se pueden validar?
- ¿Cómo se prueban atributos dentro de una receta?
- ¿Qué diferencias existen entre una prueba unitaria y una prueba real sobre el servidor?

---

## 🔗 Conexiones (muy importante)

- **ChefSpec (unitarias) ↔ Test Kitchen (integración)** → dos niveles de prueba del código Chef → [[HAD-06 · Chef - Pruebas de Integración con Test Kitchen]].
- **Construido sobre RSpec** → testing al estilo del desarrollo de software (probar antes de desplegar).
- **Integración con Git** → cookbooks versionados + pruebas automatizadas → cultura DevOps/CI-CD → [[HDO-01 · Ciclo DevOps]] (Ciclo DevOps).
- **IaC probada como software** → misma filosofía que validar plantillas de Terraform (`plan`) → [[HDO-06 · Terraform - infraestructura como código]] (Herramientas DevOps).
- Similar a pruebas unitarias en Java, PHP o JavaScript.

---

## 🧾 Resumen rápido (2–3 líneas)

Las pruebas unitarias en Chef permiten validar recetas y recursos mediante ChefSpec sin realizar cambios reales en el sistema. Esto ayuda a detectar errores tempranos y mejorar la confiabilidad de la infraestructura automatizada.