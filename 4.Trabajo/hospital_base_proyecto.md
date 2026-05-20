# MVP Portal Hospitalario — Base del Proyecto

## 📌 Flujo Core (4 pasos)

El flujo principal del MVP se estructura en 4 pasos, diseñados para validar la experiencia de reserva de citas médicas con la menor dependencia posible de sistemas legacy:

| Paso | Acción | Descripción |
|:---:|:---|:---|
| 1 | **Login (Azure AD)** | El paciente accede al portal con sus credenciales hospitalarias a través de Azure Active Directory. |
| 2 | **Búsqueda de citas** | El paciente filtra por especialidad médica y fecha, y visualiza los huecos disponibles con médico asignado. |
| 3 | **Confirmación** | El paciente revisa el resumen de la cita seleccionada (médico, fecha, hora, consulta) y confirma la reserva. |
| 4 | **Pantalla de éxito** | El sistema muestra la confirmación con código de cita, resumen completo y envío de SMS informativo. |

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   1. Login   │───▶│ 2. Búsqueda  │───▶│3. Confirmac. │───▶│  4. Éxito    │
│  (Azure AD)  │    │  de citas    │    │   de cita    │    │  + Resumen   │
└──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
   Seguridad          Funcionalidad       Funcionalidad       Notificación
    (Real)             (Mockeada)           (Mockeada)         (Mockeada)
```

---

## 📐 Definición de Alcance

| Componente | Se construye (real) | Se mockea (simulado) | Se posterga |
|:---|:---:|:---:|:---:|
| **Autenticación Azure AD** | ✅ Integración real con el AD del hospital | | |
| **Interfaz de usuario completa** (UI/UX de las 4 pantallas) | ✅ | | |
| **Listado de citas disponibles** (datos del SAP) | | ✅ Datos estáticos de médicos, especialidades y huecos | |
| **Reserva de cita** (escritura en SAP) | | ✅ Respuesta "OK" sin persistencia real en SAP | |
| **Envío de SMS de confirmación** | | ✅ Registro en consola de log, no se envía SMS real | |
| **Integración real con SAP Legacy** | | | ✅ Fase 2 |
| **Historial de citas del paciente** | | | ✅ Fase 2 |
| **Cancelación / modificación de citas** | | | ✅ Fase 2 |
| **Panel de administración médica** | | | ✅ Fase 3 |

---

## 🎯 Decisiones Clave (2)

### Decisión 1: Usabilidad visual sobre integración SAP

> **Priorizamos** la experiencia de usuario y el flujo de seguridad real (Azure AD) **sobre** la integración técnica completa con el sistema SAP Legacy, **aceptando** el riesgo de que la integración en Fase 2 desvele complejidades inesperadas.

**Justificación:** El objetivo del MVP es validar que los pacientes pueden y quieren usar un portal digital para reservar citas. La integración con SAP es un reto técnico que no aporta valor de validación si el flujo de usuario no funciona. Simular SAP con datos estáticos permite lanzar antes y recoger feedback real sin depender del equipo de sistemas legacy.

### Decisión 2: Autenticación real desde el inicio

> **Priorizamos** integrar Azure AD real desde la V1 **sobre** usar un login simulado, **aceptando** mayor complejidad inicial de despliegue.

**Justificación:** La seguridad y privacidad de datos sanitarios no son negociables. Un login mockeado no validaría el flujo real de acceso del paciente y generaría trabajo duplicado al integrar Azure AD en Fase 2. Además, el hospital ya dispone de la infraestructura Azure AD, lo que reduce el esfuerzo de integración.

---

## ⚠️ Riesgos y Mitigación (3)

| # | Riesgo | Qué puede pasar | Impacto | Plan de Mitigación |
|:---:|:---|:---|:---|:---|
| 1 | **Complejidades ocultas en SAP** | Al integrar SAP en Fase 2, se descubren APIs no documentadas, formatos de datos inesperados o restricciones de conectividad. | Retraso significativo en Fase 2 y posible rediseño del backend. | **Investigación anticipada:** durante la Fase 1 (MVP), realizar sesiones de discovery técnico con el equipo de SAP para documentar APIs reales, formatos y restricciones. Diseñar los mocks con la misma estructura de datos que SAP usa internamente. |
| 2 | **Saturación del portal en horas punta** | Muchos pacientes intentan reservar cita a primera hora de la mañana (pico de demanda). | Caída del portal o tiempos de respuesta inaceptables para el usuario. | **Observabilidad desde el día 1:** implementar logs básicos (inicio/fin de flujo, errores), KPI de tasa de éxito (Paso 1→4) y latencia del botón "Confirmar". Alerta proactiva por webhook si la tasa de error supera el 5% en 5 minutos. |
| 3 | **Rechazo del usuario final** | Los pacientes (especialmente personas mayores) no consiguen completar el flujo digital o prefieren llamar por teléfono. | Inversión en portal sin adopción suficiente, MVP no validado. | **Caso de uso controlado:** probar primero con un grupo reducido de pacientes tech-savvy (menores de 45 años). Incluir un botón visible de "¿Necesita ayuda? Llame al 900 XXX XXX" como fallback. Recoger métricas de conversión por paso para identificar dónde abandonan. |

---

## 📊 Observabilidad Mínima del MVP

| Elemento | Detalle |
|:---|:---|
| **Logs básicos** | Inicio de flujo (login), finalización exitosa (pantalla éxito), errores específicos por paso. |
| **KPIs** | Tasa de conversión completa (Paso 1 → Paso 4). Latencia del botón "Confirmar cita". |
| **Alertas** | Webhook proactivo si la tasa de error supera el 5% en un margen de 5 minutos. |

---

## 🔗 Caso de Uso Controlado para la Demo

**Escenario:** *"Un paciente reserva una cita de Cardiología para la próxima semana"*

1. El paciente **Sergio García Fernández** accede al portal e inicia sesión con su cuenta corporativa de Azure AD del hospital.
2. En la pantalla de búsqueda, selecciona la especialidad **"Cardiología"** y la fecha **"28 de mayo de 2026"**.
3. El sistema muestra 3 huecos disponibles. Sergio selecciona la cita con la **Dra. Ana Martínez** a las **10:30** en la **Consulta 201**.
4. Sergio revisa el resumen, marca "Primera visita", acepta la política de cancelación y pulsa **"Confirmar Cita"**.
5. El sistema muestra la pantalla de éxito con el código **CITA-2026-04821**, el resumen completo y la confirmación de SMS enviado.
