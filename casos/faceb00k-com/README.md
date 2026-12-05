# Investigación OSINT: `faceb00k.com`

Análisis pasivo de infraestructura, atribución y estado operativo del dominio de *typosquatting* **`faceb00k.com`**.

## Ficha del Caso
* **Objetivo:** `faceb00k.com`
* **Clasificación:** Typosquatting / Domain Parking
* **Fecha de recolección:** 5 de diciembre de 2026 (UTC-3)
* **Analista:** Alejo Geronimo Tomé
* **Estado actual:** Estacionado (sin infraestructura activa de *phishing* ni C2 observada)

## Hallazgos Clave
* **Registro y Titularidad:** Registrado originalmente el `2005-09-13` (expira el `2027-09-13`) a través de *Media Elite Holdings Limited, S.A.* (IANA ID `1114`). La identidad del titular está protegida mediante el servicio fiduciario *Fundacion Privacy Services LTD* (Panamá), lo que establece un límite técnico-legal para la atribución directa a una persona física.
* **Resolución y Hosting:** Delegado en `ns1.hastydns.com` y `ns2.hastydns.com`, resolviendo hacia la dirección IPv4 `69.162.80.61` (*Limestone Networks, Inc.*, AS46475, EE. UU.).
* **Indicadores TXT:** Presenta el registro de verificación de mercado secundario `"godaddyverification-Hod2uU1/w6eKBRHYUP6MKQ--"` (GoDaddy / Afternic) y el parámetro de plataforma `"dbg: src: ds, acme: false"`.
* **Capa TLS / Certificate Transparency:** Logs de `crt.sh` muestran emisión continua de certificados *Let's Encrypt* (subdominios específicos en abril–mayo de 2021 y *wildcard* `*.faceb00k.com` hasta noviembre de 2026). El último certificado expiró el `2026-11-22` sin renovación (`acme: false`).

## Contenido del Directorio
* `Reporte Técnico OSINT - faceb00k.com.pdf` — Informe técnico completo con metodología, análisis por vector y capturas de evidencia.
* `IoC.txt` — Indicadores observables e infraestructura asociada listos para ingesta o correlación.

## Descargo de Responsabilidad
Esta investigación fue realizada exclusivamente mediante técnicas pasivas sobre fuentes abiertas (OSINT) con fines educativos y de inteligencia defensiva, sin interacción intrusiva ni modificación de sistemas de terceros.
