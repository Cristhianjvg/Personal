# 🎓 Instalación y administración en cloud

---

## 🧠 Notas en tiempo real

### 🔹 Despliegue en la nube

|Idea clave|Desarrollo mejorado|
|---|---|
|Actualización de aplicaciones|El proceso general para actualizar una aplicación suele seguir varios pasos: primero, el desarrollador escribe o modifica el código; luego, los archivos se guardan en un sistema de control de versiones, como Git. Después, si el lenguaje o tecnología lo requiere, se compila el proyecto. Finalmente, los archivos o binarios quedan disponibles para ser ejecutados en las instancias, servidores o servicios donde funciona la aplicación.|
|Entorno tradicional|En un entorno tradicional, las aplicaciones se ejecutan normalmente sobre servidores físicos. Cada servidor suele tener un rol específico: servidor web, servidor de base de datos, servidor de archivos, servidor de aplicaciones, entre otros. Este modelo puede funcionar, pero suele ser menos flexible, más costoso de escalar y más difícil de reemplazar rápidamente ante fallos.|
|Entorno virtualizado|En los entornos virtualizados y en la nube, los servidores físicos se reemplazan por máquinas virtuales, contenedores o servicios administrados. Esto permite crear, duplicar, escalar o eliminar recursos con mayor rapidez. En la nube existen principalmente dos enfoques de despliegue: el despliegue basado en instancias y el despliegue basado en imágenes.|
|Despliegue basado en instancias|En este modelo, las instancias se crean a partir de una imagen base o imagen maestra. Luego, durante el arranque, se ejecutan scripts que configuran el rol del servidor e instalan o actualizan la aplicación. Por ejemplo, una instancia puede iniciar desde una imagen general y luego convertirse en servidor web mediante un script de configuración.|
|Actualización en despliegue basado en instancias|Una actualización en este modelo puede seguir este proceso: se genera una nueva versión del código o de los binarios, por ejemplo la versión 1.1; luego, se modifican los scripts de despliegue para que instalen o descarguen esa nueva versión. Durante un tiempo pueden convivir instancias con la versión anterior 1.0 y con la nueva versión 1.1. Esto se conoce como **rolling update** o actualización progresiva.|
|Riesgos del despliegue por instancias|Cuando dos versiones conviven durante una actualización, es necesario que ambas sean compatibles temporalmente. Si la versión 1.1 requiere cambios incompatibles en la base de datos, configuración o servicios externos, pueden aparecer errores. En esos casos puede ser necesario hacer una actualización en bloque, detener temporalmente el servicio o aplicar una estrategia de migración controlada.|
|Despliegue basado en imágenes|En este modelo se crea una nueva imagen por cada versión importante de la aplicación. La imagen contiene el sistema operativo, configuraciones, dependencias y la aplicación lista para ejecutarse. Luego se crean nuevas instancias clonando esa imagen. Cuando se lanza una nueva versión, no se modifica el servidor existente, sino que se crean nuevas instancias con la nueva imagen y se reemplazan las anteriores.|
|Ventajas del despliegue basado en imágenes|Este modelo suele ser más limpio y estable porque todas las instancias nuevas parten de una imagen previamente preparada y probada. Reduce errores por diferencias de configuración entre servidores. También facilita aplicar el principio de infraestructura inmutable, porque los servidores no se reparan manualmente, sino que se reemplazan por otros nuevos.|
|Desventajas del despliegue basado en imágenes|Crear una imagen nueva puede tomar más tiempo que modificar un script de despliegue. También requiere un proceso ordenado para construir, probar, versionar y distribuir imágenes. Sin embargo, a largo plazo ofrece mayor control y reproducibilidad.|
|Rolling update|Una **rolling update** es una actualización progresiva. No se reemplazan todos los servidores al mismo tiempo, sino por partes. Primero se actualiza un grupo de instancias; si todo funciona correctamente, se continúa con el resto. Esto reduce el riesgo de caída total del servicio.|
|Actualización en bloque|Una actualización en bloque implica detener o reemplazar todas las instancias al mismo tiempo. Puede ser necesaria cuando no es posible que convivan dos versiones de la aplicación, por ejemplo, por cambios incompatibles en la base de datos. Tiene más riesgo de interrupción del servicio.|
|Inmutabilidad de aplicaciones|La inmutabilidad consiste en evitar modificar manualmente los servidores en producción. En lugar de entrar a un servidor para corregirlo, instalar dependencias o cambiar archivos, se construye una nueva imagen o instancia y se reemplaza la anterior. Esto reduce errores humanos y diferencias entre servidores.|
|Modelo mascota y ganado|En administración de servidores se suele usar la comparación entre “mascotas” y “ganado”. En el modelo tradicional, cada servidor se trata como una mascota: tiene nombre, se cuida individualmente y se repara manualmente. En la nube, se busca tratar los servidores como ganado: todos son reemplazables, se crean automáticamente y no dependen de configuraciones únicas.|
|Servidor inmutable|Un servidor inmutable no se modifica después de ser desplegado. Si se necesita cambiar algo, se crea una nueva versión del servidor mediante una imagen o plantilla actualizada. Esto permite que todas las instancias partan del mismo punto y evita problemas derivados de configuraciones manuales.|
|Sysprep|**Sysprep** es una herramienta de Windows que permite preparar un sistema para ser clonado. Sirve para crear una imagen maestra que luego puede reutilizarse para desplegar nuevos servidores o equipos. Antes de clonar, Sysprep generaliza el sistema para evitar que las copias tengan identificadores duplicados.|
|Problema que resuelve Sysprep|Si se clona una máquina Windows sin prepararla, las copias pueden quedar con el mismo nombre de host, el mismo SID u otros identificadores internos. Esto puede causar conflictos en red, problemas de dominio o errores administrativos. Sysprep ayuda a generar identificadores únicos durante el primer arranque del sistema clonado.|
|Fases de Sysprep|El proceso general consiste en instalar el sistema operativo, configurar y actualizar el servidor, ejecutar Sysprep, apagar el servidor, crear una imagen maestra del disco y luego clonar esa imagen para desplegar nuevos servidores.|
|Instalación, configuración y actualización|Antes de ejecutar Sysprep se instala el sistema operativo, se aplican actualizaciones, se configuran servicios, se instalan parches de seguridad, se crean carpetas necesarias, se agregan aplicaciones base y se deja el servidor en el estado deseado para ser usado como plantilla.|
|Ejecución de Sysprep|Sysprep puede ejecutarse mediante interfaz gráfica o línea de comandos. Algunos modificadores comunes son: `/generalize`, que elimina identificadores específicos del equipo; `/audit`, que permite entrar en modo auditoría; `/oobe`, que prepara el sistema para el primer inicio del usuario; `/quiet`, que ejecuta sin mostrar mensajes; y `/shutdown`, que apaga el equipo al finalizar.|
|Creación de imagen maestra|Después de ejecutar Sysprep y apagar el servidor, se puede crear una imagen maestra del disco. Esta imagen puede almacenarse como plantilla de máquina virtual o como imagen base para nuevos despliegues.|
|Sysprep en la nube|Algunos proveedores cloud tienen mecanismos propios para crear imágenes, plantillas o snapshots. Aun así, Sysprep sigue siendo útil en entornos Windows porque permite preparar correctamente el sistema antes de clonarlo.|

---

## 🔹 Conclusiones

La instalación y administración en cloud cambia la forma tradicional de gestionar servidores. En lugar de depender exclusivamente de servidores físicos configurados manualmente, la nube permite trabajar con instancias, imágenes, plantillas y procesos automatizados.

El despliegue basado en instancias permite crear servidores a partir de una imagen base y configurarlos mediante scripts durante el arranque. Este modelo es flexible, pero puede generar diferencias entre servidores si los scripts no están bien controlados.

El despliegue basado en imágenes ofrece mayor estabilidad porque cada versión de la aplicación se empaqueta en una imagen previamente preparada. De esta forma, las nuevas instancias nacen con la configuración correcta y las antiguas pueden ser reemplazadas.

La idea de infraestructura inmutable es fundamental en cloud, porque reduce la necesidad de modificar servidores manualmente. Si un servidor falla o necesita cambios, se crea uno nuevo a partir de una imagen actualizada.

Sysprep es una herramienta importante en entornos Windows porque permite preparar sistemas para ser clonados sin generar conflictos de identidad, red o dominio.

---

## ❓ Dudas

* ¿Cuál es la diferencia entre un despliegue basado en instancias y uno basado en imágenes, considerando cómo se actualiza la aplicación?

* ¿Por qué el modelo de infraestructura inmutable evita muchos errores de configuración en servidores cloud?

* ¿Qué riesgos existen cuando una versión 1.0 y una versión 1.1 funcionan al mismo tiempo durante un rolling update?

* ¿Para qué se utiliza Sysprep antes de clonar un servidor Windows?

* ¿Cómo ayuda una imagen maestra a ahorrar tiempo en la instalación y configuración de nuevos servidores?

---

## ⭐ Puntos importantes

- En cloud, los servidores suelen ser virtuales, clonables y reemplazables.
- El despliegue tradicional depende más de servidores físicos y configuración manual.
- El despliegue basado en instancias usa una imagen base y scripts de configuración.
- El despliegue basado en imágenes crea una imagen completa por versión.
- El rolling update permite actualizar progresivamente sin detener todo el servicio.
- La actualización en bloque puede requerir detener el sistema.
- Dos versiones de una aplicación deben ser compatibles si conviven durante una actualización.
- La infraestructura inmutable evita modificar servidores manualmente.
- En cloud se prefiere reemplazar instancias antes que repararlas manualmente.
- Sysprep permite preparar Windows para crear imágenes maestras.
- Sysprep evita conflictos de identidad al clonar sistemas Windows.
- Una imagen maestra permite ahorrar tiempo en instalación y configuración.
- Los proveedores cloud pueden tener herramientas propias para crear imágenes o plantillas.
- La automatización mejora la estabilidad, seguridad y velocidad del despliegue.

---

## 🔗 Conexiones (muy importante)

- **Mascota vs ganado / inmutabilidad** → concepto sembrado en [[CDC-01 · DevOps]] y central en Cloud Computing → [[CDC-07 · Cloud Computing]].
- **AMI / imágenes maestras** → primera mención en [[ASC-03 · Administración de servidores Linux]]; Sysprep prepara la imagen Windows.
- **Control de versiones (Git)** → parte del ciclo de despliegue; se estudia en Herramientas DevOps.
- **Rolling update ↔ alta disponibilidad** → flotas y autoescalado (Kubernetes/AWS), enlazado con [[CDC-01 · DevOps]].
- **Infraestructura como código** → construir imágenes/instancias de forma declarativa con Terraform ([[HDO-06 · Terraform - infraestructura como código]]).
- El despliegue en cloud se relaciona con **DevOps**, porque busca automatizar el ciclo de vida de las aplicaciones.
- El control de versiones se relaciona con herramientas como **Git**, porque permite registrar y administrar cambios del código.
- El despliegue basado en imágenes se relaciona con **infraestructura inmutable**, porque los servidores se reemplazan en lugar de modificarse.
- Sysprep se relaciona con la creación de **imágenes maestras** en Windows.
- Las imágenes maestras se relacionan con plantillas de máquinas virtuales, snapshots y despliegues repetibles.
- El rolling update se relaciona con alta disponibilidad, porque permite actualizar sin detener todo el servicio.
- La actualización en bloque se relaciona con ventanas de mantenimiento, porque puede requerir detener temporalmente el sistema.
- La nube se relaciona con escalabilidad, automatización, virtualización y administración centralizada.
- El modelo “mascota vs. ganado” se relaciona con la forma moderna de administrar servidores en cloud.

---

## 🧾 Resumen rápido

En esta clase se estudió la instalación y administración de sistemas en entornos cloud. Se explicó que, a diferencia de los entornos tradicionales basados en servidores físicos, la nube permite trabajar con instancias, imágenes, plantillas y recursos virtualizados.

Existen dos enfoques principales de despliegue: el despliegue basado en instancias y el despliegue basado en imágenes. En el primero, las instancias se crean desde una imagen base y se configuran mediante scripts. En el segundo, se crea una imagen completa con el sistema operativo, dependencias y aplicación lista para ejecutarse.

También se revisó el concepto de infraestructura inmutable, que consiste en no modificar servidores manualmente, sino reemplazarlos por nuevas instancias creadas desde imágenes actualizadas.

Finalmente, se estudió Sysprep, una herramienta de Windows que permite preparar sistemas para ser clonados, evitando conflictos de identidad como nombres repetidos, SID duplicados o problemas de red. Esta herramienta es útil para crear imágenes maestras y desplegar nuevos servidores de forma más rápida y controlada.