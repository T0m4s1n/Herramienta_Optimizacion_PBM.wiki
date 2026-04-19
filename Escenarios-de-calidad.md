# Escenarios de Calidad del Sistema

---

## EC001 - Seguridad (Autenticación)

| **Campo**    | **Descripción** |
|-------------|----------------|
| **ID**       | EC001 |
| **Fuente**   | Usuario |
| **Estímulo** | Intento de inicio de sesión |
| **Artefacto**| Sistema |
| **Ambiente** | Operación normal |
| **Respuesta**| Validar credenciales y autenticar usuario de forma segura |
| **Medida**   | 95% de autenticaciones exitosas en < 2 segundos |

---

## EC002 - Seguridad (Confidencialidad)

| **Campo**    | **Descripción** |
|-------------|----------------|
| **ID**       | EC002 |
| **Fuente**   | Sistema |
| **Estímulo** | Transferencia de datos |
| **Artefacto**| Sistema |
| **Ambiente** | Operación normal |
| **Respuesta**| Proteger datos mediante cifrado (HTTPS) |
| **Medida**   | 100% de comunicaciones cifradas |

---

## EC003 - Seguridad (Recuperación de acceso)

| **Campo**    | **Descripción** |
|-------------|----------------|
| **ID**       | EC003 |
| **Fuente**   | Usuario |
| **Estímulo** | Solicitud de recuperación de contraseña |
| **Artefacto**| Sistema |
| **Ambiente** | Operación normal |
| **Respuesta**| Generar y enviar enlace de recuperación con token seguro |
| **Medida**   | 100% de solicitudes generan token válido con expiración < 15 min |

---

## EC004 - Seguridad (Sesión)

| **Campo**    | **Descripción** |
|-------------|----------------|
| **ID**       | EC004 |
| **Fuente**   | Sistema |
| **Estímulo** | Inactividad del usuario |
| **Artefacto**| Sistema |
| **Ambiente** | Operación normal |
| **Respuesta**| Cerrar sesión automáticamente |
| **Medida**   | Sesión expira tras 30 minutos de inactividad |

---

## EC005 - Rendimiento (Inicio de sesión)

| **Campo**    | **Descripción** |
|-------------|----------------|
| **ID**       | EC005 |
| **Fuente**   | Usuario |
| **Estímulo** | Inicio de sesión |
| **Artefacto**| Sistema |
| **Ambiente** | Operación normal |
| **Respuesta**| Procesar autenticación rápidamente |
| **Medida**   | Tiempo de respuesta < 2 segundos |

---

## EC006 - Fiabilidad (Pruebas)

| **Campo**    | **Descripción** |
|-------------|----------------|
| **ID**       | EC006 |
| **Fuente**   | Desarrollador |
| **Estímulo** | Ejecución de pruebas |
| **Artefacto**| Código |
| **Ambiente** | Desarrollo |
| **Respuesta**| Ejecutar pruebas unitarias e integración |
| **Medida**   | Cobertura de pruebas ≥ 80% |

---

## EC007 - Disponibilidad

| **Campo**    | **Descripción** |
|-------------|----------------|
| **ID**       | EC007 |
| **Fuente**   | Usuario |
| **Estímulo** | Uso del sistema |
| **Artefacto**| Sistema |
| **Ambiente** | Operación normal |
| **Respuesta**| Mantener el sistema disponible |
| **Medida**   | Disponibilidad ≥ 99% mensual |

---

## EC008 - Rendimiento (Base de datos)

| **Campo**    | **Descripción** |
|-------------|----------------|
| **ID**       | EC008 |
| **Fuente**   | Sistema |
| **Estímulo** | Consulta a base de datos |
| **Artefacto**| Base de datos |
| **Ambiente** | Operación normal |
| **Respuesta**| Procesar consultas eficientemente |
| **Medida**   | Tiempo de respuesta promedio < 500 ms |

---

## EC009 - Observabilidad

| **Campo**    | **Descripción** |
|-------------|----------------|
| **ID**       | EC009 |
| **Fuente**   | Usuario |
| **Estímulo** | Error en el sistema |
| **Artefacto**| Sistema |
| **Ambiente** | Operación normal |
| **Respuesta**| Mostrar mensajes de error claros y registrar logs |
| **Medida**   | 100% de errores críticos registrados en logs |

---

## EC010 - Rendimiento (Uso general)

| **Campo**    | **Descripción** |
|-------------|----------------|
| **ID**       | EC010 |
| **Fuente**   | Usuario |
| **Estímulo** | Uso del sistema |
| **Artefacto**| Sistema |
| **Ambiente** | Operación normal |
| **Respuesta**| Mantener tiempos de respuesta bajos |
| **Medida**   | Latencia promedio < 2 segundos |

---

## EC011 - Compatibilidad

| **Campo**    | **Descripción** |
|-------------|----------------|
| **ID**       | EC011 |
| **Fuente**   | Desarrollador |
| **Estímulo** | Cambio de entorno o despliegue |
| **Artefacto**| Sistema |
| **Ambiente** | Migración |
| **Respuesta**| Permitir despliegue sin fallos críticos |
| **Medida**   | 0 fallos críticos en despliegue |

---

## EC012 - Usabilidad

| **Campo**    | **Descripción** |
|-------------|----------------|
| **ID**       | EC012 |
| **Fuente**   | Usuario |
| **Estímulo** | Uso del editor estructurado |
| **Artefacto**| Interfaz |
| **Ambiente** | Operación normal |
| **Respuesta**| Facilitar la interacción con el sistema |
| **Medida**   | 90% de usuarios completan tareas sin ayuda externa |

---