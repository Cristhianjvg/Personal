# 🎓 Firmas Digitales, HTTPS y VPN

---

## 🧠 Notas en tiempo real

### 🔹 Firmas digitales

|Idea clave|Desarrollo rápido|
|---|---|
|tipos|**Firma electrónica simple:**<br>- No garantiza identidad del firmante<br>- No garantiza integridad del documento<br>- Puede impugnarse fácilmente<br>- Ejemplos: aceptar términos con clic, marcar casilla, firma escaneada<br>- **Validez jurídica:** Limitada o nula<br><br>**Firma electrónica avanzada:**<br>- Cumple requisitos técnicos y legales de seguridad<br>- Garantiza autenticidad e integridad<br>- Proporciona cierto nivel de no repudio<br>- Ejemplos: firma digital con certificado no cualificado, firma biométrica con validación técnica<br>- **Validez jurídica:** Media (depende de contexto)<br><br>**Firma electrónica cualificada:**<br>- Tiene **máxima validez jurídica** (equivalente a firma manuscrita)<br>- Garantiza autenticidad, integridad y no repudio con pruebas probatorias<br>- Emitida bajo normativa eIDAS<br>- Ejemplos: firma con DNI electrónico (España), firma con tarjeta criptográfica de certificado cualificado, firma biométrica cualificada<br>- **Validez jurídica:** Total (valor legal en procedimientos administrativos)|
|comparativa|\| Tipo \| Autenticidad \| Integridad \| No repudio \| Validez jurídica \|<br>\| Firma simple \| ❌ No \| ❌ No \| ❌ No \| Baja \|<br>\| Firma avanzada \| ✓ Sí \| ✓ Sí \| ✓ Parcial \| Media \|<br>\| Firma cualificada \| ✅ Sí \| ✅ Sí \| ✅ Sí \| Alta/Total \||
|ejemplos prac|**Firma avanzada:** Un empleado firma digitalmente su contrato laboral utilizando certificado de la empresa. La firma tiene valor interno pero requiere prueba adicional en caso de disputa.<br><br>**Firma cualificada:** Un ciudadano accede a su historial médico con su DNI electrónico, realiza una solicitud de atención que firma con certificado cualificado. La administración sanitaria reconoce esta firma como válida legalmente sin necesidad de prueba adicional.<br><br>**Otro ejemplo cualificada:** Firma de trámites administrativos (solicitud de subsidios, permisos de construcción, contrataciones públicas) donde la administración requiere máxima validez legal.|
|contexto universitario|En instituciones universitarias se pueden usar:<br>- **Firmas simples:** Aceptación de términos de uso en plataformas educativas<br>- **Firmas avanzadas:** Certificados internos para documentos académicos<br>- **Firmas cualificadas:** Títulos académicos oficiales, certificados de grado, documentos que deben tener validez legal|

### 🔹 HTTPS y VPN

|Idea clave|Desarrollo rápido|
|---|---|
|diferencia fundamental|**HTTPS:** Protege la **comunicación entre cliente y servidor web** (capa de transporte)<br>**VPN:** Crea un **túnel privado de toda la conexión de red** del dispositivo (capa de red)<br><br>HTTPS es **protocolo específico para web**, VPN es **solución de red integral**<br><br>**HTTPS protege:** Lo que se transmite en esa conexión web específica<br>**VPN protege:** Todo el tráfico de red (web, email, transferencias, etc.)|

### 🔹 HTTPS (HTTP Secure)

|Idea clave|Desarrollo rápido|
|---|---|
|qué es|Protocolo de comunicación segura entre navegador cliente y servidor web<br>**Fórmula:** HTTP + TLS/SSL = HTTPS<br>SSL (Secure Sockets Layer) y TLS (Transport Layer Security) son **protocolos criptográficos** que cifran la comunicación|
|funcionamiento|1. **Cliente solicita conexión** al servidor web (https://ejemplo.com)<br>2. **Servidor presenta certificado digital** (identidad del servidor)<br>3. **Cliente valida certificado** contra CAs conocidas (cadena de confianza)<br>4. **Intercambio de claves:** Acuerdan clave de cifrado simétrica (más rápido)<br>5. **Conexión cifrada:** Todo el tráfico se cifra con clave simétrica<br>6. **Cierre seguro:** Se cierra la sesión eliminando claves|
|indicadores|**Candado verde 🔒** en la barra de direcciones<br>**"https://"** en la URL<br>**Certificado válido** del servidor (sin errores de fecha o dominio)<br>En algunos navegadores: nombre de la organización visible|
|validez|Certificado de servidor típicamente válido por **1 año** (algunos proveedores ofrecen 2-3 años)<br>**Renovación:** Antes de que expire para mantener servicio sin interrupciones<br>**Advertencia del navegador:** Si certificado está expirado o no válido|
|ventajas|Confidencialidad: los datos están cifrados y no pueden ser interceptados<br>Autenticidad: valida identidad real del servidor (no un impostor)<br>Integridad: detecta si datos fueron modificados en tránsito<br>SEO: Google prioriza sitios con HTTPS<br>Confianza: usuarios ven candado verde|
|problemas comunes|**Certificado autofirmado:** Servidor crea su propio certificado sin validación de CA → Navegador muestra advertencia (no valida identidad real)<br>**Certificado expirado:** Necesita renovación<br>**Dominio incorrecto:** Certificado emitido para dominio diferente<br>**Cadena de confianza rota:** CA intermedia no es confiable|
|casos de uso|Todos los sitios web modernos (banca, email, redes sociales, comercio electrónico)<br>APIs REST que requieren seguridad<br>Cualquier transmisión de información sensible (contraseñas, datos personales, transacciones)|

### 🔹 VPN (Red Privada Virtual)

|Idea clave|Desarrollo rápido|
|---|---|
|qué es|**Red Privada Virtual:** Tecnología que permite conectar dos partes utilizando una red pública (Internet) de forma que **parezca una red privada única**<br>Se crea un **túnel cifrado** entre cliente y servidor VPN<br>Todo el tráfico de red pasa por este túnel protegido<br>El usuario parece estar físicamente en la red privada aunque esté en otro lugar|
|funcionamiento|1. **Usuario inicia aplicación VPN** en su dispositivo<br>2. **Establece conexión** con servidor VPN (con autenticación)<br>3. **Se crea un túnel cifrado** entre dispositivo y servidor VPN<br>4. **Servidor VPN actúa como intermediario:** Recibe todo el tráfico del usuario y lo reenvía a destino final<br>5. **Respuestas regresan** a través del túnel de forma segura<br>6. **Al usuario le parece** que está en la red privada (ve otros dispositivos, servidores, impresoras, etc.)|
|ejemplo práctico|**Empleado remoto conectándose a red corporativa:**<br>- Empleado en casa se conecta a VPN corporativa<br>- Instala aplicación VPN en su laptop<br>- Se autentica con credenciales corporativas<br>- Establece túnel cifrado con servidor VPN de la empresa<br>- Ahora puede ver y acceder a:<br> - Servidores internos de la empresa<br> - Archivos compartidos en red<br> - Impresoras de la oficina<br> - Aplicaciones internas (sistemas de RRHH, contabilidad, etc.)<br>- Todo su tráfico está protegido y autenticado|
|ventajas|**Acceso remoto seguro:** Empleados itinerantes pueden acceder a recursos corporativos desde cualquier lugar<br>**Cifrado integral:** Protege confidencialidad de todos los datos transmitidos<br>**Protección en redes públicas:** Reduce riesgos en Wi-Fi públicas (cafeterías, aeropuertos, hoteles)<br>**Flexibilidad:** Compatible con múltiples dispositivos (PC, portátil, móvil, tablet)<br>**Autenticación fuerte:** Requiere credenciales y certificados para conexión<br>**Anonimato:** En VPNs comerciales, oculta IP real del usuario|
|inconvenientes|**Coste:** Implementar VPN corporativa requiere hardware, licencias y personal especializado (IT administrators)<br>**Rendimiento:** El cifrado y procesamiento pueden reducir velocidad de conexión<br>**Complejidad de gestión:** Requiere mantenimiento, actualizaciones de seguridad, escalabilidad<br>**Riesgo de propagación de malware:** Si un dispositivo conectado a VPN tiene malware, el virus puede propagarse a toda la red corporativa (el dispositivo se ve como parte de la red interna)<br>**Congestión de ancho de banda:** Muchos usuarios conectados simultáneamente pueden saturar servidor VPN<br>**Compatibilidad:** Algunos servicios online pueden bloquear conexiones VPN (ej: algunos bancos detectan VPN)|
|tipos de VPN|**VPN de acceso remoto:**<br>- Un empleado/usuario se conecta desde cualquier ubicación a la red corporativa<br>- Utiliza aplicación instalada en su dispositivo<br>- Se conecta con servidor VPN de la empresa<br>- **Caso de uso:** Teletrabajo, trabajo nómada, empleados en terreno<br><br>**VPN sitio a sitio (Site-to-Site):**<br>- Conecta dos **redes locales completas** entre sí<br>- Ejemplo: oficina matriz conectada con sucursal en otra ciudad<br>- Requiere configuración en routers de ambos sitios<br>- **Ventaja:** Transparente para usuarios, no requiere software cliente<br><br>**VPN comercial/personal (VPN consumer):**<br>- Servicio contratado a proveedor externo (NordVPN, ExpressVPN, Surfshark, etc.)<br>- No usa servidor corporativo sino servidores del proveedor<br>- **Funcionalidad principal:** Oculta IP real del usuario, añade anonimato, acceso a contenido geobloqueado<br>- **Uso:** Privacidad en navegación, evitar restricciones geográficas<br>- **Riesgo:** Depende de confianza en proveedor (acceso a todos tus datos)<br><br>**VPN en la nube:**<br>- Permite a empleados acceder de forma segura a recursos corporativos alojados en servicios cloud (AWS, Azure, Google Cloud)<br>- Combinación de VPN + acceso a nube<br>- **Ventaja:** Escalabilidad, flexible según demanda<br><br>**VPN integrada en navegadores:**<br>- Algunos navegadores (Opera, Brave) incluyen VPN nativa<br>- Solo aplica al tráfico del navegador (no todo el dispositivo)<br>- **Cifrado doble:** HTTPS + VPN del navegador = máxima privacidad en web<br>- **Limitación:** Solo protege ese navegador específico, no email, aplicaciones, etc.|

### 🔹 HTTPS vs VPN: ¿Cuál usar?

|Aspecto|HTTPS|VPN|
|---|---|---|
|**Capa de protección**|Aplicación/Transporte|Red|
|**Qué protege**|Comunicación web específica|Todo el tráfico de red|
|**Certificado**|Valida identidad del servidor|No necesariamente valida identidad|
|**VPN con certificado autofirmado**|❌ Navegador avisa|✓ VPN sigue funcionando (pero sin validación de identidad)|
|**Uso principal**|Navegación web segura, e-commerce|Acceso remoto a red privada, privacidad integral|
|**Requisitos**|Solo navegador estándar|Aplicación VPN instalada|
|**Rendimiento**|Mínimo impacto|Puede reducir velocidad|
|**Mejor para**|Webs, servicios online|Empleados remotos, privacidad total|
|**Ideal**|Ambos simultáneamente (HTTPS + VPN)|Máxima seguridad y privacidad|

### 🔹 Seguridad en contexto universitario

|Idea clave|Desarrollo rápido|
|---|---|
|HTTPS en campus|**Imprescindible** en:<br>- Portal académico (autenticación estudiantes)<br>- Plataformas de e-learning (acceso a contenidos)<br>- Sistema de calificaciones<br>- Portales de matrícula y pagos<br>**Beneficio:** Protege credenciales de acceso de estudiantes y docentes|
|VPN universitaria|**Útil para:**<br>- Acceso a recursos académicos desde fuera del campus (bases de datos, revistas científicas, bibliotecas digitales)<br>- Trabajos en remoto de docentes e investigadores<br>- Acceso a laboratorios virtuales desde casa<br>**Típicamente:** Instituciones grandes ofrecen VPN para estudiantes/docentes con credenciales universitarias|
|Wi-Fi público en campus|**Riesgos:**<br>- Red abierta sin encriptación<br>- Posible eavesdropping (escucha de tráfico)<br>- Ataques man-in-the-middle<br>**Protección:**<br>- Usar HTTPS siempre en navegación<br>- Considerar VPN personal para máxima privacidad<br>- No acceder a servicios sensibles en Wi-Fi público|
|recomendaciones|1. **Usar HTTPS:** Obligatorio para acceder a servicios universitarios<br>2. **VPN en conexiones públicas:** Si accedes desde cafés, bibliotecas públicas, etc.<br>3. **No compartir credenciales:** Especialmente en dispositivos públicos<br>4. **Mantener software actualizado:** Sistema operativo, navegador, aplicaciones<br>5. **Usar autenticación multifactor:** Si la universidad lo ofrece (especialmente para servicios críticos)|

### 🔹 Conclusión

|Idea clave|Desarrollo rápido|
|---|---|
|importancia estratégica|**HTTPS y VPN son complementarias** en la estrategia de seguridad digital moderna|
|alcance de protección|**HTTPS:** Punto a punto (cliente-servidor web) / **VPN:** Integral (toda la red del usuario)|
|confianza en transacciones|Las **firmas digitales cualificadas** junto con **HTTPS** fundamentan la confianza en transacciones electrónicas y administrativas|
|flexibilidad de trabajo|**VPN + HTTPS** permiten trabajo remoto seguro sin comprometer acceso a recursos corporativos/académicos|
|privacidad personal|VPN comerciales ofrecen privacidad en navegación, pero requieren confianza en proveedor|
|futuro híbrido|Combinación de HTTPS, VPN, y autenticación multifactor es el estándar de seguridad en entornos modernos (corporativo, educativo, financiero)|

---

## ⭐ Puntos importantes

- **Firma simple NO tiene validez legal**, firma avanzada es **intermedia**, firma cualificada es **equivalente a manuscrita**
- **HTTPS protege LA COMUNICACIÓN web específica**, VPN protege **TODO el tráfico de red** del dispositivo
- **Certificado SSL/TLS en HTTPS** valida identidad del servidor contra Autoridades de Certificación confiables
- **VPN crea un túnel cifrado** que hace parecer al usuario que está en la red privada aunque esté remoto
- **Certificado autofirmado en VPN:** No valida identidad pero VPN sigue protegiendo (sin garantía de quién es servidor)
- **VPN con certificado autofirmado ≠ Falta de seguridad**, pero **sin validación de identidad del servidor**
- **VPN corporativa vs comercial:** Corporativa = acceso a recursos internos / Comercial = privacidad y anonimato
- **Riesgo crítico de malware en VPN:** Un dispositivo infectado puede contaminar toda la red corporativa a través del túnel
- **HTTPS + VPN simultaneamente = máxima seguridad** (cifrado en dos capas)
- **Wi-Fi pública sin VPN es peligrosa** → Usar HTTPS siempre, mejor con VPN adicional

---

## ❓ Dudas

### ¿Por qué un certificado autofirmado en VPN no valida identidad pero HTTPS sí requiere validación?

**HTTPS:**

- Se usa con **navegadores públicos** donde usuarios desconocidos se conectan
- **Riesgo alto** de que alguien intente suplantar la identidad del servidor
- **Navegador valida contra CAs confiables** para asegurar que es el servidor real
- Si no hubiera validación: **cualquiera podría crear un sitio falso** y robar datos

**VPN:**

- Se usa en **contexto controlado** (empleados de empresa, usuarios autenticados)
- Se requiere **autenticación previa** (usuario + contraseña + certificado cliente)
- Aunque servidor no sea validado por CA, cliente ya **confía en la organización**
- El riesgo es **diferente** (más sobre integridad de datos que sobre suplantación de identidad)

**Conclusión:** HTTPS = confianza de desconocidos / VPN = confianza en entorno conocido

### ¿Cuándo debería usar VPN comercial?

**Sí usar VPN comercial cuando:**

- Conectas desde Wi-Fi pública (cafetería, aeropuerto, hotel)
- Necesitas privacidad contra tu ISP o administrador de red
- Quieres acceder a contenido geobloqueado
- Valoras tu privacidad en navegación

**No es necesario si:**

- Solo accedes a servicios HTTPS (ya están cifrados)
- Estás en red corporativa/académica con controles propios
- Accedes desde casa con router personal seguro

**Riesgo importante:** VPN comercial ve TODO tu tráfico → Depende de confianza en proveedor

### ¿Qué diferencia hay entre usar HTTPS solo vs HTTPS + VPN?

|Escenario|Protección|Riesgos residuales|
|---|---|---|
|**HTTPS solo**|Cifra datos en tránsito|ISP ve que visitas cierto sitio (no contenido)|
||Valida identidad servidor|Posible filtrado por ubicación/contenido|
|**HTTPS + VPN**|Cifra datos en tránsito ✓|Depende de confianza en proveedor VPN|
||Valida servidor ✓|VPN ve a dónde se conecta|
||Oculta destino a ISP ✓|Menos privacidad si proveedor VPN no es confiable|

**Conclusión:** HTTPS + VPN = máxima privacidad, aunque requiere confiar en proveedor VPN

### ¿Cómo sé si mi VPN es segura?

- **Auditorías independientes:** Busca auditorías de seguridad públicas
- **Política de no registros:** Proveedor debe afirmar que NO guarda logs
- **Transparencia:** Empresa tiene política clara de privacidad
- **Sede en país sin vigilancia:** Mejor si está en país con leyes de privacidad fuertes
- **Open source:** Código abierto permite que expertos verifiquen seguridad
- **Ejemplos confiables:** ProtonVPN, Mullvad, IVPN (enfoque privacidad)

---

## 🔗 Conexiones

- **Firmas digitales ↔ Certificados:** Las firmas cualificadas usan certificados emitidos por CAs confiables
- **HTTPS ↔ Certificados de servidor:** HTTPS valida identidad del servidor usando certificados digitales
- **VPN ↔ Autenticación:** VPN requiere credenciales antes de permitir túnel (autenticación previa)
- **HTTPS ↔ Confidencialidad:** HTTPS es parte de la dimensión CIDAT (confidencialidad en tránsito)
- **VPN ↔ Acceso remoto:** VPN es el mecanismo técnico que permite teletrabajo seguro
- **Firma simple vs cualificada ↔ Contexto legal:** La validez jurídica depende del tipo de firma y contexto
- **Criptografía asimétrica ↔ HTTPS y firmas:** Ambos usan criptografía de clave pública/privada
- **VPN comercial ↔ Privacidad:** Las VPNs personales son herramientas de privacidad contra terceros (no contra CA)
- **Malware ↔ VPN:** El cifrado de VPN protege contra escuchas, pero NO contra malware en el dispositivo
- **Seguridad en capas:** HTTPS (capa aplicación) + VPN (capa red) = defensa en profundidad

---

## 🧾 Resumen rápido

**Firmas Digitales en 3 niveles:**

```
Firma Simple      → Sin garantías legales (aceptar términos web)
Firma Avanzada    → Garantías técnicas, validez media (documentos internos)
Firma Cualificada → Equivalente manuscrita, máxima validez legal (trámites oficiales)
```

**HTTPS vs VPN en una tabla:**

```
HTTPS: Capa de aplicación → Cifra comunicación web ↔ Valida servidor
VPN:   Capa de red        → Cifra todo tráfico     ↔ No necesariamente valida
```

**Cuándo usar cada uno:**

```
HTTPS          = Obligatorio para todos (navegación web segura)
VPN corporativa = Teletrabajo y acceso remoto a recursos internos
VPN comercial  = Privacidad en Wi-Fi pública, anonimato en navegación
Ambas juntas   = Máxima seguridad y privacidad
```

**Flujo de seguridad en transacciones:**

```
Usuario autenticado → HTTPS → Servidor validado → Firma digital cualificada
          ↓                          ↓                      ↓
    Credenciales        Certificado SSL/TLS          Certificado CA
         seguras         (servidor confiable)     (máxima validez legal)
```

---