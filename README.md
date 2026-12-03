# Escuela Sabática App

> **Nombre provisional.** El nombre definitivo de la aplicación aún no está decidido.

**Escuela Sabática App** es una aplicación gratuita y multiplataforma, en etapa de desarrollo, para estudiar la lección de la Escuela Sabática mediante **lectura**, **podcasts conversacionales** y **cuestionarios interactivos**.

> ⚠️ **Estado del proyecto:** el proyecto se encuentra en la **etapa de definición y documentación inicial**. **Aún no existe código de aplicación** ni funcionalidades implementadas. Las características y decisiones técnicas descritas en este documento son **previstas o hipótesis preliminares** y no deben interpretarse como funcionalidades ya disponibles.

---

## Contenido

- [Descripción del proyecto](#descripción-del-proyecto)
- [Problema que busca resolver](#problema-que-busca-resolver)
- [Visión y objetivos](#visión-y-objetivos)
- [Características previstas](#características-previstas)
- [Plataformas](#plataformas)
- [Idiomas previstos](#idiomas-previstos)
- [Tecnologías](#tecnologías)
- [Arquitectura](#arquitectura)
- [Estado actual del desarrollo](#estado-actual-del-desarrollo)
- [Roadmap inicial](#roadmap-inicial)
- [Contribuciones](#contribuciones)
- [Licencia](#licencia)
- [Nota sobre derechos de contenido educativo](#nota-sobre-derechos-de-contenido-educativo)
- [Documentación](#documentación)

## Descripción del proyecto

El estudio de la lección de la Escuela Sabática sigue normalmente un calendario semanal con una lección por día. Este proyecto busca reunir en una sola aplicación gratuita todo lo necesario para ese estudio: leer la lección diaria, escucharla en formato de podcast conversacional (dos voces) y reforzar lo aprendido con cuestionarios interactivos, repasos diarios y una evaluación semanal.

## Problema que busca resolver

Quienes estudian la Escuela Sabática suelen necesitar combinar varios recursos: el texto de la lección, audios o podcasts de terceros y materiales de repaso dispersos en distintos sitios o aplicaciones. Esa dispersión dificulta:

- Mantener un estudio constante y con seguimiento del progreso.
- Acceder al contenido sin conexión a internet.
- Estudiar en el idioma preferido con una experiencia coherente.
- Repasar de forma estructurada lo estudiado cada día y cada semana.

Este proyecto plantea una aplicación que integre **lectura, audio y práctica** en una experiencia unificada, gratuita y disponible en dispositivos móviles y en la web.

## Visión y objetivos

**Visión:** crear una aplicación gratuita para estudiar la Escuela Sabática mediante lectura, podcasts conversacionales y cuestionarios interactivos.

Objetivos principales:

1. Facilitar el estudio diario permitiendo elegir entre **lectura** o **podcast**.
2. Reforzar el aprendizaje con **cuestionarios interactivos**, retroalimentación inmediata y repasos.
3. Permitir el **uso sin conexión** con contenido semanal descargable.
4. Ofrecer la aplicación en **español, inglés, alemán y portugués**.
5. Respetar la **privacidad**: sin cuentas de usuario ni datos personales centralizados.

## Características previstas

> Las siguientes características están **previstas** para el producto. El alcance final y el orden de implementación están sujetos a validación.

- **Estudio diario en dos modalidades:** lectura de la lección o podcast conversacional (dos voces).
- **Cuestionarios interactivos:** una pregunta por pantalla, retroalimentación inmediata, explicación de las respuestas, indicador de progreso y resumen de resultados.
- **Tipos de preguntas previstos:** selección múltiple, verdadero/falso, completar espacios, ordenar y relacionar.
- **Repasos:** revisión de las preguntas del día anterior y evaluación semanal los viernes.
- **Contenido semanal descargable:** paquetes independientes por semana, con prioridad para la semana actual y acceso a semanas anteriores.
- **Seguimiento del progreso** almacenado localmente en el dispositivo.
- **Funcionamiento sin conexión.**
- **Notificaciones locales** con recordatorios configurables.
- **Widget de pantalla de inicio** (sujeto a disponibilidad por plataforma).
- **Comentarios, reporte de errores y valoraciones** mediante formularios voluntarios.

## Plataformas

- Android
- iOS
- Web / PWA

## Idiomas previstos

- Español
- Inglés
- Alemán
- Portugués

La **interfaz de la aplicación** y el **idioma del contenido** serán **configuraciones independientes**.

## Tecnologías

**Pendientes de selección.** Actualmente existen hipótesis técnicas preliminares (ver [Arquitectura](#arquitectura) y el [Project Brief](docs/PROJECT-BRIEF.md)), pero **no se ha tomado una decisión definitiva** sobre las tecnologías del proyecto.

## Arquitectura

**En evaluación.** Existe una propuesta de arquitectura preliminar documentada como **hipótesis** en [docs/PROJECT-BRIEF.md](docs/PROJECT-BRIEF.md). No es una decisión definitiva: debe validarse antes de la implementación.

## Estado actual del desarrollo

| Etapa | Estado |
| --- | --- |
| Definición y documentación inicial | En curso |
| Selección de tecnologías | Pendiente |
| Arquitectura | En evaluación |
| Implementación (código) | No iniciada |

El repositorio contiene actualmente únicamente documentación. **No hay código de aplicación.**

## Roadmap inicial

> Cronograma orientativo, sujeto a cambios. Las fechas y el alcance deben validarse.

1. **Definición del proyecto:** documentación inicial, alcance y criterios de éxito. *(En curso)*
2. **Validación técnica:** selección de tecnologías y validación de capacidades por plataforma (almacenamiento, descarga, reproducción en segundo plano, funcionamiento offline).
3. **Prototipo técnico / MVP:** demostrar una semana completa de estudio descargable y utilizable sin conexión.
4. **Producción de contenido:** definir el proceso y las herramientas para producir y publicar los paquetes semanales (lecturas, audios, cuestionarios y metadatos).
5. **Publicación:** lanzamiento inicial en las plataformas previstas.
6. **Iteración:** incorporar comentarios, corregir errores y ampliar funcionalidades.

## Contribuciones

El proyecto es de código abierto. Las pautas de contribución se publicarán cuando estén definidas la estructura del repositorio y las decisiones técnicas. Mientras tanto, puedes:

- Reportar errores o sugerir funcionalidades mediante los *issues* del repositorio.
- Colaborar con la documentación o las traducciones.
- Participar en la revisión técnica una vez que exista código.

## Licencia

**Pendiente de decisión.** La licencia del código se definirá una vez resueltos los aspectos relacionados con los derechos del contenido educativo. **No se ha creado ningún archivo de licencia** en el repositorio.

## Nota sobre derechos de contenido educativo

El contenido de la Escuela Sabática puede estar sujeto a **derechos de autor o permisos de uso de terceros**. Este proyecto **no asume** que puede redistribuir dicho contenido libremente. La **fuente oficial o autorizada de las lecciones** y los **permisos de uso del contenido** deben analizarse y resolverse de forma independiente antes de distribuir cualquier contenido a través de la aplicación.

## Documentación

- [docs/PROJECT-BRIEF.md](docs/PROJECT-BRIEF.md): documento de definición del proyecto (visión, decisiones de producto, arquitectura preliminar, MVP preliminar y riesgos).
