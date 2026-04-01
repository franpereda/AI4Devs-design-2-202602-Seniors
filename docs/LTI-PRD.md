# LTI — Sistema de Seguimiento de Candidatos del Futuro

> Documento de Diseño y Arquitectura del Sistema
> Versión: 1.0 | Fecha: 22 de marzo de 2026

---

## Tabla de Contenidos

1. [Descripción del Software](#1-descripción-del-software)
2. [Funciones Principales](#2-funciones-principales)
3. [Modelo de Negocio — Lean Canvas](#3-modelo-de-negocio--lean-canvas)
4. [Casos de Uso Principales](#4-casos-de-uso-principales)
5. [Modelo de Datos](#5-modelo-de-datos)
6. [Diseño del Sistema a Alto Nivel](#6-diseño-del-sistema-a-alto-nivel)
7. [Diagrama C4: AI Screening Engine](#7-diagrama-c4-ai-screening-engine)

---

## 1. Descripción del Software

### 1.1 Descripción Breve

**LTI** es un Applicant Tracking System de nueva generación diseñado para equipos de talento que necesitan contratar más rápido, con mejor criterio y sin fricciones operativas. En un mercado donde el time-to-hire promedio supera los 44 días y el 60% de los candidatos abandona procesos por falta de comunicación (fuente: LinkedIn Talent Solutions, 2025), LTI integra **IA generativa, colaboración en tiempo real y automatización inteligente** en una única plataforma. El resultado: empresas que reducen su time-to-hire en más de un 40%, mejoran la calidad de sus contrataciones con scoring predictivo explicable, y ofrecen una experiencia de candidato que se convierte en ventaja de employer branding.

### 1.2 Propuesta de Valor

**El problema del mercado actual:**

Los departamentos de HR operan con herramientas fragmentadas y procesos manuales que generan tres problemas críticos:

1. **Lentitud operativa**: El screening manual de CVs consume una media de 23 horas por posición abierta (SHRM, 2024). Para una empresa con 50 vacantes activas, esto supone más de 1.100 horas/año dedicadas solo a lectura de currículums.
2. **Colaboración rota**: Reclutadores y hiring managers intercambian feedback por email, Slack y hojas de cálculo. Según Deloitte, el 47% de los hiring managers afirma que la descoordinación con HR es la principal causa de malas contrataciones.
3. **Decisiones sin datos**: La mayoría de ATS actuales ofrecen reporting estático y retrospectivo. Los equipos toman decisiones basadas en intuición, no en evidencia, lo que se traduce en un quality-of-hire inconsistente.

**Cómo LTI lo resuelve de forma diferente:**

- **IA que trabaja contigo, no por ti**: El motor de screening semántico de LTI analiza candidaturas en segundos, genera un score 0-100 con explicación auditable de cada factor, y permite al hiring manager validar o corregir la recomendación. No es una caja negra: es un copiloto transparente.
- **Colaboración nativa, no añadida**: A diferencia de competidores que integran comentarios como una funcionalidad secundaria, LTI se construyó desde cero como un workspace colaborativo. Scorecards compartidas, decisiones en tiempo real con @mentions, y visibilidad completa del pipeline para todos los stakeholders.
- **Automatización configurable sin código**: Workflows visuales que automatizan desde el envío de emails de seguimiento hasta la progresión automática de candidatos entre etapas, con reglas de negocio que el propio recruiter configura.

**Impacto cuantificable:**

| Métrica | Sin LTI (benchmark mercado) | Con LTI (objetivo) |
|---|---|---|
| Time-to-Hire | 44 días | <26 días (-40%) |
| Horas de screening/posición | 23 h | <4 h (-83%) |
| Candidate Experience NPS | 12 (media sector) | >55 |
| Offer Acceptance Rate | 68% | >85% |

### 1.3 Ventajas Competitivas

| Dimensión | LTI | Greenhouse | Lever | Ashby | Workday Recruiting | iCIMS |
|---|---|---|---|---|---|---|
| **IA / Automatización** | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐ |
| **Experiencia de Usuario** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐ |
| **Colaboración Real-Time** | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐ |
| **Analytics & Reporting** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| **Precio / Valor** | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐ |

**¿Por qué LTI gana donde importa?**

La dimensión más valorada por los equipos de talento mid-market es la **reducción del tiempo dedicado a tareas operativas sin sacrificar calidad de contratación**. Greenhouse y Lever, los líderes actuales en este segmento, fueron diseñados en la era pre-IA: su core es un pipeline con formularios. La IA en estos productos es un add-on superficial (keyword matching), no un componente arquitectónico.

LTI nace con la IA como pilar fundacional. El scoring semántico usa embeddings vectoriales que entienden competencias reales — no solo palabras clave — lo que elimina tanto falsos positivos (candidatos que "suenan bien" en el CV) como falsos negativos (candidatos atípicos con alto potencial). Y al hacer este score explicable y auditable, LTI resuelve la objeción principal del mercado enterprise: *"no confío en que una IA decida por mí"*.

En colaboración, competidores como Lever ofrecen comentarios asíncronos, pero ninguno permite la toma de decisiones en tiempo real con visibilidad cruzada entre recruiter y hiring manager. LTI convierte el proceso de selección en un workspace compartido donde la información fluye en lugar de estancarse.

### 1.4 Target Market

**Segmento principal**: Empresas de 200 a 5.000 empleados (mid-market), con al menos 50 contrataciones anuales, en industrias de alta competencia por talento: tecnología, fintech, healthtech, consultoría y servicios profesionales. Organizaciones con madurez digital media-alta que ya usan herramientas SaaS y buscan consolidar su stack de HR.

**Persona principal**: **Talent Acquisition Manager / Head of Recruiting**
- Gestiona un equipo de 3-15 reclutadores
- Reporta al VP/Director de People o CHRO
- Pain points: demasiado tiempo en tareas operativas, dificultad para demostrar ROI del proceso de selección al C-level, feedback lento de hiring managers que alarga los procesos

**Early adopters**: Scale-ups tecnológicas (Series B-D) con crecimiento de plantilla >30% anual. Estas empresas sienten agudamente el dolor de escalar contratación sin escalar proporcionalmente el equipo de HR, están habituadas a adoptar herramientas SaaS modernas, y valoran la IA como ventaja competitiva — no como amenaza. Son el segmento ideal para validar el producto y generar casos de éxito referenciales para el mid-market más amplio.

---

## 2. Funciones Principales

LTI organiza sus capacidades en ocho módulos funcionales que cubren el ciclo completo de selección. Cada módulo está diseñado para operar de forma independiente pero integrado con el resto de la plataforma, permitiendo la adopción progresiva.

### 📋 Módulo 1: Gestión de Ofertas de Empleo (Job Management)

Centraliza la creación, publicación y ciclo de vida de todas las ofertas de trabajo, eliminando la dispersión entre sistemas y canales.

- **Creación estructurada de ofertas**: Editor guiado con campos estandarizados (título, departamento, ubicación, modalidad, rango salarial, tipo de contrato). Validación automática de coherencia antes de publicar.
- **Asistente IA para Job Descriptions** 🚀 *Diferenciador LTI*: Genera borradores de JD completos a partir de un título y 3-5 requisitos clave. El asistente calibra el lenguaje para reducir bias de género y maximizar el alcance del pool de candidatos, algo que ningún competidor ofrece de forma nativa.
- **Publicación multi-canal integrada**: Publica simultáneamente en LinkedIn Jobs, Indeed, Glassdoor, InfoJobs y la careers page propia de la empresa desde un único formulario. Gestiona las credenciales de API de cada canal sin exposición al usuario.
- **Gestión de plantillas por perfil**: Biblioteca de plantillas reutilizables por rol (Software Engineer, Sales Manager, etc.) con campos pre-rellenados y criterios de evaluación adjuntos.
- **Control de estado y aprobaciones**: Workflow configurable de aprobación de ofertas (HR → Hiring Manager → Director) antes de publicación. Trazabilidad completa de quién aprobó qué y cuándo.
- **Cierre y archivado automático**: Cierre automático de oferta al alcanzar el número de contrataciones objetivo, con notificación a canales externos y archivado del expediente.

### 👥 Módulo 2: Captación y Gestión de Candidatos (Candidate Management)

Gestiona la entrada de candidatos desde todos los canales y construye un talent pool persistente que añade valor más allá de cada proceso individual.

- **Portal de candidatos mobile-first**: Aplicación web responsive con proceso de aplicación en menos de 5 pasos. Soporte para aplicación con LinkedIn (OAuth) sin necesidad de rellenar formularios manualmente.
- **Parsing automático de CVs con IA** 🚀 *Diferenciador LTI*: Extrae automáticamente experiencia, habilidades, educación y logros del CV en cualquier formato (PDF, DOCX, LinkedIn). Los datos se estructuran en el perfil del candidato sin intervención manual, con una tasa de precisión >92%.
- **Talent Pool y CRM de candidatos**: Base de datos persistente de candidatos con historial de interacciones, etiquetas, notas y scoring histórico. Permite activar candidatos del pool ante nuevas aperturas sin pasar por canales externos.
- **Deduplicación inteligente**: Detecta automáticamente candidatos duplicados (mismo email, mismo perfil LinkedIn) y fusiona sus registros, evitando contactos repetidos y datos fragmentados.
- **Gestión del consentimiento GDPR**: Flujo automatizado de obtención y renovación de consentimiento para el tratamiento de datos. Registro auditable de consentimientos con fecha y versión de política de privacidad.
- **Importación masiva y fuentes externas**: Importación de candidatos desde CSV, ATS anteriores (Greenhouse, Lever) y agencias de reclutamiento vía API.

### 🔄 Módulo 3: Pipeline y Workflow de Selección (Pipeline Management)

El núcleo operativo del ATS: gestiona el avance de candidatos a través del proceso de selección con visibilidad total y control sobre cada transición.

- **Kanban visual del pipeline**: Vista de tabla Kanban con drag-and-drop para mover candidatos entre etapas. Indicadores de tiempo en etapa, alertas de SLA y contadores por columna visibles en tiempo real.
- **Etapas personalizables por oferta o empresa**: Cada empresa configura su pipeline estándar (ej: CV Review → Phone Screen → Technical → Panel → Offer). Las etapas pueden variar por departamento o tipo de rol.
- **Reglas de automatización entre etapas** 🚀 *Diferenciador LTI*: Constructor visual no-code para definir qué ocurre automáticamente al avanzar un candidato: enviar email, asignar entrevistador, solicitar prueba técnica o notificar al hiring manager. Elimina el 80% de las tareas administrativas de transitioning.
- **SLAs configurables por etapa**: Define tiempos máximos de permanencia en cada etapa. El sistema alerta cuando un candidato supera el SLA sin acción, evitando candidatos "perdidos" en el pipeline.
- **Vista de múltiples ofertas**: Dashboard unificado con todos los pipelines activos, filtrable por departamento, recruiter o estado. Permite priorizar esfuerzo sin abrir cada oferta individualmente.

### 🤖 Módulo 4: Screening y Evaluación con IA (AI Screening)

El diferenciador tecnológico central de LTI. Convierte el screening de CVs de una tarea manual en un proceso asistido por IA semántica con decisiones auditables.

- **Scoring semántico candidato-oferta** 🚀 *Diferenciador LTI*: Genera un score 0-100 para cada candidatura basado en similitud semántica entre el perfil del candidato y los requisitos de la oferta. Usa embeddings vectoriales, no keyword matching — entiende que "liderazgo de equipos" y "team management" son equivalentes.
- **Explicabilidad del score**: Cada score incluye un desglose de los factores que más influyeron (positiva y negativamente), presentado en lenguaje natural para el recruiter. El hiring manager puede auditar por qué un candidato fue descartado.
- **Detección de sesgos**: Analiza patrones en el proceso de selección (tasa de avance por género, edad inferida, nombre) y alerta cuando detecta anomalías estadísticas consistentes con sesgo inconsciente.
- **Resúmenes ejecutivos automáticos**: Genera un párrafo de síntesis de cada candidato para el hiring manager, destacando puntos fuertes, gaps y fit cultural percibido. Ahorra el tiempo de lectura completa del CV en la fase de revisión inicial.
- **Rankings y shortlists recomendadas**: Ordena automáticamente los candidatos de una oferta por score y permite generar una shortlist con un clic para enviar al hiring manager.

### 🤝 Módulo 5: Colaboración del Equipo de Hiring (Team Collaboration)

Elimina los silos de información entre reclutadores, hiring managers e interviewers, haciendo del proceso de selección una actividad verdaderamente colaborativa.

- **Workspace colaborativo en tiempo real** 🚀 *Diferenciador LTI*: Todos los miembros del hiring team ven el mismo estado del candidato en tiempo real. Los cambios de etapa, comentarios y evaluaciones aparecen instantáneamente sin necesidad de refrescar.
- **Comentarios y @mentions en candidaturas**: Sistema de comentarios estructurado directamente sobre el perfil del candidato. Los @mentions generan notificaciones inmediatas al usuario referenciado.
- **Scorecards compartidos para entrevistas**: Plantillas de evaluación por competencias que cada entrevistador completa de forma independiente. Los resultados se agregan visualmente para facilitar el consenso del panel.
- **Votaciones y decisiones estructuradas**: Sistema de votación (Avanzar / En espera / Descartar) con campo de comentario obligatorio. Evita decisiones informales por email o Slack que no quedan trazadas.
- **Digest de actividad configurable**: Resumen diario o semanal de actividad por oferta, enviado por email o Slack. Mantiene al hiring manager informado sin necesidad de entrar al sistema constantemente.

### 📅 Módulo 6: Orquestación de Entrevistas (Interview Management)

Automatiza la coordinación de entrevistas, el punto de mayor fricción operativa en cualquier proceso de selección.

- **Scheduling automático con integración de calendario** 🚀 *Diferenciador LTI*: Sincroniza con Google Calendar y Outlook Calendar para detectar disponibilidad real de entrevistadores. Envía al candidato un enlace con slots disponibles para que elija sin emails de ida y vuelta.
- **Generación automática de links de videollamada**: Crea automáticamente links de Zoom, Google Meet o Teams para cada entrevista y los incluye en la invitación al candidato.
- **Guías de entrevista por perfil**: Banco de preguntas por competencia y tipo de rol que el entrevistador recibe antes de la sesión. Estandariza la calidad de evaluación independientemente de la experiencia del entrevistador.
- **Formularios de feedback post-entrevista**: Scorecard estructurado que el entrevistador completa inmediatamente after la sesión (con recordatorio automático si no lo hace en 24h). Incluye criterios de evaluación, puntuación y recomendación.
- **Gestión de cancelaciones y reagendado**: Flujo automatizado para gestionar cancelaciones del candidato o entrevistador, con re-scheduling inmediato sin intervención manual del recruiter.

### ⚡ Módulo 7: Automatización y Comunicaciones (Automation & Comms)

Reduce drásticamente las tareas administrativas repetitivas mediante automatizaciones configurables sin conocimientos técnicos.

- **Constructor de workflows visuales (no-code)**: Interfaz drag-and-drop para definir reglas del tipo "Si candidato avanza a etapa X → enviar email Y y notificar a Z". Más de 20 triggers y 15 acciones disponibles.
- **Secuencias de emails y SMS a candidatos**: Comunicaciones automáticas en cada hito del proceso (confirmación de recepción, actualización de estado, invitación a entrevista, oferta). Personalizables con variables dinámicas del candidato y la oferta.
- **Chatbot de candidato para FAQs**: Bot conversacional disponible 24/7 en el portal de candidatos que responde preguntas frecuentes sobre el proceso, estado de candidatura y siguientes pasos.
- **Alertas y notificaciones internas**: Notificaciones configurables para el equipo: candidato estrella aplicado, SLA a punto de vencer, oferta rechazada, etc. Integración con Slack para notificaciones en el canal del equipo.

### 📊 Módulo 8: Analytics e Insights (Analytics)

Convierte los datos del proceso de selección en inteligencia accionable, permitiendo al equipo de HR demostrar impacto al negocio con evidencia.

- **Dashboard de métricas en tiempo real**: Visualización de KPIs clave: vacantes activas, candidatos en pipeline, time-in-stage, offer acceptance rate. Actualización en tiempo real sin necesidad de generar informes manualmente.
- **Análisis de funnel de selección**: Tasas de conversión por etapa del pipeline, identificando cuellos de botella. Si el 70% de los candidatos se pierden en Phone Screen, el dato es visible y accionable.
- **Source-of-hire analytics**: Qué canales de captación (LinkedIn, Indeed, referrals, talent pool) producen más candidatos, más contrataciones y mejor quality-of-hire. Permite optimizar la inversión en job boards.
- **Predictive analytics de quality-of-hire** 🚀 *Diferenciador LTI*: Correlaciona scores de candidatos con performance a los 6 y 12 meses (datos del HRIS integrado). Mejora el modelo de scoring progresivamente con datos propios de la empresa.
- **Reportes de DEI y cumplimiento normativo**: Análisis de diversidad del pipeline y contrataciones por género, etnia (donde aplica legalmente), con alertas de desviación respecto a objetivos de DEI. Exportable para auditorías EEOC.

---

## 3. Modelo de Negocio — Lean Canvas

### 3.1 Los 9 Bloques

| Bloque | Contenido |
|---|---|
| **1. Problema** | 1. El screening manual de CVs consume 23h por posición (SHRM 2024): los reclutadores dedican más tiempo a leer que a reclutar. <br>2. La colaboración entre reclutadores y hiring managers es asíncrona y fragmentada (email, Slack, Excel), lo que alarga los procesos y genera malas contrataciones. <br>3. Los ATS actuales ofrecen reporting retrospectivo sin capacidad predictiva, impidiendo optimizar el proceso antes de que los problemas ocurran. |
| **2. Segmentos de Clientes** | **Segmento principal**: Empresas mid-market (200-5.000 empleados) con >50 contrataciones/año, en sectores de alta competencia por talento (tech, fintech, consultoría). <br>**Early adopters**: Scale-ups tecnológicas (Series B-D) con crecimiento de plantilla >30%/año que ya usan stacks SaaS modernos y buscan reemplazar Greenhouse o Lever. |
| **3. Propuesta de Valor Única (UVP)** | El primer ATS donde la IA reduce a <10 minutos el screening de 200 CVs con recomendaciones explicables y auditables, mientras el equipo de hiring decide en tiempo real desde un workspace colaborativo. |
| **4. Solución** | 1. **AI Screening Engine**: Scoring semántico explicable 0-100 por candidatura, con desglose de factores y detección de sesgos incorporada. <br>2. **Collaborative Workspace**: Pipeline compartido en tiempo real con scorecards, @mentions y votaciones estructuradas para decisiones trazadas. <br>3. **Automation Builder**: Constructor visual no-code de workflows que automatiza el 80% de las tareas administrativas del proceso de selección. |
| **5. Canales** | **Adquisición**: Inside sales para mid-market; PLG (Product-Led Growth) con trial gratuito de 30 días para scale-ups. <br>**Distribución**: Marketplace de Workday y BambooHR; partnerships con consultoras de HR Tech; contenido SEO especializado (HR Tech benchmarks, guías de reclutamiento). |
| **6. Fuentes de Ingresos** | **Tier Growth** (200-1.000 emp.): $1.200/mes — hasta 10 usuarios y 20 vacantes activas. <br>**Tier Scale** (1.000-5.000 emp.): $3.500/mes — usuarios ilimitados, 100 vacantes activas, analytics avanzado. <br>**Tier Enterprise** (>5.000 emp.): Precio negociado — SLAs garantizados, SSO, integraciones custom, dedicated CSM. <br>**Add-ons**: Background checks integrados ($8/candidato), pruebas técnicas via CodeSignal ($15/candidato). |
| **7. Estructura de Costes** | **Personal** (~60%): Engineering (IA/ML, backend, frontend), Customer Success, Sales. <br>**Infraestructura cloud** (~15%): AWS (compute, S3, RDS), Kafka, Elasticsearch, Pinecone (vector DB). <br>**APIs de terceros** (~10%): OpenAI/Anthropic (LLM), LinkedIn API, SendGrid, Zoom. <br>**Ventas y Marketing** (~15%): Inside sales, contenido, eventos HR Tech. |
| **8. Métricas Clave** | • **ARR** (Annual Recurring Revenue): objetivo €2M al final del año 1. <br>• **NRR** (Net Revenue Retention): objetivo >115% en el primer año completo. <br>• **Time-to-Value**: días hasta que el cliente publica su primera oferta — objetivo <2 días. <br>• **Churn mensual**: objetivo <1% (equivalente a <12% anual). <br>• **CAC Payback Period**: objetivo <14 meses en mid-market. |
| **9. Ventaja Diferencial** | **Datos propios del proceso de selección + feedback loop de IA**: cada empresa que usa LTI entrena implícitamente su propio modelo de scoring (correlacionando candidatos seleccionados con su performance posterior). Este flywheel de datos es imposible de replicar desde cero por un competidor nuevo. Combinado con la red de talent pools cruzados (candidatos que aplican a múltiples empresas usuarias de LTI), crea un moat defensible a 24-36 meses. |

### 3.2 Visualización del Lean Canvas

```mermaid
graph TB
    subgraph Canvas["🎯 LEAN CANVAS — LTI ATS"]
        subgraph Fila1[" "]
            direction LR
            P["📌 PROBLEMA\n──────────\n1. Screening manual:\n23h por posición\n2. Colaboración rota\nentre HR y managers\n3. Sin analytics\npredictivos"]
            S["💡 SOLUCIÓN\n──────────\n1. AI Screening\nExplicable\n2. Collaborative\nWorkspace\n3. No-code\nAutomation Builder"]
            UVP["⭐ UVP\n──────────\nIA reduce a 10 min\nel screening de 200 CVs\ncon scores auditables\ny decisiones en\ntiempo real"]
            VD["🔒 VENTAJA\nDIFERENCIAL\n──────────\nFeedback loop de IA\ncon datos propios\nde cada empresa\n+ talent pool\ncross-company"]
            CS["👥 SEGMENTOS\n──────────\nMid-market\n200-5.000 emp.\n\nEarly adopters:\nScale-ups tech\nSeries B-D"]
        end
        subgraph Fila2[" "]
            direction LR
            EC["💰 ESTRUCTURA\nDE COSTES\n──────────\nPersonal: 60%\nCloud infra: 15%\nAPIs terceros: 10%\nSales & Mkt: 15%"]
            MK["📊 MÉTRICAS\nCLAVE\n──────────\nARR objetivo: €2M/año1\nNRR > 115%\nChurn < 1%/mes\nCAC payback < 14m"]
            CH["📣 CANALES\n──────────\nInside sales\nPLG trial 30 días\nMarketplace HRIS\nSEO HR Tech"]
            FI["💳 FUENTES\nDE INGRESOS\n──────────\nGrowth: $1.200/mes\nScale: $3.500/mes\nEnterprise: custom\nAdd-ons por uso"]
        end
    end
```

### 3.3 Análisis Estratégico: La Hipótesis Central

La apuesta estratégica más arriesgada de LTI es que **los equipos de HR adoptarán decisiones asistidas por IA si los scores son explicables y auditables**, rompiendo la resistencia cultural al "algoritmo que decide por mí". Esta hipótesis puede validarse en los primeros 90 días midiendo la tasa de aceptación de las recomendaciones de la IA (objetivo: >70% de los casos donde la IA recomienda avanzar, el recruiter efectivamente avanza al candidato), combinada con el NPS del hiring manager respecto a la transparencia del proceso. Si la tasa de aceptación es alta, el flywheel de datos se activa y el moat competitivo empieza a construirse. Si es baja, el product-market fit requiere iterar antes de escalar la inversión en ventas.

---

## 4. Casos de Uso Principales

### Actores del Sistema

| Actor | Tipo | Descripción |
|---|---|---|
| **Reclutador** | Usuario principal | Gestiona el pipeline de candidatos end-to-end y es el usuario más activo del sistema |
| **Hiring Manager** | Usuario secundario | Responsable del área contratante; revisa candidatos, da feedback y toma la decisión final |
| **Candidato** | Actor externo | Persona que aplica a una oferta y atraviesa el proceso de selección |
| **Sistema de IA** | Actor interno | Motor de screening, scoring, automatizaciones y generación de contenido |
| **Admin HR** | Usuario de soporte | Configura el sistema, gestiona permisos y supervisa el cumplimiento normativo |

---

### Caso de Uso 1: Publicación de Oferta y Captación de Candidatos

**Actor Principal**: Reclutador
**Actores Secundarios**: Hiring Manager, Sistema de IA

**Precondiciones**:
- El Hiring Manager ha solicitado formalmente una nueva contratación (requisición aprobada)
- La empresa tiene configurados sus canales de publicación (LinkedIn, Indeed, web propia)
- Existe al menos una plantilla de oferta para el tipo de rol solicitado

**Flujo Principal**:
1. El Hiring Manager envía la requisición de contratación con descripción del perfil necesario y fecha límite
2. El Reclutador inicia una nueva oferta en LTI y selecciona la plantilla base correspondiente al rol
3. El Reclutador activa el asistente IA para generar el borrador de Job Description a partir del título del rol y los requisitos proporcionados
4. El Sistema de IA genera el borrador en <30 segundos, incluyendo responsabilidades, requisitos y lenguaje calibrado para reducir bias de género
5. El Reclutador revisa y ajusta el borrador; notifica al Hiring Manager para validación final vía @mention
6. El Hiring Manager revisa la oferta en el workspace colaborativo y la aprueba (o solicita cambios con comentarios inline)
7. El Reclutador configura los canales de publicación y la fecha de cierre automático
8. LTI publica simultáneamente en todos los canales seleccionados y activa el pipeline de esa oferta
9. El Sistema de IA empieza a recibir y parsear las candidaturas entrantes, asignando un score preliminar a cada una en tiempo real

**Flujo Alternativo A — Oferta urgente sin plantilla previa**:
1. El Hiring Manager solicita un perfil nuevo sin histórico en el sistema
2. El Reclutador usa el asistente IA con entrada de texto libre (descripción informal del perfil)
3. La IA genera un borrador estructurado a partir del texto libre
4. El flujo continúa desde el paso 5 del flujo principal con revisión acelerada

**Flujo Alternativo B — Candidatos del Talent Pool disponibles**:
1. Al crear la oferta, el Sistema de IA escanea el talent pool existente
2. LTI notifica al Reclutador si existen candidatos previos con score >70 para el nuevo rol
3. El Reclutador puede invitar directamente a candidatos del pool, reduciendo tiempo de captación

**Postcondiciones**:
- La oferta está publicada en todos los canales configurados
- El pipeline de la oferta está activo y recibiendo candidatos
- Los primeros CVs han sido parseados y scored automáticamente
- El Hiring Manager tiene visibilidad del pipeline desde el primer candidato

**Rol de la IA**: La IA interviene en dos momentos críticos: (1) generación del JD con lenguaje inclusivo y (2) parsing y scoring automático de cada CV entrante, eliminando el cuello de botella de la fase inicial de revisión.

#### Diagrama

```mermaid
flowchart TB
    HM((Hiring Manager)) -->|Envía requisición| A[Reclutador recibe\nsolicitud de contratación]
    A --> B[Crea nueva oferta\nen LTI con plantilla]
    B --> C[Activa asistente IA\npara generar JD]
    C --> IA{{"Sistema IA\nGenera borrador JD\nen < 30s"}}
    IA --> D[Reclutador revisa\ny ajusta JD]
    D --> E[Notifica a HM\nvía @mention]
    E --> HM
    HM --> F{¿Aprueba\nla oferta?}
    F -->|Sí| G[Configura canales\ny fecha de cierre]
    F -->|Solicita cambios| D
    G --> H[LTI publica en\nLinkedIn, Indeed, web]
    H --> I[Pipeline activo\nrecibiendo candidatos]
    I --> IA2{{"Sistema IA\nParsea y score\ncada CV entrante"}}
    IA2 --> J[Candidatos con score\ndisponibles en pipeline]

    style HM fill:#ddf,stroke:#99b
    style IA fill:#ffd,stroke:#cc9
    style IA2 fill:#ffd,stroke:#cc9
    style J fill:#dfd,stroke:#9b9
```

---

### Caso de Uso 2: Screening Colaborativo con IA y Feedback del Equipo

**Actor Principal**: Reclutador
**Actores Secundarios**: Hiring Manager, Sistema de IA

**Precondiciones**:
- La oferta está activa y tiene al menos 10 candidaturas recibidas
- El Sistema de IA ha procesado y scored todas las candidaturas existentes
- El Hiring Manager tiene acceso al workspace de la oferta

**Flujo Principal**:
1. El Reclutador accede al pipeline de la oferta y visualiza el ranking de candidatos generado por la IA (ordenado por score semántico 0-100)
2. Para cada candidato, el Sistema de IA muestra el score con desglose explicativo: qué competencias encajan, qué gaps detecta, score de experiencia y score de fit cultural
3. El Reclutador revisa los candidatos de score alto (>75) y lee los resúmenes ejecutivos generados automáticamente por la IA
4. Para candidatos claros (score >85, sin flags), el Reclutador avanza directamente a la siguiente etapa (Phone Screen)
5. Para candidatos con score medio-alto (65-85), el Reclutador añade un comentario al perfil y @menciona al Hiring Manager para segunda opinión
6. El Hiring Manager recibe notificación, accede al perfil del candidato en el workspace y deja su valoración en la scorecard compartida
7. Con el input del Hiring Manager visible en tiempo real, el Reclutador toma la decisión final de avanzar o descartar
8. LTI envía automáticamente emails de respuesta a los candidatos descartados con mensaje personalizable
9. Los candidatos avanzados reciben email de confirmación con información sobre el siguiente paso

**Flujo Alternativo — Candidato borderline que requiere discusión del equipo**:
1. Un candidato tiene score 68 y el Reclutador no tiene clara la decisión
2. El Reclutador crea una "discusión" en el perfil del candidato con @mention al Hiring Manager y a otro entrevistador técnico
3. Los participantes dejan sus valoraciones asíncronamente en la scorecard en las próximas 24h
4. LTI consolida las valoraciones y muestra el consenso (mayoría avanzar / mayoría descartar / empate)
5. En caso de empate, el Reclutador convoca una videollamada de 15 minutos para resolver; el resultado queda registrado en el sistema

**Postcondiciones**:
- Todos los candidatos han recibido una decisión (avanzar o descartar) con trazabilidad completa
- Los candidatos avanzados están en la etapa Phone Screen con el Hiring Manager informado
- El historial de decisiones queda registrado para auditoría DEI y mejora del modelo de IA

**Diferenciador LTI**: Mientras en Greenhouse o Lever la colaboración es asíncrona (email/Slack fuera del sistema), en LTI toda la comunicación ocurre dentro del workspace del candidato, con decisiones registradas, versionadas y vinculadas a los scores de IA. Esto hace el proceso auditable, reduce el tiempo de decisión en un 60% y elimina candidatos "olvidados".

#### Diagrama

```mermaid
flowchart TB
    subgraph IA_Block["🤖 Sistema IA"]
        IA{{"Genera scores + resúmenes\npara todos los candidatos"}}
    end
    subgraph REC_Block["👤 Reclutador"]
        A[Accede al ranking\nde candidatos] --> B{Score del candidato}
        B -->|"> 85 (claro)"| C[Avanza a\nPhone Screen]
        B -->|"65-85 (revisión)"| D[Añade comentario\n@menciona HM]
        B -->|"< 65 (descarte)"| E[Descarta y envía\nemail automático]
    end
    subgraph HM_Block["👔 Hiring Manager"]
        F[Recibe notificación\nen tiempo real] --> G[Revisa perfil y\ndeja valoración]
    end

    IA --> A
    D --> F
    G --> H{Decisión\ncolaborativa}
    H -->|Avanzar| C
    H -->|Descartar| E
    H -->|Empate| I[Discusión grupal\nen el perfil]
    I --> J[Consenso\nregistrado en LTI]
    J --> H

    C --> K[Candidato recibe\nconfirmación automática]
    E --> L[Candidato recibe\nemail de cierre]

    style IA fill:#ffd,stroke:#cc9
    style C fill:#dfd,stroke:#9b9
    style E fill:#fdd,stroke:#d99
    style K fill:#dfd,stroke:#9b9
    style L fill:#fdd,stroke:#d99
```

---

### Caso de Uso 3: Coordinación y Evaluación de Entrevistas

**Actor Principal**: Reclutador
**Actores Secundarios**: Hiring Manager, Entrevistadores (panel técnico), Candidato, Sistema de IA

**Precondiciones**:
- El candidato ha superado el screening y ha sido aprobado para entrevistas
- Los entrevistadores del panel están definidos y tienen cuenta en LTI
- Los entrevistadores tienen sus calendarios sincronizados con Google Calendar u Outlook

**Flujo Principal**:
1. El Reclutador selecciona "Programar entrevista" en el perfil del candidato y define el tipo (Phone Screen, Técnica, Panel) y los entrevistadores participantes
2. LTI consulta automáticamente la disponibilidad real de todos los entrevistadores vía integración de calendario
3. El sistema calcula los slots que tienen todos los entrevistadores disponibles y genera un enlace personalizado para el candidato
4. El candidato recibe email automático con el enlace de auto-scheduling y selecciona uno de los 3-5 slots propuestos
5. LTI confirma la entrevista: crea el evento en los calendarios de todos los participantes e incluye el link de videollamada (Zoom/Meet) generado automáticamente
6. 24h antes de la entrevista, LTI envía a cada entrevistador la guía de entrevista correspondiente a su rol (preguntas técnicas, preguntas de competencias) y acceso al perfil completo del candidato
7. Tras la entrevista, cada entrevistador recibe un recordatorio automático para completar el scorecard en LTI (timeout: 24h)
8. Cada entrevistador completa su scorecard de forma independiente, puntuando criterios predefinidos (habilidades técnicas, comunicación, cultura, potencial)
9. Una vez todos los scorecards están completados, LTI consolida los resultados y notifica al Reclutador con el resumen del panel
10. El Reclutador y el Hiring Manager revisan el resumen consolidado y toman la decisión: avanzar a oferta, programar otra ronda o descartar
11. LTI envía la comunicación al candidato según la decisión tomada

**Flujo Alternativo — Candidato cancela la entrevista**:
1. El candidato accede al enlace de su entrevista y solicita cancelar/reagendar
2. LTI notifica inmediatamente al Reclutador y libera los calendarios de los entrevistadores
3. Se genera automáticamente un nuevo enlace de auto-scheduling con nuevos slots disponibles en las próximas 48h
4. Si el candidato no responde en 48h, LTI alerta al Reclutador para contacto directo o descarte del proceso

**Postcondiciones**:
- Todos los scorecards del panel están completados y consolidados en LTI
- La decisión de avanzar/descartar queda registrada con justificación de cada entrevistador
- El candidato ha recibido comunicación sobre el resultado
- Los datos de la entrevista alimentan el modelo de IA para mejorar predicciones futuras

#### Diagrama

```mermaid
flowchart TB
    A[Reclutador selecciona\nentrevistadores y tipo] --> B{{"LTI consulta\ndisponibilidad\nvía calendario API"}}
    B --> C[Genera slots\ndisponibles para candidato]
    C --> CAND((Candidato))
    CAND -->|Selecciona slot| D[LTI confirma entrevista:\nevento en calendarios\n+ link videollamada]
    D --> E["24h antes:\nEnvía guía de entrevista\na cada entrevistador"]
    E --> F[Entrevista realizada]
    F --> G[LTI envía recordatorio\nde scorecard a panel]
    G --> H[Entrevistadores\ncompletanscorecards\nde forma independiente]
    H --> I{{"LTI consolida\npuntuaciones del panel"}}
    I --> J[Reclutador y HM\nrevisandecisión final]
    J --> K{Decisión}
    K -->|Avanzar a oferta| L[Candidato recibe\nnoticias positivas]
    K -->|Segunda ronda| A
    K -->|Descartar| M[Candidato recibe\nfeedback de cierre]

    CAND2((Candidato))
    N[Candidato cancela] --> CAND2
    CAND2 --> O[LTI libera calendarios\ny notifica a recruiter]
    O --> P[Nuevo enlace de\nauto-scheduling generado]

    style CAND fill:#ddf,stroke:#99b
    style CAND2 fill:#ddf,stroke:#99b
    style B fill:#ffd,stroke:#cc9
    style I fill:#ffd,stroke:#cc9
    style L fill:#dfd,stroke:#9b9
    style M fill:#fdd,stroke:#d99
```

---

## 5. Modelo de Datos

### 5.1 Descripción de Entidades

#### Entidades Core del Proceso

- **`Company`**: Representa cada empresa cliente (tenant) que usa LTI. Es la raíz del modelo multi-tenant; todas las demás entidades tienen un `companyId` implícito o explícito que garantiza el aislamiento de datos.
- **`Department`**: Departamento o área funcional dentro de una empresa. Permite segmentar ofertas, usuarios y métricas por área (Ingeniería, Ventas, Operaciones…).
- **`JobPosting`**: Oferta de empleo publicada por la empresa. Tiene su propio ciclo de vida (draft → open → paused → closed) y es el eje alrededor del cual se organiza el pipeline de candidatos.
- **`Candidate`**: Perfil del candidato. Contiene los datos personales sujetos a GDPR (nombre, email, teléfono) de forma que pueden ser anonimizados o eliminados en ejercicio del derecho al olvido sin destruir el historial de decisiones del proceso.
- **`Application`**: Candidatura: la relación entre un `Candidate` y un `JobPosting`. Registra en qué etapa del pipeline se encuentra el candidato, cuándo aplicó, por qué canal llegó y cuál es su score IA. No puede existir sin ambas entidades padre.
- **`PipelineStage`**: Etapa configurable del proceso de selección (ej: CV Review, Phone Screen, Technical, Panel, Offer). Cada empresa define sus propias etapas ordenadas. Una `Application` siempre tiene una etapa activa.
- **`Interview`**: Entrevista concreta programada para una candidatura. Tiene tipo (phone, technical, cultural, panel), participantes, fecha/hora y estado (scheduled, completed, cancelled).
- **`Evaluation`**: Scorecard completado por un entrevistador tras una entrevista. Contiene puntuaciones por criterio, comentarios y la recomendación final. Una `Interview` de panel genera múltiples `Evaluation` (una por entrevistador).
- **`Offer`**: Oferta formal de empleo enviada al candidato seleccionado. Registra las condiciones económicas, la fecha de expiración y el estado de aceptación.

#### Entidades de Configuración y Usuarios

- **`User`**: Usuario del sistema (reclutador, hiring manager, entrevistador o admin). Pertenece a una empresa y tiene un rol que define sus permisos de acceso.
- **`InterviewTemplate`**: Plantilla de guía de entrevista que define los criterios de evaluación y preguntas sugeridas para un tipo de rol. Reutilizable entre distintas ofertas del mismo tipo.
- **`Tag`**: Etiqueta libre para clasificar candidatos en el talent pool (ej: "Python Senior", "Relocation OK", "Referido por Juan"). Permite búsqueda y segmentación futura.

#### Entidades de IA y Automatización

- **`AIScore`**: Resultado del análisis de la IA para una candidatura concreta. Almacena el score global, los sub-scores por dimensión y la explicación generada en lenguaje natural. Separado de `Application` para permitir regenerar scores sin alterar el historial de decisiones de negocio.
- **`WorkflowRule`**: Regla de automatización configurada por el equipo de HR. Define un trigger (ej: "cuando candidato avanza a etapa X") y una o varias acciones (ej: "enviar email Y", "notificar a usuario Z").
- **`Notification`**: Registro de cada notificación enviada (email, SMS, push, Slack). Permite trazabilidad de qué comunicaciones recibió cada candidato o usuario y si fueron entregadas correctamente.

### 5.2 Diagrama Entidad-Relación

```mermaid
erDiagram
    COMPANY ||--o{ DEPARTMENT : "tiene"
    COMPANY ||--o{ USER : "tiene"
    COMPANY ||--o{ JOB_POSTING : "publica"
    COMPANY ||--o{ WORKFLOW_RULE : "configura"

    DEPARTMENT ||--o{ JOB_POSTING : "agrupa"
    DEPARTMENT ||--o{ USER : "pertenece"

    USER ||--o{ JOB_POSTING : "gestiona"
    USER ||--o{ EVALUATION : "realiza"
    USER ||--o{ NOTIFICATION : "recibe"

    JOB_POSTING ||--o{ APPLICATION : "recibe"
    JOB_POSTING ||--o{ PIPELINE_STAGE : "define"
    JOB_POSTING ||--o{ INTERVIEW_TEMPLATE : "usa"

    CANDIDATE ||--o{ APPLICATION : "envía"
    CANDIDATE ||--o{ TAG : "tiene"
    CANDIDATE ||--o{ NOTIFICATION : "recibe"

    APPLICATION ||--|| PIPELINE_STAGE : "está en"
    APPLICATION ||--o{ INTERVIEW : "genera"
    APPLICATION ||--o| AI_SCORE : "tiene"
    APPLICATION ||--o| OFFER : "resulta en"

    INTERVIEW ||--o{ EVALUATION : "produce"
    INTERVIEW ||--|| INTERVIEW_TEMPLATE : "usa"

    COMPANY {
        uuid id
        string name
        string domain
        string logoUrl
        enum plan "growth|scale|enterprise"
        boolean isActive
        datetime createdAt
        datetime updatedAt
    }

    DEPARTMENT {
        uuid id
        uuid companyId
        string name
        uuid managerId
        boolean isActive
    }

    USER {
        uuid id
        uuid companyId
        uuid departmentId
        string fullName
        string email
        enum role "admin|recruiter|hiring_manager|interviewer"
        boolean isActive
        datetime lastLoginAt
        datetime createdAt
    }

    JOB_POSTING {
        uuid id
        uuid companyId
        uuid departmentId
        uuid ownerId
        string title
        text description
        text requirements
        enum status "draft|open|paused|closed"
        string location
        boolean isRemote
        enum modality "onsite|hybrid|remote"
        integer minSalary
        integer maxSalary
        string currency
        enum contractType "fulltime|parttime|contractor|internship"
        integer targetHires
        datetime publishedAt
        datetime closesAt
        datetime createdAt
        datetime updatedAt
    }

    PIPELINE_STAGE {
        uuid id
        uuid jobPostingId
        string name
        integer orderIndex
        integer slaHours
        boolean isActive
    }

    CANDIDATE {
        uuid id
        string fullName
        string email
        string phone
        string linkedinUrl
        string githubUrl
        string resumeUrl
        text resumeParsedJson
        enum gdprStatus "active|anonymized|deleted"
        datetime gdprConsentAt
        datetime gdprExpiresAt
        datetime createdAt
        datetime updatedAt
    }

    TAG {
        uuid id
        uuid companyId
        uuid candidateId
        string label
        string color
        uuid createdBy
        datetime createdAt
    }

    APPLICATION {
        uuid id
        uuid candidateId
        uuid jobPostingId
        uuid currentStageId
        enum source "linkedin|indeed|referral|careers_page|talent_pool|other"
        enum status "active|hired|rejected|withdrawn"
        text recruiterNotes
        datetime appliedAt
        datetime createdAt
        datetime updatedAt
        uuid assignedTo
    }

    AI_SCORE {
        uuid id
        uuid applicationId
        float overallScore
        float experienceScore
        float skillsScore
        float cultureFitScore
        text explanation
        boolean biasFlag
        string biasDetail
        integer modelVersion
        datetime generatedAt
    }

    INTERVIEW {
        uuid id
        uuid applicationId
        uuid templateId
        enum type "phone_screen|technical|cultural|panel"
        enum status "scheduled|completed|cancelled|no_show"
        datetime scheduledAt
        integer durationMinutes
        string meetingUrl
        enum modality "video|phone|onsite"
        datetime createdAt
        datetime updatedAt
    }

    INTERVIEW_TEMPLATE {
        uuid id
        uuid companyId
        string name
        string targetRole
        text guideJson
        boolean isActive
        datetime createdAt
    }

    EVALUATION {
        uuid id
        uuid interviewId
        uuid evaluatorId
        float technicalScore
        float communicationScore
        float cultureFitScore
        float potentialScore
        text strengths
        text concerns
        enum recommendation "advance|hold|reject"
        datetime submittedAt
    }

    OFFER {
        uuid id
        uuid applicationId
        uuid createdBy
        integer baseSalary
        string currency
        date startDate
        date expiresAt
        text additionalBenefits
        enum status "draft|sent|accepted|rejected|expired"
        datetime sentAt
        datetime respondedAt
        datetime createdAt
    }

    WORKFLOW_RULE {
        uuid id
        uuid companyId
        uuid jobPostingId
        string name
        enum triggerEvent "stage_changed|application_received|interview_completed|offer_sent"
        text triggerConditionJson
        text actionJson
        boolean isActive
        datetime createdAt
    }

    NOTIFICATION {
        uuid id
        uuid companyId
        string recipientEmail
        uuid recipientUserId
        uuid recipientCandidateId
        enum channel "email|sms|push|slack"
        string subject
        text body
        enum status "pending|sent|delivered|failed"
        datetime scheduledAt
        datetime sentAt
    }
```

### 5.3 Decisiones de Diseño

**1. Separación de datos personales del candidato para GDPR**
El modelo distingue entre los datos de negocio permanentes (decisiones, evaluaciones, scores) y los datos personales identificativos del candidato (`fullName`, `email`, `phone`, `resumeUrl`). El campo `gdprStatus` en `Candidate` permite pasar a estado `anonymized` cuando el candidato ejerce el derecho al olvido: los datos PII se sobreescriben con valores anónimos, pero las `Application`, `Evaluation` y `AIScore` asociadas se conservan para auditorías de equidad y mejora del modelo, manteniendo únicamente el `candidateId` como referencia opaca.

**2. `AIScore` como entidad independiente de `Application`**
El score de IA no se almacena como un campo dentro de `Application` sino como entidad separada por dos razones: (a) el score puede regenerarse cuando el modelo de IA mejora sin alterar el registro histórico de decisiones de negocio de la candidatura; (b) se puede versionar (`modelVersion`) para analizar la evolución de la precisión del modelo con el tiempo. La cardinalidad `Application ||--o| AIScore` (cero o uno) refleja que una candidatura puede existir sin haber sido procesada aún por la IA (recién recibida).

**3. `PipelineStage` pertenece a `JobPosting`, no a `Company`**
Las etapas del pipeline son configurables por oferta (no globales), lo que permite que una oferta de ingeniería tenga una etapa "Technical Assessment" que no existe en una oferta comercial. La entidad `Company` puede definir plantillas de pipeline reutilizables a nivel aplicación, pero el modelo de datos refleja la configuración real de cada oferta. `orderIndex` en `PipelineStage` define la secuencia sin usar IDs consecutivos, permitiendo insertar etapas intermedias sin reordenamiento masivo.

**4. `Evaluation` separada de `Interview` para soportar paneles**
Una única `Interview` de tipo `panel` puede generar múltiples `Evaluation` (una por entrevistador participante). Almacenar el scorecard dentro de `Interview` imposibilitaría este patrón. La separación también permite que los entrevistadores completen sus evaluaciones de forma independiente y asíncrona sin que una quede bloqueada por la otra, respetando el principio de evaluación ciega (los evaluadores no ven las puntuaciones de sus compañeros hasta que todos han enviado la suya).

---

## 6. Diseño del Sistema a Alto Nivel

### 6.1 Descripción de la Arquitectura

#### Estilo Arquitectónico: Microservicios Event-Driven

LTI adopta una **arquitectura de microservicios event-driven** desplegada en AWS con Kubernetes (EKS). La elección frente a un monolito modular no es dogmática: responde a dos necesidades concretas del negocio. Primera, el `ai-screening-service` tiene requisitos de cómputo radicalmente distintos al resto (GPUs, Python, grandes modelos de lenguaje) y no puede coexistir eficientemente en el mismo proceso que un servicio CRUD de Node.js. Segunda, el tiempo de onboarding de nuevos engineers es crítico en una startup: con microservicios bien definidos cada equipo puede desplegar, escalar y corregir su dominio de forma independiente sin coordinar releases globales.

La comunicación entre servicios usa **dos patrones según el caso de uso**: API REST/gRPC para operaciones síncronas donde el cliente necesita respuesta inmediata (ej: cargar el perfil de un candidato), y eventos a través de **Apache Kafka** para operaciones asíncronas donde la latencia es aceptable y el desacoplamiento es prioritario (ej: procesamiento de CV por la IA tras recibir una candidatura, envío de notificaciones, actualización de analytics).

#### Capas del Sistema

1. **Frontend**: Single Page Application en **React 19** servida desde **CloudFront** (CDN). React se eligió por su ecosistema maduro, la disponibilidad de talento y la facilidad para construir la UI colaborativa en tiempo real con WebSockets. El estado en tiempo real (pipeline updates, notificaciones) se gestiona con subscripciones GraphQL.

2. **API Gateway**: **Kong** desplegado en EKS. Responsable de autenticación JWT, rate limiting por tenant, routing hacia microservicios, logging centralizado y transformación de requests. Kong se prefirió a AWS API Gateway por su flexibilidad en plugins custom (necesarios para el header `X-Tenant-ID` que propaga el contexto multi-tenant a todos los servicios).

3. **Microservicios Core** (todos en Node.js 22 salvo el AI service):
   - `auth-service`: Gestiona autenticación OAuth2/OpenID Connect, emisión de JWTs con claims de tenant y role, y SSO enterprise (SAML para cuentas enterprise). Fuente de verdad de identidad.
   - `job-service`: CRUD de ofertas de empleo, gestión del ciclo de vida (draft→open→closed), publicación a job boards externos vía adaptadores.
   - `candidate-service`: Perfil del candidato, talent pool, parsing de CVs (integración con servicio de parsing), gestión de consentimientos GDPR.
   - `application-service`: Pipeline engine: gestiona el avance de candidaturas entre etapas, aplica `WorkflowRule` y publica eventos de dominio a Kafka cuando ocurren transiciones.
   - `interview-service`: Scheduling con integración de calendarios (Google/Outlook), generación de links de videoconferencia, gestión de scorecards.
   - `ai-screening-service`: Descrito en detalle en la sección 7. Desarrollado en **Python 3.12** por el ecosistema ML (LangChain, sentence-transformers, FastAPI).
   - `notification-service`: Consume eventos de Kafka y despacha comunicaciones por email (SendGrid), SMS (Twilio) y Slack webhooks. Gestiona plantillas y registro de entregabilidad.
   - `analytics-service`: Consume eventos de Kafka, los materializa en vistas analíticas sobre **ClickHouse** (OLAP) y sirve los datos a los dashboards del frontend.

4. **Capa de Datos**:
   - **PostgreSQL 16** (Amazon RDS Multi-AZ): datos transaccionales de todos los servicios, con bases de datos separadas por servicio (no base compartida).
   - **Elasticsearch 8**: índice de búsqueda de candidatos y ofertas. Permite búsqueda full-text y semántica con latencias <100ms.
   - **Redis 7** (ElastiCache): caché de sesiones, rate limiting, caché de embeddings frecuentes y pub/sub para notificaciones en tiempo real al frontend.
   - **Amazon S3**: almacenamiento de CVs, logos e imágenes. Acceso firmado con URLs temporales (nunca exposición directa de S3 al cliente).
   - **Pinecone**: base de datos vectorial para embeddings de candidatos y ofertas, usada exclusivamente por el `ai-screening-service`.

5. **Integraciones Externas**: LinkedIn Jobs API (publicación), Google Calendar y Outlook Calendar API (scheduling), Zoom y Google Meet API (videollamadas), Workday y BambooHR (HRIS para onboarding post-contratación), SendGrid y AWS SES (email).

#### Principios Transversales

- **Multi-tenancy**: Cada request lleva `X-Tenant-ID` en el header, validado por Kong y propagado a todos los servicios. Las consultas a BD incluyen siempre `WHERE company_id = ?` como primera condición.
- **GDPR-by-Design**: Los datos PII en `candidate-service` se encriptan en reposo con AWS KMS. Las claves de encriptación son por-tenant, lo que permite la eliminación cripto-gráfica de datos sin borrado físico.
- **Observabilidad**: OpenTelemetry en todos los servicios, trazas distribuidas en **AWS X-Ray**, métricas en **Prometheus + Grafana**, logs estructurados en **CloudWatch Logs Insights**.

### 6.2 Diagrama C4 — Nivel 1: Context

```mermaid
C4Context
    title Sistema LTI ATS — Diagrama de Contexto (Nivel 1)

    Person(recruiter, "Reclutador", "Gestiona ofertas, pipeline y candidatos")
    Person(hiring_manager, "Hiring Manager", "Revisa candidatos y toma decisiones")
    Person(candidate, "Candidato", "Aplica a ofertas y sigue su proceso")
    Person(admin, "Admin HR", "Configura el sistema y permisos")

    System(lti, "LTI ATS", "Plataforma SaaS de gestión de selección con IA, colaboración en tiempo real y automatización")

    System_Ext(linkedin, "LinkedIn Jobs API", "Publicación de ofertas y captación de candidatos")
    System_Ext(gcalendar, "Google / Outlook Calendar", "Sincronización de disponibilidad para scheduling")
    System_Ext(video, "Zoom / Google Meet", "Generación de links de videollamada")
    System_Ext(hris, "Workday / BambooHR", "HRIS para traspaso del candidato contratado")
    System_Ext(email_svc, "SendGrid / AWS SES", "Envío de emails transaccionales y comunicaciones")
    System_Ext(jobboards, "Indeed / Glassdoor", "Publicación multi-canal de ofertas")

    Rel(recruiter, lti, "Gestiona el proceso de selección", "HTTPS")
    Rel(hiring_manager, lti, "Revisa candidatos y da feedback", "HTTPS")
    Rel(candidate, lti, "Aplica a ofertas y consulta estado", "HTTPS")
    Rel(admin, lti, "Configura empresa, usuarios y permisos", "HTTPS")

    Rel(lti, linkedin, "Publica ofertas y recibe candidatos", "REST API")
    Rel(lti, jobboards, "Publica ofertas multi-canal", "REST API")
    Rel(lti, gcalendar, "Lee disponibilidad y crea eventos", "OAuth2 / REST API")
    Rel(lti, video, "Genera links de entrevista", "REST API")
    Rel(lti, hris, "Envía datos del candidato contratado", "REST API / Webhooks")
    Rel(lti, email_svc, "Envía notificaciones y comunicaciones", "SMTP / REST API")
```

### 6.3 Diagrama C4 — Nivel 2: Container

```mermaid
C4Container
    title Sistema LTI ATS — Diagrama de Contenedores (Nivel 2)

    Person(recruiter, "Reclutador / HM / Admin", "Usuarios internos del sistema")
    Person(candidate, "Candidato", "Usuario externo")

    System_Boundary(lti_boundary, "LTI ATS — AWS EKS") {
        Container(spa, "Web App", "React 19 + GraphQL", "SPA servida desde CloudFront. UI colaborativa con WebSockets")
        Container(gateway, "API Gateway", "Kong", "Autenticación JWT, rate limiting, routing, tenant context")

        Container(auth_svc, "auth-service", "Node.js / PostgreSQL", "OAuth2, JWT, SSO SAML, gestión de tenants")
        Container(job_svc, "job-service", "Node.js / PostgreSQL", "CRUD de ofertas, publicación multi-canal, plantillas JD")
        Container(candidate_svc, "candidate-service", "Node.js / PostgreSQL", "Perfiles, CVs, talent pool, GDPR")
        Container(app_svc, "application-service", "Node.js / PostgreSQL", "Pipeline engine, candidaturas, workflow rules")
        Container(interview_svc, "interview-service", "Node.js / PostgreSQL", "Scheduling, scorecards, integración calendar")
        Container(ai_svc, "ai-screening-service", "Python / FastAPI", "Scoring semántico, CV parsing, JD generator, bias detection")
        Container(notif_svc, "notification-service", "Node.js", "Email, SMS, Slack, registro de entregabilidad")
        Container(analytics_svc, "analytics-service", "Node.js / ClickHouse", "Métricas, dashboards, predictive analytics")

        ContainerDb(postgres, "PostgreSQL (RDS)", "PostgreSQL 16", "Datos transaccionales por servicio (BD separadas)")
        ContainerDb(elasticsearch, "Elasticsearch", "ES 8", "Búsqueda full-text y semántica de candidatos/ofertas")
        ContainerDb(redis, "Redis (ElastiCache)", "Redis 7", "Caché, sesiones, rate limiting, pub/sub RT")
        ContainerDb(s3, "Amazon S3", "Object Storage", "CVs, documentos, imágenes")
        ContainerDb(pinecone, "Pinecone", "Vector DB", "Embeddings de candidatos y ofertas")
        Container(kafka, "Apache Kafka (MSK)", "Event Broker", "Eventos de dominio entre microservicios")
    }

    System_Ext(ext_systems, "Sistemas Externos", "LinkedIn, Calendar, Zoom, HRIS, SendGrid")

    Rel(recruiter, spa, "Usa", "HTTPS")
    Rel(candidate, spa, "Aplica y consulta estado", "HTTPS")
    Rel(spa, gateway, "Todas las peticiones API", "HTTPS / WSS")

    Rel(gateway, auth_svc, "Valida tokens", "gRPC")
    Rel(gateway, job_svc, "Enruta /jobs/*", "REST")
    Rel(gateway, candidate_svc, "Enruta /candidates/*", "REST")
    Rel(gateway, app_svc, "Enruta /applications/*", "REST")
    Rel(gateway, interview_svc, "Enruta /interviews/*", "REST")
    Rel(gateway, analytics_svc, "Enruta /analytics/*", "REST")

    Rel(app_svc, kafka, "Publica eventos de dominio", "Kafka Producer")
    Rel(ai_svc, kafka, "Consume eventos de candidatura", "Kafka Consumer")
    Rel(notif_svc, kafka, "Consume eventos de notificación", "Kafka Consumer")
    Rel(analytics_svc, kafka, "Consume todos los eventos", "Kafka Consumer")

    Rel(ai_svc, pinecone, "Lee/escribe embeddings", "REST API")
    Rel(ai_svc, s3, "Lee CVs en bruto", "AWS SDK")
    Rel(candidate_svc, elasticsearch, "Indexa perfiles", "REST API")
    Rel(job_svc, elasticsearch, "Indexa ofertas", "REST API")

    Rel(interview_svc, ext_systems, "Calendar API + Video links", "OAuth2 / REST")
    Rel(job_svc, ext_systems, "Publica a job boards", "REST API")
    Rel(notif_svc, ext_systems, "Envía emails via SendGrid/SES", "REST API")
    Rel(app_svc, ext_systems, "Traspasa contratados al HRIS", "REST API")
```

> **Nota**: El Diagrama C4 de Nivel 3 (Component) del **AI Screening Service** — el contenedor más complejo y diferenciador de LTI — se desarrolla en detalle en la siguiente sección.

---

## 7. Diagrama C4: AI Screening Engine

### 7.1 Descripción del Componente

El **AI Screening Engine** es el servicio más estratégico de LTI y el principal diferenciador frente a competidores como Greenhouse o Lever, que se apoyan en keyword matching rudimentario. Se trata de un microservicio dedicado en Python/FastAPI que encapsula toda la inteligencia artificial del sistema: parsing de CVs, matching semántico, scoring explicable, detección de sesgos y generación de contenido.

**¿Por qué microservicio dedicado y no integrado en el Application Service?**
La separación es una decisión arquitectónica deliberada, justificada por tres razones. Primero, los **perfiles de carga son radicalmente distintos**: el procesamiento de un CV con embeddings y LLM puede tomar entre 3 y 15 segundos, mientras que una operación CRUD de candidatura tarda milisegundos. Compartir proceso degradaría la latencia de la API REST principal. Segundo, los **requisitos de infraestructura son incompatibles**: el AI Engine necesita GPUs (o acceso optimizado a APIs LLM), memoria elevada para cachear embeddings, y conexión permanente a una base de datos vectorial. Tercero, los **ciclos de vida son independientes**: el modelo de IA se actualiza con nuevos datos de feedback sin necesidad de redesplegar toda la plataforma.

**Flujo de datos de una candidatura:**
Cuando un candidato aplica, el Application Service publica un evento `application.created` en Kafka. El AI Screening Engine lo consume de forma asíncrona, descarga el CV desde S3, lo parsea y convierte a embeddings vectoriales que almacena en Pinecone. El Matching Engine calcula la similitud coseno entre el embedding del candidato y el de la oferta, produciendo un score 0-100. El Score Explainer genera una justificación en lenguaje natural (ej.: *"Coincidencia alta en skills de backend; limitada experiencia en liderazgo requerida"*). Finalmente, el resultado se persiste en PostgreSQL y se notifica al Application Service mediante evento `ai.score.ready`.

**Transparencia y ética:**
Los scores de LTI son **explicables by design** (XAI — Explainable AI). Cada score incluye los factores que más influyeron, tanto positivos como negativos, para que el reclutador entienda el razonamiento y pueda cuestionarlo. El Bias Detector analiza el historial de decisiones por género, edad inferida, nombre y otras señales protegidas, alertando si detecta patrones estadísticamente significativos de discriminación. Esto no es una funcionalidad cosmética: en Europa, el **AI Act (2024)** clasifica los sistemas de selección de empleo como IA de "alto riesgo", requiriendo auditabilidad y supervisión humana. LTI incorpora estos requisitos en su arquitectura desde el primer día.

**Mejora continua del modelo:**
El engine implementa un ciclo de feedback loop: cuando un hiring manager avanza o rechaza un candidato, ese dato retroalimenta los modelos. Un pipeline de MLOps (Apache Airflow + MLflow) reentrena periódicamente los modelos de scoring con datos anonimizados y versionados, garantizando que el sistema mejore con el uso sin comprometer la privacidad.

---

### 7.2 Diagrama C4 Component — AI Screening Engine

```mermaid
C4Component
    title AI Screening Engine — Diagrama C4 Component

    Container_Boundary(ai_engine, "AI Screening Engine (Python / FastAPI)") {
        Component(api_ctrl, "API Controller", "FastAPI Router", "Expone endpoints REST/gRPC al Application Service")
        Component(queue_consumer, "Job Queue Consumer", "Kafka Consumer", "Consume eventos application.created y triggerea pipelines de IA")
        Component(cv_parser, "CV Parser Component", "pdfplumber + spaCy", "Extrae y normaliza datos estructurados del CV: skills, experiencia, educación")
        Component(embed_gen, "Embedding Generator", "OpenAI text-embedding-3", "Convierte texto de CV y oferta a vectores semánticos de alta dimensión")
        Component(matching_eng, "Matching Engine", "Cosine Similarity + custom weights", "Calcula score de similitud candidato-oferta combinando múltiples señales")
        Component(score_expl, "Score Explainer", "LIME / SHAP + LLM", "Genera explicación en lenguaje natural de los factores que componen el score")
        Component(bias_det, "Bias Detector Component", "Fair-learn + modelo propio", "Analiza el proceso por señales de sesgo; genera alertas de equidad")
        Component(jd_gen, "JD Generator", "LLM prompt chain", "Genera y mejora Job Descriptions usando plantillas y contexto de la empresa")
        Component(llm_gw, "LLM Gateway", "Abstraction Layer", "Capa agnóstica sobre proveedores LLM (OpenAI GPT-4o / Anthropic Claude 3)")
        Component(cache_mgr, "Cache Manager", "Redis Client", "Cachea embeddings de ofertas y candidatos frecuentes para reducir latencia y coste")
    }

    ContainerDb(pinecone, "Vector DB", "Pinecone", "Almacena embeddings de candidatos y ofertas para búsqueda por similitud semántica")
    ContainerDb(redis, "Cache", "Redis", "Cache de embeddings y resultados de scoring frecuentes")
    ContainerDb(s3, "Object Storage", "AWS S3", "CVs originales: PDF, DOCX, HTML")
    ContainerDb(postgres, "Base de Datos Principal", "PostgreSQL", "Scores, explicaciones, resultados de bias y feedback de hiring managers")

    System_Ext(openai, "OpenAI API", "LLM GPT-4o y text-embedding-3 para generación y embeddings")
    System_Ext(kafka, "Kafka", "Message broker: recibe eventos application.created, publica ai.score.ready")

    Rel(kafka, queue_consumer, "Consume eventos", "application.created")
    Rel(api_ctrl, cv_parser, "Inicia parsing", "interno")
    Rel(queue_consumer, cv_parser, "Dispara pipeline", "async")
    Rel(cv_parser, s3, "Descarga CV", "S3 SDK")
    Rel(cv_parser, embed_gen, "Pasa texto normalizado", "interno")
    Rel(embed_gen, cache_mgr, "Consulta/guarda embedding", "Redis")
    Rel(embed_gen, llm_gw, "Solicita embedding", "HTTP")
    Rel(embed_gen, matching_eng, "Entrega vectores", "interno")
    Rel(matching_eng, pinecone, "Busca vectores similares", "gRPC")
    Rel(matching_eng, score_expl, "Pasa score + factores", "interno")
    Rel(score_expl, llm_gw, "Genera explicación texto", "HTTP")
    Rel(score_expl, postgres, "Persiste score + explicación", "SQL")
    Rel(score_expl, bias_det, "Envía perfil candidato anonimizado", "interno")
    Rel(bias_det, postgres, "Persiste alertas de equidad", "SQL")
    Rel(llm_gw, openai, "Llama a API LLM/embeddings", "HTTPS / REST")
    Rel(jd_gen, llm_gw, "Solicita generación de texto", "interno")
    Rel(cache_mgr, redis, "Lee/Escribe embeddings cacheados", "Redis Protocol")
    Rel(api_ctrl, jd_gen, "Solicita generación JD", "interno")
    Rel(score_expl, kafka, "Publica evento score listo", "ai.score.ready")
```

---

### 7.3 Flujo de Procesamiento de una Nueva Candidatura

La siguiente secuencia describe el ciclo completo desde que un candidato aplica hasta que el reclutador ve el score en el dashboard:

1. **Evento de entrada**: El `Application Service` publica el evento `application.created` en el topic de Kafka con el `applicationId`, `jobPostingId` y la URL del CV en S3.

2. **Consumo asíncrono**: El `Job Queue Consumer` recibe el evento y crea un job interno en la cola de procesamiento. Si el sistema está bajo alta carga, los jobs hacen backpressure en Kafka (arquitectura pull).

3. **Descarga y parsing del CV**: El `CV Parser Component` descarga el fichero raw desde S3, detecta el formato (PDF/DOCX/HTML) y extrae texto estructurado. Aplica spaCy para identificar entidades: skills, empresas anteriores, años de experiencia, titulaciones y certificaciones.

4. **Generación de embeddings del candidato**: El `Embedding Generator` consulta primero el `Cache Manager` (Redis) para verificar si ya existe un embedding para este candidato. Si no, solicita al `LLM Gateway` un vector mediante la API de OpenAI `text-embedding-3-large` sobre el texto normalizado del CV.

5. **Generación de embeddings de la oferta**: Si no existe en caché, se genera también el embedding del `JobPosting` a partir del título, descripción y requisitos. Este embedding se cachea con TTL de 24h ya que cambia raramente.

6. **Cálculo de similitud**: El `Matching Engine` recupera de Pinecone los vectores y calcula la similitud coseno entre candidato y oferta. Combina este score semántico con señales adicionales ponderadas: años de experiencia relevante (+15%), certificaciones requeridas (+10%), señales de localización y modalidad (+5%).

7. **Generación de explicación**: El `Score Explainer` usa SHAP para identificar qué fragmentos del CV contribuyeron más al score. Con esos factores, invoca al `LLM Gateway` para generar una explicación en lenguaje natural de 2-3 frases, lista para mostrarse al reclutador.

8. **Análisis de sesgo**: El `Bias Detector Component` recibe el perfil anonimizado (sin nombre, sin foto) y lo compara con el histórico de decisiones del job posting para detectar patrones estadísticos de sesgo. Si la puntuación de sesgo supera el umbral configurado, genera una alerta que se adjunta al score.

9. **Persistencia**: El score final (0-100), su explicación, los factores SHAP, las alertas de bias y los metadatos del modelo usado (versión, timestamp) se persisten en PostgreSQL en la tabla `ai_scores`.

10. **Notificación al sistema**: El `Score Explainer` publica el evento `ai.score.ready` en Kafka con el `applicationId` y el score. El `Application Service` lo consume, actualiza el estado de la candidatura y notifica en tiempo real al reclutador vía WebSocket que el score está disponible.

> **Tiempo total del pipeline**: objetivo P95 < 8 segundos para CV estándar. Para CVs complejos (+20 páginas), el SLA es de 30 segundos. El feedback del hiring manager (avanzar/rechazar) se captura y se envía al pipeline de MLOps para reentrenamiento mensual del modelo de scoring.

---

*Documento generado como parte del ejercicio de diseño de sistemas — AI4Devs*
