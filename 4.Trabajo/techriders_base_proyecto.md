# TechRiders Academy Live — Base del Proyecto

## 📌 Flujo Core (5 pasos)

El flujo principal del sistema se estructura en 5 pasos, directamente mapeados a los requisitos funcionales del análisis:

| Paso | Acción | Actor | Requisito Funcional |
|:---:|:---|:---|:---|
| 1 | **Publicar sesión** — El mentor crea un evento en el calendario con título, descripción, horario y plazas disponibles. | Mentor | RF1: Programación y gestión de calendario |
| 2 | **Inscribirse** — El alumno explora el catálogo de sesiones disponibles, selecciona una y confirma su plaza. | Alumno | RF1: Programación y gestión de calendario |
| 3 | **Unirse al directo** — El alumno accede a la transmisión en vivo en la hora programada. | Alumno | RF2: Interacción en tiempo real |
| 4 | **Participar en Q&A** — El alumno envía preguntas por el chat interactivo y el mentor las responde en directo. | Alumno / Mentor | RF2: Interacción en tiempo real |
| 5 | **Acceder a grabación** — Tras la sesión, el alumno consulta la grabación automática y los materiales complementarios. | Alumno | RF3: Grabación y acceso histórico |

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  1. Publicar │───▶│ 2. Inscribir │───▶│  3. Unirse   │───▶│  4. Q&A en   │───▶│ 5. Acceder a │
│    sesión    │    │    se        │    │  al directo  │    │  tiempo real │    │  grabación   │
│   (Mentor)   │    │  (Alumno)    │    │  (Alumno)    │    │(Alumno+Ment.)│    │   (Alumno)   │
└──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
     RF1                 RF1                 RF2                  RF2                 RF3
```

---

## 📐 Definición de Alcance

| Funcionalidad | Se construye | Se mockea | Se posterga |
|:---|:---:|:---:|:---:|
| **Calendario de sesiones** (publicar, listar, inscribirse) | ✅ | | |
| **Chat de texto / Q&A** en tiempo real | ✅ | | |
| **Grabación automática** y biblioteca de vídeos | ✅ | | |
| **Streaming de vídeo en directo** | | ✅ Se integra reproductor externo (Vimeo/YouTube) | |
| **Pasarela de pago / suscripciones** | | ✅ Flujo simulado con respuesta "OK" | |
| **Pizarras colaborativas** | | | ✅ V2+ |
| **Resolución 4K / multivídeo** | | | ✅ Se prioriza baja latencia |
| **Panel administrativo avanzado (analíticas)** | | | ✅ V2+ |
| **App móvil nativa** | | | ✅ Responsive web primero |

---

## 🎯 Decisiones Clave (2)

### Decisión 1: Baja latencia sobre calidad 4K

> **Priorizamos** la baja latencia (<3s) **sobre** la resolución 4K del streaming, **aceptando** menor fidelidad visual en pantallas grandes.

**Justificación:** La interacción en directo requiere respuestas inmediatas. Una latencia alta rompe la dinámica de la clase y la sensación de "presencia" del mentor. Los estudiantes valoran la fluidez de la comunicación por encima de la calidad de imagen.

### Decisión 2: Time-to-Market con chat de texto V1

> **Priorizamos** el lanzamiento rápido con chat de texto básico **sobre** funcionalidades avanzadas como pizarras colaborativas, **aceptando** una inmersión interactiva inicial menor.

**Justificación:** Un chat de texto cumple el requisito funcional de Q&A interactivo y permite validar la propuesta de valor (aprendizaje en directo) con usuarios reales antes de invertir en herramientas complejas. Las pizarras se incorporarán en V2 si los datos de uso lo justifican.

---

## ⚠️ Riesgos y Mitigación (3)

| # | Riesgo | Qué puede pasar | Impacto | Plan de Mitigación |
|:---:|:---|:---|:---|:---|
| 1 | **Ausencia del mentor** | Un mentor no se presenta a una sesión programada con alumnos inscritos. | Reembolsos masivos y daño severo a la imagen de marca. | **Sistema de confirmación doble:** recordatorio automático 24h y 1h antes. Política de penalización al mentor tras 2 ausencias. Pool de mentores suplentes para sesiones con >20 inscritos. |
| 2 | **Toxicidad en el chat** | Usuarios publican mensajes ofensivos o spam durante una sesión en directo. | Ambiente hostil que provoca abandono de asistentes y desgaste del mentor. | **Moderación híbrida:** filtro automático de palabras clave ofensivas + capacidad del mentor para silenciar/expulsar usuarios. Código de conducta obligatorio al registrarse. |
| 3 | **Churn alto de suscripciones** | Los alumnos cancelan su suscripción antes de completar el primer mes de uso. | Ingresos recurrentes insuficientes para cubrir costes, negocio insostenible. | **Onboarding guiado:** secuencia de bienvenida con sesión gratuita de prueba. Encuesta de salida obligatoria al cancelar para identificar causas. Contenido exclusivo para suscriptores activos (grabaciones premium). |

---

## 🔗 Caso de Uso Controlado para la Demo

**Escenario:** *"Un alumno se inscribe a una clase de React Hooks y participa en el Q&A"*

1. La mentora **María García** publica una sesión: *"Introducción a React Hooks"*, miércoles 28 de mayo a las 18:00, 30 plazas.
2. El alumno **Carlos** ve la sesión en el catálogo, lee la descripción y pulsa "Inscribirse". Recibe confirmación.
3. El miércoles a las 18:00, Carlos pulsa "Unirse al directo" y entra en la retransmisión.
4. Durante la clase, Carlos escribe en el Q&A: *"¿Cuándo usar useEffect vs useMemo?"*. María lo lee y responde en directo.
5. Tras la sesión, Carlos accede a la grabación desde su biblioteca y revisa la respuesta a su pregunta en el minuto 23:15.
