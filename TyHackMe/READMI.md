# Prácticas y Retos OSINT — TryHackMe

Este directorio reúne reportes técnicos de ejercicios, salas y desafíos prácticos resueltos en la plataforma **TryHackMe**.

A diferencia de las investigaciones sobre infraestructura real documentadas en la raíz del repositorio, esta carpeta funciona como un archivo vivo de práctica continua: acá voy subiendo los reportes de aquellos retos que me resultaron entretenidos o interesantes desde lo técnico para probar herramientas, afinar métodos de pivoteo y documentar la cadena de razonamiento paso a paso desde un entorno móvil en **Termux**.

---

## 🎯 Áreas Técnicas Practicadas

Los informes almacenados en este directorio cubren distintas disciplinas de inteligencia de fuentes abiertas y análisis forense básico:

* **Geolocalización (GEOINT / IMINT):** Análisis de entorno urbano, cartelería, arquitectura, verificación mediante mapas/Street View y descarte geográfico por cobertura comercial.
* **Análisis de Metadatos y Documentos:** Inspección de cabeceras EXIF en imágenes (`exiftool`) y extracción de estructuras XML internas (`meta.xml`, `content.xml`) en contenedores de documentos.
* **Enumeración y Pivoteo Digital:** Búsqueda cruzada de nombres de usuario (`user-scanner`), identificación de cuentas vinculadas y rastreo de exposiciones públicas en plataformas sociales.

---

## 🛠️ Stack Operativo

* **Entorno:** Termux (Android)
* **Herramientas principales:** `exiftool`, `unzip`, `user-scanner`, herramientas de análisis web y fuentes abiertas públicas.

---

## 📌 Nota Metodológica

Todos los escenarios contenidos en esta carpeta corresponden a entornos de laboratorio simulados (CTF). Los indicadores, dominios y cuentas mencionados en los reportes pertenecen exclusivamente a los desafíos de la plataforma y no representan incidentes reales.
