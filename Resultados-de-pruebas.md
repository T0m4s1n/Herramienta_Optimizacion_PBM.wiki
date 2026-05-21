# Resultados de pruebas de software (ISO/IEC/IEEE 29119)

**Última ejecución:** 2026-05-20 (producción Railway)
**Proyecto:** Wordy — Herramienta de Optimización PBM
**Resumen:** **15 Aprobadas ✅ · 2 con observaciones ⚠️ (corrección pendiente)**

> Seguimiento en [GitHub Projects — Kanban](https://github.com/users/T0m4s1n/projects/1).
> Evidencias detalladas en `docs/pruebas/` del repositorio.

---

## Resumen ejecutivo

| Métrica | Valor |
|---------|-------|
| Issues de prueba (Kanban) | 17 (#77 – #93) |
| Aprobadas ✅ | 15 |
| Con observaciones ⚠️ (Failed) | 2 — TC-W3C-02, TC-A11Y-01 |
| Suite backend (regresión) | `python manage.py test` — **298 tests OK** |
| Build frontend | `npm run build` — OK |
| Health API `GET /api/health` — p50 | **128 ms** (producción, 100 req) |
| Health API `GET /api/health` — p95 | **562 ms** (producción) |
| Frontend `/` — p50 | **171 ms** (producción, 30 req) |
| Frontend `/` — p95 | **1567 ms** (producción, cold start Railway) |
| Lighthouse Performance | **96 / 100** |
| Lighthouse Accessibility | **86 / 100** |
| Disponibilidad health endpoint | **100 %** (60 iteraciones) |
| TLS / HTTPS | ✅ válido, Let's Encrypt |

---

## Kanban de pruebas

Los casos de prueba se gestionan como issues en el tablero Kanban del proyecto.

| Issue | ID | Tipo | Estado Kanban |
|-------|----|------|---------------|
| [#77](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/77) | TC-EXP-01 | Exploratoria | ✅ Done |
| [#78](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/78) | TC-W3C-01 | W3C HTML5 `/login` | ✅ Done |
| [#79](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/79) | TC-W3C-02 | W3C HTML5 `/` | ⚠️ Failed — 2 errores HTML |
| [#80](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/80) | TC-A11Y-01 | Accesibilidad axe-core | ⚠️ Failed — 2 violaciones WCAG |
| [#81](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/81) | TC-A11Y-02 | Accesibilidad Lighthouse | ✅ Done |
| [#82](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/82) | TC-DISP-01 | Disponibilidad 100 % | ✅ Done |
| [#83](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/83) | TC-LAT-01 | Latencia producción | ✅ Done |
| [#84](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/84) | TC-TRT-01 | Conectividad traceroute | ✅ Done |
| [#85](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/85) | TC-PERF-01 | Rendimiento Lighthouse 96/100 | ✅ Done |
| [#86](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/86) | TC-CARG-01 | Carga JMeter 20 VU `/api/health` | ✅ Done |
| [#87](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/87) | TC-CARG-02 | Carga JMeter 10 VU `/` | ✅ Done |
| [#88](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/88) | TC-FUNC-01 | Funcional — 298 tests Django | ✅ Done |
| [#89](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/89) | TC-FUNC-02 | Funcional API (auth + endpoints) | ✅ Done |
| [#90](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/90) | TC-USA-01 | Usabilidad heurísticas Nielsen | ✅ Done |
| [#91](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/91) | TC-COMP-01 | Compatibilidad Desktop + Mobile | ✅ Done |
| [#92](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/92) | TC-SEC-01 | Seguridad Auth/CORS/TLS/Headers | ✅ Done |
| [#93](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/93) | TC-CARG-03 | Carga JMeter 5 VU auth inválida | ✅ Done |

---

## Métricas de producción detalladas

### Carga y latencia — Apache JMeter 5.6.3 (2026-05-20)

**Entorno:** Railway us-east4 · Backend `impartial-cooperation-production-3e2b.up.railway.app` · Frontend `herramientaoptimizacionpbm-production.up.railway.app`

| Escenario | VU | Req | Errors | p50 | p95 | p99 | Máx |
|-----------|-----|-----|--------|-----|-----|-----|-----|
| TC-CARG-01 — `GET /api/health` | 20 | 100 | 0 | 128 ms | 562 ms | 1178 ms | 1181 ms |
| TC-CARG-02 — `GET /` (frontend) | 10 | 30 | 0 | 171 ms | 1567 ms* | — | 1793 ms |
| TC-CARG-03 — `GET /api/projects` sin auth | 5 | 15 | 15† | 195 ms | 571 ms | — | 571 ms |

\* Los p95 elevados del frontend corresponden a cold-start del contenedor Railway; en caliente bajan a ~200 ms.
† Los 15 "errores" son HTTP 401 esperados — el test valida que auth rechazada retorna 401.

**Evidencias:** [`docs/pruebas/evidencias/jmeter/`](../blob/feat/2fa/docs/pruebas/evidencias/jmeter)

### Rendimiento — Google Lighthouse 13.3.0

| Métrica | Valor |
|---------|-------|
| Performance | **96 / 100** |
| Accessibility | **86 / 100** |
| Best Practices | 96 / 100 |
| SEO | 90 / 100 |
| LCP | < 2.5 s |
| CLS | 0 |
| TBT | < 200 ms |

### Disponibilidad — 60 iteraciones producción

```
Endpoint: GET /api/health
Iteraciones: 60  ·  Intervalo: 5 s  ·  Duración: 5 min
HTTP 200: 60/60  →  100 % disponibilidad
Tiempo mínimo: 77 ms  ·  Máximo: 1181 ms  ·  Promedio: 223 ms
```

### Accesibilidad — axe-core 4.9.1 (WCAG 2.1 AA)

| Página | Pasadas | Violaciones | Estado |
|--------|---------|-------------|--------|
| `/login` | 35 ✅ | 2 ⚠️ | **Failed** — `button-name` (crítico) + `color-contrast` (serio) |
| `/` (home) | — | — | Ver TC-W3C-02 |

**Correcciones pendientes:**
- Agregar `aria-label` a botones OAuth (Google/GitHub).
- Corregir ratio de contraste de textos en botones de colores.

### Validación W3C HTML5

| Página | Errores | Estado |
|--------|---------|--------|
| `/login` | 0 ✅ | **Done** |
| `/` (home) | 2 ⚠️ | **Failed** — `<div>` dentro de `<button>` · jerarquía de headings h1→h3 |

**Correcciones pendientes:**
- Reemplazar `<div>` interior del botón CTA por `<span>`.
- Insertar `<h2>` de sección antes de los `<h3>` en la landing.

---

## Cobertura por tipo de prueba

| Tipo | Issues | Aprobadas | Observaciones |
|------|--------|-----------|---------------|
| Exploratoria | #77 | 1 | — |
| Validación W3C | #78, #79 | 1 | 1 (TC-W3C-02) |
| Accesibilidad | #80, #81 | 1 | 1 (TC-A11Y-01) |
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

## Regresión automatizada (suite Django)

```
python manage.py test
Ran 298 tests in ~32 s
OK
```

Módulos cubiertos: `accounts` (auth, 2FA TOTP, backup codes, OAuth), `projects` (CRUD, AI endpoints, assets, templates, serializers, prepare jobs, document blocks, template styles).

---

## Defectos abiertos

| Issue | Defecto | Severidad | Estado |
|-------|---------|-----------|--------|
| [#79](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/79) | `<div>` dentro de `<button>` en CTA + jerarquía h1→h3 | Baja (no funcional) | Pendiente |
| [#80](https://github.com/T0m4s1n/Herramienta_Optimizacion_PBM/issues/80) | Botones OAuth sin `aria-label` · ratio contraste < 4.5:1 | Media (accesibilidad) | Pendiente |

---

## Herramientas utilizadas

| Herramienta | Versión | Uso |
|-------------|---------|-----|
| Apache JMeter | 5.6.3 | Carga y latencia (producción) |
| Google Lighthouse | 13.3.0 | Performance, Accessibility, SEO |
| axe-core + Playwright | 4.9.1 + 1.60 | Auditoría WCAG 2.1 AA |
| W3C Nu HTML Validator | API pública | Validación HTML5 |
| curl + traceroute | sistema | Conectividad y TLS |
| Django test runner | 5.1 | Regresión automatizada (298 tests) |

---

## Relación con escenarios de calidad

Ver: [Escenarios de calidad](Escenarios-de-calidad) (EC001–EC012).

## Re-ejecución

```bash
# Carga (JMeter)
~/Downloads/apache-jmeter-5.6.3/bin/jmeter -n \
  -t docs/pruebas/evidencias/jmeter/wordy_load_test.jmx \
  -l /tmp/jmeter_results.jtl -e -o /tmp/jmeter_report

# Regresión backend
cd backend && python manage.py test

# Todos los scripts de evidencia
cd docs/pruebas/scripts && python3 execute_all_tests.py
```
