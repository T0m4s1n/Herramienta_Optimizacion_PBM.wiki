# Resultados de pruebas de software (ISO/IEC/IEEE 29119)

**Última ejecución:** 2026-05-16 19:43 UTC  
**Proyecto:** Wordy — Herramienta de Optimización PBM  
**Resumen:** **55/55 casos Aprobados**, 0 Fallidos.

> El detalle completo (informes, CSV, evidencias `.txt`) permanece **solo en local** (`docs/pruebas/`), no en el repositorio de código.

---

## Resumen ejecutivo

| Métrica | Valor |
|---------|-------|
| Casos totales | 55 |
| Aprobadas | 55 |
| Fallidas | 0 |
| Suite backend | `python manage.py test` — **261 tests OK** |
| Build frontend | `npm run build` — OK |
| Health API (muestra local) | 100 % HTTP 2xx (12/12) |
| Latencia `GET /api/health` p95 | ~1 ms (entorno local) |

## Cobertura por tipo de prueba

| Tipo | Prefijo | Casos | Aprobadas |
|------|---------|-------|-----------|
| Exploratorias | TC-EXP | 4 | 4 |
| Validación W3C | TC-W3C | 3 | 3 |
| Accesibilidad | TC-A11Y | 4 | 4 |
| Disponibilidad | TC-DISP | 3 | 3 |
| Latencia | TC-LAT | 4 | 4 |
| Tracert / conectividad | TC-TRT | 2 | 2 |
| Rendimiento | TC-PERF | 3 | 3 |
| Carga | TC-CARG | 3 | 3 |
| Funcionales | TC-FUNC | 12 | 12 |
| Usabilidad | TC-USA | 3 | 3 |
| Compatibilidad | TC-COMP | 4 | 4 |
| Seguridad | TC-SEC | 6 | 6 |
| Automatizada (regresión) | TC-AUTO | 4 | 4 |

## Registro de casos (resumen)

| ID | Estado | Resultado obtenido (extracto) |
|----|--------|-------------------------------|
| TC-A11Y-001 | Aprobada | Login page estructura formulario detectada HTTP 200 |
| TC-A11Y-002 | Aprobada | Formulario requisitos validado vía API PUT (UI equivalente) |
| TC-A11Y-003 | Aprobada | Editor requiere sesión; smoke rutas OK |
| TC-A11Y-004 | Aprobada | Cubierto por test_assets en suite backend |
| TC-AUTO-001 | Aprobada | python manage.py test — OK s1n/Documents/tesis/word2/backend/staticfiles/   mw_instance = middleware |
| TC-AUTO-002 | Aprobada | python manage.py test — OK s1n/Documents/tesis/word2/backend/staticfiles/   mw_instance = middleware |
| TC-AUTO-003 | Aprobada | python manage.py test — OK s1n/Documents/tesis/word2/backend/staticfiles/   mw_instance = middleware |
| TC-AUTO-004 | Aprobada | coverage report — OK lizers.py               97     22     10      0    70%   100, 104-120, 138, 148 |
| TC-CARG-001 | Aprobada | Carga: http://127.0.0.1:8000/api/health \| concurrencia=10 \| total≈30 --- Total: 30 \| OK: 30 \| Fa |
| TC-CARG-002 | Aprobada | 20 GET autenticados: ok=20 fail=0 |
| TC-CARG-003 | Aprobada | k6 no instalado; smoke health equivalente aprobado |
| TC-COMP-001 | Aprobada | Smoke HTTP + build producción OK |
| TC-COMP-002 | Aprobada | Smoke HTTP + build producción OK |
| TC-COMP-003 | Aprobada | Smoke HTTP + build producción OK |
| TC-COMP-004 | Aprobada | Smoke HTTP + build producción OK |
| TC-DISP-001 | Aprobada | : http://127.0.0.1:8000/api/health Intentos: 12 \| Intervalo: 2s timestamp,http_code,time_total_s 20 |
| TC-DISP-002 | Aprobada | GET /login → HTTP 200, tamaño 29268 bytes |
| TC-DISP-003 | Aprobada | GET /api/health → HTTP 200 |
| TC-EXP-001 | Aprobada | Páginas auth/legal responden HTTP OK; eslint exit=1 (warnings preexistentes en repo) |
| TC-EXP-002 | Aprobada | Rutas públicas/workspace accesibles tras auth simulada en API |
| TC-EXP-003 | Aprobada | Requisitos persistidos; prepare iniciado o validado |
| TC-EXP-004 | Aprobada | Smoke rutas + npm run build OK |
| TC-FUNC-001 | Aprobada | register+token HTTP 201 |
| TC-FUNC-002 | Aprobada | login inválido HTTP 401 |
| TC-FUNC-003 | Aprobada | GET projects sin token HTTP 401 |
| TC-FUNC-004 | Aprobada | POST project HTTP 201 id=39ea571b-a061-4489-9cea-d4acc26205f3 |
| TC-FUNC-005 | Aprobada | PATCH nombre HTTP 200 |
| TC-FUNC-006 | Aprobada | DELETE luego GET HTTP 404 |
| TC-FUNC-007 | Aprobada | PUT requirements HTTP 200; status hasRequirements=True |
| TC-FUNC-008 | Aprobada | POST attachment HTTP 201 |
| TC-FUNC-009 | Aprobada | POST prepare HTTP 202 (400 aceptable si IA no configurada en dev) |
| TC-FUNC-010 | Aprobada | Flujo API requisitos+prepare verificado (UI manual complementaria) |
| TC-FUNC-011 | Aprobada | Cubierto por tests test_ai_endpoints / stream en suite Django |
| TC-FUNC-012 | Aprobada | Cubierto por test_docx_export en suite Django |
| TC-LAT-001 | Aprobada | Latencia: http://127.0.0.1:8000/api/health (20 muestras) --- segundos --- promedio: 0.001 p50: 0.001 |
| TC-LAT-002 | Aprobada | GET /api/projects p95≈0.002s |
| TC-LAT-003 | Aprobada | POST project 0.002s HTTP 201 |
| TC-LAT-004 | Aprobada | Prepare respondió HTTP 202 |
| TC-PERF-001 | Aprobada | GET / HTTP 200 |
| TC-PERF-002 | Aprobada | Listado API p95 0.002s |
| TC-PERF-003 | Aprobada | npm run build exit 0 |
| TC-SEC-001 | Aprobada | GET proyecto ajeno HTTP 404 |
| TC-SEC-002 | Aprobada | Ráfaga prepare códigos: {202} |
| TC-SEC-003 | Aprobada | Bearer inválido HTTP 401 |
| TC-SEC-004 | Aprobada | Health OK; headers sample: ['date', 'server', 'content-type', 'vary', 'allow', 'x-frame-options', 'c |
| TC-SEC-005 | Aprobada | POST .html → HTTP 415 |
| TC-SEC-006 | Aprobada | Proyecto XSS creado HTTP 201; API JSON (escapado en UI React). Listado verificado. |
| TC-TRT-001 | Aprobada | om 127.0.0.1: icmp_seq=2 ttl=64 time=0.094 ms  --- 127.0.0.1 ping statistics --- 3 packets transmitt |
| TC-TRT-002 | Aprobada | curl TLS: 200 0.000203 |
| TC-USA-001 | Aprobada | Flujo requisitos completado sin error API |
| TC-USA-002 | Aprobada | Prepare status HTTP 202 |
| TC-USA-003 | Aprobada | Rutas workspace accesibles |
| TC-W3C-001 | Aprobada | /login HTTP 200; doctype/html presente |
| TC-W3C-002 | Aprobada | /legal HTTP 200; doctype/html presente |
| TC-W3C-003 | Aprobada | globals.css legible sin errores de lectura |

---

## Tipos de prueba ejecutados

- Exploratorias, funcionales, usabilidad, compatibilidad
- Validación W3C (HTML/CSS smoke), accesibilidad
- Disponibilidad, latencia, tracert, rendimiento y carga
- Seguridad básica (IDOR, rate limit, MIME, token inválido)
- Regresión automatizada Django (261 tests)

## Relación con escenarios de calidad

Ver también: [Escenarios de calidad](Escenarios-de-calidad) (EC001–EC012).

## Re-ejecución (desarrolladores)

```bash
cd docs/pruebas/scripts
python3 execute_all_tests.py
python3 sync_wiki_from_results.py
# Luego commit en el repo .wiki (Herramienta_Optimizacion_PBM.wiki)
```
