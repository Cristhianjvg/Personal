# 🎓 Gestión Segura de Contraseñas y Uso de Gestores

---

## 🧠 Notas en tiempo real

### 🔹 Control de acceso y autenticación

|Idea clave|Desarrollo rápido|
|---|---|
|sistemas de control de acceso|**Flujo de acceso:** Autenticación → Autorización → Acceso a activos<br><br>**Autenticación:** Verificar identidad (¿quién eres?)<br>**Autorización:** Determinar permisos (¿qué puedes hacer?)<br>**Acceso:** Usar recursos permitidos<br><br>**Mecanismos de autenticación:**<br>- Contraseñas (factores de conocimiento)<br>- Certificados digitales (factores de posesión)<br>- Biométrica (factores de inherencia)<br>- Combinaciones (autenticación multifactor - MFA)|
|autenticación|**Definición:** Verificar la identidad de usuarios, dispositivos o componentes del sistema<br><br>**Pasos del proceso:**<br>1. **Identificación:** El usuario proporciona su ID/usuario<br>2. **Autenticación:** El usuario proporciona prueba de identidad (contraseña, biometría, certificado)<br>3. **Autorización:** El sistema verifica qué puede hacer ese usuario (permisos, roles)<br><br>**Factores de autenticación:**<br>- **Factor de conocimiento:** Algo que sabe (contraseña, PIN)<br>- **Factor de posesión:** Algo que posee (teléfono, tarjeta criptográfica, token)<br>- **Factor de inherencia:** Algo que es (huella dactilar, iris, rostro)<br><br>**Autenticación fuerte = MFA:** Combina 2 o más factores (ej: contraseña + código SMS)|
|flujo de autenticación típico|1. Usuario accede a aplicación/servicio<br>2. Sistema solicita credenciales (usuario/contraseña)<br>3. Usuario ingresa datos<br>4. Sistema valida contra base de datos<br>5. Si es correcto → Se genera sesión autenticada<br>6. Si es incorrecto → Rechaza acceso (intentos limitados)<br>7. Usuario accede solo a recursos autorizados<br>8. Sesión caduca después de tiempo inactividad o cierre manual|

### 🔹 Contraseñas: Riesgos y Prevención

|Idea clave|Desarrollo rápido|
|---|---|
|riesgos de contraseña débil|**Olvido de contraseña:**<br>- Bloqueo de acceso a servicios<br>- Interrupción de productividad<br>- Necesidad de recuperación (procesos costosos)<br>- Potencial de seleccionar contraseña débil como alternativa<br><br>**Robo de identidad:**<br>- Acceso no autorizado a información confidencial<br>- Uso fraudulento de credenciales<br>- Divulgación de datos personales<br>- Modificación o eliminación maliciosa de información<br>- Suplantación de identidad<br><br>**Daño reputacional:**<br>- Pérdida de confianza en usuario/empresa<br>- Exposición de datos sensibles en internet<br>- Consecuencias legales (GDPR, responsabilidad)<br>- Impacto en marca personal/corporativa|
|riesgos de olvido|- Incapacidad para acceder a servicios críticos<br>- Solicitudes frecuentes de recuperación (recursos IT gastados)<br>- Tentación a usar contraseñas débiles más fáciles de recordar<br>- Escritura de contraseña en papel o lugares inseguros|
|riesgos de robo|**Métodos de robo:**<br>- Ataques de diccionario (prueba palabras comunes)<br>- Ataques de fuerza bruta (prueba todas las combinaciones)<br>- Phishing (engaño para revelar contraseña)<br>- Malware (registra teclas digitadas)<br>- Bases de datos comprometidas (fugas de contraseñas)<br>- Ingeniería social (convencer a persona que revele contraseña)<br>- Shoulder surfing (mirar por encima del hombro)<br><br>**Consecuencias:**<br>- Acceso a cuentas personales/corporativas<br>- Robo de información confidencial<br>- Fraude financiero<br>- Suplantación de identidad|
|medidas de prevención - Olvido|- **No usar contraseñas extremadamente robusta si implica olvido frecuente:** Mejor contraseña fuerte pero recordable que contraseña imposible que escribes en paper<br>- **Usar gestor de contraseñas seguro:** Solución moderna recomendada (almacena contraseña cifrada, usuario solo recuerda contraseña maestra)<br>- **Métodos de recuperación:** Correo alterno, preguntas de seguridad, teléfono de recuperación<br>- **Sincronización entre dispositivos:** Acceso desde múltiples equipos sin memorizar|
|medidas de prevención - Robo|- **No usar contraseñas débiles:** Evita palabras simples, información personal, patrones evidentes<br>- **No comunicar contraseña a nadie:** Ni siquiera a administradores IT (no deberían pedir)<br>- **Activar bloqueo automático de sesión:** Cierra sesión tras inactividad<br>- **Cambio de contraseña si está comprometida:** Solo en caso de sospecha, no cambios periódicos innecesarios (tendencia moderna)<br>- **No reutilizar contraseñas:** Una distinta para cada servicio importante<br>- **Verificar sitios legítimos:** Evitar phishing, usar HTTPS, validar URL<br>- **Proteger dispositivos:** Antivirus, firewall, parches actualizados (previene malware)<br>- **No escribir en papel:** O si es necesario, guardar en lugar físicamente seguro|

### 🔹 Características de Contraseña Fuerte

|Idea clave|Desarrollo rápido|
|---|---|
|contraseña débil - características|❌ **Menos de 8 caracteres:** Muy corta, fácil ataque fuerza bruta<br>❌ **Uso de palabras comunes:** "password", "123456", "qwerty" (en diccionarios de ataque)<br>❌ **Información personal:** Nombre, fecha nacimiento, nombre mascota (información pública en redes)<br>❌ **Falta de variedad de caracteres:** Solo minúsculas O solo números (menor entropía)<br>❌ **Patrones simples:** Secuencias "abc123", repeticiones "aaa", teclado "asdfgh"<br>❌ **Reutilización:** Misma contraseña en múltiples servicios (breach en uno = acceso a todos)<br>❌ **Cambios predecibles:** Si cambias "Password1" a "Password2" (patrón evidente)|
|contraseña fuerte - características|✅ **Mínimo 12-16 caracteres:** Preferentemente 16+ (exponencial contra fuerza bruta)<br>✅ **Variedad de caracteres:**<br>- Mayúsculas (A-Z)<br>- Minúsculas (a-z)<br>- Números (0-9)<br>- Símbolos especiales (!@#$%^&*)<br>✅ **Sin información personal:** Nada que alguien pueda adivinar<br>✅ **Sin palabras diccionario:** Ábuscar palabras reales<br>✅ **Única para cada servicio:** Gestores de contraseñas ayudan con esto<br>✅ **Aleatoria o memorablemente aleatoria:** Combinaciones sin patrón evidente<br><br>**Ejemplo débil:** "Maria2024"<br>**Ejemplo fuerte:** "Tr0p1c@l!Giraff3&Sky" (16 caracteres, variedad, sin patrón, sin info personal)|
|entropía de contraseña|**Definición:** Medida matemática de aleatoriedad/seguridad de contraseña<br><br>**Cálculo:** Entropía = log₂(tamaño_alfabeto ^ longitud)<br>- Tamaño alfabeto = cantidad de caracteres posibles<br>- Longitud = cantidad de caracteres en contraseña<br><br>**Ejemplos entropía:**<br>- "12345678" (8 números) = 26.6 bits = **MUY DÉBIL**<br>- "Abc12345" (8 caracteres variados) = 47.6 bits = **DÉBIL**<br>- "Tr0p1c@lGiraff3Sky" (18 caracteres variados) = **MUY FUERTE**<br><br>**Regla práctica:**<br>- < 30 bits = Débil (se rompe en segundos)<br>- 30-60 bits = Aceptable (se rompe en horas/días)<br>- > 60 bits = Fuerte (se rompe en siglos)<br>- > 80 bits = Muy fuerte (protege incluso contra computadoras del futuro)|
|tendencia moderna: frases de contraseña|**Concepto:** Usar frase memorable en lugar de carácter aleatorio<br><br>**Ventajas:**<br>- Más fácil recordar<br>- Mayor entropía con menos "ruido"<br>- Menos propenso a patrón visual<br><br>**Ejemplos:**<br>- ❌ Débil: "Mi gato es bonito" (palabra diccionario, sin variedad)<br>- ✅ Fuerte: "Mi g@t0 c0me 7 p3sc@d0s y duerme bajo la luna" (más larga, variedad, significado personal)<br>- ✅ Mejor aún: "C@fé-Lun@-Gir@ff@-7-3sc@l3r@s!" (longitud, símbolos, números, capital)<br><br>**Recomendación NIST (estándar seguridad actual):** Frases largas y significativas > contraseñas cortas complejas|
|cálculo de tiempo rotura|**Tiempo aproximado de ataque fuerza bruta:**<br><br>Suposición: 1 billón intentos/segundo (computadora poderosa)<br><br>- "12345678" = < 1 milisegundo (RIESGO CRÍTICO)<br>- "Abc12345" = 1 segundo (RIESGO)<br>- "12caracteres_variados" = 12 horas (PELIGROSO)<br>- "16caracteres_muy_variados" = 12 millones años ✅<br>- "Frase de 20 caracteres fuerte" = imposible de romper en tiempo útil ✅<br><br>**Nota:** Estos cálculos mejoran si contraseña tiene hash salted (almacenamiento seguro)|

### 🔹 Políticas y Buenas Prácticas

|Idea clave|Desarrollo rápido|
|---|---|
|política de contraseñas|**Definición:** Directrices que establece una organización para la creación, gestión y cambio de contraseñas<br><br>**Elementos típicos:**<br>- **Longitud mínima:** Generalmente 12-16 caracteres<br>- **Complejidad:** Combinación de mayúsculas, minúsculas, números, símbolos<br>- **Caducidad:** Cambio cada X meses (tendencia moderna: NO cambiar periódicamente, solo si comprometida)<br>- **Historial:** No reutilizar últimas N contraseñas<br>- **Bloqueo:** Tras N intentos fallidos<br>- **Contraseña maestra:** Política para gestores de contraseñas<br>- **Prohibiciones:** No incluir usuario/nombre, sin información personal<br><br>**Ejemplo política NIST actual (2021):**<br>- Mínimo 8 caracteres (sin límite máximo)<br>- NO requerir cambios periódicos<br>- SÍ cambiar si hay sospecha de compromiso<br>- Validar contra diccionarios comunes (rechazar si en "top 10 millones contraseñas hackeds")<br>- Permitir pasos de recuperación (correo, teléfono)|
|guías de buenas prácticas|**Para usuarios:**<br>1. Crear contraseña única para cada servicio importante<br>2. No compartir contraseña (ni siquiera con administradores TI)<br>3. No escribir en papel (o si es necesario, guardar seguro)<br>4. Cambiar si sospecha compromiso (no cambios periódicos)<br>5. Usar gestor de contraseñas confiable<br>6. Activar autenticación multifactor (MFA) siempre que esté disponible<br>7. Verificar URL antes de ingresar contraseña (phishing)<br>8. No usar redes Wi-Fi públicas sin VPN para tareas sensibles<br>9. Mantener dispositivos actualizados (protege contra keyloggers)<br>10. Usar frases memorables en lugar de caracteres aleatorios si es posible<br><br>**Para administradores/organizaciones:**<br>1. No almacenar contraseñas en texto plano (usar hash salted)<br>2. Implementar gestores de contraseñas corporativos<br>3. Capacitar usuarios en seguridad de contraseñas<br>4. Auditar logs de acceso fallidos<br>5. Implementar bloqueo automático tras intentos fallidos<br>6. Ofrecer recuperación segura (correo verificado, preguntas seguridad)<br>7. Notificar si contraseña aparece en breach públicos<br>8. Requerir MFA para accesos críticos<br>9. Usar SSO (Single Sign-On) para reducir cantidad contraseñas a recordar<br>10. Revisar política según estándares actuales (NIST, OWASP)|
|tendencia moderna: cambios periódicos|**Antiguo recomendación:** Cambiar contraseña cada 30/60/90 días<br>**Justificación anterior:** Limitar ventana si contraseña comprometida<br><br>**Problemas detectados:**<br>- Usuarios crean contraseñas débiles (cansancio cambios)<br>- Patrones predecibles ("Password1" → "Password2" → "Password3")<br>- Mayor esfuerzo sin beneficio real<br>- Usuarios escriben en papel por frustración<br><br>**Nueva recomendación (NIST 2021):**<br>✅ NO cambiar periódicamente<br>✅ SÍ cambiar INMEDIATAMENTE si sospecha de compromiso<br>✅ Usar contraseñas fuertes únicas (elimina necesidad cambios)<br>✅ Usar gestores de contraseñas (almacenamiento seguro)<br>✅ Usar MFA (mitiga riesgo incluso si contraseña robada)<br><br>**Resultado:** Mejor seguridad con menos fricción para usuarios|

### 🔹 Gestores de Contraseñas

|Idea clave|Desarrollo rápido|
|---|---|
|qué es|**Definición:** Software que almacena, cifra y gestiona contraseñas de forma segura<br><br>**Funcionamiento básico:**<br>1. Usuario crea cuenta en gestor (contraseña maestra única)<br>2. Gestor cifra todas las contraseñas guardadas (AES-256)<br>3. Usuario solo necesita recordar contraseña maestra<br>4. Gestor genera y rellena contraseñas automáticamente<br>5. Base de datos cifrada sincronizada en dispositivos<br><br>**Principio:** Una contraseña fuerte protege acceso a muchas contraseñas|
|funciones principales|**Almacenamiento seguro:**<br>- Cifra contraseñas con AES-256 o similar<br>- Almacenamiento local o en nube sincronizado<br>- Protegido por contraseña maestra única<br><br>**Generador de contraseñas:**<br>- Crea contraseñas aleatorias fuertes<br>- Configurable: longitud, caracteres, símbolos<br>- Cumple políticas de complejidad organizacional<br><br>**Control de caducidad:**<br>- Rastreo de antigüedad de contraseñas<br>- Alertas cuando contraseña caduca<br>- Histórico de cambios<br><br>**Garantía de seguridad:**<br>- Encriptación end-to-end (en algunos gestores)<br>- Sincronización segura entre dispositivos<br>- Protección contra malware<br>- Auditoría de acceso a contraseñas|
|funciones adicionales avanzadas|**Recuperación de cuenta:**<br>- Códigos de recuperación (backup si olvida maestra)<br>- Correo electrónico de recuperación<br>- Preguntas de seguridad<br><br>**Integración con navegadores:**<br>- Relleno automático en formularios web<br>- Extensiones para Firefox, Chrome, Safari, Edge<br>- Aplicaciones móviles (iOS, Android)<br><br>**Análisis de vulnerabilidades:**<br>- Identifica contraseñas débiles<br>- Alerta si contraseña aparece en breach públicos (Dark Web Monitor)<br>- Sugiere cambio de contraseña comprometida<br>- Detecta reutilización (misma contraseña en múltiples sitios)<br><br>**Gestión de datos sensibles:**<br>- No solo contraseñas: tarjetas de crédito, documentos, notas cifradas<br>- Almacenamiento de información de emergencia<br>- Compartir credenciales entre miembros familia/equipo (encriptado)<br><br>**Autenticación multifactor (MFA):**<br>- Generador TOTP (Time-based One-Time Passwords)<br>- Códigos 2FA integrados<br>- Backup codes almacenados<br><br>**Auditoría y seguridad:**<br>- Logs de acceso a contraseñas<br>- Sincronización encriptada end-to-end<br>- Sin acceso servidor a datos descifrados (si usa E2E)|

### 🔹 Tipos de Gestores de Contraseñas

|Idea clave|Desarrollo rápido|
|---|---|
|gestores basados en nube|**Características:**<br>- Acceso desde cualquier dispositivo (web, móvil, desktop)<br>- Sincronización automática<br>- Recuperación automática si olvida contraseña<br>- Backups gestionados por proveedor<br><br>**Ventajas:**<br>- Comodidad máxima<br>- Acceso desde cualquier lugar<br>- No necesita backup manual<br>- Interfaz moderna y polida<br><br>**Riesgos:**<br>- Depende de confianza en proveedor<br>- Base de datos en servidores externo (si son hackeados...)<br>- Require conexión internet<br>- Privacidad: proveedor potencialmente puede ver tus datos (si no es E2E)<br><br>**Ejemplos:** Bitwarden (recomendado, open source, E2E), 1Password, LastPass, Dashlane|
|gestores locales (offline)|**Características:**<br>- Almacenamiento solo en tu computadora<br>- Sin sincronización automática<br>- Sin conexión internet requerida<br>- Control total sobre datos<br><br>**Ventajas:**<br>- Máxima privacidad (datos nunca salen dispositivo)<br>- No depende de proveedor online<br>- Funciona sin internet<br>- Control total<br><br>**Riesgos:**<br>- Menor comodidad (no sincroniza automáticamente)<br>- Backup manual necesario<br>- Acceso solo desde esa computadora<br>- Si disco falla = pérdida de contraseñas (a menos que hayas hecho backup)<br>- Menos actualizaciones de seguridad<br><br>**Ejemplos:** KeePass (gratis, open source, muy seguro), Password Safe|
|gestores híbridos (nube + local)|**Características:**<br>- Almacenamiento local de base de datos<br>- Opción de sincronizar a nube (Dropbox, Google Drive)<br>- Control local con conveniencia nube<br><br>**Ventajas:**<br>- Balance privacidad + comodidad<br>- Control sobre qué sincronizar<br>- Acceso multiplataforma si lo deseas<br>- Privacidad + conveniencia<br><br>**Riesgos:**<br>- Complejidad de configuración<br>- Sincronización puede fallar<br>- Depende de servicio nube (Dropbox, etc.) si usas sincronización<br><br>**Ejemplos:** KeePass con sincronización Dropbox, Bitwarden (opción self-hosted)|
|gestores corporativos|**Características:**<br>- Solución empresarial con administración centralizada<br>- Control por políticas IT<br>- Integración con directorio corporativo (LDAP, Active Directory)<br>- Auditoría y reporte de accesos<br>- MFA integrado obligatorio<br><br>**Ventajas:**<br>- Cumplimiento normativo (GDPR, ISO 27001)<br>- Control centralizado IT<br>- Auditoría completa de accesos<br>- Seguridad consistente en organización<br>- Recuperación estructurada<br><br>**Riesgos:**<br>- Menos privacidad (IT puede auditar)<br>- Dependencia de infraestructura corporativa<br>- Costo significativo<br><br>**Ejemplos:** Bitwarden Business, 1Password Teams, Dashlane Teams, CyberArk, Okta Vault|

### 🔹 Comparativa de Gestores Populares

|Gestor|Tipo|Plataformas|E2E|Precio|Auditoría|Mejor para|
|---|---|---|---|---|---|---|
|**Bitwarden**|Nube/Local|Web, móvil, desktop|✅ Sí|Gratis/Premium|✅ Open source|Usuarios preocupados privacidad, presupuesto limitado|
|**1Password**|Nube|Web, móvil, desktop|✅ Sí|$$$|✅ Auditorías regulares|Profesionales, familias, empresas|
|**LastPass**|Nube|Web, móvil, desktop|✅ Parcial|$$/Premium|⚠️ Múltiples brechas|NO RECOMENDADO actualmente|
|**KeePass**|Local|Desktop (plugin móvil)|N/A|Gratis|✅ Open source|Máxima privacidad, sin conexión|
|**Dashlane**|Nube|Web, móvil, desktop|✅ Sí|$$|✅ Buena|Usuarios que quieren comodidad|
|**Okta Vault**|Corporativo|Integración SSO|✅ Sí|Empresarial|✅ Completa|Grandes organizaciones|

### 🔹 Seguridad de la Contraseña Maestra

|Idea clave|Desarrollo rápido|
|---|---|
|importancia crítica|**Tu contraseña maestra es la llave a TODO** → Si la comprometen, todas tus contraseñas están en riesgo<br><br>**Debe ser:**<br>- MUY fuerte (máxima entropía, 16+ caracteres)<br>- Única (nunca usada en otro lado)<br>- NO escribida en papel (memorizable)<br>- Protegida como si fuera acceso a banco|
|mejores prácticas maestra|1. **Frase larga y única:** "C@fé-Lun@s-Gir@ff@s-Escalar-Montañas-7-Veces!"<br>2. **Memorable pero imposible de adivinar:** Significado personal pero no información pública<br>3. **Sin información pública:** No usar nombres, fechas, mascotas conocidas<br>4. **No escribir en papel:** Memorizar completamente<br>5. **Si TIENES que escribir:** Guardar en lugar físicamente seguro (caja fuerte, banco)<br>6. **No usar para nada más:** Completamente única<br>7. **Cambiar solo si sospecha compromiso:** No cambios periódicos<br>8. **Usar MFA para acceso gestor:** Si el gestor lo permite, agregar MFA adicional|
|recuperación de maestra|**Códigos de recuperación:**<br>- Gestor proporciona códigos (típicamente 10-20)<br>- Cada código permite resetear maestra si la olvidas<br>- **CRÍTICO:** Guardar en lugar seguro diferente de maestra<br>- Si olvidas maestra Y pierdes códigos = datos permanentemente perdidos<br><br>**Opciones almacenamiento códigos:**<br>- Caja fuerte física (mejor)<br>- Email de recuperación (encriptado)<br>- Depósito seguridad banco (paranoia máxima)<br>- Compartir con persona confiable (riesgo: debe ser confiable 100%)|

### 🔹 Casos de Uso Prácticos

|Idea clave|Desarrollo rápido|
|---|---|
|caso 1: usuario individual|**Escenario:** Estudiante universitario con múltiples cuentas<br>**Solución:** Bitwarden o 1Password<br>**Pasos:**<br>1. Crear cuenta en Bitwarden<br>2. Establecer contraseña maestra fuerte<br>3. Guardar códigos recuperación en lugar seguro<br>4. Generar contraseña única para cada servicio (Moodle, correo, GitHub, etc.)<br>5. Instalar extensión navegador para relleno automático<br>6. Importar contraseñas anteriores si existen<br>7. Usar MFA en servicios críticos (correo, banca)<br><br>**Beneficio:** Seguridad mejorada sin complejidad adicional|
|caso 2: familia compartida|**Escenario:** Familia con múltiples dispositivos (padres, hijos)<br>**Solución:** 1Password Family o Bitwarden Premium<br>**Pasos:**<br>1. Padre crea plan familiar<br>2. Cada miembro tiene su cuenta personal<br>3. Opcionalmente: crear bóveda compartida (contraseñas WiFi, servicios comunes)<br>4. Configurar permisos según edad/confianza<br>5. Cada uno con su contraseña maestra única<br>6. Auditar accesos ocasionalmente<br><br>**Beneficio:** Seguridad + conveniencia, sin exposición de contraseñas individuales|
|caso 3: organización/equipo|**Escenario:** Equipo de desarrollo con acceso compartido a servidores<br>**Solución:** Bitwarden Teams o 1Password Teams<br>**Pasos:**<br>1. Administrador configura equipo<br>2. Crear bóvedas compartidas por proyecto<br>3. Asignar permisos granulares (quién accede qué)<br>4. Activar auditoría completa de accesos<br>5. Requisito MFA para miembros<br>6. Rotación de credenciales cuando alguien abandona equipo<br>7. Revisar accesos periódicamente<br><br>**Beneficio:** Seguridad corporativa sin compartir credenciales en Slack/email|
|caso 4: máxima privacidad|**Escenario:** Persona muy preocupada por privacidad<br>**Solución:** KeePass instalado localmente + sincronización Dropbox encriptada<br>**Pasos:**<br>1. Instalar KeePass en computadora principal<br>2. Crear base de datos con contraseña maestra fuerte<br>3. Generar contraseñas únicas<br>4. Hacer backup manual a USB (guardar en caja fuerte)<br>5. Opcionalmente: sincronizar a Dropbox pero base de datos YA está cifrada<br>6. En móvil: usar KeePass app con sincronización Dropbox<br>7. Nunca conectarse a nube sin necesidad<br><br>**Beneficio:** Control total, privacidad máxima, sin depender de terceros|

### 🔹 Conclusión

|Idea clave|Desarrollo rápido|
|---|---|
|importancia estratégica|Las contraseñas son **la primera línea de defensa** contra acceso no autorizado a activos digitales|
|gestores de contraseñas son esenciales|**Ya es imposible recordar contraseñas únicas fuertes para todos los servicios** → Los gestores son solución moderna recomendada (no opcional)|
|equilibrio seguridad-usabilidad|Contraseña fuerte + gestor de contraseñas = **máxima seguridad con mínima fricción** (mejor que contraseña débil fácil de recordar)|
|cambio de tendencias|La industria pasó de "cambiar cada 90 días" a "cambiar solo si comprometida" (mejor seguridad con menos trabajo)|
|autenticación multifactor es complemento|MFA (contraseña + segundo factor) mitiga riesgo incluso si contraseña es robada → **Combinación ideal:** Contraseña fuerte + MFA|
|responsabilidad compartida|**Usuarios:** Mantener contraseña maestra segura / **Organizaciones:** Implementar gestores seguros y políticas actualizadas|
|en contexto universitario|Instituciones deben **proporcionar gestores corporativos o guías** para estudiantes/docentes, especialmente para acceso a datos académicos sensibles|

---

## ⭐ Puntos importantes

- **Las contraseñas débiles son la causa #1 de brechas de seguridad** → Mayor esfuerzo en contraseña fuerte tiene ROI altísimo
- **Un gestor de contraseñas es herramienta esencial moderna**, no lujo → Permitir contraseñas únicas fuertes sin memorización
- **La contraseña maestra es crítica:** Igual protección que contraseña banca (MUY fuerte, única, memorizada, nunca escrita)
- **Cambios periódicos NO mejoran seguridad:** Causa contraseñas débiles y patrones predecibles → Solo cambiar si comprometida
- **Entropía es concepto clave:** Contraseña de 16 caracteres variados >> contraseña de 8 caracteres complejos
- **Frases memorables > caracteres aleatorios:** "C@fé-Lun@s-Escalar-7-Veces" es más fuerte Y fácil recordar que "K9#mP2@wQ!"
- **MFA es defensa contra robo:** Incluso si contraseña robada, segundo factor protege (teléfono, TOTP, biometría)
- **No reutilizar contraseñas:** Breach en servicio B no compromete servicio A si usaste contraseña diferente
- **Gestor local (KeePass) > Nube insegura, pero Nube segura (Bitwarden E2E) > Gestor local sin backup**
- **Autenticación = Identificación + Verificación:** Contraseña solo hace verificación; necesita ID para identificación completa

---

## ❓ Dudas

### ¿Cuál es la diferencia entre autenticación y autorización?

|Aspecto|Autenticación|Autorización|
|---|---|---|
|**Pregunta**|¿Eres quién dices ser?|¿Qué estás autorizado a hacer?|
|**Función**|Verifica identidad|Verifica permisos|
|**Mecanismo**|Contraseña, biometría, certificado|Roles, grupos, reglas de acceso|
|**Ejemplo**|Login con usuario/contraseña|Usuario puede ver reportes pero no editarlos|
|**Fallo de seguridad**|Atacante accede con tus credenciales|Usuario accede a datos fuera de su autorización|

**Ambas son necesarias:** Sin autenticación, cualquiera puede acceder / Sin autorización, usuario autenticado accede a TODO

### ¿Qué hacer si creo que mi contraseña fue comprometida?

1. **Inmediatamente:**<br>
    
    - Cambiar contraseña EN ESE SERVICIO (no en otros)<br>
    - Usar contraseña completamente nueva (no parecida a anterior)<br>
2. **Evaluar daño potencial:**<br>
    
    - ¿Es servicio financiero/sensible? (máxima prioridad)<br>
    - ¿Tenía información personal en cuenta?<br>
    - ¿Reutilizaste en otros servicios? (sí = problema)<br>
3. **Proteger otras cuentas:**<br>
    
    - Si reutilizaste contraseña → cambiar en TODOS esos servicios<br>
    - Si tienes gestor → ver si detectó ya reutilización (algunos avisos)<br>
4. **Monitoreo posterior:**<br>
    
    - Verificar fraude en tarjetas/banco (si fue servicio financiero)<br>
    - Usar have I been pwned? (haveibeenpwned.com) para verificar si email aparece en brechas<br>
    - Activar alertas en gestor para monitoreo continuo<br>
5. **No necesita:**<br>
    
    - Cambiar contraseñas en servicios que NO estén en riesgo<br>
    - Cambiar contraseña maestra del gestor (a menos que esa fue comprometida)<br>

### ¿Bitwarden es seguro? ¿Puedo confiar en una empresa con mis contraseñas?

**Sí, Bitwarden es seguro porque:**

1. **Open source:** Código puede ser auditado por cualquiera<br>
2. **E2E encryption:** Bitwarden NO puede ver tus contraseñas (ni siquiera empleados pueden)<br>
3. **Auditorías independientes:** Terceros auditan seguridad regularmente<br>
4. **No hay credenciales en texto plano:** Todo cifrado AES-256<br>
5. **Baseada en estándares:** Usa protocolos criptográficos probados<br>

**Cómo funciona la confianza:**

- Contraseña maestra se transforma en clave de cifrado (en TU dispositivo)<br>
- Tus contraseñas se cifran con esa clave (en TU dispositivo)<br>
- Se envía cifrado a servidores Bitwarden<br>
- Servidores guardan blob cifrado (no pueden descifrar incluso si quisieran)<br>
- Solo TÚ tienes la clave para descifrar<br>

**Riesgo residual:**

- Si contraseña maestra es débil → Atacante podría forzarla<br>
- Si dispositivo tiene malware → Malware podría capturar contraseña maestra cuando la escribes<br>
- Pero esto es riesgo del usuario, no del gestor<br>

**Comparación:**

- Recordar 100 contraseñas = todas débiles (para poder recordarlas)<br>
- Gestor confiable = 1 contraseña fuerte protege 100 contraseñas fuertes<br>
- Riesgo gestor inseguro < Riesgo contraseñas débiles reutilizadas

### ¿Debo guardar contraseñas de recuperación en gestor?

**NO, guardarlas en gestor sería error de diseño:**

**Razón:** Si olvidas contraseña maestra Y contraseñas recuperación están en el gestor = **no puedes acceder al gestor para obtener códigos de recuperación = pérdida permanente**

**Dónde guardarlas:**

- ✅ **Mejor:** Caja fuerte física (casa o banco)<br>
- ✅ **Bueno:** Email encriptado enviado a ti mismo (con backup)<br>
- ✅ **Aceptable:** Documento impreso en lugar seguro<br>
- ❌ **Malo:** Pegado en post-it en monitor<br>
- ❌ **TERRIBLE:** Compartir en email/Slack/cloud público<br>

**Regla:** Códigos recuperación fuera del gestor, contraseñas dentro

### ¿Necesito MFA si uso gestor de contraseñas?

**Sí, definitivamente:**

**MFA protege contra:**

1. **Si contraseña es robada:** Atacante aún necesita segundo factor (teléfono)<br>
2. **Si contraseña maestra adivinada:** Servidor requiere MFA antes de acceso<br>
3. **Malware en dispositivo:** Malware roba contraseña pero no puede acceder sin MFA en otro dispositivo<br>

**¿Significa que gestor es inseguro?**<br> NO. Significa que **defensa en capas es mejor que defensa única**

**Ideal:** Contraseña fuerte + MFA + Gestor seguro = Combinación máxima seguridad

---

## 🔗 Conexiones

- **Contraseñas ↔ Autenticación:** Contraseña es mecanismo de autenticación (factor de conocimiento)
- **Contraseñas ↔ Certificados:** Combinación = autenticación fuerte (contraseña + certificado digital)
- **Gestores ↔ Cifrado:** Los gestores usan cifrado asimétrico/simétrico para proteger datos
- **Contraseña maestra ↔ PKI:** Es similar a clave privada en certificados (llave maestra)
- **Riesgos de contraseña ↔ Modelo CIDAT:** Contraseña débil compromete confidencialidad e integridad
- **MFA ↔ Autenticación multifactor:** Contraseña + segundo factor mitiga riesgos de robo de contraseña
- **Gestores corporativos ↔ Gobernanza:** Las organizaciones implementan gestores como control de ciberseguridad
- **Política de contraseñas ↔ Cumplimiento normativo:** Las políticas deben alinearse con NIST, GDPR, ISO 27001
- **Contraseñas ↔ Ingeniería social:** Contraseñas débiles + phishing = combinación letal (usuario puede revelar)
- **Autenticación ↔ Control de acceso:** Autenticación es primer paso; autorización es el segundo
- **Gestores ↔ HTTPS/VPN:** La contraseña maestra debe transmitirse por HTTPS, acceso remoto por VPN

---

## 🧾 Resumen rápido

**Gestión de Contraseñas en 5 pasos:**

1. **Entiende el riesgo:** Contraseña débil = acceso a todos tus datos / Contraseña robada = suplantación identidad
2. **Crea contraseña fuerte:** 16+ caracteres, variedad, única para cada servicio, frase memorable (no aleatoria)
3. **Usa gestor de contraseñas:** Bitwarden (recomendado), 1Password (alternativa premium), o KeePass (máxima privacidad)
4. **Protege contraseña maestra:** Memorízala, nunca escribas, única a todos, MFA en gestor si disponible
5. **Guarda códigos recuperación:** Lugar físico seguro separado del gestor (caja fuerte, no en email)

**Evaluación de fortaleza de contraseña:**

```
❌ DÉBIL:       "password123", "Maria2024", "MyCompany2024"
⚠️ ACEPTABLE:   "Tr0p1c@l!2024", "C@fé_Gir@ffas"
✅ FUERTE:      "C@fé-Lun@s-Escalar-7-Veces-Por-Mes!"
✅ MUY FUERTE:  "Mi gato-Negro come-Pescado bajo la-Luna-Azul-7!"
```

**Tabla decisión: Qué gestor elegir**

```
¿Quieres máxima privacidad?         → KeePass (local)
¿Quieres facilidad + buen precio?   → Bitwarden (nube, E2E)
¿Quieres máximo premium?            → 1Password (caro pero bueno)
¿Eres empresa?                      → Bitwarden Teams o 1Password Business
¿No puedes pagar?                   → Bitwarden Free (generoso)
```

---
