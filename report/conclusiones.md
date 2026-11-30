# Conclusiones

Al finalizar la primera etapa de investigación, especificación de requerimientos, diseño del producto e implementación de la presencia digital de **PulsePower**, el equipo **SportPlus** ha establecido una serie de conclusiones relacionadas con la problemática identificada, los supuestos formulados bajo el enfoque **Lean UX** y los avances alcanzados mediante el desarrollo ágil basado en **Sprints**.

### 1. Contrastación de Problem Statements y supuestos (Assumptions)

Inicialmente, se identificó como problemática la dificultad que presentan los deportistas y las personas interesadas en mejorar su bienestar para interpretar conjuntamente los indicadores de esfuerzo, sueño y recuperación. Esta situación puede llevarlos a organizar sus actividades y descansos principalmente mediante percepciones subjetivas, sin comprender completamente la información proporcionada por sus dispositivos.

A partir del **Needfinding** y las entrevistas realizadas a representantes de ambos segmentos objetivo, se identificó la necesidad de contar con explicaciones claras y contextualizadas que permitan relacionar los datos fisiológicos con las rutinas diarias. Los hallazgos respaldan el problema que **PulsePower** busca abordar y orientan su propuesta hacia la interpretación personalizada de la información, en lugar de limitarse a presentar métricas aisladas.

Asimismo, se reconoció que los dos segmentos tienen necesidades diferentes: los deportistas priorizan la planificación del esfuerzo y la recuperación, mientras que los usuarios enfocados en el bienestar buscan comprender sus hábitos de descanso y su estado cotidiano. Por ello, la personalización constituye un elemento central de la solución.

### 2. Contrastación de hipótesis (Hypothesis Statements)

- **Hipótesis de comprensión fisiológica:** Se planteó que presentar indicadores de sueño, esfuerzo y recuperación de manera centralizada y comprensible permitirá reducir la incertidumbre del usuario sobre su estado físico. La investigación inicial respalda la necesidad de esta funcionalidad, aunque su efectividad deberá comprobarse mediante pruebas de comprensión con usuarios.

- **Hipótesis de personalización:** Se estableció que incorporar los objetivos, hábitos y preferencias durante la configuración inicial permitirá generar recomendaciones más contextualizadas. Esta hipótesis orientó el diseño de los perfiles y las funcionalidades de entrenamiento y bienestar, quedando pendiente su validación mediante el uso real de la plataforma.

- **Hipótesis de integración y seguimiento:** Se consideró que la sincronización de una pulsera compatible, junto con la visualización de tendencias y reportes, facilitará el seguimiento continuo del usuario. Para contrastarla, será necesario evaluar la confiabilidad de la sincronización, la frecuencia de consulta y la utilidad percibida de las recomendaciones durante futuras pruebas.

### 3. Cumplimiento de los objetivos de diseño y avances de implementación

Durante el desarrollo del proyecto, se definió la identidad visual de **PulsePower** y se elaboraron la arquitectura de información, los wireframes, los mock-ups y los diagramas de navegación de la **Landing Page** y la aplicación web. Estos entregables permitieron representar la experiencia propuesta para ambos segmentos y mantener coherencia entre las principales funcionalidades.

Desde la perspectiva técnica, se estableció una arquitectura basada en **Angular y TypeScript** para la aplicación web, **Java y Spring Boot** para la API, y **PostgreSQL** para la persistencia de datos. El dominio se organizó en siete *bounded contexts*: Training, Sleep, Wellness, Physiology, Reports, Community e IAM. Los diagramas de arquitectura, clases y base de datos proporcionan una referencia para continuar la implementación de manera modular.

En el **Sprint 1**, el equipo avanzó en la implementación de la **Landing Page responsive** de PulsePower, orientada a presentar la propuesta de valor, los beneficios y las principales funcionalidades del producto. Asimismo, se establecieron herramientas y convenciones de trabajo colaborativo para gestionar el código fuente y organizar los siguientes incrementos del sistema.

En conjunto, estos avances permiten concluir que **PulsePower** cuenta con una propuesta de producto y una base de diseño y arquitectura definidas. La validación de sus beneficios fisiológicos, la personalización efectiva de las recomendaciones y la integración completa de los servicios permanecen como objetivos de las siguientes etapas.

En el **Sprint 3**, el equipo implementó la primera versión del **RESTful API** de PulsePower en Java 27 con Spring Boot 4.1.2, con persistencia en PostgreSQL. Se integró además un asistente de inteligencia artificial (Gemini) que interpreta los registros de sueño, entrenamiento y bienestar del usuario y genera rutinas de entrenamiento personalizadas. Se desarrollaron los siete bounded contexts del backend —IAM, Training, Sleep, Wellness, Community, Physiology y Reports—, se documentó el contrato de cada servicio con OpenAPI, se desplegó el API en Render mediante Docker y se conectó la Web Application al backend real. La Landing Page también se actualizó para redirigir a los visitantes al registro e inicio de sesión de la Web Application. Los datos que el usuario registra en la aplicación ahora persisten en la base de datos en lugar de guardarse únicamente en el navegador.

Las entrevistas de validación del Sprint 3 (sección 5.3) mostraron que los indicadores de recuperación y bienestar resultan comprensibles para los usuarios sin conocimiento técnico previo, que el flujo de registro y registro de datos es intuitivo, y que la principal área de mejora es la retroalimentación visual durante la sincronización con la pulsera y la claridad de los términos fisiológicos (HRV, frecuencia cardíaca en reposo).

La evaluación heurística (sección 5.3.3) identificó cinco problemas de usabilidad, dos de severidad mayor (cancelación de suscripción sin confirmación; ausencia de retroalimentación durante la sincronización) y tres de severidad menor o cosmética, que el equipo priorizará en el siguiente sprint.

### 4. Cierre del ciclo con el Sprint 4: validación con usuarios reales

En el **Sprint 4** —último sprint del ciclo de vida del proyecto— el equipo ejecutó seis entrevistas de validación con usuarios reales de ambos segmentos sobre la **Web Application desplegada y conectada al RESTful API** (tres del segmento Deportistas y tres del segmento Wellness Seekers), consolidadas en un único video publicado en Microsoft Stream. Adicionalmente, se incorporaron ajustes finales a la Landing Page: video del equipo embebido en la sección Overview, CTA de registro habilitado desde la sección de planes e idioma por defecto en inglés.

Los participantes completaron los flujos principales —registro e inicio de sesión, registro de entrenamiento y sueño, check-in de bienestar, creación de hábitos, consulta del panel de recuperación y generación de reporte semanal— directamente sobre la aplicación desplegada, de modo que sus datos quedaron persistidos en la base de datos PostgreSQL del backend. Los detalles por participante, el resumen individual de cada sesión y la tabla de valoraciones de 1 a 5 por tarea se presentan en la sección 5.3.2. La facilidad de uso promedio fue **4.3/5 para el segmento Deportistas** y **4.6/5 para el segmento Wellness Seekers**.

### 5. Contrastación final de los Hypothesis Statements

Con la evidencia recolectada en las entrevistas del Sprint 4 se contrastaron los tres Hypothesis Statements planteados al inicio del proyecto:

- **Hipótesis de comprensión fisiológica:** respaldada parcialmente. Los participantes interpretaron correctamente los indicadores de recuperación y bienestar presentados en el panel principal y en los resúmenes semanales. Sin embargo, los términos técnicos (HRV, frecuencia cardíaca en reposo) requieren una explicación en pantalla para usuarios sin conocimiento previo, hallazgo ya reportado en la evaluación heurística del Sprint 3.
- **Hipótesis de personalización:** respaldada. Tanto los Deportistas como los Wellness Seekers destacaron que la plataforma ofrezca secciones diferenciadas según el enfoque elegido en el registro. No obstante, surge un riesgo detectado por un participante: la elección errónea del enfoque al registrarse oculta funcionalidades (por ejemplo, la sección de entrenamiento) sin que el usuario pueda darse cuenta fácilmente del impacto de su elección.
- **Hipótesis de integración y seguimiento:** respaldada parcialmente. Los participantes valoraron positivamente que la Web Application integre entrenamiento, sueño, bienestar y recuperación en un solo lugar, en contraste con aplicaciones especializadas que usan actualmente (Sleep Cycle, entre otras). La integración con pulseras de salud y aplicaciones externas sigue siendo una oportunidad abierta: fue mencionada en dos de las seis entrevistas como la pieza que faltaría para adoptar PulsePower como su herramienta principal.

### 6. Problemas detectados durante la validación

Las seis sesiones permitieron identificar problemas de usabilidad adicionales a los de la evaluación heurística del Sprint 3:

- **Tipografía pequeña y panel principal con poca jerarquía visual** (mencionado por tres participantes), lo que dificulta la lectura y la orientación inicial del usuario.
- **Falta de resaltado de la opción activa o del hover en el menú lateral** (una participante), que impide distinguir con claridad en qué sección del producto se encuentra.
- **Falta de validación de rangos realistas al registrar el sueño** (un participante), que permitió guardar una noche de diecinueve horas sin advertencia.
- **Falta de confirmación explícita al enviar formularios de registro** (dos participantes), que se traduce en una pausa percibida como "no pasa nada" mientras el servidor responde.
- **Ausencia de un periodo de prueba antes de la suscripción** (un participante), que es la práctica habitual de aplicaciones competidoras como Sleep Cycle.

Estos problemas, junto con los cinco de la evaluación heurística, se trasladan al Roadmap de la siguiente sección.

## Recomendaciones (Roadmap)

A partir de la contrastación final de hipótesis y de los problemas identificados en las entrevistas y la evaluación heurística, se proponen las siguientes líneas de acción para continuar el desarrollo de **PulsePower** tras el cierre académico del ciclo de vida:

**Prioridad alta (resuelve hallazgos de severidad mayor):**

- **Confirmación de acciones irreversibles:** añadir un diálogo de confirmación en la cancelación de la suscripción Pro, indicando la fecha de fin del periodo activo (hallazgo heurístico #3, severidad 3).
- **Retroalimentación durante operaciones asíncronas:** mostrar un indicador de progreso durante la sincronización con la pulsera y un mensaje de error específico si falla (hallazgo heurístico #5, severidad 3); aplicar el mismo criterio al envío de formularios de registro.
- **Prevención de errores de registro realista:** validar rangos (por ejemplo, duración de la noche de sueño) antes de persistir el registro en la base de datos.

**Prioridad media (mejora la comprensión y adopción):**

- **Tipografía y jerarquía visual del panel principal:** aumentar el tamaño base de la tipografía, equilibrar el texto con elementos visuales e introducir un sistema de spacing más generoso.
- **Glosario contextual de términos fisiológicos:** incorporar tooltips o un enlace a un glosario breve junto a cada indicador técnico (HRV, frecuencia cardíaca en reposo).
- **Resaltado del estado del menú lateral:** marcar la opción activa y el hover en la navegación lateral de la Web Application.
- **Periodo de prueba antes de la suscripción:** ofrecer un periodo acotado sin pago para evaluar la plataforma completa, alineado con la práctica habitual del mercado.

**Prioridad baja (expansión del producto):**

- **Reportes automáticos recurrentes:** generar y enviar automáticamente los reportes semanales por correo, en lugar de depender de la exportación manual en PDF.
- **Integración de datos fisiológicos con servicios externos:** definir y probar el contrato con AIoTI u otras plataformas de salud, considerando autorización, sincronización, calidad de los datos y prevención de registros duplicados.
- **Aplicación móvil nativa:** evaluar una versión móvil publicada en Google Play y App Store para ampliar el alcance más allá de la Web Application responsive.

- # Bibliografía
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
| TB2                     | Presentación del cierre del ciclo: Sprint 4, entrevistas de validación, contrastación de hipótesis y Roadmap                                                                 | [PENDIENTE: URL del video de exposición TB2] |
| Video About-the-Product | Versión Final del video del producto PulsePower                                                                                                                              | https://youtu.be/PeENrbJvSIY |
| Video About-the-Team    | Versión Final del video del equipo SportPlus                                                                                                                                 | https://lix.li/Zwgxei       |
| Video de Entrevistas de Validación (Sprint 4) | Registro consolidado de las seis sesiones de validación con usuarios reales de ambos segmentos sobre la Web Application desplegada                     | [Microsoft Stream](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202111461_upc_edu_pe/IQADMMk2pOeoRarXc5UwjsyTAW70XNtUGGT1K_bx_nyF-1c?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=68Ymle) |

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
