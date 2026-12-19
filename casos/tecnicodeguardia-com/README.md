# Análisis OSINT & Threat Intelligence: `tecnicodeguardia[.]com`

* **Objetivo:** `tecnicodeguardia[.]com` (`www[.]tecnicodeguardia[.]com`)
* **Atribución observada:** JustAnswer LLC
* **Enfoque:** Recolección pasiva (DNS, WHOIS/RDAP, Certificate Transparency, Wayback Machine, HTTP Headers) y evaluación de interfaz / dark patterns
* **Fecha de análisis:** Diciembre de 2026
* **Estado:** Finalizado

---

## 📋 Resumen Ejecutivo

El dominio `tecnicodeguardia[.]com` opera como un embudo comercial orientado a la asistencia técnica remota y la contratación de una suscripción recurrente. Mediante recolección pasiva y análisis de interfaz se comprobó atribución registral, de red, de cabeceras HTTP y de marca vinculada a **JustAnswer LLC**.

* **Riesgo de malware / phishing anónimo:** **Bajo / No observado.** No se detectaron indicios de suplantación anónima, descarga de binarios maliciosos ni robo de credenciales no atribuido.
* **Riesgo comercial / fricción para el usuario:** **Moderado-Alto.** El flujo utiliza un chatbot guiado con indicadores de urgencia (cuenta regresiva), una tarifa de prueba introductoria de **AR$1.500** que deriva en una suscripción recurrente de **AR$31.000/mes**, y un aviso de consentimiento de baja prominencia visual (letra pequeña y bajo contraste) ubicado debajo del botón principal de pago (`Prueba Ahora`), sin casilla de verificación independiente.

---

## 🎯 Alcance y Metodología

El análisis se ejecutó bajo criterios **100% pasivos, éticos y reproducibles**:

* **Consultas ejecutadas:** Resolución DNS (`dig`), registros WHOIS/RDAP, transparencia de certificados (`Cert Spotter`), historial web (`Wayback Machine / CDX API`) e inspección de cabeceras HTTP y cookies (`curl`).
* **Exclusiones deliberadas:** No se realizaron escaneos activos de puertos (`nmap`) ni enumeración por fuerza bruta (`ffuf`) sobre infraestructura de terceros.
* **Criterio analítico:** Separación estricta entre **hechos verificados** en fuentes públicas/capturas, **análisis técnico** y **limitaciones** propias del enfoque pasivo.

---

## 🔍 Hallazgos Principales

### 1. Infraestructura y Atribución
* **Registrador y Titular:** Registrado vía `101domain GRS Limited` (IANA ID 1011) a nombre de **JustAnswer LLC** (Covina, CA, EE. UU.). Creado el `2025-07-24` y con vencimiento el `2027-07-24`.
* **DNS y CDN:** Delegado a Cloudflare (`corey.ns.cloudflare.com`, `treasure.ns.cloudflare.com`), resolviendo a IPs Anycast de borde. Sin registros `MX` ni `TXT` expuestos en el dominio raíz.
* **Cabeceras y Cookies:** Identificadores propios de la plataforma JustAnswer (`JAAnonymousGUID`, `JAAnonymousVisitKey`, `JAAnonymousVisit`, `PearlUserLoggingKeyUnencoded`), worker `rule-engine-javatar-tecnicodeguardia-master` y políticas CSP que apuntan a `*.justanswer.com` y `log.justanswer.com`.

### 2. Historial de Archivo (Wayback Machine)
* **2011 – 2018:** El dominio tuvo ciclos previos bajo la marca *"técnico de guardia"* (con enlaces de descarga de software en 2011) y una etapa posterior en página de estacionamiento/alojamiento de **OVH**.
* **2025 – 2026:** Reactivación bajo el registro actual de JustAnswer LLC como embudo de captación de soporte técnico.

### 3. Embudo Comercial y Diseño de Consentimiento (UX)
* **Rutas observadas:** `/tg-hac`, `/help`, `/help/contact-us` y `/membershiponly/`.
* **Atribución visible:** Encabezado *"Powered by JustAnswer"* y líneas telefónicas regionales de soporte (Argentina: `800 666 3381`, España, EE. UU./Canadá, Chile y México).
* **Presentación del consentimiento:** Debajo del botón `Prueba Ahora` se incluye un texto en gris claro y tipografía reducida que vincula el clic con la aceptación de Términos de Servicio, Política de Cookies y mayoría de edad (+18), sin repetir en ese bloque inmediato el cargo mensual posterior de `AR$31.000/mes`.

---

## 📂 Estructura de Archivos

* `informe-osint-tecnicodeguardia[.]com.pdf` — Informe técnico completo con evidencias de terminal y capturas de interfaz.
* `IOCs.md` — Listado estructurado de indicadores observables (dominios, IPs Anycast, cabeceras, cookies y rutas).

---

## ⚖️ Aviso Legal / Disclaimer

Este reporte tiene fines estrictamente educativos, de investigación OSINT defensiva y documentación de portafolio técnico. No constituye asesoramiento jurídico ni afirmación de fraude penal; documenta observaciones técnicas verificables sobre infraestructura pública e interfaz de usuario.
