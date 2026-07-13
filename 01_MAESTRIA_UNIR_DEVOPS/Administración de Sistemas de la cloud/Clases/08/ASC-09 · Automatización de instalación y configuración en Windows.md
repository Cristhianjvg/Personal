# 🎓 Automatización de instalación y configuración en Windows

---

## 🧠 Notas en tiempo real

### 🔹 Instalación de Directorio Activo

|Idea clave|Desarrollo rápido|
|---|---|
|objetivo|Automatizar la instalación y configuración de **Active Directory (AD)** mediante PowerShell.|
|crítico|Es un proceso delicado porque modifica la configuración del servidor y promueve el equipo como controlador de dominio.**Ventajas:**- agiliza creación de entornos de prueba- reduce errores humanos- automatiza tareas repetitivas- permite configuraciones avanzadas|
|ayuda interactiva|PowerShell permite documentar scripts mediante **comment-based help**.Etiquetas comunes:`.SYNOPSIS``.DESCRIPTION``.PARAMETER``.INPUTS``.OUTPUTS``.EXAMPLE``.NOTES`|
|ejemplo ayuda|Ver ejemplo en bloque de código inferior.|
|parámetros|El bloque `param()` define parámetros reutilizables con validación y obligatoriedad.|
|validación dominio|El dominio puede validarse usando `.Split(".")` para comprobar estructura.|
|componentes separados|Las contraseñas deben almacenarse como **SecureString**.|
|cambio contraseña local|ADSI permite modificar contraseña del administrador local antes de promover el dominio.|
|configuración firewall|El firewall debe habilitar tráfico relacionado con Active Directory y DNS.|
|servidores DNS|WMI o cmdlets de red permiten localizar la NIC y configurar DNS automáticamente.|
|instalación roles y características|Se instalan AD DS, DNS, GPMC y herramientas administrativas.|
|creación del bosque y primer dominio|Se utiliza `Install-ADDSForest` y normalmente requiere reinicio del servidor.|

#### 💻 Ejemplo — Ayuda integrada

```powershell
<#
.SYNOPSIS
Script de creación de dominio

.DESCRIPTION
Instala roles y características necesarias
para un controlador de dominio.

.PARAMETER Dominio
Nombre del nuevo dominio.

.EXAMPLE
.\instalar-ad.ps1 -Dominio demo.loc
#>
```

#### 💻 Ejemplo — Parámetros

```powershell
param(
    [string]$Dominio = "demo.loc",
    [string]$Dns1 = "8.8.8.8",
    [string]$Dns2 = "8.8.4.4",

    [Parameter(Mandatory=$true)]
    [string]$Password
)
```

#### 💻 Ejemplo — Validación del dominio

```powershell
$componentes = $Dominio.Split(".")

if ($componentes.Length -ne 2) {
    Write-Host "Formato inválido"
    Exit 3
}
```

#### 💻 Ejemplo — SecureString

```powershell
$netbios,$suffix = $componentes

$PassSegura = ConvertTo-SecureString `
-String $Password `
-AsPlainText -Force
```

#### 💻 Ejemplo — Cambio contraseña local

```powershell
$admin=[adsi]("WinNT://./administrator,user")
$admin.psbase.Invoke("SetPassword",$Password)
```

#### 💻 Ejemplo — Configuración DNS

```powershell
$nic = Get-WmiObject Win32_NetworkAdapterConfiguration `
-Filter "IPEnabled=True"
```

#### 💻 Ejemplo — Instalación de roles

```powershell
Start-Job -Name addFeature -ScriptBlock {
    Add-WindowsFeature AD-Domain-Services
}
```

---

### 🔹 Creación de usuario y grupos

|Idea clave|Desarrollo rápido|
|---|---|
|creación OU|Una **OU (Organizational Unit)** organiza cuentas y grupos dentro del dominio.|
|credenciales|`PSCredential` permite ejecutar acciones con otra identidad.|
|creación usuarios|Los usuarios pueden crearse masivamente mediante bucles.|
|atributos usuarios|Pueden definirse nombre, contraseña, descripción, UPN y estado de cuenta.|
|creación grupos|Los grupos permiten administrar permisos centralizados.|
|grupos y miembros|`Add-ADGroupMember` agrega usuarios automáticamente.|
|comprobación|Verificación desde GUI o PowerShell (`Get-ADUser`, `Get-ADGroup`).|

#### 💻 Ejemplo — Crear OU

```powershell
New-ADOrganizationalUnit `
-Name Groups `
-Path "DC=$netbios,DC=$suffix"
```

#### 💻 Ejemplo — Credenciales

```powershell
$credencial = New-Object `
System.Management.Automation.PSCredential(
"$netbios\Administrator",
$PassSeguraAdmin
)
```

#### 💻 Ejemplo — Crear usuarios

```powershell
$a=1

Do{
    New-ADUser ...
    $a++
}While($a -le 5)
```

#### 💻 Ejemplo — Agregar miembros

```powershell
Add-ADGroupMember `
-Identity "Administrators_1" `
-Members "Tester-1"
```

---

### 🔹 Conclusiones

|Idea clave|Desarrollo rápido|
|---|---|
|automatización|PowerShell reduce tiempo y errores en despliegues AD.|
|seguridad|SecureString y validación de parámetros mejoran seguridad.|
|administración|Scripts documentados son reutilizables y mantenibles.|
|escalabilidad|Muy útil en laboratorios y entornos empresariales grandes.|

---

## ❓ Dudas

- ¿Qué ventajas tiene automatizar Active Directory?
    
- ¿Por qué es importante validar el dominio?
    
- ¿Qué función cumple `SecureString`?
    
- ¿Cuál es la diferencia entre usuario local y de dominio?
    
- ¿Para qué sirven las OUs?
    
- ¿Cómo verificar que un grupo fue creado correctamente?
    
- ¿Cuándo conviene usar `Start-Job`?
    

---

## ⭐ Puntos importantes

- AD puede instalarse completamente con PowerShell.
    
- Los parámetros hacen reutilizables los scripts.
    
- `SecureString` protege contraseñas.
    
- DNS y red pueden configurarse automáticamente.
    
- OUs, usuarios y grupos pueden automatizarse.
    
- La documentación integrada mejora mantenimiento.
    

---

## 🔗 Conexiones (muy importante)

- **Continúa [[ASC-08 · Guía de estudio de PowerShell]]** → aquí se aplican cmdlets, `param()`, funciones y jobs de PowerShell a un caso real (montar un dominio).
- **Automatiza [[ASC-07 · Administración de servidores Windows]]** → el proceso manual de «crear un dominio» (Server Manager → promocionar) se convierte en script con `Install-ADDSForest`.
- **Seguridad de credenciales** → `SecureString` y `PSCredential` conectan con el manejo seguro de secretos (paralelo a las variables de entorno de Bash en [[ASC-05 · Automatización de instalación y configuración en Linux]]).
- **Equivalente Linux** → crear usuarios/grupos con bucles ≈ `useradd`/`groupadd` en scripts Bash ([[ASC-06 · Administración básica de sistemas operativos en Linux]]).
- **DevOps / IaC** → automatizar el aprovisionamiento anticipa el enfoque declarativo de Terraform y Ansible ([[HAD-07 · Ansible - introducción e instalación]]).
- **`Start-Job` (segundo plano)** → equivale a la ejecución asíncrona de Bash ([[ASC-04 · Guía de estudio de Bash]]).


---

## 🧾 Resumen rápido

PowerShell permite automatizar la instalación y configuración de Active Directory mediante scripts reutilizables. Esto incluye DNS, roles, bosque, dominio, usuarios y grupos, reduciendo errores y mejorando la administración de entornos Windows.