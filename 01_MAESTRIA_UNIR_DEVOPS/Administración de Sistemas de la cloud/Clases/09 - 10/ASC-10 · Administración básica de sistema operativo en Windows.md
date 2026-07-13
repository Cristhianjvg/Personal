# 🎓 Administración básica de sistema operativo en Windows 

---

## 🧠 Notas en tiempo real

### 🔹 Directivas de grupo

|Idea clave|Desarrollo mejorado|
|---|---|
|¿Qué son?|Las **Directivas de Grupo** o **Group Policy** son un mecanismo de administración de Windows que permite configurar, restringir y controlar el comportamiento de usuarios y equipos dentro de una organización. Sirven para aplicar reglas de seguridad, personalizar el entorno del usuario, limitar acciones y estandarizar configuraciones. Aunque pueden afectar a usuarios concretos, normalmente se administran por grupos, departamentos, unidades organizativas o equipos. Muchas configuraciones modifican el Registro de Windows, pero las directivas permiten hacerlo de forma centralizada y más segura.|
|Funcionamiento general|Las directivas se configuran mediante **plantillas administrativas**, que ofrecen una lista de opciones disponibles para el sistema operativo, aplicaciones y componentes de Windows. Windows incluye plantillas predeterminadas, pero los administradores o desarrolladores también pueden crear plantillas propias para configurar software específico o necesidades particulares de la empresa.|
|Opciones de configuración|Las directivas normalmente tienen tres estados: **Enabled** o habilitada, **Disabled** o deshabilitada, y **Not Configured** o no configurada. Pueden aplicarse tanto a **usuarios** como a **equipos**. La configuración de usuario controla el entorno, permisos y restricciones del usuario. La configuración de equipo controla el comportamiento del sistema, servicios, seguridad y parámetros generales del equipo.|
|Tipos de configuración|Existen tres grandes áreas dentro de una GPO: **Configuración de software**, **Configuración de Windows** y **Plantillas administrativas**. La configuración de software permite definir qué aplicaciones pueden instalarse o ejecutarse. La configuración de Windows permite administrar parámetros del sistema operativo, seguridad, scripts, red, Internet, registro de eventos, entre otros. Las plantillas administrativas permiten personalizar de forma más detallada el comportamiento de Windows y de algunas aplicaciones.|
|Objetos de directiva de grupo|Las configuraciones se agrupan en **Objetos de Directiva de Grupo**, conocidos como **GPO**. Una GPO es un contenedor que almacena reglas o configuraciones que luego se vinculan a sitios, dominios o unidades organizativas. Esto permite administrar políticas de manera granular, por ejemplo, por departamentos, áreas, perfiles de usuario o grupos de equipos.|
|Niveles de aplicación|Las directivas se aplican siguiendo una jerarquía. Primero están las **directivas locales**, que afectan a un equipo individual. Luego se aplican las directivas de **sitio**, que pueden afectar a varios dominios o servidores dentro de una ubicación. Después se aplican las directivas de **dominio**, que afectan a todos los usuarios y equipos del dominio. Finalmente se aplican las directivas de **Unidades Organizativas**, conocidas como **OU**, que permiten asignar configuraciones específicas a departamentos o áreas de negocio.|
|Herencia de GPO|La configuración de las GPO es acumulativa. Esto significa que un usuario o equipo puede recibir varias directivas desde distintos niveles: local, sitio, dominio y unidad organizativa. Si existen contradicciones entre configuraciones, normalmente prevalece la última directiva aplicada. El orden habitual es: **Local → Sitio → Dominio → Unidad Organizativa**.|
|Bloqueo y forzado de herencia|Existen mecanismos para modificar la herencia de las GPO. El **bloqueo de herencia** impide que una unidad organizativa reciba ciertas directivas superiores. La opción **forzar directiva** o **enforced** permite que una GPO tenga prioridad incluso si existe bloqueo de herencia. Esto se usa cuando una configuración debe aplicarse obligatoriamente en toda la organización.|
|Uso empresarial|En una empresa, las directivas de grupo permiten controlar contraseñas, bloqueo de pantalla, acceso a panel de control, instalación de programas, configuración de impresoras, unidades de red, políticas de seguridad, actualizaciones, restricciones de USB, configuración del navegador y ejecución de scripts de inicio o cierre de sesión.|

---

### 🔹 PowerShell remota

|Idea clave|Desarrollo mejorado|
|---|---|
|Concepto general|**PowerShell remota** permite administrar equipos Windows desde otro equipo mediante comandos. Es útil para consultar información, ejecutar scripts, reiniciar servicios, revisar configuraciones o realizar cambios sin estar físicamente frente al servidor. Su funcionamiento se basa principalmente en **WinRM**, que permite establecer sesiones remotas seguras.|
|Pasos generales|Para usar PowerShell remota se deben cumplir dos pasos principales: primero, preparar el servidor para aceptar conexiones remotas; segundo, conectarse desde el equipo administrador para ejecutar comandos o abrir una sesión interactiva.|
|1. Preparar el servidor|Se debe verificar que el servicio **WinRM** esté activo. En muchos entornos puede estar habilitado, pero conviene revisarlo. El comando principal para habilitar la administración remota es: `Enable-PSRemoting -Force`. Este comando configura WinRM, crea reglas de firewall y permite recibir conexiones remotas de PowerShell.|
|Conexión entre dominios o grupos de trabajo|Cuando los equipos no pertenecen al mismo dominio o están en grupos de trabajo diferentes, puede ser necesario configurar equipos de confianza mediante: `Set-Item WSMan:\localhost\Client\TrustedHosts -Value "nombre_o_ip_del_servidor"`. Esta configuración permite que el cliente confíe en el equipo remoto. Debe usarse con cuidado porque afecta la seguridad de la conexión.|
|2. Ejecutar comandos remotos|Una forma de usar PowerShell remota es ejecutar comandos individuales en otro equipo. Por ejemplo: `Get-Service -ComputerName server1`. Esto permite obtener información de servicios en un servidor remoto sin abrir una sesión completa. También se pueden usar comandos como `Invoke-Command` para ejecutar bloques de código en equipos remotos.|
|3. Abrir sesión interactiva|Otra opción es abrir una sesión interactiva, similar a conectarse por SSH. El comando es: `Enter-PSSession -ComputerName server1`. Desde ese momento, los comandos se ejecutan dentro del entorno del servidor remoto. Para salir se usa: `Exit-PSSession`.|
|Uso de credenciales|Si se necesita ingresar con otra cuenta, se puede usar el parámetro `-Credential`. Ejemplo: `Enter-PSSession -ComputerName server1 -Credential NOMBRE_USUARIO`. Esto solicita la contraseña del usuario indicado y permite conectarse con privilegios distintos.|
|Aplicaciones prácticas|PowerShell remota permite administrar servicios, revisar procesos, instalar características, consultar eventos, ejecutar scripts de mantenimiento, comprobar configuraciones y automatizar tareas administrativas en varios servidores.|

---

### 🔹 Herramientas de sistema

|Idea clave|Desarrollo mejorado|
|---|---|
|Visor de eventos|El **Visor de eventos** permite revisar los registros o logs de Windows. Los eventos se organizan por categorías, como aplicación, seguridad, sistema e instalación. Está basado en la consola **MMC** y también puede conectarse a registros de otros equipos. Los eventos con icono azul suelen ser informativos, los amarillos indican advertencias y los rojos muestran errores. Estos niveles se parecen a los tradicionales **INFO**, **WARNING** y **ERROR** usados en sistemas Linux o aplicaciones.|
|Administrador de tareas|El **Administrador de tareas** permite revisar procesos, rendimiento, usuarios, detalles y servicios. Desde sus pestañas se puede observar el consumo de CPU, memoria, disco y red. También permite finalizar procesos, revisar aplicaciones de inicio y administrar servicios básicos. Es similar al comando `top` o `htop` en Linux, pero con interfaz gráfica.|
|Programador de tareas|El **Programador de tareas** permite automatizar acciones administrativas. Puede ejecutar programas, scripts o comandos en horarios específicos, al iniciar sesión, al arrancar el sistema o cuando ocurre un evento determinado. Es equivalente a `cron` en Linux. Es útil para copias de seguridad, limpieza de archivos, generación de reportes, ejecución de scripts y tareas de mantenimiento.|
|Sysinternals|**Sysinternals** es un conjunto de herramientas avanzadas de Microsoft para diagnóstico, monitoreo y administración de Windows. Incluye utilidades muy útiles para administradores de sistemas.|
|PsExec|**PsExec** permite ejecutar comandos o procesos en equipos remotos. Es útil para tareas administrativas, ejecución remota de scripts y soporte técnico.|
|Process Explorer|**Process Explorer** es una alternativa avanzada al Administrador de tareas. Permite ver procesos de forma jerárquica, analizar consumo de recursos, revisar archivos abiertos, DLL cargadas y procesos dependientes.|
|BGInfo|**BGInfo** permite mostrar información del sistema directamente en el fondo de pantalla, como nombre del equipo, dirección IP, sistema operativo, usuario, memoria y otros datos útiles para soporte técnico.|
|TCPView|**TCPView** es una herramienta gráfica similar a `netstat`. Permite visualizar conexiones TCP y UDP activas, puertos abiertos, procesos asociados y direcciones remotas. Es útil para diagnóstico de red y detección de conexiones sospechosas.|

---

## 🔹 Conclusiones

La administración básica de Windows requiere conocer herramientas que permitan configurar, controlar, monitorear y automatizar el sistema operativo. Las **Directivas de Grupo** son fundamentales en entornos empresariales porque permiten aplicar reglas de seguridad y configuración de forma centralizada. **PowerShell remota** facilita la administración de servidores y equipos sin necesidad de acceso físico. Finalmente, herramientas como el **Visor de eventos**, **Administrador de tareas**, **Programador de tareas**, **Sysinternals** y **TCPView** permiten diagnosticar problemas, automatizar tareas y supervisar el comportamiento del sistema.

En conjunto, estas herramientas permiten que un administrador de sistemas mantenga equipos más seguros, estandarizados, controlados y fáciles de gestionar.

---

## ❓ Dudas

### 1. ¿Cómo configurar las directivas de grupo en una empresa?

Para configurar directivas de grupo en una empresa, primero se debe contar con un entorno de dominio mediante **Active Directory**. Luego, desde la herramienta **Group Policy Management**, se crean Objetos de Directiva de Grupo o **GPO**. Estas GPO se vinculan a sitios, dominios o unidades organizativas según la estructura de la organización.

Por ejemplo, una empresa puede tener unidades organizativas para administración, contabilidad, ventas y soporte técnico. A cada una se le pueden aplicar políticas diferentes. Para contabilidad se podrían restringir instalaciones de software y permitir acceso a impresoras específicas. Para soporte técnico se podrían habilitar herramientas administrativas adicionales.

El proceso general sería:

1. Identificar qué configuración se necesita aplicar.
    
2. Crear o editar una GPO.
    
3. Definir si la política afectará a usuarios o equipos.
    
4. Configurar las opciones necesarias.
    
5. Vincular la GPO a la unidad organizativa correspondiente.
    
6. Verificar que se aplique correctamente.
    
7. Documentar los cambios realizados.
    

Las directivas deben aplicarse con cuidado, porque una mala configuración puede bloquear funciones necesarias para los usuarios o generar problemas de acceso.

---

### 2. ¿Cómo aprovechar las herramientas del sistema?

Las herramientas del sistema se aprovechan utilizando cada una según el tipo de tarea administrativa. El **Visor de eventos** se usa para investigar errores, fallos de servicios, problemas de seguridad o reinicios inesperados. El **Administrador de tareas** permite revisar el consumo de recursos y detectar procesos que afectan el rendimiento. El **Programador de tareas** sirve para automatizar acciones repetitivas. Las herramientas de **Sysinternals** permiten hacer diagnósticos más avanzados. **TCPView** ayuda a revisar conexiones de red activas y puertos abiertos.

Estas herramientas permiten actuar de forma preventiva y correctiva. Preventiva, porque ayudan a detectar comportamientos anormales antes de que se conviertan en fallos graves. Correctiva, porque permiten analizar errores, detener procesos problemáticos, revisar logs y solucionar incidentes.

---

## ⭐ Puntos importantes

- Las Directivas de Grupo permiten administrar configuraciones de usuarios y equipos de forma centralizada.
    
- Las GPO se pueden aplicar a nivel local, sitio, dominio y unidad organizativa.
    
- La herencia de GPO es acumulativa, pero puede modificarse con bloqueo o forzado de herencia.
    
- PowerShell remota permite administrar servidores y equipos sin acceso físico.
    
- WinRM es el servicio principal que permite la administración remota con PowerShell.
    
- `Enable-PSRemoting -Force` habilita las conexiones remotas de PowerShell.
    
- `Enter-PSSession` permite abrir una sesión remota interactiva.
    
- El Visor de eventos permite revisar logs del sistema.
    
- El Administrador de tareas permite supervisar procesos y rendimiento.
    
- El Programador de tareas permite automatizar acciones, similar a `cron` en Linux.
    
- Sysinternals ofrece herramientas avanzadas para diagnóstico y administración.
    
- TCPView permite revisar conexiones de red y puertos abiertos de forma gráfica.
    

---

## 🔗 Conexiones (muy importante)

- **Directivas de Grupo (GPO) ↔ [[ASC-07 · Administración de servidores Windows]] / [[ASC-09 · Automatización de instalación y configuración en Windows]]** → se vinculan a dominios y OUs de Active Directory.
- **PowerShell Remoting ↔ [[ASC-08 · Guía de estudio de PowerShell]]** → WinRM es el equivalente Windows de [[SSH (SECURE SHELL)]] ([[ASC-03 · Administración de servidores Linux]]).
- **Programador de tareas ↔ `cron`** → misma idea de tareas programadas vista en Linux ([[ASC-06 · Administración básica de sistemas operativos en Linux]]).
- **Visor de eventos ↔ logs de Linux** (`/var/log/syslog`) y **TCPView ↔ `netstat`/`ss`** → paralelismos Windows/Linux útiles para el examen.
- Las Directivas de Grupo se relacionan con **Active Directory**, porque permiten administrar usuarios y equipos dentro de un dominio.
    
- PowerShell remota se relaciona con **automatización**, **DevOps** y **administración de servidores**, porque permite ejecutar comandos en varios equipos sin intervención manual.
    
- El Programador de tareas se relaciona con `cron` en Linux, ya que ambos permiten ejecutar tareas programadas.
    
- El Visor de eventos se relaciona con los logs de Linux, como `/var/log/syslog`, porque ambos sirven para revisar eventos del sistema.
    
- TCPView se relaciona con `netstat` o `ss` en Linux, porque permite revisar conexiones de red.
    
- Sysinternals se relaciona con herramientas de diagnóstico avanzado, similares a utilidades como `top`, `lsof`, `ps`, `strace` o `netstat` en sistemas Unix/Linux.
    
- Las herramientas estudiadas son útiles para administración de sistemas, soporte técnico, ciberseguridad, monitoreo y automatización.
    

---

## 🧾 Resumen rápido

En esta clase se estudiaron herramientas básicas para la administración de Windows. Las **Directivas de Grupo** permiten configurar y controlar usuarios y equipos dentro de una organización mediante GPO. Estas políticas pueden aplicarse a nivel local, sitio, dominio o unidad organizativa, y permiten administrar restricciones, seguridad, software, entorno de usuario y configuraciones del sistema.

También se revisó **PowerShell remota**, que permite ejecutar comandos y administrar servidores desde otro equipo. Para ello se utiliza WinRM y comandos como `Enable-PSRemoting`, `Enter-PSSession` e `Invoke-Command`.

Finalmente, se analizaron herramientas del sistema como el **Visor de eventos**, el **Administrador de tareas**, el **Programador de tareas**, **Sysinternals** y **TCPView**. Todas estas herramientas ayudan a diagnosticar problemas, monitorear recursos, automatizar tareas y mejorar la administración del sistema operativo Windows.
