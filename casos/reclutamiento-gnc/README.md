# Investigación OSINT & Análisis de Atribución: Campaña de Reclutamiento Fraudulento (Ofertas de GNC)

- **Objetivo:** Verificación técnica del indicador telefónico `+54 9 11 4409-7029` y análisis de vectores de captación asociados a ofertas laborales falsas (*"playera de GNC"*).
- **Vector / Infraestructura:** Publicaciones anónimas en grupos de empleo de Facebook con derivación directa a mensajería instantánea (WhatsApp).
- **Enfoque:** OSINT pasivo sobre telecomunicaciones, enumeración de plataformas sin interacción, análisis de huella en billeteras virtuales y evaluación de homonimias en registros públicos.
- **Ventana de actividad observada:** Diciembre de 2026.
- **Veredicto operativo:** **Campaña fraudulenta confirmada / Atribución individual abierta (Límite técnico de OSINT pasivo alcanzado; requiere oficio judicial).**

---

## 📋 Resumen Ejecutivo

Se ejecutó una investigación pasiva de inteligencia de fuentes abiertas (OSINT) tras detectar una campaña recurrente de ofertas laborales falsas difundidas desde perfiles anónimos en grupos de empleo de Facebook (con reportes en GBA/Zona Sur y Córdoba Capital). El esquema utiliza la promesa de puestos como *"playera de GNC"* con remuneraciones elevadas para migrar a las postulantes hacia WhatsApp (`+54 9 11 4409-7029`) y exigir material fotográfico o audiovisual de carácter íntimo bajo presión de urgencia.

El relevamiento permitió consolidar el indicador principal, caracterizar el *modus operandi* y delimitar el techo probatorio de las fuentes abiertas:

- **Infraestructura de contacto:** Verificada. Línea móvil activa con prefijo `11` (AMBA, Argentina), asignada inicialmente a Movistar (sujeta a confirmación de titularidad y portabilidad mediante requerimiento judicial).
- **Huella digital y pivotes:** Parcial / No concluyente. El cruce en billetera virtual arroja una identidad parcialmente enmascarada reportada como inactiva, mientras que la enumeración en redes sociales (Instagram y Telegram) devuelve resultados negativos o no vinculables.
- **Atribución personal:** No concluyente. El contraste nominal en fuentes públicas arroja múltiples homónimos homógrafos en la Provincia de Buenos Aires, sin un nexo técnico verificable que permita imputar la línea a una persona física sin intervención judicial.

---

## 🎯 Metodología Aplicada

- **Análisis de Telecomunicaciones y Numeración:** Normalización al formato estándar E.164 (`+5491144097029`), validación de prefijo geográfico (AMBA) y consulta de operadora de origen.
- **Enumeración Pasiva en Plataformas:** Verificación de presencia y metadatos visibles en WhatsApp, consulta de enlaces directos en Telegram (`t.me`) y comprobación de existencia de cuenta en flujos de acceso de Instagram sobre múltiples variantes de formato.
- **Pivote en Billeteras Virtuales:** Consulta pasiva de directorio/transferencia para identificar huellas nominales enmascaradas vinculadas al número móvil sin ejecutar operaciones ni contactos.
- **Análisis de Homonimia y Límites Probatorios:** Contraste de registros públicos abiertos para evaluar coincidencias nominales, descartando inferencias basadas en variables no discriminatorias (cobertura de antenas, cuota de mercado o comportamiento crediticio indirecto).

---

## 🔍 Hallazgos Principales

### 1. Vector de Captación y Modus Operandi (MO)
- **Origen:** Publicaciones anónimas en grupos abiertos de empleo y compraventa en Facebook bajo el señuelo de *"playera de GNC"*.
- **Migración:** Derivación inmediata fuera de la plataforma hacia WhatsApp (`+54 9 11 4409-7029`), utilizando una imagen de perfil genérica (Obelisco, Buenos Aires) sin rasgos fisonómicos identificables.
- **Ingeniería social:** Empleo de un guion de falsa autoridad/urgencia para exigir fotografías o videos de cuerpo completo y contenido explícito como supuesto requisito de selección.

### 2. Correlación Técnica y Huella Digital (OSINT)
- **Línea móvil:** `+54 9 11 4409-7029` (Formato nacional: `011 15-4409-7029`), operadora observada: Movistar (AMBA).
- **Billetera virtual (Mercado Pago):** La consulta pasiva sobre el número devuelve el patrón nominal enmascarado `Ari*** Max*** Paz`, con estado reportado de inactividad prolongada al momento del relevamiento.
- **Redes sociales:** Las pruebas sobre distintas variantes del número en Instagram arrojaron respuesta negativa (`"No se encuentra la cuenta"`), y la consulta en Telegram no devolvió perfiles públicos asociados. No se dispuso de correo electrónico semilla para pivotes adicionales.

### 3. Análisis de Homonimia y Techo de Atribución
- **Multiplicidad nominal:** La búsqueda abierta bajo el nombre completo reconstruido (`PAZ ARIEL MAXIMILIANO`) en jurisdicción bonaerense evidencia al menos tres homónimos de distintos rangos etarios (24, 25 y 50 años).
- **Criterio de rigor:** Dado que una línea prepaga o reciclada puede no coincidir con el titular histórico de una billetera inactiva, y que la densidad de antenas o el historial financiero no vinculan técnicamente un dispositivo con un abonado, se mantiene la atribución individual como **abierta** para evitar falsos positivos.

---

## 📂 Estructura de Archivos

- `Informe OSINT — Campaña de Reclutamiento Fraudulento GNC.pdf` — Informe técnico completo con el desarrollo paso a paso de cada fase, pivotes ejecutados, matriz de verificación y límites probatorios.
- `IOCs.md` — Listado técnico sanitizado de indicadores de compromiso, formatos de numeración y artefactos observados.

---

## ⚖️ Aviso Legal / Descargo de Responsabilidad

Este análisis documenta una investigación pasiva de inteligencia de fuentes abiertas (OSINT) elaborada con fines de prevención, documentación técnica y portafolio profesional. Todos los datos personales identificatorios de terceros (DNI, CUIL/CUIT, domicilios y registros financieros individuales) han sido omitidos deliberadamente. Las coincidencias nominales no verificadas técnicamente se tratan como homonimias contextuales bajo estándares éticos de OSINT; la determinación de titularidad y autoría corresponde exclusivamente al Ministerio Público Fiscal y al Poder Judicial mediante los oficios pertinentes.
