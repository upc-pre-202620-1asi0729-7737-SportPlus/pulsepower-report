<div align="center">

<img src="../assets/images/upc-logo.png" alt="UPC Logo" width="150px">  

**Universidad Peruana de Ciencias Aplicadas**

Carrera de Ingeniería de Software

**1ASI0729**

**Desarrollo de Aplicaciones Open Source**

NRC

**7737**

**Informe del Trabajo Final**

Docente

**Robles Fernández, Ivan**

Equipo: **SportPlus**

Proyecto: **PulsePower**

**Integrantes**

<div style="text-align: center;">
<div style="display: inline-block;">
<table style="width: auto; border-collapse: collapse; text-align: center;">
  <thead>
    <tr>
      <th style="padding: 8px; border: 1px solid #666; text-align: center;">Código</th>
      <th style="padding: 8px; border: 1px solid #666; text-align: center;">Apellidos y Nombres</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 8px; border: 1px solid #666; text-align: center;">U202211295</td>
      <td style="padding: 8px; border: 1px solid #666; text-align: center;">Evangelista Ygnacio, Sergio Joaquin</td>
    </tr>
    <tr>
      <td style="padding: 8px; border: 1px solid #666; text-align: center;">U202111461</td>
      <td style="padding: 8px; border: 1px solid #666; text-align: center;">Carbajal Santivañez, Sebastian Aaron</td>
    </tr>
    <tr>
      <td style="padding: 8px; border: 1px solid #666; text-align: center;">U202515871</td>
      <td style="padding: 8px; border: 1px solid #666; text-align: center;">Martín Farro, Alexis Sebastián</td>
    </tr>
    <tr>
      <td style="padding: 8px; border: 1px solid #666; text-align: center;">U202322849</td>
      <td style="padding: 8px; border: 1px solid #666; text-align: center;">Viza Quispe, Marlon Packard</td>
    </tr>
    <tr>
      <td style="padding: 8px; border: 1px solid #666; text-align: center;">U202421631</td>
      <td style="padding: 8px; border: 1px solid #666; text-align: center;">Osorio Ramírez, Eduardo Jesús</td>
    </tr>
  </tbody>
</table>
</div>
</div>

**Período 2026-02**

**Noviembre 2026**

</div>

---

# Registro de versiones del informe
| Entregable | Versión | Fecha      | Autor | Descripción de modificación |
|------------|---------|------------|-------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| AV1 | 1.0.0 | 18/09/2026 | SportPlus    | Carátula. Registro de Versiones del Informe. Project Report Collaboration Insights. Contenido. Student Outcome. Capítulo I: Introducción. Capítulo II: Requirements Elicitation & Analysis. Capítulo III: Requirements Specification. Capítulo IV: Product Design. Capítulo V: Product Implementation, Validation & Deployment. **5.1. Software Configuration Management:** 5.1.1. Software Development Environment Configuration, 5.1.2. Source Code Management, 5.1.3. Source Code Style Guide & Conventions, 5.1.4. Software Deployment Configuration. **5.2. Landing Page, Services & Applications Implementation:** Sprint 1 (Planning, Aspect Leaders and Collaborators, Sprint Backlog, Development Evidence, Execution Evidence, Services Documentation, Software Deployment, Team Collaboration Insights). Conclusiones. Bibliografía. Anexos. |
| TB1 | 2.0.0 | 08/10/2026 | SportPlus    | Corrección de observaciones de la AV1 en los Capítulos I al V. Actualización de Project Report Collaboration Insights y Student Outcome. **5.2.2. Sprint 2:** Sprint Planning 2, Aspect Leaders and Collaborators, Sprint Backlog 2, Development Evidence for Sprint Review, Execution Evidence for Sprint Review, Services Documentation Evidence for Sprint Review y Software Deployment Evidence for Sprint Review. Implementación de la Web Application en Angular y despliegue de la API simulada en Render. |
| AV2 | 3.0.0 | 15/10/2026 | SportPlus    | Corrección de observaciones del informe de evaluación de la TB1. **Carátula:** unificación de nombres de los integrantes y sección Atención de observaciones de la AV1. **Capítulo I:** código de alumno y rango de edad del Segmento 2. **Capítulo IV:** proceso central de evaluación de recuperación con sus reglas de decisión y recorridos (4.6.1). **Capítulo V:** descripción y tabla de commits de la Landing Page (5.2.1.4 y 5.2.1.5); Sprint 2 medido en Story Points; Review y Retrospective Summary; matriz LACX; estado verificado de las tareas; commits por integrante; pies de figura y origen de los datos por pantalla. Nueva User Story US47 para el idioma de la Web Application. Reasignación de las tareas de los Sprint Backlog 1 y 2 y de la matriz LACX según los commits de cada integrante, y evidencia de aporte por integrante (5.2.2.8). **Landing Page:** alineación con el informe: se retiró el contenido ajeno al producto (coaching, salud hormonal, consulta gratuita), se corrigió el precio anual del plan Basic a USD 182, se estableció el inglés como idioma por defecto, se añadieron los beneficios por segmento y la misión y visión, se tradujeron las páginas legales y los botones de inicio de sesión y registro se conectaron a la Web Application. |
| AV2 | 4.0.0 | 14/11/2026 | SportPlus    | **Capítulo V – Sprint 3:** Sprint Planning 3, Aspect Leaders and Collaborators, Sprint Backlog 3 con 13 tareas técnicas, Development Evidence (44 commits del backend), Execution Evidence, Services Documentation (tabla completa de endpoints OpenAPI), Software Deployment Evidence y Team Collaboration Insights. **Backend:** primera versión del RESTful API en Java 27 con Spring Boot 4.1.2, con los siete bounded contexts (IAM, Training, Sleep, Wellness, Community, Physiology y Reports) desplegados en Render mediante Docker y con persistencia en PostgreSQL. Asistente de IA (`POST /api/v1/assistant/messages`) y generación de rutinas con Gemini (`POST /api/v1/assistant/routines`). **Web Application:** conectada al RESTful API real con `authInterceptor` y `environment.ts` actualizado; sección de asistente y generador de rutinas. **Landing Page:** botones "Log In" y "Sign Up" apuntan a la Web Application desplegada. **5.3 Validation Interviews:** diseño de entrevistas para ambos segmentos y evaluación heurística con cinco hallazgos. **5.4 y 5.5:** Video About-the-Product (https://youtu.be/PeENrbJvSIY) y Video About-the-Team (https://lix.li/Zwgxei). **Anexos:** enlaces de despliegue actualizados y video de exposición AV2 (https://lix.li/YjmIXF). |
| TB2 | 5.0.0 | 29/11/2026 | SportPlus    | **Cierre del ciclo de vida del proyecto.** **Capítulo V – Sprint 4 (5.2.4):** Sprint Planning 4, Aspect Leaders and Collaborators, Sprint Backlog 4 con siete work-items (US15, US36, US45 y tareas de validación T55–T58), Development Evidence (tres commits en `pulsepower-website` y cierre documental en `pulsepower-report`), Execution Evidence, Services Documentation (sin cambios respecto al Sprint 3), Software Deployment Evidence (Landing Page redesplegada con video del equipo y CTA de registro) y Team Collaboration Insights. **5.3.2 Registro de Entrevistas:** seis sesiones de validación con usuarios reales de ambos segmentos (tres Deportistas y tres Wellness Seekers), video consolidado en Microsoft Stream y tabla de valoraciones. **Collaboration Insights:** nuevas secciones AV2 y TB2. **Student Outcome:** nuevas filas AV2 y TB2 con acciones realizadas por cada integrante. **Conclusiones:** cierre con contrastación final de hipótesis a partir de la validación y Roadmap priorizado de mejoras. **Anexos:** enlaces al video de validación (Sprint 4) y al video de exposición TB2. |

## Atención de observaciones de la AV1

La siguiente tabla resume cómo se atendió cada observación del reporte de evaluación de la AV1 y en qué sección del informe se puede comprobar.

| Observación de la AV1 | Qué se cambió | Dónde se comprueba |
|:-|:-|:-|
| Historia US-00 sin correspondencia | Se eliminó. El Product Backlog solo usa US01–US47 y TS01–TS04, y ninguna tabla menciona US-00. | 3.1, 3.3, 5.2.1.3 y 5.2.2.3 |
| Historias técnicas mal clasificadas | Se separaron cuatro Technical Stories (TS01–TS04) con el rol Developer, vinculadas a sus Epics y a tareas del Sprint Backlog: TS04 a T01 y T11 (Sprint 1); TS01, TS02 y TS03 a T30 y T31 (Sprint 2, pendientes). | 3.1, 3.3, 5.2.1.3 y 5.2.2.3 |
| Falta de reglas claras en el modelo | Cada bounded context documenta sus aggregates, commands, events y policies. Se añadió el proceso central de evaluación de recuperación con ocho reglas de decisión y un caso concreto: sesión intensa, 5 horas de sueño y estrés 6 dan un nivel de 35, que genera la orientación de descansar y una alerta de sobrecarga. | 4.6.1 y 4.7.1 |
| Desajuste del selector de idioma | La Landing Page tiene un selector ES/EN que traduce todas sus secciones (US45, T08). La Web Application usa los catálogos `es.json` y `en.json` en toda la interfaz (US47, T25), con el selector EN/ES en la barra superior. | 5.2.1.3, 5.2.1.5, 5.2.2.3 y 5.2.2.5 |
| Fechas y nombres ajenos al proyecto | Se corrigieron la descripción de la Landing Page que no correspondía al sitio real, la mención "Landing Page de SportPlus", los nombres de integrantes sin tildes, el código de alumno de Osorio Ramírez y el rango de edad del Segmento 2 (20 a 55 años). Los commits registrados como "catch-up-platform" se atribuyen a su autor real (@V8Z5). | Carátula, 1.1.2, 1.3, 5.2.1.4, 5.2.1.5 y 5.2.2.4 |
| Escasa trazabilidad entre artefactos | Se enlazan Business Goals con User Stories (3.2), User Stories con vistas (4.2.3), User Stories con tareas (5.2.1.3 y 5.2.2.3) y tareas con pantallas y origen de datos (5.2.2.5). Abajo se trazan tres necesidades completas. | 3.2, 4.2.3, 5.2.1.3, 5.2.2.3 y 5.2.2.5 |
| Evidencia desigual de participación | La LACX del Sprint 2 refleja los aportes reales, la tabla de commits por integrante y la columna de autor del Sprint 1 muestran la contribución verificable en GitHub, y el informe declara que un integrante no registró aportes. | Carátula (Collaboration Insights y Student Outcome), 5.2.1.4, 5.2.2.1, 5.2.2.2 y 5.2.2.4 |

**Trazabilidad de tres necesidades hasta su pantalla**

| Necesidad (Capítulo II) | User Story | Vista (4.2.3) | Tarea | Pantalla implementada |
|:-|:-|:-|:-|:-|
| El Deportista no sabe si está recuperado antes de entrenar | US01 Ver mi nivel de recuperación actual | Dashboard y Recovery Page | T16 Recovery page (Done) | Panel principal y página de recuperación de la Web Application |
| El Wellness Seeker no sabe si realmente descansó | US02 Ver resumen de sueño al despertar | Sleep Page | T20 Sleep records (Done) | Pantalla de Sueño de la Web Application |
| El Visitante necesita decidir qué plan le conviene | US36 Comparar los planes Basic y Pro | Landing Page | T09 Maquetar sección "Planes" (Done) | Sección Planes de la Landing Page |


# Project Report Collaboration Insights

**Repositorio de la documentación del proyecto:** [https://github.com/upc-pre-202620-1asi0729-7737-SportPlus/pulsepower-report](https://github.com/upc-pre-202620-1asi0729-7737-SportPlus/pulsepower-report)

A continuación, se detallan las actividades realizadas en cada entrega, la participación de los miembros del equipo, y las evidencias correspondientes.

**AV1**

![CommitsAV1.jpeg](../assets/images/CommitsAV1.jpeg)

**TB1**

Reporte:

![report-commits-tb1.png](../assets/images/report-commits-tb1.png)

Web-App:
![commits-tb1.png](../assets/images/commits-tb1.png)

## AV1 – Sprint Review (Semana 4)

Durante la elaboración de la entrega **AV1**, el equipo se organizó distribuyendo los capítulos y secciones del informe de acuerdo con las responsabilidades de cada integrante. Se realizaron sesiones de coordinación y revisión conjunta para consolidar los avances del proyecto y preparar la presentación final. Cada integrante participó tanto en el desarrollo de la documentación como en la presentación oral de las partes asignadas.

| **Integrantes** | **Actividades realizadas en el informe y presentación**                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| --------------------------------------------------- |------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Evangelista Ygnacio, Sergio Joaquin** | Redactó el Capítulo I: Startup Profile, Solution Profile y Segmentos Objetivo, incluyendo la descripción de la startup, los perfiles de los integrantes y el proceso Lean UX completo con Problem Statements, Assumptions, Hypothesis Statements y Lean UX Canvas. Asimismo, corrigió las User Stories y elaboró los Impact Maps.                                                                                                                                                                    |
| **Viza Quispe, Marlon Packard** | Desarrolló el Capítulo IV: Product Design de PulsePower, incluyendo Style Guidelines, Information Architecture, Landing Page UI Design y Web Applications UX/UI Design, con sus respectivos wireframes, wireflow diagrams y mock-ups. Además, elaboró los diagramas de arquitectura de software (Context, Container y Components), el diseño orientado a objetos mediante Class Diagrams y el diseño de base de datos mediante Database Diagrams.                                                    |
| **Osorio Ramírez, Eduardo Jesús** | Desarrolló el Capítulo II: Requirements Elicitation & Analysis: diseñó y registró las entrevistas de needfinding, elaboró los User Personas, User Task Matrix, **User Journey Mapping, Empathy Maps y Big Picture EventStorming, y redactó el Ubiquitous Language. Asimismo, participó en el desarrollo del Landing Page.                                                                                                                                                                            |
| **Martín Farro, Alexis Sebastián** | Desarrolló el Capítulo V: Product Implementation, Validation & Deployment: definió los Aspect Leaders and Collaborators, elaboró el Sprint Planning y el Sprint Backlog, y redactó los lineamientos de Software Configuration Management, Source Code Management y Source Code Style Guide & Conventions. Además, documentó el Software Deployment Configuration junto con las evidencias de implementación de la primera iteración, y participó en el desarrollo del Landing Page. |
| **Carbajal Santivañez, Sebastian Aaron** | Desarrolló parte del Capítulo IV: Product Design, con las imágenes del capítulo y los enlaces al prototipo y al video de demostración.                                                                                                                                                                                                                                                                                                                                                                                               |


## TB1 – Sprint Review (Semana 7)

Durante la elaboración de la entrega **TB1**, el equipo corrigió las observaciones de la AV1 en el informe y desarrolló el Sprint 2, centrado en la implementación de la Web Application de PulsePower en Angular. El trabajo se distribuyó por bounded context, de modo que cada integrante implementó sus módulos y los integró en la rama develop mediante commits propios. Además, se desplegó en Render una API simulada con datos del wearable, que la Web Application consume. Uno de los integrantes no registró aportes en esta entrega, por lo que su parte se redistribuyó entre los demás.

| **Integrantes** | **Bounded contexts (LACX)** | **Actividades realizadas en el informe, la Web Application y la presentación** |
| --- | --- | --- |
| **Evangelista Ygnacio, Sergio Joaquin** | Sleep (L), Wellness (L) y Physiology (L) | Implementó en la Web Application los bounded contexts Physiology (página de recuperación, alertas de orientación y escenarios de la pulsera), Wellness (check-ins, hábitos y ejercicios de respiración) y Sleep (registros y rutina de sueño). En el informe, actualizó los Hypothesis Statements y el contenido del Capítulo I, los resúmenes de entrevistas y los perfiles de segmentos del Capítulo II, y revisó la especificación de requisitos del Capítulo III. |
| **Viza Quispe, Marlon Packard** | Colaborador en los siete (base compartida de la aplicación) | Desarrolló la base de la Web Application en Angular: configuración del proyecto, shell de la aplicación, tema y estilos globales, servicios y adaptadores compartidos, componentes de UI comunes, centro de ayuda, preferencias de notificación y catálogos de traducción ES/EN; además, implementó los primeros DTOs del bounded context Training. En el informe, actualizó el Capítulo IV con los diagramas de arquitectura de software, el diseño orientado a objetos (Class Diagrams por bounded context), el diseño de base de datos y la sección de planes; también revisó los bounded contexts del Capítulo II y finalizó las conclusiones. |
| **Osorio Ramírez, Eduardo Jesús** | Training (L) y Reports (L) | Implementó la API simulada de datos del wearable con JSON Server y la desplegó en Render; integró la Web Application con esa API mediante un adaptador HTTP en el bounded context Physiology, y desarrolló los módulos Training y Reports y las rutas de la aplicación. En el informe, extendió el Big Picture EventStorming y el Ubiquitous Language a los siete bounded contexts, corrigió la matriz de trazabilidad y el rango de edad del segmento 2, añadió la trazabilidad de Business Goals a User Stories (Capítulo III) y de User Stories a vistas y flujos (Capítulo IV), unificó los nombres de los bounded contexts en los Capítulos II, IV y V y completó la tabla de Aspect Leaders and Collaborators. |
| **Martín Farro, Alexis Sebastián** | Community (L) e IAM (L) | Implementó en la Web Application los bounded contexts IAM (inicio de sesión, registro en dos pasos con onboarding de objetivos, configuración, suscripción y eliminación de cuenta) y Community (rachas, logros y avance compartido). En el informe, corrigió las User Stories del Capítulo III, añadió wireflow diagrams y user goals al Capítulo IV y redactó el Sprint 2 del Capítulo V: Sprint Planning, Sprint Backlog con el tablero de Trello y las evidencias de desarrollo y de despliegue. |
| **Carbajal Santivañez, Sebastian Aaron** | — | No registra aportes en el repositorio del informe ni en el de la Web Application durante esta entrega. |

## AV2 – Sprint Review (Semana 12)

Durante la elaboración de la entrega **AV2**, el equipo implementó el Sprint 3: el RESTful API en Java 27 con Spring Boot 4.1.2 y persistencia en PostgreSQL para los siete bounded contexts, su despliegue en Render mediante Docker, y la conexión de la Web Application al backend real. La Landing Page quedó conectada a la Web Application por los botones de inicio de sesión y registro. Además se incorporó el asistente de IA basado en Gemini con generación de rutinas de entrenamiento. Se documentaron el diseño y la evaluación heurística de las entrevistas de validación. Dos integrantes no registraron aportes en el desarrollo del backend durante esta entrega.

| **Integrantes** | **Bounded contexts del Backend (LACX)** | **Actividades realizadas en el informe, el RESTful API, la Web Application, la Landing Page y la presentación** |
| --- | --- | --- |
| **Martín Farro, Alexis Sebastián** | IAM (L), Shared (L), Despliegue (L) | Implementó en el backend los bounded contexts IAM, Shared, Physiology y Reports, con su capa de dominio, servicios de aplicación, controladores REST y pruebas; configuró el despliegue Docker en Render con los perfiles Spring Boot `dev` y `prod`. En el informe, documentó el Sprint 3 (5.2.3) completo con Sprint Planning, Sprint Backlog, LACX y evidencias de desarrollo y despliegue, y redactó las secciones 5.3.1 (Diseño de Entrevistas), 5.3.3 (Evaluación Heurística), 5.4 (Video About-the-Product) y 5.5 (Video About-the-Team). |
| **Viza Quispe, Marlon Packard** | Physiology (L), Reports (L), Integración Frontend (L) | Implementó en el backend la capa de persistencia y los endpoints de Physiology y Reports; integró la Web Application con el RESTful API real actualizando `environment.ts` y configurando el `authInterceptor` con Bearer token; actualizó la Landing Page para que los botones "Log In" y "Sign Up" redirijan a la Web Application desplegada. En el informe, documentó la sección 5.2.3.7 (Software Deployment Evidence for Sprint Review). |
| **Evangelista Ygnacio, Sergio Joaquin** | Training (L), Sleep (L) | Implementó en el backend los bounded contexts Training y Sleep con su modelo de dominio, servicios, controladores y pruebas de dominio. En el informe, documentó la evidencia de desarrollo (5.2.3.4) y la LACX (5.2.3.2) del Sprint 3. |
| **Carbajal Santivañez, Sebastian Aaron** | Wellness (L), Community (L) | Participó en la revisión de los módulos Wellness y Community de la Web Application y en la grabación del video About-the-Team. |
| **Osorio Ramírez, Eduardo Jesús** | — | No registra aportes en los repositorios del backend, la Web Application, la Landing Page ni el informe durante esta entrega. |

## TB2 – Release Review (Semana 15)

Durante la elaboración de la entrega **TB2**, el equipo cerró el ciclo de vida del proyecto con la ejecución de las seis entrevistas de validación con usuarios reales de ambos segmentos, la consolidación del video único en Microsoft Stream, los ajustes finales de experiencia de usuario en la Landing Page (video del equipo embebido, CTA de registro desde la sección de planes e idioma por defecto en inglés) y el cierre documental del informe (sección 5.2.4 Sprint 4, sección 5.3.2 Registro de Entrevistas, actualización del Registro de Versiones, Student Outcome y Collaboration Insights, y versión final de Conclusiones y Anexos). Los repositorios del RESTful API y la Web Application permanecieron estables respecto al Sprint 3; el trabajo se concentró en los repositorios de la Landing Page y del informe.

| **Integrantes** | **Frentes del Sprint 4 (LACX)** | **Actividades realizadas en el informe, los repositorios y la presentación** |
| --- | --- | --- |
| **Evangelista Ygnacio, Sergio Joaquin** | Entrevistas de validación (L), Cierre documental del informe (L), Video de exposición TB2 (L) | Coordinó las sesiones de validación con los seis participantes, consolidó el video único en Microsoft Stream y lideró el cierre documental del informe. Redactó la sección 5.2.4 (Sprint 4) del Capítulo V con Sprint Planning, LACX, Sprint Backlog, evidencias de desarrollo, ejecución, documentación de servicios, despliegue y Collaboration Insights. Actualizó el Registro de Versiones del Informe, las secciones AV2 y TB2 de Project Report Collaboration Insights y las filas AV2 y TB2 de Student Outcome. Redactó la versión final de Conclusiones (contrastación final de hipótesis a partir de la validación y Roadmap). Lideró la preparación del video de exposición TB2. |
| **Viza Quispe, Marlon Packard** | Ajustes de Landing Page (L), Entrevistas de validación (C) | Lideró los ajustes finales de la Landing Page: integró el video About-the-Team embebido en la sección Overview con enlace a Microsoft Stream, conectó los CTA "Comenzar" de la sección de planes al flujo de registro de la Web Application y estableció el inglés como idioma por defecto manteniendo el selector ES/EN. Colaboró en la preparación del video de exposición TB2. |
| **Martín Farro, Alexis Sebastián** | Cierre documental del informe (C), Entrevistas de validación (C), Video de exposición TB2 (C) | Colaboró en la organización logística de las sesiones de validación, en la revisión final del Capítulo V y en la preparación del video de exposición TB2. |
| **Carbajal Santivañez, Sebastian Aaron** | — | No registra aportes propios en los repositorios ni en el informe durante esta entrega. |
| **Osorio Ramírez, Eduardo Jesús** | — | No registra aportes propios en los repositorios ni en el informe durante esta entrega. |

# Tabla de contenidos

**[Registro de versiones del informe](caratula.md#registro-de-versiones-del-informe)**

**[Project Report Collaboration Insights](caratula.md#project-report-collaboration-insights)**

**[Tabla de contenidos](caratula.md#tabla-de-contenidos)**

**[Student Outcome](caratula.md#student-outcome)**

**[Capítulo I: Introducción](chapter1.md#capítulo-i-introducción)**

[1.1. Startup Profile](chapter1.md#11-startup-profile)  
[1.1.1. Descripción de la Startup](chapter1.md#111-descripción-de-la-startup)  
[1.1.2. Perfiles de integrantes del equipo](chapter1.md#112-perfiles-de-integrantes-del-equipo)  
[1.2. Solution Profile](chapter1.md#12-solution-profile)  
[1.2.1. Antecedentes y problemática](chapter1.md#121-antecedentes-y-problemática)  
[1.2.2. Lean UX Process](chapter1.md#122-lean-ux-process)  
[1.2.2.1. Lean UX Problem Statements](chapter1.md#1221-lean-ux-problem-statements)  
[1.2.2.2. Lean UX Assumptions](chapter1.md#1222-lean-ux-assumptions)  
[1.2.2.3. Lean UX Hypothesis Statements](chapter1.md#1223-lean-ux-hypothesis-statements)  
[1.2.2.4. Lean UX Canvas](chapter1.md#1224-lean-ux-canvas)  
[1.3. Segmentos objetivo](chapter1.md#13-segmentos-objetivo)

**[Capítulo II: Requirements Elicitation & Analysis](chapter2.md#capítulo-ii-requirements-elicitation--analysis)**

[2.1. Competidores](chapter2.md#21-competidores)  
[2.1.1. Análisis competitivo](chapter2.md#211-análisis-competitivo)  
[2.1.2. Estrategias y tácticas frente a competidores](chapter2.md#212-estrategias-y-tácticas-frente-a-competidores)  
[2.2. Entrevistas](chapter2.md#22-entrevistas)  
[2.2.1. Diseño de entrevistas](chapter2.md#221-diseño-de-entrevistas)  
[2.2.2. Registro de entrevistas](chapter2.md#222-registro-de-entrevistas)  
[2.2.3. Análisis de entrevistas](chapter2.md#223-análisis-de-entrevistas)  
[2.3. Needfinding](chapter2.md#23-needfinding)  
[2.3.1. User Personas](chapter2.md#231-user-personas)  
[2.3.2. User Task Matrix](chapter2.md#232-user-task-matrix)  
[2.3.3. User Journey Mapping](chapter2.md#233-user-journey-mapping)  
[2.3.4. Empathy Mapping](chapter2.md#234-empathy-mapping)  
[2.4. Big Picture EventStorming](chapter2.md#24-big-picture-eventstorming)  
[2.5. Ubiquitous Language](chapter2.md#25-ubiquitous-language)

**[Capítulo III: Requirements Specification](chapter3.md#capítulo-iii-requirements-specification)**

[3.1. User Stories](chapter3.md#31-user-stories)  
[3.2. Impact Mapping](chapter3.md#32-impact-mapping)  
[3.3. Product Backlog](chapter3.md#33-product-backlog)

**[Capítulo IV: Product Design](chapter4.md#capítulo-iv-product-design)**

[4.1. Style Guidelines](chapter4.md#41-style-guidelines)  
[4.1.1. General Style Guidelines](chapter4.md#411-general-style-guidelines)  
[4.1.2. Web Style Guidelines](chapter4.md#412-web-style-guidelines)  
[4.2. Information Architecture](chapter4.md#42-information-architecture)  
[4.2.1. Organization Systems](chapter4.md#421-organization-systems)  
[4.2.2. Labeling Systems](chapter4.md#422-labeling-systems)  
[4.2.3. SEO Tags and Meta Tags](chapter4.md#423-seo-tags-and-meta-tags)  
[4.2.4. Searching Systems](chapter4.md#424-searching-systems)  
[4.2.5. Navigation Systems](chapter4.md#425-navigation-systems)  
[4.3. Landing Page UI Design](chapter4.md#43-landing-page-ui-design)  
[4.3.1. Landing Page Wireframe](chapter4.md#431-landing-page-wireframe)  
[4.3.2. Landing Page Mock-up](chapter4.md#432-landing-page-mock-up)  
[4.4. Web Applications UX/UI Design](chapter4.md#44-web-applications-uxui-design)  
[4.4.1. Web Applications Wireframes](chapter4.md#441-web-applications-wireframes)  
[4.4.2. Web Applications Wireflow Diagrams](chapter4.md#442-web-applications-wireflow-diagrams)  
[4.4.3. Web Applications Mock-ups](chapter4.md#443-web-applications-mock-ups)  
[4.4.4. Web Applications User Flow Diagrams](chapter4.md#444-web-applications-user-flow-diagrams)  
[4.5. Web Applications Prototyping](chapter4.md#45-web-applications-prototyping)  
[4.6. Domain-Driven Software Architecture](chapter4.md#46-domain-driven-software-architecture)  
[4.6.1. Design-Level EventStorming](chapter4.md#461-design-level-eventstorming)  
[4.6.2. Software Architecture Context Diagram](chapter4.md#462-software-architecture-context-diagram)  
[4.6.3. Software Architecture Container Diagrams](chapter4.md#463-software-architecture-container-diagrams)  
[4.6.4. Software Architecture Components Diagrams](chapter4.md#464-software-architecture-components-diagrams)  
[4.7. Software Object-Oriented Design](chapter4.md#47-software-object-oriented-design)  
[4.7.1. Class Diagrams](chapter4.md#471-class-diagrams)  
[4.8. Database Design](chapter4.md#48-database-design)  
[4.8.1. Database Diagram](chapter4.md#481-database-diagram)

**[Capítulo V: Product Implementation, Validation & Deployment](chapter5.md#capítulo-v-product-implementation-validation--deployment)**

[5.1. Software Configuration Management](chapter5.md#51-software-configuration-management)  
[5.1.1. Software Development Environment Configuration](chapter5.md#511-software-development-environment-configuration)  
[5.1.2. Source Code Management](chapter5.md#512-source-code-management)  
[5.1.3. Source Code Style Guide & Conventions](chapter5.md#513-source-code-style-guide--conventions)  
[5.1.4. Software Deployment Configuration](chapter5.md#514-software-deployment-configuration)  
[5.2. Landing Page, Services & Applications Implementation](chapter5.md#52-landing-page-services--applications-implementation)  
[5.2.1. Sprint 1](chapter5.md#521-sprint-1)  
[5.2.1.1. Sprint Planning 1](chapter5.md#5211-sprint-planning-1)  
[5.2.1.2. Aspect Leaders and Collaborators](chapter5.md#5212-aspect-leaders-and-collaborators)  
[5.2.1.3. Sprint Backlog 1](chapter5.md#5213-sprint-backlog-1)  
[5.2.1.4. Development Evidence for Sprint Review](chapter5.md#5214-development-evidence-for-sprint-review)  
[5.2.1.5. Execution Evidence for Sprint Review](chapter5.md#5215-execution-evidence-for-sprint-review)  
[5.2.1.6. Services Documentation Evidence for Sprint Review](chapter5.md#5216-services-documentation-evidence-for-sprint-review)  
[5.2.1.7. Software Deployment Evidence for Sprint Review](chapter5.md#5217-software-deployment-evidence-for-sprint-review)  
[5.2.1.8. Team Collaboration Insights during Sprint](chapter5.md#5218-team-collaboration-insights-during-sprint)  
[5.2.2. Sprint 2](chapter5.md#522-sprint-2)  
[5.2.2.1. Sprint Planning 2](chapter5.md#5221-sprint-planning-2)  
[5.2.2.2. Aspect Leaders and Collaborators](chapter5.md#5222-aspect-leaders-and-collaborators)  
[5.2.2.3. Sprint Backlog 2](chapter5.md#5223-sprint-backlog-2)  
[5.2.2.4. Development Evidence for Sprint Review](chapter5.md#5224-development-evidence-for-sprint-review)  
[5.2.2.5. Execution Evidence for Sprint Review](chapter5.md#5225-execution-evidence-for-sprint-review)  
[5.2.2.6. Services Documentation Evidence for Sprint Review](chapter5.md#5226-services-documentation-evidence-for-sprint-review)  
[5.2.2.7. Software Deployment Evidence for Sprint Review](chapter5.md#5227-software-deployment-evidence-for-sprint-review)  
[5.2.2.8. Team Collaboration Insights during Sprint](chapter5.md#5228-team-collaboration-insights-during-sprint)  
[5.2.3. Sprint 3](chapter5.md#523-sprint-3)  
[5.2.3.1. Sprint Planning 3](chapter5.md#5231-sprint-planning-3)  
[5.2.3.2. Aspect Leaders and Collaborators](chapter5.md#5232-aspect-leaders-and-collaborators)  
[5.2.3.3. Sprint Backlog 3](chapter5.md#5233-sprint-backlog-3)  
[5.2.3.4. Development Evidence for Sprint Review](chapter5.md#5234-development-evidence-for-sprint-review)  
[5.2.3.5. Execution Evidence for Sprint Review](chapter5.md#5235-execution-evidence-for-sprint-review)  
[5.2.3.6. Services Documentation Evidence for Sprint Review](chapter5.md#5236-services-documentation-evidence-for-sprint-review)  
[5.2.3.7. Software Deployment Evidence for Sprint Review](chapter5.md#5237-software-deployment-evidence-for-sprint-review)  
[5.2.3.8. Team Collaboration Insights during Sprint](chapter5.md#5238-team-collaboration-insights-during-sprint)  
[5.2.4. Sprint 4](chapter5.md#524-sprint-4)  
[5.2.4.1. Sprint Planning 4](chapter5.md#5241-sprint-planning-4)  
[5.2.4.2. Aspect Leaders and Collaborators](chapter5.md#5242-aspect-leaders-and-collaborators)  
[5.2.4.3. Sprint Backlog 4](chapter5.md#5243-sprint-backlog-4)  
[5.2.4.4. Development Evidence for Sprint Review](chapter5.md#5244-development-evidence-for-sprint-review)  
[5.2.4.5. Execution Evidence for Sprint Review](chapter5.md#5245-execution-evidence-for-sprint-review)  
[5.2.4.6. Services Documentation Evidence for Sprint Review](chapter5.md#5246-services-documentation-evidence-for-sprint-review)  
[5.2.4.7. Software Deployment Evidence for Sprint Review](chapter5.md#5247-software-deployment-evidence-for-sprint-review)  
[5.2.4.8. Team Collaboration Insights during Sprint](chapter5.md#5248-team-collaboration-insights-during-sprint)  
[5.3. Validation Interviews](chapter5.md#53-validation-interviews)  
[5.3.1. Diseño de Entrevistas](chapter5.md#531-diseño-de-entrevistas)  
[5.3.2. Registro de Entrevistas](chapter5.md#532-registro-de-entrevistas)  
[5.3.3. Evaluaciones según heurísticas](chapter5.md#533-evaluaciones-según-heurísticas)  
[5.4. Video About-the-Product](chapter5.md#54-video-about-the-product)  
[5.5. Video About-the-Team](chapter5.md#55-video-about-the-team)  

**[Conclusiones](conclusiones.md#conclusiones)**

**[Bibliografía](conclusiones.md#bibliografía)**

**[Anexos](conclusiones.md#anexos)**

# Student Outcome
| Criterio específico | Acciones realizadas | Conclusiones |
| --- | --- | --- |
| Comunica oralmente con efectividad a diferentes rangos de audiencia. | **AV1:** <br><br> **Evangelista Ygnacio, Sergio Joaquin**: presenté los contenidos del Capítulo I (Startup Profile, Solution Profile y Segmentos Objetivo), explicando la descripción de la startup SportPlus y su producto PulsePower, los perfiles de los integrantes y el proceso Lean UX con sus Problem Statements, Assumptions, Hypothesis Statements y Lean UX Canvas, además de las User Stories corregidas y los Impact Maps. <br><br> **Viza Quispe, Marlon Packard**: explicó los contenidos del Capítulo IV: Product Design de PulsePower, incluyendo Style Guidelines, Information Architecture, wireframes, wireflow diagrams y mock-ups, así como los diagramas de arquitectura de software, Class Diagrams y Database Diagrams. <br><br> **Osorio Ramírez, Eduardo Jesús**: comunicó los contenidos del Capítulo II: Requirements Elicitation & Analysis, incluyendo las entrevistas de needfinding, User Personas, User Task Matrix, User Journey Mapping, Empathy Maps, Big Picture EventStorming y Ubiquitous Language. <br><br> **Martín Farro, Alexis Sebastián**: presentó los contenidos del Capítulo V: Product Implementation, Validation & Deployment, incluyendo Sprint Planning, Sprint Backlog, lineamientos de gestión de configuración y código, y el Software Deployment Configuration. <br><br> **Carbajal Santivañez, Sebastian Aaron**: explicó las partes desarrolladas del Capítulo IV. <br><br> **TB1:** <br><br> **Osorio Ramírez, Eduardo Jesús**: explicó la integración de la Web Application con la API simulada de datos del wearable desplegada en Render, los módulos de entrenamiento y reportes, y las actualizaciones del informe: el Big Picture EventStorming y el Ubiquitous Language extendidos a los siete bounded contexts y la trazabilidad de las User Stories en los Capítulos III y IV. <br><br> **Viza Quispe, Marlon Packard**: explicó la base de la Web Application en Angular (configuración del proyecto, layout, componentes compartidos y catálogos de idioma ES/EN) y las actualizaciones del Capítulo IV: diagramas de arquitectura de software, Class Diagrams por bounded context y diseño de base de datos. <br><br> **Martín Farro, Alexis Sebastián**: presentó el Sprint 2 del Capítulo V (Sprint Planning, Sprint Backlog y evidencias de desarrollo y despliegue), los wireflow diagrams del Capítulo IV y los módulos de cuentas (IAM) y comunidad de la Web Application. <br><br> **Evangelista Ygnacio, Sergio Joaquin**: explicó las actualizaciones de los Capítulos I, II y III (Hypothesis Statements, resúmenes de entrevistas, perfiles de segmentos y especificación de requisitos) y los módulos de recuperación, bienestar y sueño de la Web Application. <br><br> **Carbajal Santivañez, Sebastian Aaron**: no registra participación en la preparación de los contenidos de esta entrega. | **AV1:** Considero que como equipo logramos comunicar oralmente de manera efectiva los avances del proyecto, distribuyendo la presentación de acuerdo con las responsabilidades de cada integrante. Esto nos permitió explicar las diferentes partes del producto de forma organizada, clara y comprensible para la audiencia. <br><br> **TB1:** Como equipo comunicamos con claridad el avance del Sprint 2, mostrando la Web Application en funcionamiento e integrada con la API desplegada en Render, y explicando las correcciones realizadas a partir de la AV1. Sin embargo, la participación no fue equitativa: uno de los integrantes no contribuyó en esta entrega, por lo que la exposición se repartió entre los cuatro miembros restantes. |
| Comunica oralmente con efectividad a diferentes rangos de audiencia. | **AV2:** <br><br> **Martín Farro, Alexis Sebastián**: presentó el Sprint 3 del Capítulo V: Sprint Planning, Sprint Backlog, evidencias de desarrollo del RESTful API (bounded contexts IAM, Physiology y Reports), despliegue con Docker en Render y conexión de la Web Application con el backend real. <br><br> **Evangelista Ygnacio, Sergio Joaquin**: explicó los bounded contexts Training y Sleep del RESTful API, incluyendo sus pruebas de dominio, y el avance de Validación de Entrevistas (5.3). <br><br> **Carbajal Santivañez, Sebastian Aaron**: presentó los bounded contexts Wellness y Community del RESTful API y la integración de la Web Application con el backend. <br><br> **Viza Quispe, Marlon Packard**: explicó el bounded context Physiology, Reports, la generación de rutinas con IA, el CTA de la Landing Page y las evidencias de despliegue. <br><br> **Osorio Ramírez, Eduardo Jesús**: no registra participación en la preparación ni en la exposición de esta entrega. | **AV2:** Como equipo comunicamos oralmente el avance del Sprint 3, mostrando el RESTful API en Spring Boot desplegado y conectado a la Web Application, y explicando las decisiones de arquitectura y los resultados de las entrevistas de validación. La participación fue más equitativa respecto al TB1, aunque Eduardo Osorio no registra aportes en la implementación del backend. |
| Comunica oralmente con efectividad a diferentes rangos de audiencia. | **TB2:** <br><br> **Evangelista Ygnacio, Sergio Joaquin**: presentó el cierre del ciclo de vida del proyecto en el video de exposición TB2, con el resumen del Sprint 4 del Capítulo V (Sprint Planning, Sprint Backlog, evidencias de desarrollo y despliegue), la presentación de las seis entrevistas de validación (Diseño, Registro y Evaluación Heurística), la contrastación final de los Hypothesis Statements y el Roadmap priorizado de mejoras. <br><br> **Viza Quispe, Marlon Packard**: explicó los ajustes finales de la Landing Page (video del equipo embebido en la sección Overview, CTA de registro desde la sección de planes e idioma por defecto en inglés) y su alineación con la Web Application desplegada. <br><br> **Martín Farro, Alexis Sebastián**: colaboró con comentarios sobre la operación de la Web Application durante las entrevistas de validación. <br><br> **Carbajal Santivañez, Sebastian Aaron**: no registra participación en la preparación ni en la exposición de esta entrega. <br><br> **Osorio Ramírez, Eduardo Jesús**: no registra participación en la preparación ni en la exposición de esta entrega. | **TB2:** Como equipo comunicamos oralmente el cierre del proyecto, presentando la validación con usuarios reales de ambos segmentos sobre la Web Application desplegada y conectada al RESTful API, y explicando los hallazgos que se incorporaron al Roadmap. La exposición la lideró Sergio Evangelista con el apoyo de Marlon Viza y Alexis Martín Farro; dos integrantes no registraron aportes en esta entrega. |
| Comunica por escrito con efectividad a diferentes rangos de audiencia. | **AV1:** <br><br> **Evangelista Ygnacio, Sergio Joaquin**: redacté el Capítulo I (Startup Profile, Solution Profile y Segmentos Objetivo), incluyendo la descripción de SportPlus y su producto PulsePower, los perfiles de los integrantes y el proceso Lean UX completo. Asimismo, corregí las User Stories y elaboré los Impact Maps. <br><br> **Viza Quispe, Marlon Packard**: desarrolló el Capítulo IV: Product Design de PulsePower, con Style Guidelines, Information Architecture, Landing Page UI Design y Web Applications UX/UI Design, junto con los diagramas de arquitectura de software (Context, Container y Components), Class Diagrams y Database Diagrams. <br><br> **Osorio Ramírez, Eduardo Jesús**: desarrolló el Capítulo II: Requirements Elicitation & Analysis, y redactó el Ubiquitous Language. También participó en el desarrollo del Landing Page. <br><br> **Martín Farro, Alexis Sebastián**: desarrolló el Capítulo V: Product Implementation, Validation & Deployment, redactando los lineamientos de Software Configuration Management, Source Code Management y Source Code Style Guide & Conventions, y documentando el Software Deployment Configuration junto con las evidencias de implementación de la primera iteración. También participó en el desarrollo del Landing Page. <br><br> **Carbajal Santivañez, Sebastian Aaron**: desarrolló parte del Capítulo IV. <br><br> **TB1:** <br><br> **Osorio Ramírez, Eduardo Jesús**: implementó la API simulada de datos del wearable con JSON Server y la desplegó en Render; integró la Web Application con esa API mediante un adaptador HTTP en el bounded context Physiology, y desarrolló los módulos Training y Reports y las rutas de la aplicación. En el informe, extendió el Big Picture EventStorming y el Ubiquitous Language a los siete bounded contexts, corrigió la matriz de trazabilidad y el rango de edad del segmento 2, añadió la trazabilidad de Business Goals a User Stories (Capítulo III) y de User Stories a vistas y flujos (Capítulo IV), unificó los nombres de los bounded contexts en los Capítulos II, IV y V y completó la tabla de Aspect Leaders and Collaborators. <br><br> **Viza Quispe, Marlon Packard**: desarrolló la base de la Web Application en Angular: configuración del proyecto, shell de la aplicación, tema y estilos globales, servicios y adaptadores compartidos, componentes de UI comunes y catálogos de traducción ES/EN; además, implementó los primeros DTOs del bounded context Training. En el informe, actualizó el Capítulo IV con los diagramas de arquitectura de software, el diseño orientado a objetos (Class Diagrams por bounded context), el diseño de base de datos y la sección de planes; también revisó los bounded contexts del Capítulo II y finalizó las conclusiones. <br><br> **Martín Farro, Alexis Sebastián**: implementó en la Web Application los bounded contexts IAM (inicio de sesión, registro, configuración y suscripción) y Community (rachas, logros y avance compartido). En el informe, corrigió las User Stories del Capítulo III, añadió wireflow diagrams y user goals al Capítulo IV y redactó el Sprint 2 del Capítulo V: Sprint Planning, Sprint Backlog con el tablero de Trello y las evidencias de desarrollo y de despliegue. <br><br> **Evangelista Ygnacio, Sergio Joaquin**: implementó en la Web Application los bounded contexts Physiology (página de recuperación), Wellness (check-ins, hábitos y ejercicios de respiración) y Sleep (registros y rutina de sueño). En el informe, actualizó los Hypothesis Statements y el contenido del Capítulo I, los resúmenes de entrevistas y los perfiles de segmentos del Capítulo II, y revisó la especificación de requisitos del Capítulo III. <br><br> **Carbajal Santivañez, Sebastian Aaron**: no registra aportes en el repositorio del informe ni en el de la Web Application durante esta entrega. | **AV1:** Considero que como equipo logramos comunicar por escrito de manera efectiva la información del proyecto, distribuyendo la elaboración de los capítulos según las responsabilidades asignadas. La organización y documentación de cada sección permitió presentar los avances del AV1 de forma clara, ordenada y comprensible para los lectores. <br><br> **TB1:** Logramos documentar por escrito la implementación de la Web Application y las correcciones de la AV1, manteniendo la coherencia entre el informe y el código (bounded contexts, User Stories y trazabilidad). La redacción y la implementación se distribuyeron entre cuatro integrantes, ya que uno de ellos no registró aportes en esta entrega. |
| Comunica por escrito con efectividad a diferentes rangos de audiencia. | **AV2:** <br><br> **Martín Farro, Alexis Sebastián**: implementó en el backend los bounded contexts IAM, Shared, Physiology y Reports; documentó el Sprint 3 (5.2.3) del Capítulo V con Sprint Planning, Sprint Backlog, evidencias de desarrollo y despliegue; redactó las secciones 5.3.1 (Diseño de Entrevistas), 5.3.3 (Evaluaciones según heurísticas) y 5.4 y 5.5 (Videos). <br><br> **Viza Quispe, Marlon Packard**: implementó en el backend los bounded contexts Physiology (capa de persistencia y endpoints) y Reports, integró la Web Application con el RESTful API, actualizó el CTA de la Landing Page y documentó la evidencia de despliegue (5.2.3.7). <br><br> **Evangelista Ygnacio, Sergio Joaquin**: implementó en el backend los bounded contexts Training y Sleep con pruebas de dominio; documentó la evidencia de desarrollo (5.2.3.4) y el LACX (5.2.3.2). <br><br> **Carbajal Santivañez, Sebastian Aaron**: implementó en el backend los bounded contexts Wellness y Community con pruebas de dominio, e integró la Web Application; documentó la evidencia de ejecución (5.2.3.5). <br><br> **Osorio Ramírez, Eduardo Jesús**: no registra aportes en los repositorios del backend, la Web Application, la Landing Page ni el informe durante esta entrega. | **AV2:** Logramos documentar por escrito la implementación del RESTful API, la integración con la Web Application y el diseño de las entrevistas de validación, manteniendo la coherencia entre el informe y el código (bounded contexts, User Stories, endpoints). La redacción y la implementación se distribuyeron entre cuatro integrantes; Eduardo Osorio no registra aportes en esta entrega. |
| Comunica por escrito con efectividad a diferentes rangos de audiencia. | **TB2:** <br><br> **Evangelista Ygnacio, Sergio Joaquin**: redactó la sección 5.2.4 (Sprint 4) del Capítulo V con Sprint Planning, Aspect Leaders and Collaborators, Sprint Backlog, Development Evidence, Execution Evidence, Services Documentation, Software Deployment Evidence y Team Collaboration Insights. Documentó la sección 5.3.2 Registro de Entrevistas con los resúmenes individuales de los seis participantes y la tabla de valoraciones. Actualizó el Registro de Versiones del Informe con la fila TB2, incorporó las secciones AV2 y TB2 en Project Report Collaboration Insights y las filas AV2 y TB2 en Student Outcome. Redactó la versión final de Conclusiones con la contrastación de los Hypothesis Statements a partir de los hallazgos de validación y el Roadmap priorizado. Actualizó la Tabla de Contenidos con los enlaces a 5.2.4, y los Anexos con el enlace al video de validación (Sprint 4) y al video de exposición TB2. <br><br> **Viza Quispe, Marlon Packard**: documentó los ajustes de la Landing Page del Sprint 4 en la sección 5.2.4.4 (Development Evidence) y 5.2.4.7 (Software Deployment Evidence), incluyendo el video del equipo embebido, el CTA desde la sección de planes y el cambio de idioma por defecto. <br><br> **Martín Farro, Alexis Sebastián**: colaboró en la revisión final del Capítulo V y en la validación de la consistencia entre las User Stories del Product Backlog, los Sprint Backlogs y las pantallas implementadas en la Web Application. <br><br> **Carbajal Santivañez, Sebastian Aaron**: no registra aportes propios en los repositorios ni en el informe durante esta entrega. <br><br> **Osorio Ramírez, Eduardo Jesús**: no registra aportes propios en los repositorios ni en el informe durante esta entrega. | **TB2:** Logramos documentar por escrito el cierre del ciclo de vida de PulsePower, consolidando el Sprint 4 con las entrevistas de validación, los ajustes finales de la Landing Page y las conclusiones del proyecto a partir de evidencia real de uso. La redacción fue liderada por Sergio Evangelista con el apoyo de Marlon Viza y Alexis Martín Farro; dos integrantes no registran aportes en esta entrega. |
