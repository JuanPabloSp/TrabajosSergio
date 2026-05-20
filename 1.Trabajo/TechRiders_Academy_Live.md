# TRABAJO PRÁCTICO: TechRiders Academy Live
## Análisis de Negocio, Requisitos y Riesgos del Sistema

**Grupo de Trabajo / Equipo:** [Nombre o Número del Equipo] (ej: *ByteRiders*)  

---

### Introducción y Enfoque del Trabajo
*A continuación presento el análisis desarrollado para el proyecto asignado **TechRiders Academy Live**. Siguiendo estrictamente las indicaciones dadas para la práctica, este documento se centra de forma exclusiva en el **espacio del problema**. Por lo tanto, se han omitido de manera deliberada decisiones de tecnología (lenguajes, bases de datos), soluciones técnicas o cualquier tipo de diseño de arquitectura de software, enfocando el esfuerzo en comprender las necesidades de negocio y los requisitos de los usuarios.*

---

## 1. Problema Real

*   **Qué está pasando:** La formación tecnológica online actual es a menudo solitaria y estática. Los estudiantes consumen contenido pregrabado, lo que provoca una falta de compromiso y dificultades para resolver dudas específicas en tiempo real.
*   **Qué duele de verdad:** La alta tasa de abandono debido a la frustración de no recibir feedback inmediato y el aislamiento del aprendizaje puramente digital.
*   **A quién le duele:** Estudiantes que pierden tiempo y dinero, y mentores expertos que carecen de una plataforma eficiente para monetizar su conocimiento de forma interactiva.

---

## 2. Objetivo del Usuario

> **Formato Obligatorio de Clase:**
> Como estudiante de tecnología, quiero asistir a sesiones interactivas en directo con mentores y recibir feedback en tiempo real para aumentar mi tasa de finalización de estudios en un 40% y resolver mis bloqueos de aprendizaje al instante.

---

## 3. Objetivo de Negocio

Crear un ecosistema educativo escalable y de alta retención que genere ingresos recurrentes conectando talento experto con estudiantes, posicionando a la academia como el referente en educación tecnológica interactiva.

---

## 4. Stakeholders (Tabla de Perfiles)

| Perfil | Quiénes son | Qué les importa | Qué les molesta | Qué no sacrificarían nunca |
| :--- | :--- | :--- | :--- | :--- |
| **Estudiantes** | Personas en formación tecnológica (juniors, reconversión profesional o autodidactas) que buscan acelerar su aprendizaje con acompañamiento experto. | Aprender rápido, resolver dudas, networking. | Mala calidad de audio/vídeo, clases canceladas. | La interactividad en directo. |
| **Mentores** | Profesionales senior y expertos del sector tecnológico que comparten su conocimiento a cambio de visibilidad y compensación económica. | Reputación, ingresos, facilidad de uso. | Trabajo administrativo, problemas de pago. | Su reputación y el control de su tiempo. |
| **Dirección** | Equipo directivo y fundadores de TechRiders Academy, responsables de la viabilidad económica, el crecimiento y la estrategia de la plataforma. | Crecimiento (MAU), retención e ingresos. | Fuga de estudiantes (Churn), altos costes. | Prestigio de la marca. |

---

## 5. Requisitos Funcionales (3)

*   **Programación y gestión de calendario:** Permite a mentores publicar horarios y a alumnos inscribirse al evento.
    *   *Qué problema evita:* Confusión de zonas horarias y absentismo a las sesiones.
*   **Interacción en tiempo real (Q&A y Chat):** Permite enviar preguntas gestionadas por el mentor durante el transcurso del directo.
    *   *Qué problema evita:* Caos en las comunicaciones del chat y desatención de dudas del alumno.
*   **Grabación y acceso histórico:** Almacenamiento automático de la sesión en vídeo para consumo diferido.
    *   *Qué problema evita:* Pérdida del contenido educativo por problemas técnicos durante el vivo o incompatibilidad de agendas.

---

## 6. Requisitos NO Funcionales (5)

| Requisito | Qué protege | Medición | Si no se cumple... |
| :--- | :--- | :--- | :--- |
| **Baja Latencia** | Naturalidad del directo. | Latencia < 3 segundos en la transmisión. | Interrupciones constantes en la explicación y mala experiencia. |
| **Disponibilidad** | Confianza en la plataforma. | 99.9% de uptime operativo en horas de clase. | Cancelaciones masivas de eventos en vivo y daño reputacional. |
| **Escalabilidad** | Crecimiento en eventos masivos. | Capacidad para soportar x10 carga concurrente en 2 min. | Colapso total del sistema en momentos álgidos de la sesión. |
| **Privacidad** | Datos personales/financieros. | Auditoría interna de cumplimiento RGPD semestral. | Sanciones legales graves y pérdida total de confianza. |
| **Accesibilidad** | Inclusión de todos los usuarios. | Nivel AA bajo pautas de la norma WCAG 2.1. | Exclusión de mercado de alumnos y duras críticas éticas. |

---

## 7. Trade-offs (3)

> **Decisiones de Diseño / Formato Obligatorio:**

1.  Priorizamos la **baja latencia** sobre la **resolución 4K**, aceptando el riesgo de **menor fidelidad visual en pantallas grandes**.
2.  Priorizamos el **Time-to-Market** (lanzando solo chat de texto en la V1) sobre **pizarras colaborativas complejas**, aceptando **una inmersión interactiva inicial menor**.
3.  Priorizamos la **alta disponibilidad (redundancia)** sobre la **reducción de costes operativos**, aceptando **menores márgenes de beneficio iniciales**.

---

## 8. Riesgos (5)

| Riesgo | Qué puede pasar | Impacto | A quién le dolería más |
| :--- | :--- | :--- | :--- |
| **Ausencia del mentor** | Un mentor no se presenta a una sesión programada con alumnos inscritos. | Reembolsos económicos masivos y daño severo a la imagen de marca. | Negocio y Estudiantes. |
| **Toxicidad en el chat** | Usuarios publican mensajes ofensivos o spam durante una sesión en directo. | Ambiente hostil que provoca abandono de asistentes y desgaste del mentor. | Mentores y Estudiantes. |
| **Caída de pasarela de pago** | El proveedor de pagos sufre una interrupción durante el proceso de suscripción. | Pérdida directa de ventas e imposibilidad de registrar nuevos alumnos. | Dirección de Negocio. |
| **Infracción de derechos de autor** | Un mentor utiliza material protegido de terceros sin licencia en su sesión grabada. | Demandas legales, retirada de contenido y sanciones económicas. | Legal y Dirección de Negocio. |
| **Churn alto de suscripciones** | Los alumnos cancelan su suscripción antes de completar el primer mes de uso. | Ingresos recurrentes insuficientes para cubrir costes, negocio insostenible. | Dirección de Negocio. |

---

## 9. Supuestos (5)

> **Formato Obligatorio:**

*   Asumimos que los usuarios disponen de banda ancha estable de conexión en sus hogares.
*   Asumimos que el pico de tráfico de los eventos en directo será en horario de tarde/noche.
*   Asumimos que los mentores crean y preparan su propio material didáctico para las sesiones.
*   Asumimos un modelo de ingresos para la plataforma basado en suscripción mensual.
*   Asumimos que el equipo de desarrollo interno puede operar y mantener la V1 sin subcontratar servicios.

---

## 10. Preguntas de Arquitecto (10)

### Preguntas a Negocio (3)
1.  ¿Cuál es el volumen máximo esperado de asistentes simultáneos a las clases en directo durante el año 1?
2.  ¿Preferimos suspender o cancelar la sesión o bien degradar dinámicamente la calidad visual si falla el vídeo del mentor?
3.  ¿Los vídeos grabados históricamente tienen alguna fecha de caducidad para el acceso del alumno?

### Preguntas a Operaciones (3)
4.  ¿Qué nivel de soporte técnico en vivo habrá para las clases programadas en fin de semana?
5.  ¿Cuál es el presupuesto operativo mensual máximo asignado para la retransmisión de las clases?
6.  ¿Dispondremos de ventanas programadas de mantenimiento o requerimos disponibilidad 100% Zero Downtime?

### Preguntas a Seguridad / Legal (2)
7.  ¿Quién es el dueño legal de los derechos sobre las sesiones de clase grabadas (el mentor o la academia)?
8.  ¿Es obligatorio por normativa legal el almacenamiento físico de los datos en una región geográfica específica?

### Preguntas al Equipo (2)
9.  ¿Tenemos experiencia previa en el equipo trabajando con streaming y envío de datos en tiempo real?
10. ¿Cómo nos organizaremos para cubrir las guardias ante incidencias críticas ocurridas fuera de nuestro horario habitual?
