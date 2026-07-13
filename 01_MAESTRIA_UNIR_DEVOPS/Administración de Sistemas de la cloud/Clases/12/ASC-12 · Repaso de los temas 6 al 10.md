# 🎓 Repaso de los temas 6 al 10

---

## 🧠 Notas en tiempo real

## 🔹 Tema 6 — Administración de servidores Windows

### Ediciones y modos de instalación

|Idea clave|Desarrollo mejorado|
|---|---|
|Windows Server|Es el sistema operativo de Microsoft orientado a la administración de servidores, redes, usuarios, servicios, almacenamiento y recursos empresariales.|
|Edición Standard|Está dirigida a entornos físicos o con un nivel reducido de virtualización. Incluye las principales funciones de Windows Server, pero sus derechos de virtualización son más limitados que los de la edición Datacenter.|
|Edición Datacenter|Está orientada a centros de datos, infraestructuras altamente virtualizadas y entornos cloud. Incluye funciones avanzadas de virtualización, almacenamiento, redes definidas por software y protección de máquinas virtuales.|
|Diferencia principal entre Standard y Datacenter|Ambas ediciones comparten muchas funciones básicas. La principal diferencia se encuentra en los derechos de virtualización y en determinadas características avanzadas disponibles en Datacenter.|
|Desktop Experience|Modo de instalación que incluye una interfaz gráfica completa. Facilita la administración mediante ventanas, asistentes y herramientas visuales, pero consume más recursos.|
|Server Core|Instalación reducida de Windows Server, sin el escritorio gráfico tradicional. Consume menos recursos, presenta una menor superficie de ataque y requiere mayor uso de PowerShell o administración remota.|
|Nano Server|Opción extremadamente ligera de Windows Server, diseñada especialmente para cargas de trabajo concretas, contenedores y servicios administrados de forma remota. No incluye una interfaz gráfica tradicional.|
|Elección del modo de instalación|La elección depende de la carga de trabajo, los conocimientos del administrador, los recursos disponibles, la seguridad requerida y las herramientas de administración remota.|

---

### Microsoft Management Console — MMC

|Idea clave|Desarrollo mejorado|
|---|---|
|MMC|Microsoft Management Console es una estructura que permite reunir diferentes herramientas administrativas de Windows dentro de una misma consola.|
|Snap-ins|Son complementos administrativos que se agregan a MMC para gestionar componentes concretos del sistema.|
|Consola personalizada|El administrador puede crear una consola MMC personalizada que contenga únicamente las herramientas que necesita.|
|Ejemplos de snap-ins|Administración de equipos, usuarios y equipos de Active Directory, visor de eventos, servicios, certificados, directivas de grupo y administración de discos.|
|Ventaja principal|Permite centralizar múltiples herramientas administrativas y simplificar la gestión local o remota de servidores.|
|Apertura de MMC|Se puede abrir ejecutando el comando `mmc`. Desde la opción «Agregar o quitar complemento» se seleccionan los snap-ins necesarios.|

---

### RSAT

|Idea clave|Desarrollo mejorado|
|---|---|
|RSAT|Remote Server Administration Tools es un conjunto de herramientas que permite administrar servidores Windows desde otro equipo, generalmente desde una estación de trabajo con Windows.|
|Administración remota|Evita que el administrador tenga que iniciar sesión directamente en cada servidor para realizar tareas administrativas.|
|Herramientas incluidas|Puede incluir herramientas para Active Directory, DNS, DHCP, directivas de grupo, administración de servidores, Hyper-V y otros roles.|
|Ventaja|Centraliza la administración, reduce el acceso directo al servidor y mejora la seguridad operacional.|
|Requisito|El equipo administrador debe tener instaladas las herramientas correspondientes y contar con permisos suficientes sobre el servidor remoto.|

---

### Active Directory

|Idea clave|Desarrollo mejorado|
|---|---|
|Active Directory Domain Services — AD DS|Es el servicio de directorio de Microsoft que permite administrar de forma centralizada usuarios, equipos, grupos, permisos, políticas y otros recursos de una red.|
|Objetos|Son los elementos almacenados en Active Directory, como usuarios, grupos, equipos, impresoras, servidores y unidades organizativas.|
|Dominio|Es una estructura lógica que agrupa objetos y comparte una base de datos, reglas de seguridad, políticas y nombre de dominio.|
|Unidad organizativa — OU|Contenedor lógico utilizado para organizar objetos dentro de un dominio y facilitar la delegación de permisos y aplicación de directivas de grupo.|
|Árbol|Conjunto de uno o más dominios que comparten un espacio de nombres continuo y una relación jerárquica.|
|Bosque o forest|Es la estructura lógica superior de Active Directory. Puede contener uno o varios árboles de dominios que comparten esquema, catálogo global y relaciones de confianza.|
|Forest root domain|Es el primer dominio creado dentro de un bosque. Constituye la raíz inicial de la estructura de Active Directory.|
|Controlador de dominio|Servidor que contiene una copia de la base de datos de Active Directory y presta servicios de autenticación y autorización.|
|Autenticación|Proceso mediante el cual el sistema verifica la identidad de un usuario o equipo.|
|Autorización|Proceso mediante el cual se determina qué recursos puede utilizar el usuario después de ser autenticado.|

---

## 🔹 Tema 7 — Guía de estudio de PowerShell

> Este tema tiene un enfoque principalmente práctico. Lo más importante es reconocer los comandos, comprender su estructura y saber utilizarlos para realizar tareas administrativas.

### Conceptos y comandos básicos

|Idea clave|Desarrollo mejorado|
|---|---|
|PowerShell|Es una consola, un lenguaje de scripting y una plataforma de automatización desarrollada por Microsoft. Permite administrar sistemas operativos, servidores, servicios, usuarios y aplicaciones.|
|Cmdlet|Es un comando especializado de PowerShell. Normalmente utiliza la estructura `Verbo-Sustantivo`, por ejemplo: `Get-Service`, `New-Item` o `Stop-Process`.|
|Estructura Verbo-Sustantivo|El verbo indica la acción y el sustantivo señala el elemento sobre el cual se realiza. Por ejemplo, en `Get-Process`, `Get` significa obtener y `Process` representa los procesos.|
|`Get-Command`|Muestra los comandos, funciones, alias y scripts disponibles en PowerShell.|
|`Get-Help`|Muestra ayuda e información sobre un comando. Puede incluir su sintaxis, parámetros y ejemplos.|
|Ejemplo de ayuda|`Get-Help Get-Service -Examples` muestra ejemplos de utilización del comando `Get-Service`.|
|`Update-Help`|Descarga o actualiza los archivos de ayuda de PowerShell, cuando el sistema dispone de acceso y permisos para hacerlo.|
|`Get-Member`|Muestra las propiedades y métodos disponibles en los objetos que genera un comando.|
|Ejemplo de `Get-Member`|`Get-Process \| Get-Member` permite conocer las propiedades y métodos de los objetos correspondientes a los procesos.|
|Alias|Nombre alternativo y generalmente más corto para ejecutar un comando de PowerShell.|
|`Get-Alias`|Muestra los alias existentes y el comando al que corresponde cada uno.|
|`New-Alias`|Permite crear un nuevo alias para un comando durante la sesión.|
|Recomendación sobre alias|Los alias son útiles al trabajar directamente en la consola, pero en scripts es preferible utilizar los nombres completos de los cmdlets para mejorar la claridad.|

---

### Política de ejecución

|Política|Descripción|
|---|---|
|`Restricted`|Impide la ejecución de scripts. Permite utilizar comandos individuales en la consola.|
|`AllSigned`|Permite ejecutar únicamente scripts firmados digitalmente por un editor de confianza.|
|`RemoteSigned`|Exige firma digital para los scripts descargados de Internet, pero permite ejecutar scripts locales sin firma.|
|`Unrestricted`|Permite ejecutar scripts, aunque puede mostrar advertencias para archivos descargados de Internet.|
|`Bypass`|No bloquea scripts ni muestra advertencias relacionadas con la política de ejecución. Debe utilizarse con precaución.|
|`Undefined`|Indica que no existe una política definida expresamente para un ámbito determinado.|

Comandos relacionados:

```powershell
Get-ExecutionPolicy
Get-ExecutionPolicy -List
Set-ExecutionPolicy RemoteSigned
```

La política de ejecución ayuda a controlar la utilización de scripts, pero no debe considerarse por sí sola como una barrera completa de seguridad.

---

### Ámbitos de ejecución

|Ámbito|Descripción|
|---|---|
|`MachinePolicy`|Política definida para todo el equipo mediante una directiva de grupo.|
|`UserPolicy`|Política definida para el usuario mediante una directiva de grupo.|
|`Process`|Se aplica únicamente a la sesión actual de PowerShell.|
|`CurrentUser`|Se aplica solamente al usuario actual.|
|`LocalMachine`|Se aplica a todos los usuarios del equipo.|

---

### Scripts y dot sourcing

|Idea clave|Desarrollo mejorado|
|---|---|
|Script de PowerShell|Archivo con extensión `.ps1` que contiene comandos, variables, funciones y estructuras de control.|
|Ejecución normal|Cuando se ejecuta un script normalmente, sus variables y funciones se crean dentro del ámbito propio del script.|
|Dot sourcing|Permite ejecutar un script dentro del ámbito actual, haciendo que sus funciones y variables permanezcan disponibles después de ejecutarlo.|
|Sintaxis|Se coloca un punto, un espacio y luego la ruta del archivo.|

Ejemplo:

```powershell
. .\Funciones.ps1
```

---

### Variables, expresiones y estructuras

|Idea clave|Desarrollo mejorado|
|---|---|
|Variables|Se identifican con el símbolo `$` y permiten almacenar valores u objetos. Ejemplo: `$nombre = "Servidor01"`.|
|Comentarios de una línea|Se escriben utilizando `#`.|
|Comentarios de varias líneas|Se escriben entre `<#` y `#>`.|
|Funciones|Agrupan instrucciones reutilizables dentro de un nombre determinado.|
|Condicional `if`|Ejecuta instrucciones cuando una condición es verdadera.|
|`if-elseif-else`|Permite evaluar varias condiciones y establecer una acción alternativa.|
|Bucle `for`|Repite instrucciones mientras se cumpla una condición basada normalmente en un contador.|
|Bucle `foreach`|Recorre cada elemento de una colección.|
|Bucle `while`|Repite instrucciones mientras una condición sea verdadera.|
|Operadores de comparación|PowerShell utiliza operadores como `-eq`, `-ne`, `-gt`, `-ge`, `-lt` y `-le`.|

Ejemplo:

```powershell
$memoria = 85

if ($memoria -gt 80) {
    Write-Output "Uso elevado de memoria"
} else {
    Write-Output "Uso normal"
}
```

---

### Tuberías o pipelines

|Idea clave|Desarrollo mejorado|
|---|---|
|Pipeline|Permite enviar los objetos generados por un comando hacia otro comando mediante el símbolo `|
|Trabajo con objetos|PowerShell no transmite únicamente texto. La tubería transmite objetos con propiedades y métodos.|
|`Where-Object`|Filtra objetos según una condición.|
|`Sort-Object`|Ordena objetos según una o varias propiedades.|
|`Select-Object`|Selecciona determinadas propiedades o una cantidad específica de objetos.|
|`ForEach-Object`|Ejecuta una acción sobre cada objeto recibido mediante la tubería.|
|`Measure-Object`|Calcula cantidades, sumas, promedios, máximos o mínimos.|

Ejemplos:

```powershell
Get-Service |
    Where-Object Status -eq "Running"
```

```powershell
Get-Process |
    Sort-Object CPU -Descending |
    Select-Object -First 10 Name, CPU
```

```powershell
Get-ChildItem |
    Select-Object Name, Length, LastWriteTime
```

---

### Comandos prácticos que conviene reconocer

|Comando|Función|
|---|---|
|`Get-Service`|Muestra los servicios del sistema.|
|`Start-Service`|Inicia un servicio.|
|`Stop-Service`|Detiene un servicio.|
|`Restart-Service`|Reinicia un servicio.|
|`Get-Process`|Muestra los procesos en ejecución.|
|`Stop-Process`|Finaliza un proceso.|
|`Get-ChildItem`|Muestra archivos, directorios u otros elementos de una ubicación.|
|`Set-Location`|Cambia la ubicación actual.|
|`New-Item`|Crea archivos, directorios u otros elementos.|
|`Remove-Item`|Elimina elementos.|
|`Copy-Item`|Copia archivos o directorios.|
|`Move-Item`|Mueve elementos.|
|`Get-Content`|Lee el contenido de un archivo.|
|`Set-Content`|Reemplaza el contenido de un archivo.|
|`Add-Content`|Agrega contenido a un archivo.|
|`Get-ComputerInfo`|Muestra información general del equipo.|
|`Get-WinEvent`|Consulta registros del visor de eventos.|
|`Get-NetIPAddress`|Muestra las direcciones IP del equipo.|
|`Test-Connection`|Comprueba la conectividad con otro equipo.|

---

## 🔹 Tema 8 — Automatización de la instalación y configuración en Windows

### Instalación automatizada de Active Directory

|Idea clave|Desarrollo mejorado|
|---|---|
|Automatización|Permite instalar roles, configurar características, crear objetos y aplicar ajustes mediante scripts, reduciendo las tareas manuales y los errores humanos.|
|Instalación de roles|PowerShell permite instalar roles y características utilizando `Install-WindowsFeature`.|
|Active Directory Domain Services|Antes de crear un dominio es necesario instalar el rol de servicios de dominio de Active Directory.|
|Creación del bosque|Después de instalar el rol, puede crearse un nuevo bosque mediante los comandos correspondientes del módulo AD DS Deployment.|
|Configuración del firewall|Deben habilitarse las reglas necesarias para que los equipos puedan comunicarse con servicios como DNS, Active Directory y administración remota.|
|ADSI|Active Directory Service Interfaces permite acceder y manipular objetos de servicios de directorio mediante interfaces de programación.|
|Módulo Active Directory|Proporciona cmdlets para administrar usuarios, grupos, equipos, unidades organizativas y otros objetos de Active Directory.|

Ejemplo simplificado de instalación del rol:

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

Ejemplo de creación de un bosque:

```powershell
Install-ADDSForest `
    -DomainName "empresa.local" `
    -InstallDNS
```

Antes de ejecutar estos comandos deben definirse correctamente la configuración de red, el nombre del servidor, el dominio y las credenciales administrativas.

---

### Trabajos en segundo plano

|Comando|Función|
|---|---|
|`Start-Job`|Inicia una tarea en segundo plano.|
|`Get-Job`|Muestra los trabajos existentes y su estado.|
|`Wait-Job`|Espera a que finalice uno o varios trabajos.|
|`Receive-Job`|Obtiene los resultados producidos por un trabajo.|
|`Stop-Job`|Detiene un trabajo.|
|`Remove-Job`|Elimina un trabajo de la sesión.|

Ejemplo:

```powershell
$trabajo = Start-Job {
    Get-Service
}

Wait-Job $trabajo
Receive-Job $trabajo
Remove-Job $trabajo
```

Los jobs son útiles cuando una tarea puede tardar mucho tiempo y no se desea bloquear la consola principal.

---

### Creación automatizada de usuarios y grupos

|Idea clave|Desarrollo mejorado|
|---|---|
|Creación masiva de usuarios|PowerShell permite crear varios usuarios mediante bucles, listas o archivos CSV.|
|Creación de grupos|Los grupos pueden generarse automáticamente y clasificarse según departamentos, cargos o niveles de acceso.|
|Bucle de usuarios|Se recorre una colección de datos y se crea un usuario por cada elemento.|
|Bucle de grupos|Puede utilizarse un bucle para crear los grupos y otro para incorporar usuarios a cada grupo.|
|Verificación previa|Antes de crear un objeto se debe comprobar si ya existe para evitar errores o duplicados.|
|Validación del directorio|Después de ejecutar el script debe comprobarse la existencia de las unidades organizativas, usuarios y grupos creados.|
|Archivo CSV|Facilita la creación masiva de usuarios al almacenar nombres, apellidos, cuentas, departamentos y otros datos en una tabla.|

Ejemplo de importación:

```powershell
$usuarios = Import-Csv ".\usuarios.csv"

foreach ($usuario in $usuarios) {
    New-ADUser `
        -Name $usuario.Nombre `
        -SamAccountName $usuario.Cuenta `
        -Enabled $true `
        -AccountPassword (
            ConvertTo-SecureString $usuario.Clave -AsPlainText -Force
        )
}
```

Comprobación de existencia:

```powershell
$existe = Get-ADUser `
    -Filter "SamAccountName -eq 'jperez'" `
    -ErrorAction SilentlyContinue

if (-not $existe) {
    Write-Output "El usuario puede ser creado"
}
```

---

### Flujo recomendado de automatización

1. Comprobar que el script se ejecuta con privilegios administrativos.
    
2. Validar el nombre del servidor y la configuración de red.
    
3. Configurar una dirección IP adecuada.
    
4. Comprobar la conectividad.
    
5. Instalar los roles y características.
    
6. Configurar el firewall.
    
7. Crear el bosque o incorporar el servidor al dominio.
    
8. Crear las unidades organizativas.
    
9. Crear los grupos.
    
10. Crear los usuarios.
    
11. Incorporar los usuarios a sus grupos.
    
12. Verificar todos los objetos creados.
    
13. Registrar los resultados y errores de la ejecución.
    

---

## 🔹 Tema 9 — Administración básica del sistema operativo Windows, parte 1

### Directivas de grupo

|Idea clave|Desarrollo mejorado|
|---|---|
|Directiva de grupo|Es un mecanismo de Windows que permite configurar y controlar de forma centralizada usuarios y equipos.|
|GPO|Group Policy Object es el objeto que contiene las configuraciones de una directiva de grupo.|
|Uso de las GPO|Permiten aplicar configuraciones de seguridad, restricciones, scripts, instalación de software, ajustes del sistema y configuraciones administrativas.|
|Configuración del equipo|Se aplica al equipo, independientemente del usuario que inicie sesión.|
|Configuración del usuario|Se aplica al usuario, independientemente del equipo en el que inicie sesión dentro del ámbito correspondiente.|
|Plantillas administrativas|Contienen configuraciones basadas principalmente en el Registro de Windows y permiten controlar numerosos elementos del sistema y de las aplicaciones.|
|Estado `Enabled`|La configuración se encuentra habilitada y aplica el comportamiento indicado por la directiva.|
|Estado `Disabled`|La configuración se encuentra expresamente deshabilitada.|
|Estado `Not Configured`|La GPO no define esa configuración, por lo que puede ser determinada por otra directiva o por la configuración local.|

---

### Secciones principales de una GPO

|Sección|Contenido|
|---|---|
|Configuración de software|Permite distribuir, instalar o administrar determinados programas.|
|Configuración de Windows|Incluye configuraciones de seguridad, scripts, red, impresoras, inicio, apagado y otros componentes.|
|Plantillas administrativas|Contienen configuraciones para componentes de Windows, panel de control, escritorio, menú Inicio, red y aplicaciones.|
|Preferencias|Permiten establecer valores recomendados o configuraciones que, en determinados casos, el usuario puede modificar posteriormente.|

---

### Ámbitos de aplicación

Las directivas pueden aplicarse en distintos niveles:

1. **Local:** se configura directamente en un equipo.
    
2. **Sitio:** se aplica a los objetos vinculados con un sitio de Active Directory.
    
3. **Dominio:** se aplica a los usuarios y equipos del dominio.
    
4. **Unidad organizativa:** se aplica a los objetos que se encuentran dentro de una OU.
    

El orden general se recuerda mediante las siglas **LSDOU**:

```text
Local → Site → Domain → Organizational Unit
```

Las directivas aplicadas posteriormente pueden sobrescribir configuraciones incompatibles establecidas anteriormente. Sin embargo, existen mecanismos que pueden alterar este comportamiento, como la exigencia forzada de una GPO o el bloqueo de herencia.

---

### Herencia y precedencia

|Idea clave|Desarrollo mejorado|
|---|---|
|Herencia|Las unidades organizativas reciben normalmente las GPO vinculadas a sus niveles superiores.|
|Precedencia|Cuando existen configuraciones contradictorias, suele prevalecer la configuración con mayor prioridad o aplicada en el nivel más cercano al objeto.|
|Orden de vínculos|Cuando varias GPO están vinculadas al mismo contenedor, su orden ayuda a determinar cuál tiene mayor precedencia.|
|Block Inheritance|Permite impedir que determinadas GPO de niveles superiores se hereden hacia un contenedor inferior.|
|Enforced|Fuerza la aplicación de una GPO y evita que sus configuraciones sean reemplazadas por GPO vinculadas en niveles inferiores.|
|Filtrado de seguridad|Permite determinar qué usuarios, grupos o equipos reciben una GPO.|
|Filtros WMI|Permiten aplicar una GPO únicamente cuando el equipo cumple ciertas condiciones, como una versión específica del sistema operativo.|

---

### Herramientas relacionadas con GPO

|Herramienta o comando|Función|
|---|---|
|`gpmc.msc`|Abre la consola de administración de directivas de grupo.|
|`gpedit.msc`|Abre el editor de directivas de grupo local.|
|`gpupdate /force`|Fuerza la actualización de las directivas aplicadas.|
|`gpresult /r`|Muestra un resumen de las directivas aplicadas al usuario y al equipo.|
|`gpresult /h informe.html`|Genera un informe HTML con información detallada sobre las directivas aplicadas.|
|Resultant Set of Policy|Permite analizar el conjunto resultante de políticas y detectar qué configuraciones se aplicaron finalmente.|

---

## 🔹 Tema 9 — Administración básica del sistema operativo Windows, parte 2

### PowerShell Remoting

|Idea clave|Desarrollo mejorado|
|---|---|
|PowerShell Remoting|Permite ejecutar comandos y administrar equipos Windows de manera remota mediante PowerShell.|
|WinRM|Windows Remote Management es el servicio utilizado habitualmente para establecer la comunicación remota.|
|Preparación del servidor remoto|Debe habilitarse la administración remota, configurarse el servicio, el firewall y los permisos correspondientes.|
|Conexión al servidor|Puede realizarse mediante una sesión interactiva o ejecutando comandos específicos en el equipo remoto.|
|Seguridad|Se deben utilizar credenciales adecuadas, conexiones de confianza y una configuración segura de red.|

#### Pasos principales

1. Preparar el servidor remoto.
    
2. Habilitar PowerShell Remoting.
    
3. Comprobar el servicio WinRM.
    
4. Verificar las reglas del firewall.
    
5. Comprobar la conectividad.
    
6. Autenticarse con una cuenta autorizada.
    
7. Crear una sesión o ejecutar el comando remoto.
    
8. Cerrar la sesión cuando termine la administración.
    

Comandos importantes:

```powershell
Enable-PSRemoting -Force
```

```powershell
Test-WSMan Servidor01
```

```powershell
Enter-PSSession -ComputerName Servidor01
```

```powershell
Invoke-Command `
    -ComputerName Servidor01 `
    -ScriptBlock {
        Get-Service
    }
```

```powershell
$sesion = New-PSSession -ComputerName Servidor01
Enter-PSSession $sesion
Exit-PSSession
Remove-PSSession $sesion
```

Diferencia principal:

- `Enter-PSSession` abre una sesión interactiva con un equipo remoto.
    
- `Invoke-Command` ejecuta comandos o bloques de instrucciones en uno o varios equipos.
    
- `New-PSSession` crea una sesión persistente que puede reutilizarse.
    

---

### Herramientas del sistema Windows

> Para el examen es importante saber nombrar cada herramienta y explicar brevemente para qué sirve.

|Herramienta|Función principal|
|---|---|
|Visor de eventos|Permite consultar registros de aplicaciones, seguridad, sistema, instalaciones y otros componentes. Es útil para diagnosticar errores e incidentes.|
|Administrador de tareas|Muestra procesos, rendimiento, usuarios, aplicaciones de inicio y servicios. También permite finalizar procesos y revisar el consumo de recursos.|
|Programador de tareas|Permite ejecutar programas, comandos o scripts automáticamente según una hora, evento o condición determinada.|
|Monitor de rendimiento|Permite recopilar y visualizar contadores relacionados con CPU, memoria, disco, red y otros componentes.|
|Monitor de recursos|Muestra información detallada sobre el uso de CPU, memoria, disco y red por cada proceso.|
|Administración de equipos|Consola que reúne herramientas como visor de eventos, usuarios locales, administración de discos, servicios y dispositivos.|
|Información del sistema|Muestra información detallada sobre hardware, componentes, controladores y configuración del sistema.|
|Servicios|Permite iniciar, detener, reiniciar y configurar los servicios de Windows.|
|Administración de discos|Permite crear, eliminar, formatear y administrar particiones y volúmenes.|
|Administrador de dispositivos|Permite consultar y administrar dispositivos, controladores y posibles errores de hardware.|
|Registro de Windows|Base de datos jerárquica donde se almacenan configuraciones del sistema operativo, usuarios y aplicaciones. Debe modificarse con precaución.|

---

### Sysinternals

Sysinternals es un conjunto de herramientas avanzadas de Microsoft para administrar, analizar y diagnosticar sistemas Windows.

|Herramienta|Función principal|
|---|---|
|PsExec|Permite ejecutar procesos o comandos en equipos locales o remotos.|
|Process Explorer|Muestra información avanzada sobre procesos, subprocesos, archivos, DLL y relaciones entre procesos.|
|BgInfo|Muestra información del sistema directamente sobre el fondo del escritorio, como nombre del equipo, dirección IP, sistema operativo y memoria.|
|TCPView|Muestra conexiones TCP y UDP, puertos locales y remotos, estado de conexiones y procesos responsables.|
|Autoruns|Muestra programas, servicios, controladores y componentes configurados para iniciarse automáticamente.|
|Process Monitor|Captura en tiempo real la actividad del sistema de archivos, Registro, procesos y subprocesos.|
|PsList|Muestra información sobre procesos locales o remotos.|
|PsKill|Permite finalizar procesos locales o remotos.|

---

## 🔹 Tema 10 — Instalación y administración en cloud

### Virtualización y enfoques de despliegue

|Idea clave|Desarrollo mejorado|
|---|---|
|Virtualización|Permite crear recursos virtuales, como servidores, redes, discos y sistemas operativos, sobre infraestructura física.|
|Máquina virtual|Entorno aislado que ejecuta un sistema operativo utilizando recursos virtualizados.|
|Instancia cloud|Máquina virtual creada y ejecutada dentro de un proveedor de servicios en la nube.|
|Despliegue basado en instancias|Consiste en crear una máquina virtual y posteriormente instalar, actualizar y configurar la aplicación dentro de ella.|
|Despliegue basado en imágenes|Consiste en crear una imagen previamente configurada y utilizarla para generar nuevas instancias idénticas.|
|Imagen de máquina|Plantilla que contiene un sistema operativo, configuraciones, aplicaciones y otros componentes necesarios para crear instancias.|
|Ventaja del despliegue por imágenes|Permite obtener entornos más uniformes, rápidos, predecibles y repetibles.|
|Riesgo del despliegue manual|Las instancias pueden terminar con configuraciones diferentes debido a cambios manuales, instalaciones parciales o actualizaciones no controladas.|

---

### Despliegue basado en instancias

|Característica|Desarrollo|
|---|---|
|Creación|Se crea una máquina virtual a partir de una imagen base del proveedor.|
|Configuración|La aplicación y sus dependencias se instalan directamente en la instancia.|
|Actualización|Los cambios se aplican sobre la misma máquina virtual.|
|Versiones|Pueden existir diferencias de versión entre servidores si las actualizaciones no se controlan correctamente.|
|Ventaja|Puede resultar sencillo para entornos pequeños o para tareas iniciales.|
|Desventaja|Favorece cambios manuales, inconsistencias y configuraciones difíciles de reproducir.|
|Riesgo|La instancia puede convertirse en un servidor único difícil de reemplazar, conocido informalmente como servidor mascota.|

---

### Despliegue basado en imágenes

|Característica|Desarrollo|
|---|---|
|Creación|Se prepara una instancia base con el sistema operativo, las dependencias y la aplicación.|
|Generación de imagen|Una vez comprobado el funcionamiento, se crea una imagen reutilizable.|
|Despliegue|Las nuevas instancias se crean directamente desde la imagen validada.|
|Actualización|En lugar de modificar las instancias existentes, se genera una nueva versión de la imagen.|
|Estabilidad|Todas las instancias creadas desde la misma imagen mantienen una configuración uniforme.|
|Escalabilidad|Facilita la creación rápida de varias instancias idénticas.|
|Recuperación|Una instancia defectuosa puede eliminarse y reemplazarse por otra creada desde una imagen estable.|
|Versionamiento|Las imágenes pueden conservarse por versiones para facilitar despliegues, pruebas y recuperación.|

---

### Inmutabilidad de la aplicación

|Idea clave|Desarrollo mejorado|
|---|---|
|Infraestructura inmutable|Modelo en el que los servidores desplegados no se modifican manualmente después de su creación.|
|Actualizaciones|Para actualizar la aplicación se crea una nueva imagen y se reemplazan las instancias antiguas.|
|Consistencia|Reduce las diferencias entre servidores y evita configuraciones no documentadas.|
|Recuperación|Facilita volver a una versión anterior mediante una imagen previamente validada.|
|Automatización|Se relaciona con pipelines de integración y despliegue continuo, infraestructura como código y escalado automático.|
|Beneficio|Mejora la reproducibilidad, la estabilidad y la seguridad de los despliegues.|
|Datos persistentes|La información importante no debe almacenarse únicamente dentro de la instancia, sino en bases de datos, discos persistentes o servicios externos.|

---

### Sysprep

|Idea clave|Desarrollo mejorado|
|---|---|
|Sysprep|System Preparation Tool es una herramienta de Microsoft utilizada para preparar una instalación de Windows antes de capturarla y utilizarla como imagen maestra.|
|Objetivo|Elimina o generaliza información específica del equipo para que la imagen pueda utilizarse en otros equipos o máquinas virtuales.|
|Imagen maestra|Instalación de Windows preparada, configurada y validada que sirve como base para crear nuevas máquinas.|
|Generalización|Elimina información única de la instalación, permitiendo reutilizar la imagen de manera segura.|
|OOBE|Out-of-Box Experience muestra el proceso inicial de configuración cuando se inicia una máquina creada desde la imagen.|
|Apagado|Después de preparar el sistema, Sysprep puede apagar la máquina para permitir la captura de la imagen.|
|Reinicio|También puede reiniciar el sistema después del proceso, aunque para capturar imágenes suele utilizarse el apagado.|

Comando representativo:

```powershell
sysprep.exe /generalize /oobe /shutdown /quiet
```

|Parámetro|Función|
|---|---|
|`/generalize`|Elimina información específica de la instalación y prepara el sistema para ser duplicado.|
|`/oobe`|Configura el siguiente inicio para mostrar la experiencia inicial de Windows.|
|`/shutdown`|Apaga el equipo cuando finaliza el proceso.|
|`/reboot`|Reinicia el equipo después de completar el proceso.|
|`/quiet`|Ejecuta Sysprep sin mostrar una interfaz interactiva.|
|`/unattend`|Permite utilizar un archivo de respuestas para automatizar la configuración.|

---

### Fases de configuración de Windows

|Fase|Descripción|
|---|---|
|`windowsPE`|Se utiliza durante el entorno de preinstalación de Windows para preparar discos, particiones e instalación.|
|`offlineServicing`|Permite aplicar actualizaciones, controladores y paquetes a una imagen sin iniciar completamente el sistema operativo.|
|`generalize`|Elimina información específica del equipo y prepara la imagen para su reutilización.|
|`specialize`|Aplica configuraciones específicas a la nueva instancia, como nombre del equipo, red, dominio y otros parámetros.|
|`auditSystem`|Aplica configuraciones durante el modo de auditoría antes de que un usuario inicie sesión.|
|`auditUser`|Ejecuta configuraciones durante el modo de auditoría después de iniciar sesión.|
|`oobeSystem`|Aplica configuraciones durante la experiencia inicial del usuario.|

La fase **generalize** es especialmente importante porque permite convertir una instalación configurada en una imagen reutilizable.

---

### Creación de imágenes en AWS

|Elemento|Desarrollo mejorado|
|---|---|
|EC2|Servicio de AWS utilizado para crear y administrar máquinas virtuales en la nube.|
|AMI|Amazon Machine Image es una imagen que contiene la información necesaria para crear una instancia EC2.|
|Creación|Se configura una instancia base, se valida su funcionamiento y posteriormente se genera una AMI.|
|Lanzamiento|Las nuevas instancias pueden crearse utilizando la AMI personalizada.|
|Versionamiento|Se pueden conservar varias AMI para representar diferentes versiones de la aplicación.|
|Auto Scaling|Las AMI pueden utilizarse dentro de plantillas de lanzamiento para crear instancias automáticamente.|

Flujo general:

1. Crear una instancia EC2.
    
2. Instalar actualizaciones y dependencias.
    
3. Configurar la aplicación.
    
4. Limpiar archivos temporales y datos sensibles.
    
5. Ejecutar Sysprep cuando corresponda.
    
6. Apagar o preparar la instancia.
    
7. Crear la AMI.
    
8. Lanzar una nueva instancia desde la AMI.
    
9. Comprobar que funciona correctamente.
    

---

### Creación de imágenes en Azure

|Elemento|Desarrollo mejorado|
|---|---|
|Azure Virtual Machines|Servicio utilizado para crear y administrar máquinas virtuales en Microsoft Azure.|
|Imagen administrada|Recurso que permite conservar una copia preparada de una máquina virtual para crear otras instancias.|
|Azure Compute Gallery|Servicio que permite almacenar, versionar y distribuir imágenes entre regiones y suscripciones.|
|Preparación|La máquina virtual debe configurarse, validarse y generalizarse antes de crear la imagen reutilizable.|
|Versionamiento|La galería permite conservar diferentes versiones de una misma definición de imagen.|
|Escalado|Las imágenes pueden utilizarse para crear varias máquinas virtuales o conjuntos de escalado.|

Flujo general:

1. Crear una máquina virtual.
    
2. Instalar el sistema y la aplicación.
    
3. Realizar las configuraciones necesarias.
    
4. Eliminar archivos temporales y credenciales.
    
5. Ejecutar Sysprep con generalización.
    
6. Detener o desasignar la máquina.
    
7. Crear la imagen.
    
8. Publicarla en una galería, cuando sea necesario.
    
9. Crear nuevas máquinas desde la imagen.
    
10. Verificar el correcto funcionamiento.
    

---

## 🔹 Conclusiones

La administración de Windows Server comprende la instalación del sistema, la selección de la edición adecuada, la administración de roles y el control centralizado de usuarios, equipos y políticas mediante Active Directory.

PowerShell constituye una herramienta esencial para la administración moderna de Windows. Aunque es necesario conocer sus conceptos fundamentales, su aprendizaje debe centrarse principalmente en la práctica: ejecutar comandos, utilizar tuberías, crear scripts y automatizar tareas.

La automatización permite instalar roles, configurar servicios y crear usuarios o grupos de forma rápida y repetible. Para que un script sea confiable debe validar previamente el entorno, comprobar si los objetos existen y verificar los resultados después de la ejecución.

Las directivas de grupo permiten administrar configuraciones de usuarios y equipos desde un punto central. Para aplicarlas correctamente es necesario comprender su ámbito, herencia, precedencia, filtrado y orden de aplicación.

PowerShell Remoting y las herramientas de Windows permiten administrar y diagnosticar equipos sin necesidad de acceder físicamente a cada servidor. Las herramientas Sysinternals amplían estas capacidades mediante funciones avanzadas de análisis.

En entornos cloud, el despliegue basado en imágenes ofrece mayor consistencia que la configuración manual de cada instancia. Sysprep permite preparar una instalación de Windows para crear imágenes maestras reutilizables en plataformas como AWS y Azure.

---

## ❓ Dudas

### Tema 6

- ¿Cuál es la principal diferencia entre Windows Server Standard y Datacenter?
    
- ¿Qué diferencias existen entre Desktop Experience y Server Core?
    
- ¿Qué es MMC y para qué se utilizan los snap-ins?
    
- ¿Qué significa RSAT y cuál es su utilidad?
    
- ¿Qué es un dominio de Active Directory?
    
- ¿Cuál es la diferencia entre dominio, árbol y bosque?
    
- ¿Qué es el forest root domain?
    
- ¿Qué función cumple un controlador de dominio?
    
- ¿Qué diferencia existe entre autenticación y autorización?
    

### Tema 7

- ¿Qué es PowerShell?
    
- ¿Qué es un cmdlet?
    
- ¿Cuál es la estructura habitual del nombre de un cmdlet?
    
- ¿Para qué se utiliza `Get-Help`?
    
- ¿Qué información muestra `Get-Member`?
    
- ¿Qué es un alias?
    
- ¿Cuál es la función de `Get-Alias`?
    
- ¿Qué diferencias existen entre `Restricted`, `AllSigned` y `RemoteSigned`?
    
- ¿Qué es el dot sourcing?
    
- ¿Qué función cumple una tubería?
    
- ¿Para qué se utilizan `Where-Object`, `Sort-Object` y `Select-Object`?
    
- ¿Qué operadores se utilizan para comparar valores en PowerShell?
    

### Tema 8

- ¿Qué ventajas ofrece automatizar la instalación de roles?
    
- ¿Qué comando permite instalar características de Windows Server?
    
- ¿Qué es ADSI?
    
- ¿Para qué se utilizan los jobs de PowerShell?
    
- ¿Qué diferencias existen entre `Wait-Job` y `Receive-Job`?
    
- ¿Cómo se pueden crear usuarios de Active Directory en forma masiva?
    
- ¿Por qué debe comprobarse si un usuario o grupo ya existe?
    
- ¿Qué ventajas ofrece utilizar un archivo CSV?
    

### Tema 9

- ¿Qué es una GPO?
    
- ¿Cuál es la diferencia entre configuración de equipo y configuración de usuario?
    
- ¿Qué significan `Enabled`, `Disabled` y `Not Configured`?
    
- ¿Cuál es el orden general LSDOU?
    
- ¿Qué es la herencia de directivas?
    
- ¿Qué función cumple `Block Inheritance`?
    
- ¿Qué efecto produce marcar una GPO como `Enforced`?
    
- ¿Para qué se utiliza `gpupdate /force`?
    
- ¿Qué información muestra `gpresult`?
    
- ¿Qué es PowerShell Remoting?
    
- ¿Qué servicio permite normalmente la comunicación remota?
    
- ¿Cuál es la diferencia entre `Enter-PSSession` e `Invoke-Command`?
    
- ¿Para qué sirve el visor de eventos?
    
- ¿Qué función cumple el programador de tareas?
    
- ¿Qué herramientas pertenecen a Sysinternals?
    
- ¿Para qué se utilizan Process Explorer y TCPView?
    

### Tema 10

- ¿Cuál es la diferencia entre un despliegue basado en instancias y uno basado en imágenes?
    
- ¿Qué significa infraestructura inmutable?
    
- ¿Por qué las imágenes mejoran la consistencia de los servidores?
    
- ¿Qué es Sysprep?
    
- ¿Para qué se utiliza el parámetro `/generalize`?
    
- ¿Qué función cumple `/oobe`?
    
- ¿Cuál es la utilidad de `/shutdown`?
    
- ¿Qué ocurre durante la fase `specialize`?
    
- ¿Qué es una AMI en AWS?
    
- ¿Qué es Azure Compute Gallery?
    
- ¿Qué pasos deben seguirse antes de capturar una imagen maestra?
    
- ¿Dónde deberían almacenarse los datos persistentes de una aplicación?
    

---

## ⭐ Puntos importantes

- Windows Server Standard y Datacenter se diferencian principalmente por sus capacidades avanzadas y derechos de virtualización.
    
- Desktop Experience incluye una interfaz gráfica completa, mientras que Server Core utiliza una instalación reducida.
    
- MMC permite agrupar varias herramientas administrativas mediante snap-ins.
    
- RSAT permite administrar servidores desde otro equipo.
    
- Active Directory organiza objetos mediante dominios, unidades organizativas, árboles y bosques.
    
- El primer dominio de un bosque se conoce como forest root domain.
    
- PowerShell utiliza comandos con la estructura `Verbo-Sustantivo`.
    
- Los comandos que deben recordarse son `Get-Help`, `Get-Command`, `Get-Member`, `Get-Alias` y `New-Alias`.
    
- La política `RemoteSigned` permite scripts locales sin firma, pero exige firma para los descargados de Internet.
    
- El dot sourcing permite cargar funciones y variables de un script en el ámbito actual.
    
- Las tuberías envían objetos de un comando a otro.
    
- `Where-Object` filtra, `Sort-Object` ordena y `Select-Object` selecciona propiedades.
    
- PowerShell es un tema principalmente práctico: no basta con memorizar los comandos, es necesario saber ejecutarlos.
    
- Los jobs permiten ejecutar tareas en segundo plano.
    
- Antes de crear usuarios y grupos debe comprobarse que no existan.
    
- Los archivos CSV permiten automatizar la creación masiva de usuarios.
    
- Las GPO pueden aplicarse localmente, a sitios, dominios y unidades organizativas.
    
- El orden general de aplicación se representa mediante LSDOU.
    
- La última configuración aplicable suele prevalecer, salvo reglas especiales de herencia, exigencia y prioridad.
    
- `gpupdate /force` actualiza las directivas y `gpresult` muestra las políticas aplicadas.
    
- PowerShell Remoting permite administrar equipos a distancia.
    
- `Enter-PSSession` crea una sesión interactiva e `Invoke-Command` ejecuta instrucciones remotas.
    
- El visor de eventos permite investigar errores y sucesos del sistema.
    
- El programador de tareas permite automatizar la ejecución de programas y scripts.
    
- PsExec, Process Explorer, BgInfo y TCPView pertenecen a Sysinternals.
    
- En cloud pueden utilizarse despliegues basados en instancias o en imágenes.
    
- El despliegue basado en imágenes ofrece mayor uniformidad y estabilidad.
    
- La infraestructura inmutable evita cambios manuales sobre servidores ya desplegados.
    
- Sysprep prepara Windows para crear una imagen maestra.
    
- Los parámetros más importantes de Sysprep son `/generalize`, `/oobe`, `/shutdown` y `/quiet`.
    
- AWS utiliza AMI para crear nuevas instancias EC2.
    
- Azure permite administrar y versionar imágenes mediante Azure Compute Gallery.
    

---

## 🔗 Conexiones (muy importante)

- **Nota de repaso integrador (temas 6–10)**: reúne [[ASC-07 · Administración de servidores Windows]], [[ASC-08 · Guía de estudio de PowerShell]], [[ASC-09 · Automatización de instalación y configuración en Windows]], [[ASC-10 · Administración básica de sistema operativo en Windows]] y [[ASC-11 · Instalación y administración en cloud]]. Úsala como guía de estudio junto con [[ASC-13 · Repaso — Estructura del examen]].
- **Puente entre materias** → el despliegue por imágenes e infraestructura inmutable conecta con Cloud Computing ([[CDC-07 · Cloud Computing]]) y con la IaC de Terraform ([[HDO-06 · Terraform - infraestructura como código]]).
- Windows Server se relaciona con Active Directory porque los controladores de dominio normalmente se ejecutan sobre este sistema operativo.
    
- MMC se conecta con Active Directory, servicios, eventos, certificados, discos y directivas de grupo mediante snap-ins.
    
- RSAT se relaciona con la administración remota porque permite gestionar servidores desde una estación de trabajo.
    
- PowerShell se conecta con Windows Server porque permite instalar roles, configurar servicios y administrar el sistema.
    
- PowerShell se relaciona con Active Directory mediante cmdlets como `Get-ADUser`, `New-ADUser`, `New-ADGroup` y `Add-ADGroupMember`.
    
- Las tuberías conectan comandos y permiten construir operaciones administrativas más complejas.
    
- Los jobs se relacionan con la automatización porque permiten ejecutar tareas largas en segundo plano.
    
- Los archivos CSV se conectan con la creación masiva de usuarios y grupos.
    
- Las GPO se relacionan con Active Directory porque pueden vincularse a dominios y unidades organizativas.
    
- Las unidades organizativas permiten organizar objetos y aplicar GPO de forma específica.
    
- PowerShell Remoting se conecta con WinRM y con la administración centralizada de servidores.
    
- El visor de eventos se relaciona con la monitorización y el análisis de incidentes.
    
- El programador de tareas se conecta con PowerShell porque puede ejecutar scripts automáticamente.
    
- Sysinternals se relaciona con el diagnóstico avanzado de procesos, conexiones, inicio automático y actividad del sistema.
    
- La virtualización se conecta con cloud porque los proveedores crean instancias a partir de recursos virtualizados.
    
- Sysprep se relaciona con las imágenes maestras porque generaliza una instalación de Windows.
    
- Las AMI de AWS y las imágenes de Azure permiten crear instancias repetibles.
    
- La infraestructura inmutable se conecta con DevOps, CI/CD e infraestructura como código.
    
- Las imágenes versionadas permiten realizar despliegues controlados y regresar a una versión anterior.
    
- La automatización de servidores reduce errores manuales y favorece la creación de entornos reproducibles.
    

---

## 🧾 Resumen rápido

Los temas 6 al 10 abarcan la administración de servidores Windows, PowerShell, automatización, directivas de grupo, herramientas del sistema, administración remota y despliegue de máquinas en cloud.

Windows Server dispone de diferentes ediciones y modos de instalación. Standard está orientada a entornos con menor virtualización, mientras que Datacenter ofrece funciones avanzadas para centros de datos. Desktop Experience incluye interfaz gráfica y Server Core ofrece una instalación más ligera.

MMC permite reunir diferentes herramientas administrativas mediante snap-ins. RSAT permite administrar servidores de manera remota. Active Directory organiza usuarios, equipos y recursos por medio de objetos, dominios, unidades organizativas, árboles y bosques.

PowerShell es una herramienta práctica de administración y automatización. Utiliza cmdlets con estructura `Verbo-Sustantivo`. Los comandos principales que deben conocerse son `Get-Help`, `Get-Command`, `Get-Member`, `Get-Alias`, `Where-Object`, `Sort-Object` y `Select-Object`.

La automatización permite instalar roles, configurar Active Directory y crear usuarios o grupos en forma masiva. Los jobs permiten ejecutar tareas en segundo plano, mientras que los archivos CSV facilitan el procesamiento de grandes cantidades de datos.

Las directivas de grupo permiten controlar configuraciones de usuarios y equipos. Su aplicación sigue generalmente el orden local, sitio, dominio y unidad organizativa. También intervienen la herencia, precedencia, exigencia, bloqueo de herencia y filtrado.

PowerShell Remoting permite ejecutar comandos en equipos remotos. Las principales herramientas de diagnóstico de Windows incluyen el visor de eventos, administrador de tareas, programador de tareas, monitor de rendimiento y monitor de recursos. Sysinternals incorpora herramientas avanzadas como PsExec, Process Explorer, BgInfo y TCPView.

En cloud existen despliegues basados en instancias y despliegues basados en imágenes. Las imágenes proporcionan mayor consistencia y facilitan la creación de infraestructura inmutable. Sysprep prepara una instalación de Windows para convertirla en una imagen maestra reutilizable en servicios como AWS EC2 y Azure Virtual Machines.