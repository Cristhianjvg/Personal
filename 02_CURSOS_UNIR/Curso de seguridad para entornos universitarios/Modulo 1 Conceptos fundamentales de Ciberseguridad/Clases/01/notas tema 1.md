# 🎓 Principios de Ciberseguridad

---

## 🧠 Notas en tiempo real

### 🔹 Activos de información

|Idea clave|Desarrollo rápido|
|---|---|
|tic|Para gestión de datos e información digital: computadores, redes, internet, etc.|
|activo|Componente de un sistema de información susceptible a ataque|
|tipos|**Físicos:** ordenadores, servidores, infraestructura<br>**Lógicos:** bases de datos, archivos, software, aplicaciones<br>**Humanos:** empleados, usuarios, contratistas<br>**Intangibles:** reputación, propiedad intelectual, marca, conocimiento|
|dimensiones|**Física:** estado físico del activo, desgaste, antigüedad<br>**Funcional:** eficacia, confiabilidad, cumplimiento de funciones<br>**Económica:** costes asociados, valor residual, inversión inicial<br>**Estratégica:** aporte del activo al cumplimiento de objetivos organizacionales<br>**Normativa/Legal:** cumplimiento de regulaciones, normas técnicas y requisitos legales aplicables|
|ejemplo|**Mesa despacho:** Física: 2/5, Funcional: 5/5, Económica: 1/5, Estratégica: 1/5, Legal: 3/5 → **Valoración final: 2/5**<br>**Portátil director:** Física: 4/5, Funcional: 5/5, Económica: 4/5, Estratégica: 5/5, Legal: 4/5 → **Valoración final: 4.4/5**<br>**Servidor de datos:** Física: 3/5, Funcional: 5/5, Económica: 5/5, Estratégica: 5/5, Legal: 5/5 → **Valoración final: 4.6/5**|
|dimensiones para ciber|**Confidencialidad (C):** solo usuarios autorizados acceden a la información<br>**Integridad (I):** la información no se modifica sin autorización<br>**Disponibilidad (D):** acceso cuando se requiere<br>**Autenticidad (A):** verificación de identidad de usuarios/datos<br>**Trazabilidad (T):** registro de acciones y auditoría<br><br>**Acrónimo:** CID = triada básica / CIDAT = modelo completo ciberseguridad|
|valorar activo|![[Valoraciones de activos ciberseguridad.png]]<br><br>Escala: **Muy Baja (MB):** 1/5 \| **Baja (B):** 2/5 \| **Media (M):** 3/5 \| **Alta (A):** 4/5 \| **Muy Alta (MA):** 5/5<br>Se evalúa cada dimensión y se obtiene promedio ponderado según criticidad organizacional|
|ejemplo:|**Base de datos clientes:** C=MA, I=MA, D=A, A=MA, T=A → **Riesgo crítico**<br>**Servidor backup:** C=B, I=M, D=MA, A=M, T=M → **Riesgo alto (por disponibilidad)**<br>**Sistema correo interno:** C=M, I=M, D=M, A=A, T=A → **Riesgo medio**<br><br>**Objetivo ciberseguridad:** Proteger la información y activos aplicando controles según su criticidad|

### 🔹 Análisis de riesgos

|Idea clave|Desarrollo rápido|
|---|---|
|vulnerabilidades|Fallos o debilidades en sistemas: errores de software, configuración inadecuada, puertas traseras, protocolos débiles, falta de cifrado, contraseñas por defecto, código obsoleto|
|amenazas|Acción o evento que aprovecha una vulnerabilidad generando efectos negativos: **Ciberataques** (robo, virus, ransomware, phishing), **Sucesos físicos** (incendios, inundaciones, sabotaje), **Errores humanos** (malmanejo de contraseñas, divulgación accidental)|
|incidente seguridad|Materialización de amenaza que aprovecha una vulnerabilidad, causando daño efectivo al activo o servicio|
|riesgo|Probabilidad de que ocurra un incidente × Impacto potencial en los activos/servicios|
|análisis de riesgos|**Fases principales:**<br>1. Identificar criticidad de riesgos<br>2. Valorar cada riesgo (cualitativo/cuantitativo)<br>3. Determinar tolerancia al riesgo (qué se acepta vs. qué tratar)<br>4. Plan de tratamiento: medidas para eliminar, mitigar, transferir o evitar riesgos<br>5. Implementar medidas de seguridad: acciones y mecanismos para proteger activos|
|consiste en|1. **Determinar alcance** del análisis (qué sistemas, áreas, períodos)<br>2. **Identificar activos** y su criticidad (usando modelo CIDAT)<br>3. **Identificar posibles incidentes** de seguridad específicos<br>4. **Analizar riesgo** ante aparición de incidentes (probabilidad × impacto)<br>5. **Determinar nivel de riesgo** (bajo, medio, alto, crítico)<br>6. **Identificar riesgos** aceptables vs. no asumibles|
|ejemplo de análisis|![[Analisis de riesgos.png]]<br><br>**Activo:** Base de datos estudiantes<br>**Amenaza:** Inyección SQL / Acceso no autorizado<br>**Vulnerabilidad:** Software desactualizado + credenciales débiles<br>**Probabilidad:** Media (3/5) - exploits disponibles públicamente<br>**Impacto:** Muy Alto (5/5) - exposición de datos personales<br>**Riesgo Inherente:** 3×5 = 15/25 = ALTO<br>**Control implementado:** Firewall + encriptación<br>**Riesgo Residual:** 1×5 = 5/25 = BAJO<br><br>Puede ser **análisis cualitativo** (descriptivo) o **cuantitativo** (numérico)<br><br>Agregar una columna de vulnerabilidades, riesgo inherente o residual.|
|servicios|**Servicios finalistas:** Presentan funcionalidad directa para cumplimiento de objetivos organizacionales → **Mayor impacto en incidentes**<br>Ejemplos: Aplicaciones que gestionan expedientes, portales para clases online, sistemas de gestión académica<br><br>**Servicios instrumentales:** Dan apoyo a los servicios finalistas; usuarios no interactúan directamente → **Menos críticos funcionalmente pero vitales**<br>Ejemplos: Sistema de correo electrónico interno, servicio de autenticación, herramientas de gestión de recursos humanos, almacenamiento compartido|
|por último|**Vigilancia continua:** Monitoreo constante del entorno de riesgos<br>**Nuevos análisis periódicamente:** Revisar riesgos semestralmente o ante cambios significativos<br>**Reducir puntos de contacto:** Minimizar superficies de ataque (menos servicios expuestos, menos usuarios con privilegios)<br>**Actualización de controles:** Ajustar medidas según nuevas amenazas emergentes|

### 🔹 Medidas de seguridad

| Idea clave       | Desarrollo rápido                                                                                                                                                                                                                                                                                                                                                             |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| tipos de medidas | **Preventivas:** Evitar que ocurra el incidente (firewalls, autenticación, encriptación, formación de usuarios)<br>**Detectivas:** Identificar incidentes cuando ocurren (logs, monitores, IDS/IPS)<br>**Correctivas:** Solucionar daños tras incidente (copias de seguridad, planes de recuperación)<br>**Disuasorias:** Desalentar ataques (sanciones, auditorías visibles) |
| técnicas         | Cifrado de datos, control de acceso, autenticación multifactor, firewalls, antivirus, actualizaciones de seguridad, segmentación de redes, copias de seguridad                                                                                                                                                                                                                |
| organizativas    | Políticas de seguridad, procedimientos de incidentes, formación de usuarios, segregación de responsabilidades, auditorías internas                                                                                                                                                                                                                                            |
| legales          | Cumplimiento normativo (GDPR, ISO 27001), contratos de confidencialidad, términos de servicio                                                                                                                                                                                                                                                                                 |

### 🔹 Tratamiento de riesgos

|Idea clave|Desarrollo rápido|
|---|---|
|eliminar|Desactivar el activo o función que genera riesgo (ej: desactivar puertos USB no utilizados)|
|mitigar|Reducir probabilidad o impacto implementando controles (ej: actualizar software, usar autenticación multifactor) - **Opción más común**|
|transferir|Traspasar el riesgo a terceros mediante seguros o servicios externos (ej: contratar servicio cloud certificado)|
|evitar|No realizar la actividad que genera riesgo (ej: no usar ciertos programas no autorizados)|
|aceptar|Asumir el riesgo residual si es tolerable y está documentado|

### 🔹 Conclusión

|Idea clave|Desarrollo rápido|
|---|---|
|objetivo integral|La ciberseguridad no es un evento puntual, sino un **proceso continuo** de identificación, análisis y tratamiento de riesgos|
|enfoque holístico|Requiere **combinación de técnicas, procesos organizativos y cultura de seguridad** en toda la organización|
|responsabilidad compartida|Todos (TI, directivos, usuarios) tienen rol en protección de información y activos|
|valor estratégico|**Inversión en seguridad = inversión en confianza y sostenibilidad** del servicio o producto|

---

## ⭐ Puntos importantes

- El **análisis de riesgos es fundamental** para priorizar qué activos proteger y cómo
- La **triada CID es base de ciberseguridad**, completada con Autenticidad y Trazabilidad (CIDAT)
- **Vulnerabilidades + Amenazas = Riesgo potencial**; sin control → Incidente real
- **No existe seguridad al 100%** → Objetivo es reducir riesgo a niveles tolerables
- **Valoración de activos determina qué proteger** con mayor rigor según criticidad
- **Monitoreo continuo** es esencial; análisis de riesgos no es único, sino periódico
- **Medidas preventivas siempre prefieren** a correctivas (mejor prevenir que lamentar)

---

## ❓ Dudas

### Pregunta principal

¿Qué podemos hacer para controlar los riesgos que conlleva el uso de las tecnologías de la información en el sector universitario, eliminándolos o, si no fuera posible, al menos, minimizando su impacto?

### Posible respuesta:

1. **Inventario de activos:** Identificar todos los sistemas, datos y recursos críticos
2. **Análisis de riesgos periódico:** Evaluar vulnerabilidades y amenazas específicas del contexto universitario
3. **Plan de medidas escalonadas:** Priorizar controles según criticidad (CIDAT)
4. **Formación y conciencia:** Entrenar usuarios y personal TI en buenas prácticas
5. **Monitoreo y respuesta:** Detectar incidentes rápidamente y tener planes de recuperación
6. **Gobernanza y políticas:** Establecer normas claras de seguridad y responsabilidades
7. **Actualización constante:** Mantener sistemas parchados y medidas actualizadas ante nuevas amenazas

---

## 🔗 Conexiones

- **Activos ↔ Vulnerabilidades:** Los activos son objetivos; las vulnerabilidades son brechas
- **Vulnerabilidades ↔ Amenazas:** Juntas generan riesgos; sin vulnerabilidad, amenaza es inofensiva
- **Riesgos ↔ Medidas de seguridad:** El análisis determina qué medidas implementar
- **CIDAT ↔ Medidas:** Cada dimensión requiere controles específicos
- **Análisis de riesgos ↔ Tratamiento:** Análisis identifica, tratamiento soluciona
- **Servicios finalistas ↔ Criticidad:** Mayor impacto requiere mayor protección

---

## 🧾 Resumen rápido

**Ciberseguridad en 5 puntos:**

1. **Identifica:** Qué tienes (activos) y qué tan valioso es (CIDAT)
2. **Analiza:** Qué te amenaza (vulnerabilidades + amenazas) y con qué probabilidad (riesgos)
3. **Prioriza:** Dónde invertir esfuerzo según tolerancia al riesgo
4. **Protege:** Implementa medidas preventivas, detectivas y correctivas
5. **Supervisa:** Monitorea constantemente y revisa periódicamente

---
