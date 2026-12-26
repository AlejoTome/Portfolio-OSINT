# Caso de Estudio OSINT — Análisis Pasivo de Infraestructura de Correo (Versión Sanitizada)

> **AVISO DE PRIVACIDAD Y ANONIMIZACIÓN**
> Este repositorio/documento contiene una **versión sanitizada y totalmente anónima** de un expediente técnico de Fase I (OSINT pasivo) elaborado con fines educativos y de portafolio profesional.
> * Todos los nombres propios, organizaciones, dominios, direcciones de correo electrónico, servidores DNS específicos, fechas exactas y hashes criptográficos originales fueron **reemplazados o redactados** (placeholders `[REDACTED]`).
> * No se publican capturas de pantalla originales ni datos personales de terceros (ni denunciantes ni titulares registrales).
> * Este material **no atribuye autoría material** de ningún delito; únicamente demuestra la metodología técnica de recolección pasiva y preservación de evidencia digital.

---

## Alcance metodológico (Fase I — OSINT Pasivo)
El objetivo del ejercicio es documentar, sin interactuar con el emisor ni realizar accesos no autorizados, la infraestructura pública asociada a una dirección de correo reportada en una alerta de posible fraude/suplantación en el sector de reclutamiento industrial.

### Herramientas y técnicas aplicadas
* **WHOIS público:** Verificación de fecha de alta, vigencia, agente registrador y delegación DNS.
* **Resolución DNS autoritativa (`dig @1.1.1.1`):** Auditoría de registros `MX`, `TXT` (`SPF`), `_dmarc` y `A`.
* **Certificate Transparency (`crt.sh`):** Búsqueda histórica de certificados SSL/TLS emitidos para el dominio y subdominios.
* **OSINT de correo (pasivo):** Verificación de huella digital en >130 servicios web mediante *User-Scanner*, *Holehe* y *Blackbird* (omitiendo módulos activos que notifiquen al objetivo).
* **Cadena de custodia (ref. ISO/IEC 27037):** Preservación local de artefactos con cálculo de integridad `SHA-256` y marcas de tiempo en `UTC`.

---

## Hallazgos técnicos (sanitizados)
1. **Dominio descartable:** Alta reciente (`~16 días` previos al reporte) con vigencia mínima de 1 año.
2. **Sin infraestructura operativa:** Registros `MX`, `SPF`, `DMARC` y `A` vacíos al momento de la auditoría.
3. **Sin historial SSL/TLS:** `0` certificados registrados en `crt.sh`.
4. **Identidad emisora sin huella:** Sin perfiles profesionales ni presencia corporativa verificable.
5. **Delimitación probatoria:** Separación explícita entre hechos técnicos verificados e hipótesis investigativas (ej. uso no autorizado de datos personales en el registro vs. registro directo/intermediado).

---

## Estructura de archivos sanitizados
* `informe-osint-dominio-phishing[.]cl.pdf` — Informe técnico anonimizado de muestra (sin datos personales).
* `IoC.txt` — Plantilla de Indicadores de Compromiso redactados.
* `README.md` — Documentación metodológica y aviso de anonimización.

---

## Fase II (no ejecutada / fuera de alcance)
El análisis forense de cabeceras SMTP originales (`.eml` / cabecera `Received` inicial, `Return-Path`, `Authentication-Results`) requiere el insumo aportado directamente por el receptor afectado o por la autoridad competente. En este caso de estudio, la Fase I se cierra como respaldo documental pasivo.
