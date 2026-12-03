# Project Brief — Escuela Sabática App

> **Nombre provisional.** El nombre definitivo de la aplicación está pendiente de decisión.
>
> **Estado del documento:** definición inicial del proyecto. Separa **decisiones confirmadas**, **hipótesis** y **pendientes**. No constituye una especificación técnica definitiva.

- **Repositorio:** <https://github.com/enocpari/escuela-sabatica-app>
- **Fecha:** 2026-12-03

## Contenido

1. [Visión](#1-visión)
2. [Experiencia de estudio](#2-experiencia-de-estudio)
3. [Cuestionarios](#3-cuestionarios)
4. [Repasos](#4-repasos)
5. [Contenido y descargas](#5-contenido-y-descargas)
6. [Idiomas](#6-idiomas)
7. [Almacenamiento y privacidad](#7-almacenamiento-y-privacidad)
8. [Notificaciones](#8-notificaciones)
9. [Widget](#9-widget)
10. [Financiamiento](#10-financiamiento)
11. [Comentarios y valoraciones](#11-comentarios-y-valoraciones)
12. [Open Source](#12-open-source)
13. [Arquitectura preliminar](#13-arquitectura-preliminar)
14. [MVP preliminar](#14-mvp-preliminar)
15. [Riesgos y decisiones pendientes](#15-riesgos-y-decisiones-pendientes)

## 1. Visión

**Decisión confirmada (definición inicial).** Crear una aplicación gratuita para estudiar la Escuela Sabática mediante **lectura**, **podcasts conversacionales** y **cuestionarios interactivos**.

## 2. Experiencia de estudio

Decisiones de producto confirmadas en esta etapa:

- El usuario puede **elegir entre lectura o podcast** para estudiar la lección diaria.
- **Ambas modalidades comparten** las preguntas interactivas, los repasos y el seguimiento del progreso.
- Los podcasts tendrán **dos voces en formato conversacional**.
- La **duración** de cada podcast dependerá de la **complejidad del tema**.
- El **viernes** habrá un **podcast especial de repaso semanal** y un **cuestionario de 12 a 18 preguntas**.

## 3. Cuestionarios

Decisiones confirmadas:

- Una **pregunta por pantalla**.
- **Retroalimentación inmediata**.
- **Explicación de las respuestas**.
- **Indicador de progreso**.
- **Resumen de resultados**.
- **Tipos previstos:** selección múltiple, verdadero/falso, completar espacios, ordenar y relacionar.
- **Prioridad MVP:** el MVP debe priorizar **selección múltiple** y **verdadero/falso**.

## 4. Repasos

Decisiones confirmadas:

- Cada día se revisan las **preguntas del día anterior**.
- El **domingo no tiene repaso anterior**.
- El **viernes incluye el repaso normal y la evaluación semanal**.

## 5. Contenido y descargas

Decisiones confirmadas:

- Cada semana será un **paquete independiente**.
- La **semana actual tendrá prioridad**.
- Se podrá **consultar y descargar contenido de semanas anteriores**.
- **No habrá eliminación automática** de paquetes.
- **No se mostrarán semanas futuras** antes de su publicación.
- Los paquetes incluirán **lecturas, audios, cuestionarios y metadatos**.
- Se contemplan **actualizaciones parciales** y **verificaciones de integridad**.
- El contenido de una semana en un idioma debe estar **completo antes de publicarse**.

## 6. Idiomas

Decisiones confirmadas:

- **Idiomas previstos:** español, inglés, alemán y portugués.
- La **interfaz** y el **idioma del contenido** serán **configuraciones independientes**.

## 7. Almacenamiento y privacidad

Decisiones confirmadas:

- **No habrá cuentas de usuario**.
- El **progreso se almacenará localmente** en el dispositivo.
- Se permitirá **exportar e importar respaldos manualmente**.
- Se contemplará **compatibilidad entre versiones** del formato de respaldo.
- **No se asume sincronización automática en la nube**.

## 8. Notificaciones

Decisiones confirmadas:

- **Notificaciones locales**.
- **Recordatorios configurables** para estudiar y para descargar la nueva lección.
- **No se contempla inicialmente** un sistema de notificaciones push.

## 9. Widget

**Decisión (definición inicial), sujeta a validación técnica:** se contempla un **widget de pantalla de inicio** con:

- Lección actual.
- Progreso.
- Racha de estudio.
- Mensaje motivacional.

**Nota:** los widgets requieren **implementación específica según plataforma** y **no se garantiza su disponibilidad equivalente en PWA**.

## 10. Financiamiento

Decisiones confirmadas:

- **Donaciones voluntarias**.
- En la primera etapa, **enlaces externos de donación**.
- **Posible integración de pagos en el futuro**.
- **Ninguna funcionalidad educativa estará condicionada a una donación**.

## 11. Comentarios y valoraciones

Decisiones confirmadas:

- **Formulario voluntario** de comentarios.
- **Reporte de errores**.
- **Sugerencias de funcionalidades**.
- **Valoraciones de la aplicación**.

**Pendiente:** se necesitará **evaluar un servicio externo** para recibir y administrar los comentarios.

## 12. Open Source

Decisiones confirmadas:

- La **aplicación principal será pública**.
- Las **herramientas internas** de producción de podcasts, administración y publicación **permanecerán privadas inicialmente**.
- La **licencia del código está pendiente de decisión**.
- Los **derechos del contenido educativo** deben analizarse **independientemente** del código.

## 13. Arquitectura preliminar

> **Hipótesis, no decisiones definitivas.** Deben validarse antes de la implementación.

| Componente | Candidato (hipótesis) |
| --- | --- |
| Framework de aplicación | **Flutter** (candidato principal) |
| Lenguaje | **Dart** |
| Almacenamiento local móvil | **SQLite** |
| Almacenamiento local web | **IndexedDB** |
| Manifiestos y metadatos | **JSON** |
| Archivos de audio | **MP3** o **AAC** |
| Distribución de contenido | **Almacenamiento de objetos + CDN** |

**Validaciones requeridas por plataforma:** las capacidades de **almacenamiento**, **descarga**, **reproducción en segundo plano** y **funcionamiento offline** deben validarse para Android, iOS y web/PWA, ya que cada plataforma impone restricciones distintas.

## 14. MVP preliminar

**Objetivo técnico inicial:** demostrar **una semana completa de estudio** que pueda **descargarse y utilizarse sin conexión**.

**Funcionalidades prioritarias:**

1. Navegación por la semana.
2. Lectura de una lección diaria.
3. Reproducción de podcasts.
4. Cuestionarios básicos.
5. Almacenamiento local del progreso.
6. Descarga de paquetes semanales.
7. Funcionamiento offline.

**Excluido del alcance inicial del MVP:**

- Pagos integrados.
- Panel administrativo completo.
- Herramientas internas de producción.
- Widgets avanzados.

> **Pendiente:** el alcance final del MVP todavía debe validarse.

## 15. Riesgos y decisiones pendientes

| # | Riesgo / decisión | Descripción |
| --- | --- | --- |
| 1 | Derechos y permisos del contenido educativo | Determinar si es posible distribuir las lecciones y con qué autorización. |
| 2 | Fuente oficial o autorizada de las lecciones | Identificar y asegurar la fuente de las lecciones. |
| 3 | Producción y distribución de podcasts | Definir el proceso, las herramientas y los costos de la producción de audio. |
| 4 | Selección definitiva de tecnologías | Validar las hipótesis técnicas y elegir el stack definitivo. |
| 5 | Compatibilidad offline entre plataformas | Validar almacenamiento, descarga y reproducción sin conexión en cada plataforma. |
| 6 | Servicio para recibir comentarios | Evaluar y seleccionar un servicio externo. |
| 7 | Proveedor de donaciones | Elegir proveedor y mecanismo (enlaces externos en la primera etapa). |
| 8 | Política de privacidad | Redactar y publicar la política correspondiente. |
| 9 | Licencia del código y licencia del contenido | Decidir la licencia del código y resolver la del contenido por separado. |
| 10 | Alcance definitivo del MVP | Confirmar qué entra y qué queda fuera del MVP. |

## Estado de las decisiones

| Categoría | Contenido |
| --- | --- |
| **Decisiones confirmadas (definición inicial)** | Visión; experiencia de estudio; cuestionarios; repasos; contenido y descargas; idiomas; almacenamiento y privacidad; notificaciones; widget (sujeto a validación técnica); financiamiento; comentarios y valoraciones; modelo open source. |
| **Hipótesis** | Arquitectura preliminar; alcance del MVP. |
| **Pendientes** | Riesgos y decisiones pendientes de la sección 15. |

Este documento debe revisarse y actualizarse conforme avance la etapa de arquitectura y planificación del desarrollo.
