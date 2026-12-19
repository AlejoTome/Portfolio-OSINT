# Verificación OSINT & Threat Intelligence: Outreach Comercial Marvel Rivals (NetEase / Youdao)

* **Objetivo:** Verificación de autenticidad sobre correo de propuesta comercial (`[PAID Collaboration] Marvel Rivals x ARZER`)
* **Entidad atribuida:** NetEase / Youdao (`rd[.]netease[.]com`)
* **Enfoque:** Análisis forense de cabeceras de correo (SPF/DKIM/DMARC/MTA), decodificación UTF-8/Base64 y correlación OSINT de identidad
* **Ventana de campaña evaluada:** 10 de diciembre de 2026 – 15 de enero de 2027
* **Veredicto operativo:** **Legítimo / Luz verde condicionada (Proceder con higiene OPSEC)**

---

## 📋 Resumen Ejecutivo

Se ejecutó una investigación de Threat Intelligence y OSINT a solicitud de un creador de contenido (`ARZER`) tras recibir una propuesta de patrocinio pago para el videojuego **Marvel Rivals**, gestionada aparentemente bajo el entorno de **NetEase / Youdao**. 

El objetivo fue descartar campañas de *spear-phishing* dirigidas a creadores (robo de sesiones de YouTube/Instagram o despliegue de *infostealers* disfrazados de contratos/briefs) y establecer pautas seguras de negociación:

* **Autenticidad de infraestructura:** **Verificada.** Los registros de autenticación (`SPF`, `DKIM` y `DMARC`) pasaron correctamente sobre infraestructura legítima saliente de NetEase (`ntesmail[.]com`) y CDN asociada (`127[.]net`).
* **Riesgo técnico inmediato:** **Bajo.** El mensaje inicial no contiene archivos adjuntos ejecutables ni enlaces maliciosos.
* **Recomendación:** Continuar la negociación exclusivamente dentro del mismo hilo de correo oficial, aplicando controles estrictos ante futuros adjuntos o enlaces externos.

---

## 🎯 Metodología Aplicada

* **Análisis de Cabeceras y Transporte:** Inspección de ruta `Received`, validación criptográfica (`SPF`, `DKIM`, `DMARC`), identificación de servidores MTA salientes, IP de origen y cliente de correo utilizado.
* **Decodificación de Metadatos:** Conversión del campo `From` codificado en MIME UTF-8 / Base64 para identificar el nombre real configurado en la cuenta.
* **OSINT de Identidad y Huella Digital:** Enumeración de nombres de usuario (`user-scanner`) y búsqueda cruzada de variantes en caracteres chinos, *pinyin* y nombre comercial en inglés, separando coincidencias confirmadas de posibles homonimias.

---

## 🔍 Hallazgos Principales

### 1. Cabeceras e Infraestructura de Envío
* **Remitente:** `wb.linsy01[@]rd[.]netease[.]com` (el prefijo `wb.` en entornos corporativos chinos suele corresponder a cuentas externas o contratistas/*waibao*).
* **Autenticación:** `SPF: pass`, `DKIM: pass`, `DMARC: pass`.
* **Servidor MTA y Origen:** Enviado mediante transporte cifrado ESMTPS a través de `mail-m10313119132.xmail.ntesmail[.]com` (`103.131.191[.]32`), con origen en cliente webmail / `MailMasterPC` desde la IP `115.236.116[.]73` (China).
* **Recursos y Contacto:** Imágenes alojadas en `127[.]net` (CDN habitual de NetEase) y contacto de área `YDInfluencers[@]rd[.]netease[.]com`.

### 2. Correlación de Identidad (OSINT)
* **Decodificación del remitente:** El encabezado visible `5p6X50Cd5rqQ` decodifica a **林思宇** (*Lín Sīyŭ* en *pinyin*), mientras que la firma comercial utiliza el nombre en inglés **Samantha Lam** (*Influencer Marketing Manager*).
* **Huella digital:** El identificador `wb.linsy01` presenta una huella pública mínima, consistente con una cuenta operativa laboral recién asignada o interna. Las búsquedas por variantes de *Samantha Lam* y *林思宇* arrojan homónimos (como registros académicos en ORCID vinculados a la Universidad de Soochow o referencias en CUHK), documentados estrictamente como contexto no concluyente para evitar falsos positivos de atribución personal.

### 3. Pautas de Seguridad Operativa (OPSEC)
1. **Mantener el canal verificado:** Responder únicamente en el hilo original de `wb.linsy01[@]rd[.]netease[.]com` (y copias a `YDInfluencers[@]rd[.]netease[.]com`), evitando validar acuerdos por DMs no verificados en redes sociales.
2. **Higiene frente a archivos y briefs:** Bloquear o aislar cualquier archivo comprimido con contraseña, ejecutable o script (`.exe`, `.scr`, `.iso`, `.lnk`) que pudiera enviarse en etapas posteriores.
3. **Formalización contractual:** Documentar por escrito entregables (obra original en Instagram/X, código de pauta por 30 días, Link in Bio por 7 días), tarifa en USD y cesión de derechos antes de producir material final.

---

## 📂 Estructura de Archivos

* `Informe OSINT — Marvel Rivals Outreach Verification.pdf` — Reporte completo de Threat Intelligence y OSINT entregado al peer.
* `IOCs.md` — Listado técnico de artefactos de red, cabeceras, dominios e identificadores observados.

---

## ⚖️ Aviso Legal / Disclaimer

Este análisis documenta una verificación defensiva de seguridad operativa y análisis de cabeceras con fines educativos y de portafolio profesional. Los datos personales no verificados de forma concluyente se tratan como homonimias contextuales bajo estándares éticos de OSINT.
