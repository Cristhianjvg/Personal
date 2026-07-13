# 🎓 Tema 08: Roles de Ansible

---

## 🧠 Notas en tiempo real

### 🔹 Roles

| Idea clave                                    | Desarrollo mejorado                                                                                                                                                                                                                                                                                                                                          |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Ansible Galaxy                                | **Ansible Galaxy** es un repositorio web donde los usuarios pueden publicar, compartir y descargar roles desarrollados por la comunidad. Cada rol suele incluir un enlace a su código fuente, documentación, variables disponibles y forma de uso. En un playbook, los roles permiten reutilizar configuraciones ya preparadas y organizar mejor las tareas. |
| Función de los roles                          | Los roles sirven para organizar tareas, variables, archivos, plantillas, manejadores y metadatos en una estructura ordenada. En lugar de tener un playbook largo y difícil de mantener, se puede dividir la automatización en roles especializados, por ejemplo: un rol para instalar PHP, otro para configurar Apache y otro para desplegar una aplicación. |
| Ejecución de roles en playbooks               | Cuando se usan roles dentro de un playbook, Ansible ejecuta primero las partes del rol según su estructura interna. Las tareas principales se encuentran en `tasks/main.yml`. También pueden ejecutarse handlers, cargarse variables, copiarse archivos o procesarse plantillas según lo definido en el rol.                                                 |
| Creación de un rol                            | Para crear un rol se recomienda seguir convenciones de nombres. Una forma común es usar un identificador y el nombre del rol, por ejemplo: `ansibleunir.php`. Para iniciar un rol se puede usar el comando `ansible-galaxy init`.                                                                                                                            |
| Comando para crear rol                        | Ejemplo básico: `bash<br>mkdir -p provisioning/roles<br>cd provisioning/roles<br>ansible-galaxy init ansibleunir.php<br>`Este comando crea automáticamente la estructura estándar del rol.                                                                                                                                                                   |
| Estructura de un rol                          | Un rol de Ansible tiene varias carpetas y archivos organizados. Cada carpeta cumple una función específica: tareas, variables, archivos, plantillas, manejadores y metadatos. Normalmente cada carpeta contiene un archivo llamado `main.yml`, que funciona como punto principal de entrada.                                                                 |
| Estructura                                    | Crear rol con convenciones de nombres: `<identificador>.<nombreRol>`.<br><br>```bash<br>mkdir -p provisioning/roles<br>cd provisioning/roles<br>ansible-galaxy init ansibleunir.php<br>```<br><br>![[Estructura de roles.png]]                                                                                                                               |
| README.md                                     | El archivo `README.md` describe el propósito del rol, su funcionalidad, requisitos, variables disponibles, dependencias y ejemplos de uso. Es importante para documentar el rol, especialmente si se va a compartir en Ansible Galaxy o con otros administradores.                                                                                           |
| defaults/main.yml                             | En `defaults/main.yml` se definen valores por defecto para las variables del rol. Estas variables tienen menor prioridad que otras variables definidas en el playbook o en inventarios, por lo que pueden ser sobrescritas fácilmente.                                                                                                                       |
| vars/main.yml                                 | En `vars/main.yml` también se definen variables, pero con mayor prioridad que las de `defaults`. Se usa cuando se quiere establecer valores más fijos o menos modificables.                                                                                                                                                                                  |
| files/                                        | La carpeta `files` contiene archivos que el rol necesita copiar directamente al nodo remoto. Estos archivos no se procesan como plantillas; simplemente se copian tal como están.                                                                                                                                                                            |
| handlers/main.yml                             | En `handlers/main.yml` se definen manejadores. Los handlers son tareas especiales que se ejecutan solo cuando son notificadas por otra tarea. Se usan comúnmente para reiniciar servicios después de modificar una configuración.                                                                                                                            |
| meta/main.yml                                 | En `meta/main.yml` se definen metadatos del rol. Ansible Galaxy usa este archivo para identificar información como autor, descripción, versión mínima de Ansible, plataformas compatibles, etiquetas y dependencias con otros roles.                                                                                                                         |
| tasks/main.yml                                | `tasks/main.yml` es el punto principal de entrada del rol. Allí se definen las tareas que Ansible ejecutará cuando se invoque el rol. También puede incluir otros archivos de tareas para mantener mejor organizada la lógica.                                                                                                                               |
| templates/                                    | La carpeta `templates` contiene archivos de plantilla procesados con **Jinja2**. Estas plantillas permiten sustituir variables antes de copiar el archivo al servidor remoto. Son útiles para generar archivos de configuración personalizados.                                                                                                              |
| Archivos main.yml                             | Muchas carpetas de un rol contienen un archivo `main.yml`. Este archivo actúa como punto de entrada. También se pueden crear otros archivos `.yml` y llamarlos desde `main.yml` usando mecanismos como `include_tasks` o `import_tasks`.                                                                                                                     |
| Includes dinámicos                            | Los includes dinámicos cargan tareas durante la ejecución del playbook. La sintaxis actual es: `yaml<br>include_tasks: php.yml<br>`La tarea se carga cuando Ansible llega a esa línea. Permite usar variables calculadas durante la ejecución y aplicar condiciones sobre la propia inclusión.                                                               |
| Imports estáticos                             | Los imports estáticos cargan tareas antes de iniciar la ejecución del playbook. La sintaxis es: `yaml<br>import_tasks: php.yml<br>`Se usa cuando se conoce desde el inicio qué tareas deben formar parte del playbook.                                                                                                                                       |
| Diferencia entre include_tasks e import_tasks | `include_tasks` es dinámico y se evalúa durante la ejecución. `import_tasks` es estático y se procesa antes de ejecutar el playbook. En general, `include_tasks` es útil cuando la decisión depende de variables calculadas, mientras que `import_tasks` es mejor cuando la estructura de tareas ya está definida.                                           |
| Roles envoltorio                              | Un **rol envoltorio** es un rol que encapsula o reutiliza otro rol para adaptarlo a un caso concreto. Se usa cuando un rol general es demasiado flexible o complejo y se desea simplificar su uso para una plataforma, cliente o escenario específico.                                                                                                       |
| Ejemplo de rol envoltorio                     | Un rol descargado de Ansible Galaxy puede funcionar para varias distribuciones, como Debian, Ubuntu, CentOS o Rocky Linux. Si en un proyecto solo se usará Debian, se puede crear un rol envoltorio que configure automáticamente las variables necesarias para esa plataforma.                                                                              |
| Tipos de roles                                | Existen roles más flexibles y roles más rígidos. Los roles flexibles suelen publicarse en Ansible Galaxy y buscan servir para muchos escenarios. Los roles rígidos suelen ser internos, específicos para una empresa, cliente, aplicación o caso de uso.                                                                                                     |
| Roles flexibles                               | Los roles flexibles son reutilizables y configurables. Permiten modificar muchas variables para adaptarse a distintos sistemas operativos, versiones o necesidades. Su ventaja es la reutilización, pero pueden ser más complejos de entender y configurar.                                                                                                  |
| Roles rígidos                                 | Los roles rígidos son más específicos. Se diseñan para cumplir requisitos concretos de un proyecto. Su ventaja es que son más simples de aplicar en un contexto determinado, aunque menos reutilizables en otros escenarios.                                                                                                                                 |
| Módulos de Ansible                            | Los módulos, también llamados plugins de tareas, son fragmentos de código que Ansible ejecuta para realizar acciones concretas. Pueden usarse desde la línea de comandos o dentro de tareas en un playbook. Ansible ejecuta el módulo en el nodo remoto y luego recoge los valores de retorno.                                                               |
| Ejemplos de módulos                           | Algunos módulos básicos son `apt`, `copy`, `template`, `service`, `file`, `user` y `debug`. Por ejemplo, `apt` permite instalar paquetes en sistemas Debian/Ubuntu; `copy` copia archivos; `template` procesa plantillas Jinja2; y `service` administra servicios.                                                                                           |
| Tipos de módulos                              | Ansible proporciona módulos básicos incluidos en la instalación. También existen módulos adicionales que pueden encontrarse en colecciones, extensiones o en Ansible Galaxy.                                                                                                                                                                                 |
| Rol o módulo                                  | Si se necesita organizar varias tareas para instalar, configurar y dejar funcionando un servicio, normalmente conviene crear un rol. Si se necesita interactuar con una API, una fuente externa o realizar una acción muy concreta y reutilizable, puede ser mejor crear un módulo.                                                                          |
| Cuándo crear un rol                           | Conviene crear un rol cuando hay varias tareas relacionadas: instalar paquetes, copiar archivos, configurar servicios, aplicar plantillas, reiniciar procesos y definir variables. Por ejemplo, crear un rol para instalar y configurar PHP, Apache, MySQL o una aplicación completa.                                                                        |
| Cuándo crear un módulo                        | Conviene crear un módulo cuando se necesita una acción concreta que no existe en Ansible o cuando se debe interactuar con un servicio externo, una API, una base de datos o una fuente de datos especializada. El módulo debe aceptar variables, ejecutar una acción específica y devolver un resultado.                                                     |

---

## 🔹 Conclusiones

Los roles de Ansible permiten organizar mejor la automatización y evitar playbooks extensos, repetitivos o difíciles de mantener. Gracias a los roles, las tareas, variables, archivos, plantillas y handlers pueden separarse en una estructura clara y reutilizable.

Ansible Galaxy facilita el uso de roles creados por la comunidad, aunque no siempre estos roles se ajustan exactamente a las necesidades de una empresa o proyecto. Por eso, en algunos casos conviene crear roles propios o roles envoltorio que simplifiquen la configuración.

También es importante diferenciar entre roles y módulos. Los roles organizan varias tareas relacionadas, mientras que los módulos ejecutan acciones concretas. Ambos son importantes para construir automatizaciones más ordenadas, reutilizables y mantenibles.

---

## ⭐ Puntos importantes

- Los roles permiten organizar tareas, variables, archivos, plantillas, handlers y metadatos.
    
- Ansible Galaxy es un repositorio donde se pueden compartir y descargar roles.
    
- `ansible-galaxy init` permite crear la estructura base de un rol.
    
- `tasks/main.yml` es el punto principal de entrada de las tareas del rol.
    
- `defaults/main.yml` define variables por defecto.
    
- `vars/main.yml` define variables con mayor prioridad.
    
- `files/` almacena archivos que se copian sin procesar.
    
- `templates/` almacena plantillas procesadas con Jinja2.
    
- `handlers/main.yml` define acciones que se ejecutan cuando son notificadas.
    
- `meta/main.yml` contiene metadatos y dependencias del rol.
    
- `include_tasks` carga tareas dinámicamente durante la ejecución.
    
- `import_tasks` carga tareas de forma estática antes de la ejecución.
    
- Los roles flexibles son más reutilizables, pero más complejos.
    
- Los roles rígidos son más específicos para un proyecto o cliente.
    
- Un rol envoltorio permite adaptar un rol general a un caso concreto.
    
- Los módulos ejecutan acciones específicas en los nodos remotos.
    
- Se crea un rol cuando se necesita organizar varias tareas.
    
- Se crea un módulo cuando se necesita una acción concreta o integración especial.
    

---

## ❓ Dudas

- ¿Para qué sirven los roles en Ansible y qué problema ayudan a resolver?
    
- ¿Qué diferencia existe entre `include_tasks` e `import_tasks`?
    
- ¿Cuándo conviene crear un rol propio en lugar de usar directamente uno de Ansible Galaxy?
    
- ¿Cuál es la diferencia entre un rol y un módulo en Ansible?
    
- ¿Por qué puede ser útil crear un rol envoltorio?
    

---

## 🔗 Conexiones (muy importante)

- **Roles ↔ módulos de Puppet** → misma idea de empaquetar configuración reutilizable → [[HAD-03 · Utilización de Puppet — Manifests]].
- **Ansible Galaxy ↔ Terraform Registry** → repositorios de componentes reutilizables → [[HDO-08 · Terraform - infraestructura como código]].
- **Plantillas Jinja2** → generan archivos de configuración con variables → [[HAD-13 · Variables de Ansible]].
- **Los roles ejecutan sobre el inventario** → [[HAD-08 · Ansible - Inventario]] (dónde) + roles (qué).
- **`handlers` (reiniciar servicios)** → `systemctl`/`service` de Linux → [[ASC-06 · Administración básica de sistemas operativos en Linux]] (Admin. de la Cloud).
- Los roles se relacionan con **automatización**, porque permiten ejecutar configuraciones repetibles.
    
- Ansible Galaxy se relaciona con la reutilización de código, porque permite descargar roles ya creados.
    
- Los roles se conectan con **DevOps**, porque ayudan a estandarizar despliegues y configuraciones.
    
- Las plantillas Jinja2 se relacionan con la personalización de archivos de configuración.
    
- Los handlers se relacionan con la administración de servicios, como reiniciar Apache, Nginx, PHP-FPM o MySQL.
    
- Los módulos se relacionan con acciones concretas, como instalar paquetes, copiar archivos o consultar servicios externos.
    
- Los roles envoltorio se relacionan con la simplificación de configuraciones complejas.
    
- Los roles rígidos se conectan con proyectos empresariales específicos.
    
- Los roles flexibles se conectan con herramientas reutilizables y compartidas por la comunidad.
    

---

## 🧾 Resumen rápido

Los roles de Ansible permiten organizar la automatización en una estructura ordenada y reutilizable. Un rol puede contener tareas, variables, archivos, plantillas, handlers y metadatos. Esto evita tener playbooks demasiado largos y facilita mantener configuraciones complejas.

Ansible Galaxy es un repositorio donde se pueden descargar y compartir roles. Sin embargo, no siempre un rol comunitario se adapta perfectamente a un proyecto, por lo que pueden crearse roles propios o roles envoltorio.

También se revisó la diferencia entre `include_tasks` e `import_tasks`. El primero carga tareas dinámicamente durante la ejecución, mientras que el segundo las importa de forma estática antes de ejecutar el playbook.

Finalmente, se estudió la diferencia entre roles y módulos. Los roles agrupan varias tareas relacionadas, mientras que los módulos ejecutan acciones concretas. Ambos permiten mejorar la automatización, reutilización y mantenimiento de infraestructura.