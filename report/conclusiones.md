# Conclusiones

Al cierre del ciclo de vida de **PulsePower**, que comprende la investigación, la especificación de requerimientos, el diseño del producto, la implementación en cuatro sprints y la validación con usuarios reales, el equipo **SportPlus** establece las siguientes conclusiones. Se contrastan los Problem Statements, los supuestos y los siete Hypothesis Statements formulados bajo el enfoque **Lean UX** con los resultados obtenidos en la validación.

### 1. Contrastación de Problem Statements y supuestos (Assumptions)

Inicialmente, se identificó como problemática la dificultad que presentan los deportistas y las personas interesadas en mejorar su bienestar para interpretar conjuntamente los indicadores de esfuerzo, sueño y recuperación. Esta situación puede llevarlos a organizar sus actividades y descansos principalmente mediante percepciones subjetivas.

El **Needfinding** del Capítulo II respaldó el problema y la necesidad de explicaciones claras y contextualizadas. La validación de la sección 5.3 aportó evidencia adicional sobre los supuestos:

- **Integración en un solo lugar:** se confirma. César Santivañez (E4), usuario de Sleep Cycle, destacó que PulsePower reúna funciones que en otras aplicaciones están separadas, y Enrique Escobar (E2) valoró que la aplicación tenga "lo justo y necesario".
- **Diferencias entre segmentos:** se confirman. Los Deportistas recorrieron entrenamiento, sueño, recuperación y reporte; los Wellness Seekers, sueño, check-in, hábitos y resumen. Ambos grupos valoraron que cada enfoque organice secciones propias (E3).
- **Lenguaje sencillo para Wellness Seekers:** se confirma parcialmente. Los Wellness Seekers completaron 15 de 15 tareas, pero pidieron más detalle diario en el resumen semanal (E5) y una interfaz más visual (E6).
- **Disposición a pagar una suscripción:** sin evidencia concluyente. Hubo valoración del precio accesible (E1, E6), interés condicionado a un plan intermedio (E2) y a un periodo de prueba (E4).

El criterio de éxito del Problem Statement (al menos el 70 % de los participantes de un piloto de cuatro semanas interpreta correctamente los indicadores, y al menos el 60 % consulta la plataforma tres días distintos en la última semana) **no se midió**. Las entrevistas fueron sesiones únicas de 20 a 30 minutos y no un piloto. Por ello, el criterio se mantiene sin ajustes como meta del piloto propuesto en el Roadmap.

### 2. Implementación del producto por sprint

- **Sprint 1:** se implementó y desplegó la **Landing Page** responsive, con la propuesta de valor, los beneficios por segmento, los planes y el cambio de idioma ES/EN. También se establecieron GitFlow, Conventional Commits y las guías de estilo de código.
- **Sprint 2:** se implementó la primera versión de la **Web Application** en Angular con los siete bounded contexts (IAM, Training, Sleep, Wellness, Community, Physiology y Reports). Consumía una API simulada desplegada en Render.
- **Sprint 3:** se implementó el **RESTful API** en Java 27 con Spring Boot 4.1.2 y persistencia en PostgreSQL para los siete bounded contexts. Se documentó con OpenAPI, se desplegó en Render mediante Docker y se conectó la Web Application al backend real. Se integró además un asistente de IA (Gemini) que interpreta los registros del usuario y genera rutinas de entrenamiento. Quedó pendiente la importación desde Apple Health y Google Fit (US22, US23).
- **Sprint 4:** se completaron los ajustes finales de la Landing Page: video del equipo embebido, CTA de los planes hacia el registro, inglés por defecto y URLs de la Web Application en producción. También se realizó el cierre documental del informe.
- **Validación (sección 5.3):** el incremento del Sprint 3 se validó con seis usuarios reales, tres por segmento, en sesiones ejecutadas el 28 y el 29 de noviembre de 2026.

### 3. Resultados de la validación

- **Facilidad de uso:** 4.7/5 en ambos segmentos. El promedio por participante es 4.67 en Deportistas (4.0, 5.0 y 5.0) y 4.67 en Wellness Seekers (4.6, 4.8 y 4.6).
- **Tareas completadas:** 13 de 15 en Deportistas y 15 de 15 en Wellness Seekers. Las dos tareas no completadas corresponden a E2 y se originan en la elección errónea del enfoque al registrarse y en el historial mínimo que exige el reporte semanal.
- **Problemas identificados:** la evaluación de la sección 5.3.3 registra catorce problemas. Cuatro son de severidad 3:
    - enfoque que oculta secciones;
    - duración de sueño no realista;
    - cancelación de la suscripción Pro sin confirmación;
    - sincronización con la pulsera sin retroalimentación.
- **Alcance de la evidencia:** por el tamaño de la muestra (n = 3 por segmento), estos resultados se interpretan como indicios cualitativos.

### 4. Contrastación final de los Hypothesis Statements

La tabla contrasta cada uno de los siete Hypothesis Statements de la sección 1.2.2.3 con la evidencia disponible. Como se estableció en esa sección, los umbrales no se ajustan a posteriori. Una hipótesis cuyo umbral requiere el piloto de cuatro semanas se declara **no medida**, aunque existan señales cualitativas.

| Hipótesis | Umbral definido | Evidencia obtenida | Resultado |
| :--- | :--- | :--- | :--- |
| **H1 – Sincronización de la pulsera** | ≥ 70 % sincroniza al menos 5 de 7 días durante cuatro semanas | Las sesiones usaron registros manuales; la sincronización con AIoTI existe en el API, pero no formó parte de las tareas. La inspección detectó la falta de retroalimentación al sincronizar (problema #11). | **No medida.** Pendiente del piloto. |
| **H2 – Registro de perfil y objetivos** | > 90 % completa su perfil en la primera sesión | 6 de 6 participantes completaron el registro con selección de enfoque en su primera sesión. 1 de 6 eligió un enfoque equivocado y perdió acceso a la sección de entrenamiento (problema #1). | **Respaldada con observación** (6/6). Requiere corregir la explicación del enfoque. |
| **H3 – Panel de indicadores** | Consulta antes de las 11:00 al menos 4 de 7 días | Frecuencia no medible en una sesión única. Señal: el panel de recuperación fue completado por 3 de 3 deportistas (4.7/5), pero E1 y E6 reportaron exceso de texto (problema #5). | **No medida.** Señal favorable de facilidad de uso. |
| **H4 – Recomendaciones personalizadas** | ≥ 60 % de recomendaciones calificadas como útiles | No se calificaron recomendaciones durante las sesiones. E2 pidió información de recuperación más detallada mediante el asistente de IA. | **No medida.** |
| **H5 – Avisos configurables** | Apertura > 40 % y < 10 % desactiva las alertas | Los avisos no formaron parte de las tareas. E5 solicitó espontáneamente recordatorios con un resumen diario del sueño. | **No medida.** Señal de demanda. |
| **H6 – Historial y reportes** | Al menos 2 consultas de reportes al mes | 5 de 6 participantes generaron el reporte o consultaron el resumen semanal; E2 no lo logró por historial insuficiente. E4 pidió reportes automáticos por correo y E5, detalle por día. | **No medida** en frecuencia. Valor percibido respaldado; requiere mejoras. |
| **H7 – Suscripción Pro** | ≥ 25 % elige Pro y lo mantiene el segundo mes | No hubo periodo de prueba ni conversión. E1 y E6 consideraron accesible el precio; E2 está dispuesto a pagar, pero propuso un plan intermedio; E4 pidió un periodo de prueba. | **No medida.** Señales mixtas sobre la disposición de pago. |

En síntesis, la validación respalda el problema y el valor de la propuesta integrada (H2 y la percepción favorable de las funcionalidades de H3 y H6). Las hipótesis de comportamiento sostenido (H1, H3 a H7) requieren el piloto de cuatro semanas definido en la sección 1.2.2.3.

### 5. Lecciones del proceso

La validación con usuarios reales evidenció problemas que no aparecían en la inspección interna. Los más relevantes fueron el efecto oculto de la elección del enfoque y la falta de límites realistas en el registro de sueño. Para un próximo ciclo, el equipo reconoce que las entrevistas de validación deben ejecutarse dentro del mismo sprint que entrega el incremento. Así queda tiempo para corregir los hallazgos de severidad 3 antes del cierre.

## Recomendaciones (Roadmap)

A partir de la contrastación de hipótesis y de los catorce problemas de la sección 5.3.3, se proponen las siguientes líneas de acción para continuar el desarrollo de **PulsePower** tras el cierre académico del ciclo de vida:

**Prioridad alta (hallazgos de severidad 3):**

- **Explicar el enfoque en el registro y permitir cambiarlo** desde Configuración (problema #1).
- **Validar duraciones realistas del sueño** en la Web Application y en el backend, con confirmación cuando superen 14 horas (problema #2).
- **Confirmar la cancelación de la suscripción Pro** indicando la fecha de fin del periodo activo (problema #10).
- **Mostrar retroalimentación durante operaciones asíncronas**, tanto en la sincronización con la pulsera como en el envío de formularios (problemas #11 y #7).

**Prioridad media (comprensión y adopción):**

- **Tipografía y jerarquía visual del panel principal:** tamaño base de 16 px, menos texto y tres indicadores visuales (problemas #4 y #5).
- **Resaltar la opción activa del menú lateral** (problema #6).
- **Glosario contextual** para HRV y frecuencia cardíaca en reposo (problema #12).
- **Requisitos de la contraseña visibles** (problema #13) e indicador del origen de los datos (problema #14).
- **Informar el historial mínimo del reporte** antes de generarlo (problema #3) y detallar el resumen semanal por día (problema #9).
- **Periodo de prueba y evaluación de un plan intermedio** antes de medir la conversión de H7.

**Prioridad baja (expansión del producto):**

- **Piloto de cuatro semanas** para medir H1 a H7 y el criterio de éxito del Problem Statement con sus umbrales originales.
- **Reportes automáticos recurrentes** enviados por correo y **recordatorios con resumen diario del sueño**.
- **Integración con servicios externos de salud** (Apple Health, Google Fit; US22 y US23).
- **Aplicación móvil nativa** publicada en Google Play y App Store.

# Bibliografía
<ul>
  <li>
    Brown, S. (2020). <em>The C4 model for visualising software architecture</em>. C4 Model. Recuperado de <a href="https://c4model.com/">https://c4model.com/</a>
  </li>
  <li>
    Cohn, M. (2004). <em>User Stories Applied: For Agile Software Development</em>. Addison-Wesley Professional.
  </li>
  <li>
    Evans, E. (2003). <em>Domain-Driven Design: Tackling Complexity in the Heart of Software</em>. Addison-Wesley Professional.
  </li>
  <li>
    Gothelf, J., & Seiden, J. (2021). <em>Lean UX: Designing Great Products with Agile Teams</em> (3rd ed.). O'Reilly Media.
  </li>
  <li>
    Robertson, J., Robertson, S., & Reed, A. (2023). <em>Mastering the Requirements Process: Getting Requirements Right</em> (4th ed.). Addison-Wesley Professional.
  </li>
  <li>
    Wiegers, K., & Hokanson, C. (2023). <em>Software Requirements Essentials: Core Practices for Successful Business Analysis</em>. Addison-Wesley Professional.
  </li>
  <li>
    Heath, F. (2020). <em>Managing Software Requirements the Agile Way</em>. Packt Publishing.
  </li>
  <li>
    Lee, C. (2023). <em>The Art of Crafting User Stories</em>. O'Reilly Media.
  </li>

  <li>
    Mendel, J. (s.f.). <em>Seriously, what’s your startup’s problem?</em>. Recuperado de <a href="https://medium.com/@jakemendel/seriously-whats-your-startup-s-problemb3a884c54ab4">https://medium.com/@jakemendel/seriously-whats-your-startup-s-problemb3a884c54ab4</a>
  </li>
  <li>
    <em>Lean UX – Chapter 3 (Sampler)</em>. Recuperado de <a href="https://www.scribd.com/document/655516553/Leanux-Sampler">https://www.scribd.com/document/655516553/Leanux-Sampler</a>
  </li>
  <li>
    Dittrich, J. (s.f.). <em>A Beginner’s Guide to Finding User Needs</em>. Recuperado de <a href="https://jdittrich.github.io/userNeedResearchBook/">https://jdittrich.github.io/userNeedResearchBook/</a>
  </li>
  <li>
    Mountain Goat Software. (s.f.). <em>User Stories Articles</em>. Recuperado de <a href="https://www.mountaingoatsoftware.com/blog/tag/user-stories">https://www.mountaingoatsoftware.com/blog/tag/user-stories</a>
  </li>
  <li>
    Sameera, S. (s.f.). <em>How to Write a User Story for an API Product</em>. Recuperado de <a href="https://sameera17w.medium.com/how-to-write-a-user-story-for-an-api-product7af6abd4ad2e">https://sameera17w.medium.com/how-to-write-a-user-story-for-an-api-product7af6abd4ad2e</a>
  </li>

  <li>
    UXPressia. (s.f.). <em>User vs. Buyer Persona: Differences and free template</em>. Recuperado de <a href="https://uxpressia.com/blog/user-persona-vs-buyer-persona-difference">https://uxpressia.com/blog/user-persona-vs-buyer-persona-difference</a>
  </li>
  <li>
    UXPressia. (s.f.). <em>How to create an Impact Map in 4 easy steps?</em>. Recuperado de <a href="https://uxpressia.com/blog/build-impact-map-4-easy-steps">https://uxpressia.com/blog/build-impact-map-4-easy-steps</a>
  </li>
  <li>
    IBM. (s.f.). <em>As-is Scenario Map</em>. Recuperado de <a href="https://www.ibm.com/design/thinking/page/toolkit/activity/as-is-scenario-map">https://www.ibm.com/design/thinking/page/toolkit/activity/as-is-scenario-map</a>
  </li>
  <li>
    IBM. (s.f.). <em>To-be Scenario Map</em>. Recuperado de <a href="https://www.ibm.com/design/thinking/page/toolkit/activity/to-be-scenario-map">https://www.ibm.com/design/thinking/page/toolkit/activity/to-be-scenario-map</a>
  </li>
  <li>
    IBM. (s.f.). <em>Empathy Map</em>. Recuperado de <a href="https://www.ibm.com/design/thinking/page/toolkit/activity/empathy-map">https://www.ibm.com/design/thinking/page/toolkit/activity/empathy-map</a>
  </li>
  <li>
    Nielsen Norman Group. (s.f.). <em>Empathy Mapping</em>. Recuperado de <a href="https://www.nngroup.com/articles/empathy-mapping/">https://www.nngroup.com/articles/empathy-mapping/</a>
  </li>
  <li>
    Nielsen Norman Group. (s.f.). <em>Design Systems 101</em>. Recuperado de <a href="https://www.nngroup.com/articles/design-systems-101/">https://www.nngroup.com/articles/design-systems-101/</a>
  </li>
  <li>
    Nielsen Norman Group. (s.f.). <em>Front-End Style Guides</em>. Recuperado de <a href="https://www.nngroup.com/articles/front-end-style-guides/">https://www.nngroup.com/articles/front-end-style-guides/</a>
  </li>
  <li>
    Nielsen Norman Group. (s.f.). <em>The Four Dimensions of Tone of Voice</em>. Recuperado de <a href="https://www.nngroup.com/articles/tone-of-voice-dimensions/">https://www.nngroup.com/articles/tone-of-voice-dimensions/</a>
  </li>
  <li>
    CareerFoundry. (s.f.). <em>What are User Flows in UX Design?</em>. Recuperado de <a href="https://careerfoundry.com/en/blog/ux-design/what-are-user-flows/">https://careerfoundry.com/en/blog/ux-design/what-are-user-flows/</a>
  </li>

  <li>
    Progressa Lean. (s.f.). <em>5W2H – Técnica de análisis de problemas</em>. Recuperado de <a href="https://www.progressalean.com/5w2h-tecnica-de-analisis-de-problemas/">https://www.progressalean.com/5w2h-tecnica-de-analisis-de-problemas/</a>
  </li>
  <li>
    DZone. (s.f.). <em>Acceptance Criteria in Scrum</em>. Recuperado de <a href="https://dzone.com/articles/acceptance-criteria-in-software-explanation-exampl">https://dzone.com/articles/acceptance-criteria-in-software-explanation-exampl</a>
  </li>
  <li>
    Modern Requirements. (s.f.). <em>Requirements Traceability Matrix</em>. Recuperado de <a href="https://www.modernrequirements.com/blogs/using-a-requirements-traceabilitymatrix-to-improve-project-quality/">https://www.modernrequirements.com/blogs/using-a-requirements-traceabilitymatrix-to-improve-project-quality/</a>
  </li>

  <li>
    Fowler, M. (s.f.). <em>Ubiquitous Language</em>. Recuperado de <a href="https://martinfowler.com/bliki/UbiquitousLanguage.html">https://martinfowler.com/bliki/UbiquitousLanguage.html</a>
  </li>
  <li>
    Open Practice Library. (s.f.). <em>Ubiquitous Language</em>. Recuperado de <a href="https://openpracticelibrary.com/practice/ubiquitous-language/">https://openpracticelibrary.com/practice/ubiquitous-language/</a>
  </li>
  <li>
    Nick Tune. (s.f.). <em>Domain-Driven Architecture Diagrams</em>. Recuperado de <a href="https://medium.com/nick-tune-tech-strategy-blog/domain-driven-architecturediagrams-139a75acb578">https://medium.com/nick-tune-tech-strategy-blog/domain-driven-architecturediagrams-139a75acb578</a>
  </li>
  <li>
    Domain Storytelling. (s.f.). <em>Domain Storytelling and Requirements</em>. Recuperado de <a href="https://domainstorytelling.org/#dst-requirements">https://domainstorytelling.org/#dst-requirements</a>
  </li>
  <li>
    DDD Crew. (s.f.). <em>Big Picture EventStorming</em>. Recuperado de <a href="https://github.com/ddd-by-examples/library/blob/master/docs/big-picture.md">https://github.com/ddd-by-examples/library/blob/master/docs/big-picture.md</a>
  </li>
  <li>
    DDD Crew. (s.f.). <em>Design Level EventStorming</em>. Recuperado de <a href="https://github.com/ddd-by-examples/library/blob/master/docs/design-level.md">https://github.com/ddd-by-examples/library/blob/master/docs/design-level.md</a>
  </li>

  <li>
    <em>The Markdown Guide</em>. Recuperado de <a href="https://www.markdownguide.org/">https://www.markdownguide.org/</a>
  </li>
  <li>
    Noam Tamim. (s.f.). <em>How to use PlantUML with Markdown</em>. Recuperado de <a href="https://gist.github.com/noamtamim/f11982b28602bd7e604c233fbe9d910f">https://gist.github.com/noamtamim/f11982b28602bd7e604c233fbe9d910f</a>
  </li>
  <li>
    Structurizr. (s.f.). <em>Embedding diagrams</em>. Recuperado de <a href="https://docs.structurizr.com/cloud/embed">https://docs.structurizr.com/cloud/embed</a>
  </li>
  <li>
    Connect2Group. (s.f.). <em>Using PlantUML for diagrams</em>. Recuperado de <a href="https://connect2grp.medium.com/using-plantuml-for-creating-clear-and-concisediagrams-2fc621529560">https://connect2grp.medium.com/using-plantuml-for-creating-clear-and-concisediagrams-2fc621529560</a>
  </li>

  <li>
    Nielsen, J. (2024). <em>10 Usability Heuristics for User Interface Design</em>. Nielsen Norman Group. Recuperado de <a href="https://www.nngroup.com/articles/ten-usability-heuristics/">https://www.nngroup.com/articles/ten-usability-heuristics/</a>
  </li>
  <li>
    Driessen, V. (2010). <em>A successful Git branching model</em>. Recuperado de <a href="https://nvie.com/posts/a-successful-git-branching-model/">https://nvie.com/posts/a-successful-git-branching-model/</a>
  </li>
  <li>
    <em>Semantic Versioning 2.0.0</em>. Recuperado de <a href="https://semver.org/">https://semver.org/</a>
  </li>
  <li>
    <em>Conventional Commits</em>. Recuperado de <a href="https://www.conventionalcommits.org/">https://www.conventionalcommits.org/</a>
  </li>
</ul>

<div style="page-break-after: always;"></div>
<div style="page-break-after: always;"></div>

# Anexos

## Anexo A. Videos de Exposiciones

| Entrega                 | Título                                                                                                                                                                       | Enlace                      |
|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------|
| AV1                     | Presentación de la propuesta de negocio, Lean UX Process y primera versión del Landing Page                                                                                  | https://lix.li/zRbaU        |
| TB1                     | Presentación de la propuesta de negocio, Lean UX Process, Landing Page y primera versión del Web App                                                                         | https://lix.li/Yoc6V        |
| AV2                     | Presentación del Sprint 3: RESTful API, integración con la Web Application y entrevistas de validación                                                                       | https://lix.li/HPwfl        |
| TB2                     | Presentación del cierre del ciclo: Sprint 4, entrevistas de validación, contrastación de hipótesis y Roadmap                                                                 | https://lix.li/kUxwh |
| Video About-the-Product | Versión Final del video del producto PulsePower                                                                                                                              | https://youtu.be/PeENrbJvSIY |
| Video About-the-Team    | Versión Final del video del equipo SportPlus                                                                                                                                 | https://lix.li/Zwgxei       |
| Video de Entrevistas de Validación | Registro consolidado de las seis sesiones de validación con usuarios reales de ambos segmentos sobre la Web Application desplegada                     | [Microsoft Stream](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202111461_upc_edu_pe/IQADMMk2pOeoRarXc5UwjsyTAW70XNtUGGT1K_bx_nyF-1c?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=68Ymle) |

## Anexo B. Repositorios del Proyecto

| Descripción | Enlace |
|------------|--------|
| Repositorio del Informe del Proyecto | https://github.com/upc-pre-202620-1asi0729-7737-SportPlus/pulsepower-report |
| Repositorio de la Landing Page | https://github.com/upc-pre-202620-1asi0729-7737-SportPlus/pulsepower-website |
| Repositorio de la Web Application | https://github.com/upc-pre-202620-1asi0729-7737-SportPlus/pulsepower-webapp |
| Repositorio del RESTful API (Backend) | https://github.com/upc-pre-202620-1asi0729-7737-SportPlus/pulsepower-backend |

## Anexo C. Enlaces de Despliegue (Deployment)

| Descripción | Enlace |
|------------|--------|
| Deployment de la Landing Page en Render (Static Site) | https://pulsepower-website.onrender.com |
| Deployment de la Web Application (Vercel) | https://pulsepower-webapp.vercel.app/sign-in |
| Deployment del RESTful API (Render) | https://pulsepower-backend.onrender.com/api/v1 |

## Anexo D. Diseño

| Descripción | Enlace                                                                                               |
|------------|------------------------------------------------------------------------------------------------------|
| Link del Figma del Trabajo | https://www.figma.com/design/EpIU0MtmPNWZ9SRbxlpHb3/Sin-t%C3%ADtulo?t=J7onJ0Zc1CGCVNFR-1  |
