# 🎓 Guía de estudio de PowerShell

---

## 🧠 Notas en tiempo real

### 🔹 PowerShell

|Idea clave|Desarrollo rápido|
|---|---|
|qué es|PowerShell es una consola de línea de comandos para Windows que incluye **shell interactiva** y **lenguaje de scripting**, similar a Bash pero orientado a objetos.|
|cmdlets|Utilizan el esquema **Verbo-Nombre** (_Verb-Noun_). El verbo expresa la acción y el nombre indica el recurso u objeto sobre el que se trabaja.|
|ejemplos|`Get-Command -Noun Process` → muestra comandos relacionados con procesos.`Get-Help` → proporciona ayuda sobre cmdlets.`Get-Help Get-Command -Detailed` → ayuda detallada de un cmdlet.|
|objetos|En PowerShell **todo es un objeto**. Los comandos intercambian objetos mediante tuberías (`|
|Get-Member|`Get-Member` muestra propiedades, métodos y detalles del objeto recibido. Muy útil para explorar qué puede hacerse con un objeto.|
|versión|`$PSVersionTable.PSVersion` permite consultar la versión actual de PowerShell.|
|Alias|Son nombres alternativos para comandos y cmdlets que permiten escribir código más conciso.`Get-Alias` → listar alias.`New-Alias` → crear alias personalizados.Por defecto muchos alias son temporales y desaparecen al cerrar la consola, salvo que se guarden en el perfil.|
|ayuda|El sistema de ayuda es muy potente.`Update-Help` actualiza la documentación.`Get-Help about_*` permite estudiar conceptos generales del lenguaje.|

---

### 🔹 Scripts PowerShell

|Idea clave|Desarrollo rápido|
|---|---|
|características|Los scripts usan extensión **`.ps1`**.Pueden editarse con **PowerShell ISE**, **VS Code** o cualquier editor de texto compatible.|
|política de ejecución|Es un mecanismo de seguridad que limita qué scripts pueden ejecutarse.`Restricted` → no permite scripts.`AllSigned` → solo scripts firmados.`RemoteSigned` → scripts remotos deben estar firmados.`Unrestricted` → permite ejecución con advertencias.`Get-ExecutionPolicy``Set-ExecutionPolicy`|
|tipos|**Controladores (controller scripts):** coordinan tareas y llaman otros scripts o funciones.**Herramientas (tool scripts):** realizan una tarea específica y reutilizable.|
|ámbitos (scope)|Cada script ejecuta su propio ámbito (_scope_). Variables, funciones y alias creados dentro del script permanecen en ese ámbito.|
|dot sourcing|El **dot sourcing** (`.`) ejecuta un script en el ámbito actual en lugar de crear uno nuevo.Ejemplo:`. .\script.ps1`Permite reutilizar funciones y variables en la sesión activa.|
|parámetros|Soporta parámetros nativos con validación de tipo, obligatoriedad, valores predeterminados y ayudas automáticas.|
|funciones|PowerShell soporta funciones reutilizables.Las funciones pueden recibir parámetros y devolver objetos.|
|comentarios|Los comentarios especiales permiten generar ayuda integrada.Etiquetas comunes:`.SYNOPSIS``.DESCRIPTION``.PARAMETER``.INPUTS`|
|if-else|Su sintaxis es similar a otros lenguajes:`if``elseif``else`|
|bucles|Muy usado `ForEach-Object`.Ejemplo:`Get-ChildItem -Path C:\Users -File|
|tuberías|Las tuberías (`|

---

### 🔹 Cómo desarrollar un script sencillo

|Idea clave|Desarrollo rápido|
|---|---|
|planificación|Definir primero qué problema resolverá el script y qué entrada/salida tendrá.|
|cmdlets base|Identificar los cmdlets necesarios usando `Get-Command` y `Get-Help`.|
|pruebas|Probar comandos individualmente antes de integrarlos al script completo.|
|parámetros|Diseñar parámetros reutilizables en lugar de valores fijos.|
|validación|Verificar errores y validar entradas del usuario.|
|salida|Preferir devolver objetos en lugar de imprimir texto cuando sea posible.|
|ejemplo básico|`powershell<br>param($nombre)<br>Write-Host "Hola $nombre"<br>`|

---

### 🔹 Conclusiones

|Idea clave|Desarrollo rápido|
|---|---|
|PowerShell como herramienta|PowerShell combina administración del sistema y automatización mediante scripting.|
|ventaja principal|Su mayor ventaja es trabajar con **objetos**, lo que simplifica filtrado, automatización y reutilización.|
|aprendizaje|Dominar cmdlets, tuberías y scopes permite crear scripts más profesionales y mantenibles.|
|aplicación|Muy utilizado en administración de Windows, automatización, DevOps y gestión de servidores.|

---

## ❓ Dudas

- ¿Qué diferencia existe entre PowerShell y CMD tradicional?
    
- ¿Por qué PowerShell trabaja con objetos y no solo con texto?
    
- ¿Qué riesgos puede tener cambiar la política de ejecución?
    
- ¿Cuándo conviene usar dot sourcing?
    
- ¿Qué ventajas ofrecen los cmdlets frente a comandos clásicos?
    
- ¿Qué diferencia hay entre `ForEach` y `ForEach-Object`?
    

---

## ⭐ Puntos importantes

- PowerShell trabaja con objetos.
    
- Los cmdlets usan estructura Verbo-Nombre.
    
- Las tuberías transfieren objetos.
    
- `Get-Help` y `Get-Member` son herramientas esenciales de aprendizaje.
    
- La política de ejecución es una medida de seguridad.
    
- El dot sourcing permite reutilizar código en la sesión actual.
    

---

## 🔗 Conexiones (muy importante)

- **PowerShell ↔ Bash** → mismo objetivo (automatización por scripting), distinto paradigma: objetos vs texto. Comparar con [[ASC-04 · Guía de estudio de Bash]]. En el examen entra un script de cada uno → [[ASC-13 · Repaso — Estructura del examen]].
- **PowerShell → Active Directory** → se usa para automatizar la creación de bosque, OUs, usuarios y grupos en [[ASC-09 · Automatización de instalación y configuración en Windows]] (`Install-ADDSForest`, `New-ADUser`).
- **PowerShell Remoting (WinRM)** → equivalente Windows del acceso remoto por [[SSH (SECURE SHELL)]] ([[ASC-03 · Administración de servidores Linux]]); se detalla en [[ASC-10 · Administración básica de sistema operativo en Windows]].
- **Objetos y tuberías** → filtrar/ordenar (`Where-Object`, `Sort-Object`) recuerda al *pipe* de Bash pero transportando objetos con propiedades.
- **DevOps / IaC** → el scripting es la base de la automatización que Terraform y Ansible elevan a nivel declarativo ([[HAD-07 · Ansible - introducción e instalación]]).


---

## 🧾 Resumen rápido

PowerShell es una shell y lenguaje de scripting orientado a objetos diseñado para automatizar tareas y administrar sistemas. Utiliza cmdlets, tuberías y objetos para conectar comandos de forma poderosa y flexible. El uso de scripts `.ps1`, funciones y parámetros permite construir herramientas reutilizables y automatizar procesos complejos de manera eficiente.