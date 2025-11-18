# OMEGA – Servicio PRIP (TELCO, 2013)

Validación funcional y estrategia UAT para el servicio **PRIP (Omega)** en TELCO: activación → provisión → llamadas PTT → uso en WiFi/Roaming → soporte → baja del servicio, certificando la operación end-to-end en terminales Android.

---

## 🎯 Objetivo del proyecto
Asegurar la correcta activación, provisión y uso del servicio PRIP mediante:
- Certificación técnica y funcional E2E.
- Validación multiescenario (WiFi, red Nextel, roaming nacional/internacional).
- Aseguramiento en terminales Android 2.3+.
- Defect management estructurado (priorización, SLA, grupos resolutores).
- Criterios de salida formales para Go/No-Go.

---

## 🧩 Alcance
- Activación del servicio en Digital + provisión + confirmación.
- Instalación desde Google Play, registro y configuración inicial.
- Llamadas PRIP (locales, internacionales, iDEN/Evolution).
- Mensajería PTT, alertas, agenda, contactos y permisos.
- Uso en WiFi y escenarios mixtos (datos + wifi).
- Portabilidad, baja, swap de equipo y pruebas de borde.

---

## 🧪 Estrategia de pruebas (resumen)
- Periodo UAT: **5–19 julio 2013**.
- Pruebas en ambientes productivos controlados.
- Priorización de escenarios y test-cases por el Product Owner.
- Valorización de calidad por caso.
- Gestión diaria de defectos por severidad y prioridad.
- Ejecución por usuarios de negocio + Ingeniería + Owner.

---

## 📚 Artefactos incluidos

📁 `/diagrams`  
- [`flujo-e2e-prip.mmd`](./diagrams/flujo-e2e-prip.mmd): flujo completo de activación → provisión → llamadas → baja.  
- [`arquitectura-prip.mmd`](./diagrams/arquitectura-prip.mmd): vista general (Dispositivo → PRIP App → Servicios TELCO).

📁 `/docs`  
- [`kpis.md`](./docs/kpis.md): TTGL, TTV y métricas de calidad de certificación.  
- [`guia-express.md`](./docs/guia-express.md): visión ejecutiva del proyecto y su impacto.  
- [`funcionalidad.md`](./docs/funcionalidad.md): resumen funcional basado en casos de uso.

📁 `/uat`  
- [`plan-uat.md`](./uat/plan-uat.md): ciclos, criterios de aceptación y escenarios críticos.  
- [`checklist-go-no-go.md`](./uat/checklist-go-no-go.md): mínimos necesarios para habilitar el servicio.

---

## 📌 Resultados
- Certificación funcional completa en terminales compatibles.
- Aseguramiento de escenarios sensibles (roaming + wifi).
- Defect management con cierre bajo SLA por Ingeniería.
- Validación E2E que permitió liberar servicio a clientes con restricciones claras (Android 2.3+).

---

## 🔒 Nota de confidencialidad
Este repositorio forma parte de un **portafolio profesional**.  
Todas las referencias a empresa están anonimizadas como **TELCO**.  
No se incluyen datos de clientes ni información sensible.
