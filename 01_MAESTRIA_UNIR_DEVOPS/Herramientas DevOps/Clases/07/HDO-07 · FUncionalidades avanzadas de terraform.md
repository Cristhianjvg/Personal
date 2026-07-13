# 🎓 FUncionalidades avanzadas de terraform

---

## 🧠 Notas en tiempo real

### 🔹 Aprovisionadores

| Idea clave              | Desarrollo rápido                                                                                                                                                                                                                                                                                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| aprovisionadores        | Los **provisioners** permiten ejecutar acciones adicionales durante la creación o destrucción de recursos.<br>Pueden copiar archivos o ejecutar scripts.<br>![[Provisioner Terraform.png]]<br><br>**local-exec**: ejecuta comandos en la máquina donde corre Terraform.<br>**remote-exec**: ejecuta comandos en una máquina remota mediante SSH o WinRM.                       |
| uso y limitaciones      | Los provisioners suelen ejecutarse durante la **creación** del recurso y, en algunos casos, durante su destrucción.<br>Terraform recomienda usarlos solo cuando sea necesario, ya que el objetivo principal es describir infraestructura declarativamente y no depender de scripts manuales.                                                                                   |
| recurso contaminado     | Si ocurre un error durante la ejecución del aprovisionador, el recurso puede quedar marcado como **tainted (contaminado)**.<br>Esto significa que Terraform considera el recurso inconsistente y normalmente propondrá recrearlo para garantizar integridad y estado correcto.                                                                                                 |
| variables               | Las variables representan ubicaciones lógicas donde almacenar y reutilizar datos.<br>Permiten leer, escribir y parametrizar configuraciones.<br><br>Componentes principales:<br>- Variables de entrada (*input variables*)<br>- Variables de salida (*outputs*)<br>- Valores locales (*locals*)<br><br>Funcionan bajo lógica clave → valor.<br>![[Variables en Terraform.png]] |
| variables de entrada    | Permiten parametrizar módulos y configuraciones.<br>Ejemplo: nombre del servidor, región cloud o tamaño de instancia.                                                                                                                                                                                                                                                          |
| variables de salida     | Los **outputs** exponen información generada por Terraform para reutilizarla o mostrarla al finalizar la ejecución.<br>Ejemplo: IP pública o ID del recurso creado.                                                                                                                                                                                                            |
| valores locales         | Los **locals** permiten definir valores internos reutilizables dentro de la configuración, mejorando legibilidad y evitando duplicación.                                                                                                                                                                                                                                       |
| 3 formas usar variables | Existen varias formas de proporcionar valores:<br>- Definirlas dentro del módulo principal o secundario.<br>- Desde archivos `.tfvars`.<br>- Desde variables de entorno (`TF_VAR_nombre`).<br>- Desde línea de comandos (CLI) mediante `-var`.                                                                                                                                 |
| tipos de variables      | Terraform soporta múltiples tipos de datos:<br><br>**string** → cadenas de texto.<br>`type = string`<br><br>**number** → números enteros o decimales.<br>`type = number`<br><br>**bool** → valores booleanos (`true/false`).<br>`type = bool`<br><br>**list** → listas ordenadas.<br>`type = list(string)`<br><br>**map** → pares clave-valor.<br>`type = map(string)`         |
| validación              | Terraform permite validar variables para evitar configuraciones inválidas.<br>Esto mejora seguridad y reduce errores en tiempo de ejecución.                                                                                                                                                                                                                                   |

### 🔹 Casos de uso

| Idea clave                 | Desarrollo rápido                                                                                                                                                                                                 |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| configuración inicial      | Ejecutar scripts o copiar archivos después de crear servidores o máquinas virtuales.                                                                                                                              |
| integración con Ansible    | Terraform puede crear infraestructura y luego activar herramientas como Ansible mediante `local-exec` o scripts externos.                                                                                        |
| bootstrap de servidores    | Instalar paquetes, crear usuarios o preparar el entorno básico de una VM recién creada.                                                                                                                           |
| parametrización reusable   | Variables permiten reutilizar módulos y desplegar múltiples entornos con distinta configuración sin duplicar código.                                                                                             |
| automatización DevOps      | Variables y outputs facilitan integración con CI/CD y pipelines automatizados.                                                                                                                                    |
| gestión de múltiples entornos | Separar configuraciones para **dev**, **testing** y **producción** usando variables y archivos `.tfvars`.                                                                                                     |

### 🔹 Conclusión

Terraform no solo crea infraestructura; también permite parametrizarla y automatizar ciertos procesos mediante variables y aprovisionadores. Sin embargo, las buenas prácticas recomiendan priorizar configuraciones declarativas y utilizar provisioners únicamente cuando aporten valor real al flujo de automatización.

---

## ⭐ Puntos importantes

- Los **provisioners** ejecutan scripts o acciones complementarias.
- `local-exec` corre localmente y `remote-exec` remotamente.
- Un error puede marcar recursos como **tainted**.
- Variables permiten reutilización y parametrización.
- Los valores pueden venir de `.tfvars`, entorno o CLI.
- Terraform recomienda minimizar dependencia de provisioners.

---

## ❓ Dudas

- ¿Cuándo conviene usar `local-exec` frente a `remote-exec`?
- ¿Por qué Terraform desaconseja abusar de provisioners?
- ¿Qué significa exactamente un recurso **tainted**?
- ¿Cuál es la diferencia entre variables de entrada y `locals`?
- ¿Qué método es mejor para manejar variables sensibles?
- ¿Cuándo usar `.tfvars` y cuándo variables de entorno?
- ¿Terraform debe configurar servidores o eso corresponde a Ansible?

---

## 🔗 Conexiones (muy importante)

- **Provisioners (`remote-exec`) usan [[SSH (SECURE SHELL)]]** → mismo acceso remoto de Admin. de la Cloud → [[ASC-03 · Administración de servidores Linux]].
- **Provisioner con Ansible** → Terraform crea, Ansible configura de forma idempotente → [[HAD-07 · Ansible - introducción e instalación]] (Ansible).
- **Recurso *tainted*** → conecta con la idea de infraestructura inmutable (recrear en vez de reparar) → [[ASC-11 · Instalación y administración en cloud]].
- **Variables/outputs/locals** → se amplían en [[HDO-08 · Terraform - infraestructura como código]] (módulos y backends).
- **Fundamentos** → [[HDO-06 · Terraform - infraestructura como código]] (Terraform base) y comparación con CloudFormation → [[CDC-11 · Infraestructura como Código]].
- **Bootstrap con scripts** → equivalente a los scripts Bash de instalación → [[ASC-05 · Automatización de instalación y configuración en Linux]] (Admin. de la Cloud).

---

## 🧾 Resumen rápido

Terraform utiliza variables y aprovisionadores para parametrizar infraestructura y ejecutar tareas complementarias. Los provisioners permiten automatización adicional, mientras que las variables mejoran reutilización, flexibilidad e integración con flujos DevOps y múltiples entornos.

![[Resumen de funcionalidades avanzadas de Terraform.png]]