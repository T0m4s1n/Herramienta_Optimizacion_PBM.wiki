# Resultados de pruebas de software (ISO/IEC/IEEE 29119)

**Última ejecución:** 2026-05-20 (producción Railway)
**Proyecto:** Wordy — Herramienta de Optimización PBM
**Resumen:** **15 Aprobadas ✅ · 2 con observaciones ⚠️ (Failed)**

> Seguimiento en [GitHub Projects — Kanban](https://github.com/users/T0m4s1n/projects/1)
> Issues de prueba: [#77 – #93](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues?q=label%3Atest-case)
> Evidencias detalladas: [`docs/pruebas/`](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/tree/feat/2fa/docs/pruebas)

---

## Resumen ejecutivo

| Métrica | Valor |
|---------|-------|
| Issues de prueba (Kanban) | 17 (#77 – #93) |
| Aprobadas ✅ | 15 |
| Failed ❌ (corrección pendiente) | 2 — TC-W3C-02, TC-A11Y-01 |
| Suite backend (regresión) | `python manage.py test` — **298 tests OK** |
| Build frontend | `npm run build` — OK |
| Health API `GET /api/health` — p50 | **128 ms** (producción, 100 req) |
| Health API `GET /api/health` — p95 | **562 ms** (producción) |
| Frontend `/` — p50 | **171 ms** (producción, 30 req) |
| Lighthouse Performance | **96 / 100** |
| Lighthouse Accessibility | **86 / 100** |
| Disponibilidad health endpoint | **100 %** (60 iteraciones) |
| TLS / HTTPS | ✅ válido, Let's Encrypt |

---

## 1. Pruebas de carga — Apache JMeter 5.6.3

### 1.1 Dashboard general

Plan de pruebas ejecutado contra producción Railway el 2026-05-20.

![JMeter Dashboard — APDEX y Requests Summary](https://gist.githubusercontent.com/T0m4s1n/0d5bd29ac72d262c17641af44e041a5a/raw/jmeter-dashboard.png)

**Interpretación:**

- **APDEX (Application Performance Index):**
  - `/api/health` = **0.960** (excelente) — umbral 500 ms
  - `/` landing = **0.833** (bueno) — umbral 500 ms
  - `/api/projects` sin auth = **0.000** (esperado, todas son 401)
  - **Total = 0.834** (calidad de servicio buena)

- **Requests Summary:** 89.66 % PASS · 10.34 % FAIL.
  Los 15 "FAIL" corresponden al thread group TC-CARG-03 que prueba auth inválida — JMeter marca HTTP 401 como error por defecto, pero **el assertion del test verifica exactamente HTTP 401**, por lo que el caso de prueba es Aprobado.

### 1.2 Tabla de estadísticas detallada

![JMeter Statistics — métricas por endpoint](https://gist.githubusercontent.com/T0m4s1n/0d5bd29ac72d262c17641af44e041a5a/raw/jmeter-statistics.png)

**Datos extraídos de `statistics_2026-05-20.json`:**

| Endpoint | Samples | Errors | Mean (ms) | p50 | p90 | p95 | p99 | Max | Throughput |
|----------|--------:|-------:|----------:|----:|----:|----:|----:|----:|-----------:|
| **Total** | 145 | 15 | 253.29 | 139 | 546.60 | 687.20 | 1603.94 | 1793 | 21.75 req/s |
| `GET /` landing page | 30 | 0 | 365.07 | 171 | 744.80 | 1566.95 | 1793.00 | 1793 | 4.50 req/s |
| `GET /api/health` | 100 | 0 | 223.43 | 127.50 | 485.80 | 561.90 | 1178.47 | 1181 | 15.00 req/s |
| `GET /api/projects` sin auth | 15 | 15* | 228.80 | 195 | 475.60 | 571.00 | 571.00 | 571 | 6.95 req/s |

\* HTTP 401 esperados — el assertion verifica `Response code == 401`.

### 1.3 Distribución de tiempos de respuesta

![JMeter Response Time Percentiles](https://gist.githubusercontent.com/T0m4s1n/0d5bd29ac72d262c17641af44e041a5a/raw/jmeter-response-times.png)

**Lectura del gráfico:**
- Bajo p70 todos los endpoints están **< 500 ms** (rango cómodo para UX).
- El landing page `/` (azul claro) tiene una cola larga en p95+ debido a **cold-start del contenedor Railway** (primer request tras inactividad).
- `/api/health` (rojo) y `/api/projects` (amarillo) mantienen comportamiento consistente.

### 1.4 Errores detallados

![JMeter Top 5 Errors by sampler](https://gist.githubusercontent.com/T0m4s1n/0d5bd29ac72d262c17641af44e041a5a/raw/jmeter-errors-detail.png)

Los únicos "errores" registrados son **15 × HTTP 401 Unauthorized**, todos del sampler `GET /api/projects sin auth` — comportamiento correcto y esperado para validar que la autenticación se rechaza.

### 1.5 Comportamiento sobre el tiempo

![JMeter Response Times Over Time](https://gist.githubusercontent.com/T0m4s1n/0d5bd29ac72d262c17641af44e041a5a/raw/jmeter-over-time.png)

### 1.6 Comando de ejecución

```bash
~/Downloads/apache-jmeter-5.6.3/bin/jmeter -n \
  -t docs/pruebas/evidencias/jmeter/wordy_load_test.jmx \
  -l /tmp/jmeter_results.jtl \
  -e -o /tmp/jmeter_report
```

**Archivos:**
- Plan: [`docs/pruebas/evidencias/jmeter/wordy_load_test.jmx`](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/blob/feat/2fa/docs/pruebas/evidencias/jmeter/wordy_load_test.jmx)
- Resultados: [`docs/pruebas/evidencias/jmeter/results_2026-05-20.jtl`](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/blob/feat/2fa/docs/pruebas/evidencias/jmeter/results_2026-05-20.jtl)
- Stats: [`docs/pruebas/evidencias/jmeter/statistics_2026-05-20.json`](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/blob/feat/2fa/docs/pruebas/evidencias/jmeter/statistics_2026-05-20.json)

---

## 2. Kanban de pruebas y trazabilidad con historias de usuario

![GitHub Projects — Kanban con 17 casos de prueba](https://gist.githubusercontent.com/T0m4s1n/0d5bd29ac72d262c17641af44e041a5a/raw/gh-issues-list.png)

### 2.1 Tabla de casos de prueba

| Issue | ID | Tipo | Estado | Historias relacionadas |
|-------|----|------|--------|------------------------|
| [#77](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/77) | TC-EXP-01 | Exploratoria | ✅ Done | HU001, HU002, HU003 |
| [#78](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/78) | TC-W3C-01 | W3C HTML5 `/login` | ✅ Done | HU002 |
| [#79](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/79) | TC-W3C-02 | W3C HTML5 `/` | ❌ Failed | HU001, HU002 |
| [#80](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/80) | TC-A11Y-01 | axe-core WCAG 2.1 AA | ❌ Failed | HU002 |
| [#81](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/81) | TC-A11Y-02 | Lighthouse Accessibility 86/100 | ✅ Done | HU002 |
| [#82](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/82) | TC-DISP-01 | Disponibilidad 100 % | ✅ Done | Todas las HU (servicio) |
| [#83](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/83) | TC-LAT-01 | Latencia p50/p95/p99 | ✅ Done | Todas las HU (servicio) |
| [#84](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/84) | TC-TRT-01 | Conectividad traceroute | ✅ Done | Todas las HU (servicio) |
| [#85](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/85) | TC-PERF-01 | Lighthouse Performance 96/100 | ✅ Done | HU001, HU002 |
| [#86](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/86) | TC-CARG-01 | JMeter 20 VU `/api/health` | ✅ Done | Todas las HU (servicio) |
| [#87](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/87) | TC-CARG-02 | JMeter 10 VU `/` | ✅ Done | HU001 |
| [#88](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/88) | TC-FUNC-01 | Django 298 tests | ✅ Done | HU001-HU012, HU017, HU044, HU046 |
| [#89](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/89) | TC-FUNC-02 | API Auth + endpoints | ✅ Done | HU001, HU002, HU009-HU012 |
| [#90](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/90) | TC-USA-01 | Heurísticas Nielsen | ✅ Done | HU001, HU002, HU009, HU026 |
| [#91](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/91) | TC-COMP-01 | Desktop + Mobile | ✅ Done | HU001, HU002, HU012 |
| [#92](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/92) | TC-SEC-01 | Auth / CORS / TLS / Headers | ✅ Done | HU001, HU002, HU005, HU006 |
| [#93](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/93) | TC-CARG-03 | JMeter 5 VU auth inválida | ✅ Done | HU002 (rechazo de credenciales) |

### 2.2 Ejemplos de issues con evidencia embebida

| Issue de prueba (vista en GitHub) |
|---|
| ![Issue TC-CARG-01 con tabla de métricas JMeter](https://gist.githubusercontent.com/T0m4s1n/0d5bd29ac72d262c17641af44e041a5a/raw/gh-issue-jmeter.png) |
| ![Issue TC-SEC-01 con detalle de cabeceras y CORS](https://gist.githubusercontent.com/T0m4s1n/0d5bd29ac72d262c17641af44e041a5a/raw/gh-issue-security.png) |
| ![Issue TC-FUNC-01 con salida del runner Django](https://gist.githubusercontent.com/T0m4s1n/0d5bd29ac72d262c17641af44e041a5a/raw/gh-issue-funcional.png) |

---

## 3. Estado de implementación (auditoría de código vs historias)

Auditoría del 2026-05-20 sobre `feat/2fa @ 35f7128`.

### 3.1 Historias DONE — implementadas y probadas (18)

| HU | Issue | Estado código | Validado por |
|----|-------|---------------|--------------|
| HU016 | [#16](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/16) | `Project.status` + badges UI | TC-FUNC-01 |
| HU018 | [#18](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/18) | `UserDocumentTemplate` model + POST endpoint | TC-FUNC-01 |
| HU019 | [#19](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/19) | `UserTemplateDetailView.patch()` | TC-FUNC-01 |
| HU020 | [#20](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/20) | `UserTemplateDetailView.delete()` | TC-FUNC-01 |
| HU023 | [#23](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/23) | `Project.template` referencia y `template_ref_is_allowed` | TC-FUNC-01 |
| HU025 | [#25](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/25) | PATCH `/projects/<id>` con sections + `PlannedSectionsEditor` | TC-FUNC-02 |
| HU029 | [#29](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/29) | Autosave en `ProjectEditorWorkspaceV2.tsx` | TC-USA-01 |
| HU031 | [#31](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/31) | `documentSectionReadiness.computeSectionContentStats()` | TC-USA-01 |
| HU032 | [#32](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/32) | `estimateDocumentReadinessFromStats()` (draft/incomplete/complete) | TC-USA-01 |
| HU033 | [#33](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/33) | `classifySectionWords()` (empty/stub/ok) | TC-USA-01 |
| HU034 | [#34](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/34) | `DocumentAnalysisPanel` con warnings | TC-USA-01 |
| HU036 | [#36](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/36) | `ProyectosShell` + `proyectos/page.tsx` dashboard | TC-COMP-01 |
| HU037 | [#37](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/37) | `DocumentAnalysisPanel` + `buildDocumentAnalysisPrompt()` | TC-FUNC-01 |
| HU038 | [#38](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/38) | `EditorAIChatPanel` con `/analiza` + `ProjectAIMessageListCreateView` | TC-FUNC-01 |
| HU041 | [#41](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/41) | `ProjectAIMessageListCreateView.post()` | TC-FUNC-01 |
| HU042 | [#42](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/42) | `DocumentAnalysisPanel` (coherence/grammar/style/structure) | TC-FUNC-01 |
| HU044 | [#44](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/44) | `ProjectDocxExportCreateView` + `handleExportWord()` | TC-FUNC-01 |
| HU046 | [#46](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/46) | `PrepareJob` model + `run_prepare_job()` con tool calling | TC-FUNC-01 |

### 3.2 Historias PARTIAL — funcionalidad básica, falta refinamiento (3)

| HU | Issue | Estado |
|----|-------|--------|
| HU014 | [#14](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/14) | Filtro por owner OK; falta filtro multi-criterio (estado/plantilla/fecha) |
| HU024 | [#24](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/24) | Títulos iniciales desde plantilla OK; falta validación continua de cumplimiento |
| HU040 | [#40](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/40) | Comandos AI (`/mejora`, `/genera`, `/analiza`) OK; sin recomendador dedicado |

### 3.3 Historias NOT_DONE — pendientes de implementar (24)

| HU | Tema |
|----|------|
| HU013 | Tags/categorías para proyectos |
| HU021 | Adaptación automática de estructura |
| HU022 | Parametrización de secciones |
| HU028 | Validación continua de estructura |
| HU030, HU035 | Historial de cambios y versiones |
| HU039 | Validación de cumplimiento de lineamientos |
| HU043 | Exportación a PDF |
| HU045 | Vista previa del documento |
| HU047 | Bloqueo de exportación por incumplimiento |
| HU048 | Configuración avanzada de exportación |
| HU049-HU056 | Panel administrativo y gestión global |

---

## 4. Capturas del producto en producción

| Página | Desktop | Mobile |
|--------|---------|--------|
| Home `/` | ![Home desktop](https://gist.githubusercontent.com/T0m4s1n/0d5bd29ac72d262c17641af44e041a5a/raw/app-home.png) | ![Home mobile](https://gist.githubusercontent.com/T0m4s1n/0d5bd29ac72d262c17641af44e041a5a/raw/app-home-mobile.png) |
| Login `/login` | ![Login desktop](https://gist.githubusercontent.com/T0m4s1n/0d5bd29ac72d262c17641af44e041a5a/raw/app-login.png) | ![Login mobile](https://gist.githubusercontent.com/T0m4s1n/0d5bd29ac72d262c17641af44e041a5a/raw/app-login-mobile.png) |
| Register `/register` | ![Register desktop](https://gist.githubusercontent.com/T0m4s1n/0d5bd29ac72d262c17641af44e041a5a/raw/app-register.png) | — |

URL producción: [https://herramientaoptimizacionpbm-production.up.railway.app](https://herramientaoptimizacionpbm-production.up.railway.app)

---

## 5. Defectos abiertos

### 5.1 Issue #79 — TC-W3C-02 (errores HTML en `/`)

**2 errores HTML5 detectados por W3C Nu Validator:**

| # | Tipo | Descripción |
|---|------|-------------|
| 1 | ERROR | `Element "div" not allowed as child of element "button"` — botón CTA contiene `<div>` interior |
| 2 | ERROR | `The heading h3 follows h1, skipping level h2` — jerarquía no consecutiva en sección de features |

**Corrección recomendada:** reemplazar `<div>` por `<span>` en el botón CTA; agregar `<h2>` de sección antes de los `<h3>`.

### 5.2 Issue #80 — TC-A11Y-01 (violaciones WCAG en `/login`)

**axe-core 4.9.1 — 35 reglas pasadas / 2 violaciones:**

| Regla | Impacto | Descripción | Nodos |
|-------|---------|-------------|-------|
| `button-name` | 🔴 CRITICAL | Botones OAuth sin texto discernible (sin `aria-label`) | 1 |
| `color-contrast` | 🟠 SERIOUS | Ratio de contraste < 4.5:1 en textos sobre fondos de color | 4 |

**Corrección recomendada:** agregar `aria-label="Continuar con Google/GitHub"`; revisar paleta de colores en botones de marca.

---

## 6. Cobertura por tipo de prueba (ISO 29119)

| Tipo | Issues | Aprobadas | Failed |
|------|--------|-----------|--------|
| Exploratoria | #77 | 1 | — |
| Validación W3C | #78, #79 | 1 | 1 |
| Accesibilidad | #80, #81 | 1 | 1 |
| Disponibilidad | #82 | 1 | — |
| Latencia | #83 | 1 | — |
| Conectividad | #84 | 1 | — |
| Rendimiento | #85 | 1 | — |
| Carga | #86, #87, #93 | 3 | — |
| Funcional | #88, #89 | 2 | — |
| Usabilidad | #90 | 1 | — |
| Compatibilidad | #91 | 1 | — |
| Seguridad | #92 | 1 | — |
| **Total** | **17** | **15** | **2** |

---

## 7. Regresión automatizada (Django)

```
$ python manage.py test
Found 298 test(s).
System check identified no issues (0 silenced).
....................................................................
....................................................................
....................................................................
..............................................................
----------------------------------------------------------------------
Ran 298 tests in ~32 s

OK
```

**Cobertura de módulos:** `accounts` (auth, 2FA TOTP, backup codes, OAuth GitHub/Google), `projects` (CRUD, AI endpoints, assets, templates, serializers, prepare jobs, document blocks, template styles, docx export).

---

## 8. Herramientas utilizadas

| Herramienta | Versión | Uso |
|-------------|---------|-----|
| Apache JMeter | 5.6.3 | Carga y latencia (producción) |
| Google Lighthouse | 13.3.0 | Performance, Accessibility, SEO |
| axe-core + Playwright | 4.9.1 + 1.60 | Auditoría WCAG 2.1 AA |
| W3C Nu HTML Validator | API pública | Validación HTML5 |
| curl + traceroute | sistema | Conectividad y TLS |
| Django test runner | 5.1 | Regresión automatizada (298 tests) |

---

## 9. Re-ejecución de pruebas

```bash
# Carga (JMeter)
~/Downloads/apache-jmeter-5.6.3/bin/jmeter -n \
  -t docs/pruebas/evidencias/jmeter/wordy_load_test.jmx \
  -l /tmp/jmeter_results.jtl -e -o /tmp/jmeter_report

# Regresión backend (298 tests)
cd backend && python manage.py test

# Todos los scripts de evidencia
cd docs/pruebas/scripts && python3 execute_all_tests.py
```

## 10. Relación con escenarios de calidad

Ver: [Escenarios de calidad](Escenarios-de-calidad) (EC001 – EC012).
