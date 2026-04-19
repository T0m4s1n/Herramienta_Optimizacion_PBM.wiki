# Requisitos No Funcionales

---

### 1. Asegurar identidad (SEGURIDAD)
El sistema debe garantizar la identidad de los usuarios que ingresan a realizar operaciones en la plataforma.

- Se deben validar credenciales mediante autenticación segura.
- El sistema debe impedir accesos no autorizados.
- El 95% de los intentos de autenticación deben resolverse en menos de 2 segundos.

---

### 2. Confidencialidad de los datos (SEGURIDAD)
El sistema debe garantizar la confidencialidad de los datos transmitidos entre el cliente y el servidor.

- El 100% de la comunicación debe realizarse mediante HTTPS.
- Los datos sensibles no deben almacenarse ni transmitirse en texto plano.

---

### 3. Autenticación y autorización (SEGURIDAD)
El sistema debe implementar mecanismos de autenticación y control de acceso.

- Los usuarios deben autenticarse mediante correo y contraseña.
- Los accesos administrativos deben requerir autenticación reforzada.
- El sistema debe restringir funcionalidades según el rol del usuario.

---

### 4. Gestión de sesiones (SEGURIDAD)
El sistema debe gestionar las sesiones de usuario de forma segura.

- Las sesiones deben expirar automáticamente después de 30 minutos de inactividad.
- El sistema debe invalidar la sesión al cerrar sesión.
- No se deben permitir sesiones simultáneas no autorizadas.

---

### 5. Tiempo de respuesta (RENDIMIENTO)
El sistema debe responder de forma eficiente a las solicitudes de los usuarios.

- El tiempo de respuesta promedio debe ser menor a 2 segundos.
- El sistema debe mantener este rendimiento bajo carga normal.

---

### 6. Pruebas automatizadas (FIABILIDAD)
El sistema debe contar con mecanismos de validación automática del código.

- Se deben implementar pruebas unitarias y de integración.
- El sistema debe alcanzar al menos un 80% de cobertura de pruebas.

---

### 7. Disponibilidad (CONFIABILIDAD)
El sistema debe estar disponible para los usuarios la mayor parte del tiempo.

- La disponibilidad del sistema debe ser al menos del 99% mensual.
- Se deben programar mantenimientos en horarios de baja actividad.

---

### 8. Escalabilidad de la base de datos (RENDIMIENTO)
La base de datos debe soportar múltiples consultas concurrentes sin degradación significativa.

- El tiempo de respuesta de consultas debe ser menor a 500 ms en condiciones normales.
- El sistema debe soportar múltiples usuarios concurrentes.

---

### 9. Manejo de errores (OBSERVABILIDAD)
El sistema debe gestionar errores de forma clara y controlada.

- Los errores deben mostrarse con mensajes comprensibles al usuario.
- El 100% de errores críticos deben registrarse en logs.
- Los errores no deben exponer información sensible del sistema.

---

### 10. Consumo de recursos (RENDIMIENTO)
La aplicación debe optimizar el uso de recursos del sistema.

- El sistema debe evitar consumo excesivo de CPU y memoria.
- Debe mantener estabilidad durante picos de uso moderado.

---

### 11. Implementación de la plataforma (COMPATIBILIDAD)
La plataforma debe ser fácilmente desplegable en diferentes entornos.

- El sistema debe poder ejecutarse en distintos proveedores de nube.
- El despliegue no debe requerir cambios estructurales en el código.
- Debe ser compatible con navegadores modernos.

---