# 🎓 Certificados y Firma Digital

---

## 🧠 Notas en tiempo real

### 🔹 Certificados digitales

| Idea clave         | Desarrollo rápido                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| qué es             | Identificación electrónica emitida por una autoridad de certificación (CA)<br>Valida la **autenticidad** de una persona, empresa o servidor<br>Frecuentemente presentado en forma de archivo digital<br>Contiene información personal y claves criptográficas                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| utilidades         | 1. **Autenticación segura:** Identificación fiable de personas, empresas o sistemas en entornos digitales<br>2. **Firma digital:** Sustituye a la firma manuscrita en documentos y transacciones electrónicas<br>3. **Cifrado de comunicaciones:** Proteger la información transmitida entre dos partes mediante encriptación<br>4. **No repudio:** Garantiza que el firmante no puede negar la autoría del documento                                                                                                                                                                                                                                                                                                                             |
| tipos              | **Según tipo de identidad:**<br>- Certificados de persona física (DNI, pasaporte)<br>- Certificados de persona jurídica (empresa)<br>- Certificados de entidad (organismos públicos)<br><br>**Según su cualificación:**<br>- Certificados simples: identificación básica<br>- Certificados cualificados: valor jurídico en trámites oficiales<br><br>**Según ámbito de aplicación:**<br>- Certificados de servidor (HTTPS, SSL/TLS)<br>- Certificados de pertenencia a empresa<br>- Certificados de representante/apoderado<br><br>**Según soporte de almacenamiento:**<br>- **Software:** Guardado en ordenador, disco duro, USB<br>- **Hardware:** Almacenado en tarjeta criptográfica (DNI electrónico, tarjeta inteligente) - mayor seguridad |
| quién puede emitir | **Autoridades de Certificación (CA):** Entidades especializadas en emitir certificados digitales<br>**Requisitos:** Deben ser auditadas y cumplir normativas internacionales (ISO 27001, ETSI)<br>**Ejemplos:** FNMT-RCM (España), Verisign, Globalsign, DigiCert<br>**Cadena de confianza:** Las CA están respaldadas por Autoridades de Certificación Raíz (Root CA)                                                                                                                                                                                                                                                                                                                                                                            |
| validez temporal   | **Período de validez:** Generalmente entre 1 a 3 años<br>**Renovación:** Debe renovarse antes de expirar para mantener servicios activos<br>**Revocación:** Puede ser revocada si se compromete la clave privada o se detecta fraude<br>**Verificación:** Se comprueba mediante listas de revocación (CRL) o OCSP                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| estructura         | **Información que contiene:**<br>- Identificación del titular (nombre, DNI, email)<br>- Clave pública<br>- Identificación de la CA emisora<br>- Período de validez<br>- Número de serie único<br>- Firma digital de la CA<br>**Formato estándar:** X.509 (certificados en formato .cer, .pfx, .pem)                                                                                                                                                                                                                                                                                                                                                                                                                                               |

### 🔹 Cartera de credenciales

|Idea clave|Desarrollo rápido|
|---|---|
|cartera digital|**Definición:** Aplicaciones software que permiten almacenar y utilizar documentos digitales de forma segura<br>**Ejemplos de documentos:** DNI electrónico, títulos académicos, tarjetas de fidelización, criptomonedas, pasaportes digitales<br>**Funcionalidad:** Acceso rápido a credenciales sin necesidad de documentos físicos|
|cartera de credenciales|**Definición:** Sistemas especializados que almacenan credenciales digitales verificables de forma segura<br>**Ejemplos:** Cédula de identidad, licencia de conducir, certificados médicos, permisos profesionales<br>**Ventaja:** Credenciales emitidas por autoridades que pueden verificarse en tiempo real<br>**Interoperabilidad:** Compatible con sistemas y servicios públicos y privados|
|cartera fría|**Características:**<br>- Funcionamiento sin conexión a internet<br>- Requiere dispositivo físico específico (USB, tarjeta inteligente, DNI electrónico)<br>- **Mayor seguridad** contra ataques remotos<br>- Ideal para: almacenamiento de documentos críticos, claves de acceso, fondos en criptomonedas<br>**Desventaja:** Menos práctica para uso diario frecuente|
|cartera caliente|**Características:**<br>- Aplicaciones móviles o web conectadas a internet<br>- Acceso rápido y fácil desde cualquier dispositivo<br>- Sincronización automática<br>- **Menor seguridad** que carteras frías (vulnerable a ataques remotos)<br>**Ventaja:** Comodidad y disponibilidad inmediata<br>**Uso ideal:** Documentos de acceso frecuente, aplicaciones diarias|
|diferencias clave|**Cartera fría vs Cartera caliente:**<br>- Fría: Seguridad máxima, sin internet, menos accesible<br>- Caliente: Comodidad máxima, con internet, más vulnerable<br>**Estrategia recomendada:** Usar ambas según criticidad (fría para documentos valiosos, caliente para uso diario)|

### 🔹 Cifrado

|Idea clave|Desarrollo rápido|
|---|---|
|qué es|Proceso que transforma datos legibles en un formato ilegible/codificado para protegerlos de acceso no autorizado<br>**Objetivo:** Garantizar la confidencialidad de la información durante su transmisión o almacenamiento<br>**Componentes:** Datos originales + algoritmo de cifrado + clave = Datos cifrados|
|tipos de cifrado|![[Cifrado simetrico y Asimetrico.png]]<br><br>**Cifrado simétrico:**<br>- Usa la **misma clave** para cifrar y descifrar<br>- Rápido y eficiente<br>- Ejemplos: AES-256, DES, 3DES<br>- Problema: Distribución segura de la clave entre partes<br>- Uso: Protección de datos en reposo<br><br>**Cifrado asimétrico (criptografía de clave pública):**<br>- Usa **dos claves diferentes:** clave pública (compartida) y clave privada (secreta)<br>- La información cifrada con la clave pública solo se descifra con la clave privada (y viceversa)<br>- Ejemplos: RSA, ECDSA, DSA<br>- Ventaja: No requiere compartir claves secretas<br>- Uso: Firma digital, intercambio seguro de claves, autenticación<br><br>**Cifrado híbrido:**<br>- Combina ambos métodos<br>- Se usa cifrado asimétrico para intercambiar clave simétrica<br>- Se usa cifrado simétrico para los datos (más rápido)<br>- Uso: HTTPS, SSL/TLS|
|certificados digitales|**Relación con cifrado asimétrico:**<br>Los certificados digitales utilizan **criptografía asimétrica** para garantizar:<br>1. **Autenticidad:** Verifica identidad del titular mediante firma digital de la CA<br>2. **Integridad:** Asegura que los datos no han sido modificados<br>3. **No repudio:** El firmante no puede negar la autoría (responsabilidad legal)<br><br>**Proceso de firma digital con certificado:**<br>1. Se crea un hash de los datos (resumen criptográfico)<br>2. El hash se cifra con la clave privada del firmante<br>3. Se envía el documento + firma digital + certificado<br>4. El receptor verifica con la clave pública del certificado<br><br>**Garantías legales:** Los certificados cualificados tienen valor jurídico en procesos administrativos|

### 🔹 Infraestructura de clave pública (PKI)

|Idea clave|Desarrollo rápido|
|---|---|
|qué es|**PKI (Public Key Infrastructure):** Sistema que gestiona certificados digitales y claves criptográficas en entornos de gran escala<br>**Componentes principales:**<br>1. **CA (Autoridad Certificadora):** Emite y gestiona certificados<br>2. **RA (Autoridad de Registro):** Verifica identidad de solicitantes<br>3. **Repositorio:** Almacén central de certificados<br>4. **Servicio de revocación:** CRL o OCSP para verificar validez<br>5. **Usuarios:** Poseedores de certificados|
|cadena de confianza|**Estructura jerárquica:**<br>- **Root CA (CA Raíz):** Certifica a CAs intermedias (confía en sí misma)<br>- **CA Intermedias:** Emiten certificados a usuarios finales<br>- **Certificados de servidor:** Para HTTPS y servicios web<br>- **Certificados de usuario:** Para firma digital y autenticación<br><br>**Verificación:** El navegador/sistema verifica la firma de cada nivel hasta llegar a la CA Raíz confiable|
|estándares|**Formatos:** X.509 (estándar internacional para certificados digitales)<br>**Algoritmos:** RSA (2048, 4096 bits), ECDSA (elíptico, más eficiente)<br>**Protocolos:** SSL/TLS (comunicación segura), OCSP (verificación de revocación)<br>**Normativas:** ETSI (europea), NIST (estadounidense), ISO 27001|

### 🔹 Aplicaciones prácticas

|Idea clave|Desarrollo rápido|
|---|---|
|HTTPS y SSL/TLS|**Certificados de servidor:** Protegen la conexión entre navegador y servidor web<br>**Proceso:** El servidor presenta su certificado, el cliente lo verifica, se establece conexión cifrada<br>**Indicador:** Candado verde en navegador + "https://"<br>**Renovación:** Típicamente anual|
|banca electrónica|**Uso:** Autenticación de usuarios y firma de transacciones<br>**Certificados:** Cualificados con valor jurídico<br>**Seguridad:** Autenticación multifactor (usuario + certificado + contraseña)<br>**Garantía legal:** Las transacciones firmadas digitalmente tienen validez jurídica|
|firma de documentos|**Documentos PDF:** Firmados digitalmente para garantizar autenticidad e integridad<br>**Trámites administrativos:** Expedientes, solicitudes, contrataciones públicas<br>**Evidencia:** Permite demostrar quién firmo y cuándo (timestamp)<br>**Validez jurídica:** Certificados cualificados confieren validez legal equivalente a firma manuscrita|
|sistemas de identidad|**DNI electrónico:** Contiene certificado digital cualificado para firma y autenticación<br>**Pasaporte digital:** Credencial verificable para viajes y trámites internacionales<br>**Certificados de empleado:** Para acceso a sistemas corporativos y firma de documentos internos|
|criptomonedas|**Billeteras digitales:** Usan criptografía asimétrica para proteger fondos<br>**Claves privadas:** Acceso exclusivo al dinero digital (equivalente a contraseña maestra)<br>**Carteras:** Frías (máxima seguridad) o calientes (máxima comodidad)<br>**Riesgo:** Pérdida de clave privada = pérdida permanente de fondos|

### 🔹 Conclusión

|Idea clave|Desarrollo rápido|
|---|---|
|importancia estratégica|Los certificados y firma digital son **pilares de la confianza digital** en transacciones electrónicas, administrativas y financieras|
|seguridad integral|Combinan **autenticidad, integridad, confidencialidad y no repudio** mediante criptografía asimétrica y infraestructura PKI|
|aplicación universal|Presentes en navegadores web (HTTPS), banca digital, trámites administrativos, criptomonedas y dispositivos móviles|
|evolución digital|Las carteras digitales representan el futuro: consolidación de documentos en formato electrónico verificable y seguro|
|cumplimiento normativo|Certificados cualificados garantizan validez jurídica en procesos administrativos y legales (GDPR, eIDAS)|

---

## ⭐ Puntos importantes

- Los **certificados digitales son documentos de identidad electrónica** que garantizan autenticidad en transacciones digitales
- La **criptografía asimétrica (clave pública/privada) es la base** de certificados y firma digital
- **Cifrado simétrico** es rápido pero requiere compartir claves; **asimétrico** es más seguro pero más lento
- **Carteras frías = máxima seguridad, carteras calientes = máxima comodidad** → elegir según el caso de uso
- **Certificados cualificados tienen valor jurídico** en trámites administrativos y legales
- **HTTPS utiliza certificados de servidor** para proteger comunicaciones entre usuario y sitio web
- **PKI es el sistema que gestiona** toda la infraestructura de confianza digital a nivel organizacional
- **No repudio = garantía legal** de que quien firmó no puede negar su autoría
- **Timestamp en firma digital** permite demostrar cuándo se realizó la firma (prueba temporal)

---

## ❓ Dudas

### ¿Cuál es la diferencia entre cifrado simétrico y asimétrico?

|Aspecto|Cifrado Simétrico|Cifrado Asimétrico|
|---|---|---|
|**Claves**|Una clave compartida|Clave pública + privada|
|**Velocidad**|Muy rápido|Más lento|
|**Distribución de claves**|Difícil y riesgosa|Segura (clave pública puede compartirse)|
|**Casos de uso**|Datos en reposo, archivos locales|Firma digital, intercambio de claves|
|**Ejemplo**|AES-256|RSA, ECDSA|

### ¿Qué información contiene un certificado digital?

1. Nombre e identificación del titular
2. Clave pública del titular
3. Nombre de la Autoridad Certificadora (CA)
4. Período de validez (fecha inicio y fin)
5. Número de serie único
6. Firma digital de la CA
7. Extensiones adicionales (usos permitidos, restricciones)

### ¿Por qué un certificado cualificado es más valioso que uno simple?

- **Certificado simple:** Solo identifica, no tiene valor legal
- **Certificado cualificado:** Emitido bajo regulación (eIDAS), tiene valor jurídico equivalente a firma manuscrita en trámites administrativos y legales

### ¿Qué pasa si pierdo mi cartera fría?

- **Si está protegida con contraseña:** El atacante no puede acceder sin ella
- **Si es una criptomoneda sin backup:** Pérdida permanente de fondos (imposible recuperar)
- **Recomendación:** Hacer backup de la clave privada en lugar seguro

---

## 🔗 Conexiones

- **Certificados ↔ Ciberseguridad:** Los certificados son controles de **autenticidad e integridad** en el modelo CIDAT
- **Criptografía ↔ Confianza digital:** La criptografía asimétrica es la base de toda infraestructura de certificados
- **PKI ↔ Escala empresarial:** Las organizaciones implementan PKI para gestionar certificados de miles de usuarios
- **Firma digital ↔ No repudio:** La firma digital proporciona evidencia legal de autoría (aspecto crucial en transacciones)
- **HTTPS ↔ Certificados de servidor:** Cada sitio web seguro usa un certificado digital para identificarse
- **Carteras digitales ↔ Identidad digital:** Representan el futuro consolidado de documentos e identidad en formato digital
- **DNI electrónico ↔ Autenticación:** Contiene certificados que permiten acceder a servicios públicos y privados
- **Criptomonedas ↔ Claves asimétricas:** Las billeteras usan criptografía para controlar acceso a fondos digitales

---

## 🧾 Resumen rápido

**Certificados y Firma Digital en 5 conceptos clave:**

1. **Certificado Digital:** Documento electrónico de identidad emitido por una CA que garantiza autenticidad
2. **Criptografía Asimétrica:** Sistema de clave pública/privada que fundamenta certificados y firma digital
3. **Firma Digital:** Técnica que sustituye firma manuscrita, garantizando autenticidad, integridad y no repudio
4. **Carteras Digitales:** Aplicaciones que almacenan credenciales y documentos (frías = seguras, calientes = cómodas)
5. **PKI:** Infraestructura que gestiona toda la cadena de confianza digital (CA → certificados → usuarios)

**Flujo de una firma digital:**

```
Documento + Clave privada → Firma digital → Documento + Firma + Certificado                                                            ↓

garantizado
```
---