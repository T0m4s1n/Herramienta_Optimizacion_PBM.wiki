# Historias de Usuario - Gestión de Usuarios

---

| **ID** | **HU001 - Registro de usuario** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario nuevo, **quiero** registrarme con mi correo electrónico y contraseña **para** acceder a la plataforma y crear proyectos. |
| **Criterios de aceptación** | - El usuario debe ingresar un correo electrónico y una contraseña. <br> - El sistema debe validar el formato del correo electrónico. <br> - El sistema debe verificar que el correo no esté previamente registrado. <br> - La contraseña debe cumplir requisitos mínimos de seguridad (longitud, caracteres). <br> - El sistema debe almacenar los datos correctamente. <br> - Se debe mostrar un mensaje de registro exitoso. <br> - En caso de error, el sistema debe mostrar mensajes claros al usuario. |
| **Mockup** | N/A |

---

| **ID** | **HU002 - Inicio de sesión** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario registrado, **quiero** iniciar sesión con mi correo y contraseña **para** acceder a mi cuenta y mis proyectos. |
| **Criterios de aceptación** | - El usuario debe ingresar correo y contraseña. <br> - El sistema debe validar las credenciales ingresadas. <br> - Si las credenciales son correctas, el usuario es redirigido al dashboard. <br> - Si son incorrectas, se muestra un mensaje de error. <br> - El sistema debe crear una sesión activa. |
| **Mockup** | N/A |

---

| **ID** | **HU003 - Recuperación de contraseña** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** recuperar mi contraseña **para** acceder nuevamente a mi cuenta en caso de olvido. |
| **Criterios de aceptación** | - El usuario debe ingresar su correo electrónico. <br> - El sistema debe verificar que el correo exista. <br> - Se debe generar un enlace de recuperación con token único. <br> - El sistema debe enviar el enlace al correo del usuario. <br> - El enlace debe tener tiempo de expiración. |
| **Mockup** | N/A |

---

| **ID** | **HU004 - Gestión de contraseña** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** cambiar o restablecer mi contraseña **para** mantener o recuperar el acceso a mi cuenta de forma segura. |
| **Criterios de aceptación** | - El usuario puede acceder mediante enlace de recuperación o desde su perfil. <br> - El sistema debe solicitar una nueva contraseña. <br> - La nueva contraseña debe cumplir requisitos de seguridad. <br> - En caso de cambio desde perfil, se debe solicitar la contraseña actual. <br> - El sistema confirma el cambio exitoso. <br> - El token de recuperación se invalida después del uso. |
| **Mockup** | N/A |

---

| **ID** | **HU005 - Cierre de sesión** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** cerrar sesión **para** proteger mi cuenta cuando deje de usar la aplicación. |
| **Criterios de aceptación** | - El sistema debe ofrecer una opción visible de cerrar sesión. <br> - Al cerrar sesión, se elimina la sesión activa. <br> - El usuario es redirigido a la pantalla de inicio de sesión. |
| **Mockup** | N/A |

---

| **ID** | **HU006 - Expiración de sesión** |
|------|--------------------------------|
| **Descripción** | **Yo como** sistema, **quiero** cerrar sesiones por inactividad **para** mejorar la seguridad del usuario. |
| **Criterios de aceptación** | - El sistema detecta inactividad del usuario. <br> - Se define un tiempo máximo de inactividad. <br> - La sesión se cierra automáticamente. <br> - Se notifica al usuario cuando sea posible. |
| **Mockup** | N/A |

---

| **ID** | **HU007 - Eliminación de cuenta** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** eliminar mi cuenta **para** dejar de usar la plataforma y eliminar mis datos. |
| **Criterios de aceptación** | - El sistema debe mostrar opción de eliminar cuenta. <br> - Se debe solicitar confirmación explícita. <br> - El sistema elimina la cuenta del usuario. <br> - Se eliminan los datos asociados (proyectos). <br> - Se muestra confirmación de eliminación. |
| **Mockup** | N/A |

---

| **ID** | **HU008 - Edición de perfil** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** editar mi información personal **para** mantener mis datos actualizados. |
| **Criterios de aceptación** | - El usuario puede modificar datos personales. <br> - El sistema valida los datos ingresados. <br> - Los cambios se guardan correctamente. <br> - Se muestra mensaje de confirmación. |
| **Mockup** | N/A |

---