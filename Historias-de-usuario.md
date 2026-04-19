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

# Historias de Usuario - Gestión de Proyectos / Documentos

---

| **ID** | **HU009 - Creación de proyecto** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** crear un nuevo proyecto **para** comenzar a estructurar un documento según mis necesidades. |
| **Criterios de aceptación** | - El usuario debe ingresar un nombre para el proyecto. <br> - El sistema debe permitir seleccionar una plantilla asociada. <br> - El sistema debe crear el proyecto correctamente. <br> - El proyecto debe almacenarse en la base de datos. <br> - El usuario debe ser redirigido al editor del proyecto. <br> - Se debe mostrar confirmación de creación exitosa. |
| **Mockup** | N/A |

---

| **ID** | **HU010 - Edición de proyecto** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** editar un proyecto existente **para** actualizar su contenido o configuración. |
| **Criterios de aceptación** | - El usuario puede acceder a un proyecto existente. <br> - El sistema permite modificar nombre, contenido o estructura. <br> - Los cambios se guardan correctamente. <br> - Se mantiene la integridad del proyecto. <br> - Se muestra confirmación de actualización. |
| **Mockup** | N/A |

---

| **ID** | **HU011 - Eliminación de proyecto** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** eliminar un proyecto **para** organizar mis documentos y eliminar información innecesaria. |
| **Criterios de aceptación** | - El sistema debe permitir seleccionar un proyecto para eliminar. <br> - Se debe solicitar confirmación antes de eliminar. <br> - El proyecto se elimina permanentemente. <br> - El sistema actualiza la lista de proyectos. <br> - Se muestra mensaje de confirmación. |
| **Mockup** | N/A |

---

| **ID** | **HU012 - Visualización de proyectos** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** visualizar mis proyectos **para** acceder rápidamente a ellos y gestionarlos. |
| **Criterios de aceptación** | - El sistema muestra una lista de proyectos del usuario. <br> - Cada proyecto muestra información básica (nombre, fecha, estado). <br> - El usuario puede acceder al proyecto desde la lista. <br> - La lista se actualiza automáticamente al crear o eliminar proyectos. |
| **Mockup** | N/A |

---

| **ID** | **HU013 - Organización por categorías o etiquetas** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** organizar mis proyectos por categorías o etiquetas **para** facilitar su gestión y búsqueda. |
| **Criterios de aceptación** | - El usuario puede asignar categorías o etiquetas a un proyecto. <br> - El sistema permite crear nuevas categorías o etiquetas. <br> - Los proyectos se agrupan según su categoría. <br> - La organización se mantiene al recargar el sistema. |
| **Mockup** | N/A |

---

| **ID** | **HU014 - Filtrado de proyectos** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** filtrar mis proyectos por categoría o etiqueta **para** encontrar información rápidamente. |
| **Criterios de aceptación** | - El sistema permite seleccionar una categoría o etiqueta. <br> - Solo se muestran los proyectos relacionados. <br> - El usuario puede eliminar el filtro fácilmente. |
| **Mockup** | N/A |

---

| **ID** | **HU015 - Búsqueda de proyectos** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** buscar proyectos por nombre **para** acceder rápidamente a uno específico. |
| **Criterios de aceptación** | - El sistema incluye un campo de búsqueda. <br> - La búsqueda se realiza por nombre del proyecto. <br> - Los resultados se muestran en tiempo real o tras confirmar la búsqueda. |
| **Mockup** | N/A |

---

| **ID** | **HU016 - Visualización de estado del proyecto** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** ver el estado de mis proyectos **para** conocer su nivel de avance. |
| **Criterios de aceptación** | - Cada proyecto muestra un estado (en progreso, completo, etc.). <br> - El estado se actualiza según el avance del documento. <br> - El usuario puede identificar fácilmente proyectos incompletos. |
| **Mockup** | N/A |

---

# Historias de Usuario - Sistema de Plantillas Dinámicas

---

| **ID** | **HU017 - Selección de plantilla** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** seleccionar una plantilla para mi proyecto **para** estructurar el documento según los lineamientos requeridos. |
| **Criterios de aceptación** | - El sistema debe mostrar una lista de plantillas disponibles. <br> - Cada plantilla debe incluir una descripción de su estructura. <br> - El usuario puede seleccionar una plantilla antes o durante la creación del proyecto. <br> - Al seleccionar una plantilla, el sistema debe asociarla al proyecto. |
| **Mockup** | N/A |

---

| **ID** | **HU018 - Creación de plantillas personalizadas** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** crear plantillas personalizadas **para** adaptar la estructura del documento a necesidades específicas. |
| **Criterios de aceptación** | - El usuario puede definir el nombre de la plantilla. <br> - El usuario puede agregar, eliminar y organizar secciones. <br> - Cada sección puede tener un título y descripción. <br> - El sistema guarda la plantilla correctamente. <br> - La plantilla queda disponible para futuros proyectos. |
| **Mockup** | N/A |

---

| **ID** | **HU019 - Edición de plantillas** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** editar una plantilla existente **para** ajustarla a nuevos requerimientos. |
| **Criterios de aceptación** | - El usuario puede modificar nombre y estructura de la plantilla. <br> - Se pueden agregar, eliminar o reorganizar secciones. <br> - Los cambios se guardan correctamente. <br> - La plantilla actualizada se refleja en nuevos proyectos. |
| **Mockup** | N/A |

---

| **ID** | **HU020 - Eliminación de plantillas** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** eliminar una plantilla **para** mantener organizada la lista de plantillas disponibles. |
| **Criterios de aceptación** | - El sistema permite seleccionar una plantilla para eliminar. <br> - Se solicita confirmación antes de eliminar. <br> - La plantilla se elimina del sistema. <br> - No se eliminan proyectos que ya usan esa plantilla. |
| **Mockup** | N/A |

---

| **ID** | **HU021 - Adaptación automática de estructura** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** que el sistema adapte automáticamente la estructura del documento según la plantilla seleccionada **para** facilitar la organización del contenido. |
| **Criterios de aceptación** | - Al seleccionar una plantilla, el sistema genera automáticamente las secciones del documento. <br> - Las secciones se crean en el orden definido por la plantilla. <br> - El usuario puede visualizar la estructura generada. <br> - La estructura se mantiene consistente durante la edición del proyecto. |
| **Mockup** | N/A |

---

| **ID** | **HU022 - Parametrización de secciones** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** configurar parámetros en las secciones de una plantilla **para** cumplir requisitos específicos de diferentes proyectos. |
| **Criterios de aceptación** | - El usuario puede definir si una sección es obligatoria u opcional. <br> - El usuario puede establecer límites de contenido (mínimo/máximo). <br> - El sistema valida el cumplimiento de estos parámetros. <br> - Se muestran alertas si no se cumplen los requisitos. |
| **Mockup** | N/A |

---

| **ID** | **HU023 - Reutilización de plantillas** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** reutilizar plantillas existentes **para** ahorrar tiempo en la creación de nuevos proyectos. |
| **Criterios de aceptación** | - El usuario puede seleccionar una plantilla ya creada. <br> - La plantilla se aplica automáticamente al nuevo proyecto. <br> - Se mantiene la estructura definida sin necesidad de recrearla. |
| **Mockup** | N/A |

---

| **ID** | **HU024 - Validación de estructura según plantilla** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** que el sistema valide la estructura del documento según la plantilla **para** asegurar que cumplo los lineamientos requeridos. |
| **Criterios de aceptación** | - El sistema verifica que todas las secciones obligatorias estén presentes. <br> - Se identifican secciones incompletas o vacías. <br> - Se muestran alertas visuales al usuario. <br> - El sistema impide finalizar el documento si no cumple requisitos mínimos. |
| **Mockup** | N/A |

---

# Historias de Usuario - Editor Estructurado de Documentos

---

| **ID** | **HU025 - Creación de apartados** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** crear apartados dentro del documento **para** organizar la información de manera estructurada. |
| **Criterios de aceptación** | - El usuario puede agregar nuevos apartados dentro del documento. <br> - Cada apartado debe tener un título. <br> - Los apartados se integran dentro de la estructura del proyecto. <br> - El sistema respeta la plantilla asociada al proyecto. |
| **Mockup** | N/A |

---

| **ID** | **HU026 - Edición de contenido por secciones** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** editar el contenido de cada sección **para** desarrollar mi documento de forma organizada. |
| **Criterios de aceptación** | - El usuario puede escribir y modificar contenido dentro de cada sección. <br> - El sistema permite edición continua del texto. <br> - Los cambios se reflejan inmediatamente en la interfaz. <br> - El contenido se guarda correctamente. |
| **Mockup** | N/A |

---

| **ID** | **HU027 - Reordenamiento de secciones** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** reorganizar el orden de las secciones **para** adaptar el documento a necesidades específicas. |
| **Criterios de aceptación** | - El usuario puede mover secciones dentro del documento. <br> - El sistema permite reordenamiento mediante interacción (drag & drop o controles). <br> - El nuevo orden se guarda correctamente. <br> - Se respeta la lógica de la plantilla si existen restricciones. |
| **Mockup** | N/A |

---

| **ID** | **HU028 - Validación de estructura del documento** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** que el sistema valide la estructura del documento **para** asegurar que cumple con los requisitos definidos. |
| **Criterios de aceptación** | - El sistema verifica que las secciones obligatorias estén completas. <br> - Se identifican apartados vacíos o incompletos. <br> - Se muestran alertas o indicadores visuales. <br> - Se impide finalizar el documento si no cumple condiciones mínimas. |
| **Mockup** | N/A |

---

| **ID** | **HU029 - Guardado automático del progreso** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** que el sistema guarde automáticamente mi progreso **para** evitar la pérdida de información. |
| **Criterios de aceptación** | - El sistema guarda los cambios automáticamente en intervalos de tiempo. <br> - También se guarda al realizar cambios importantes. <br> - El usuario no pierde información ante fallos o cierres inesperados. <br> - Se muestra un indicador de guardado exitoso. |
| **Mockup** | N/A |

---

| **ID** | **HU030 - Historial de cambios** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** visualizar el historial de cambios del documento **para** revisar o recuperar versiones anteriores. |
| **Criterios de aceptación** | - El sistema registra cambios realizados en el documento. <br> - El usuario puede visualizar versiones anteriores. <br> - El usuario puede restaurar una versión previa. |
| **Mockup** | N/A |

---

| **ID** | **HU031 - Indicadores de progreso por sección** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** visualizar el progreso de cada sección **para** conocer qué partes del documento están completas. |
| **Criterios de aceptación** | - Cada sección muestra un estado (completa, incompleta, en progreso). <br> - El sistema calcula el progreso según contenido ingresado. <br> - Se muestran indicadores visuales claros. |
| **Mockup** | N/A |

---
# Historias de Usuario - Seguimiento del Progreso

---

| **ID** | **HU032 - Visualización del progreso general** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** visualizar el progreso general de redacción de mi documento **para** conocer el nivel de avance del proyecto. |
| **Criterios de aceptación** | - El sistema debe mostrar un porcentaje global de progreso del documento. <br> - El progreso se calcula con base en las secciones completadas. <br> - El usuario puede visualizar este indicador en el dashboard del proyecto. <br> - El progreso se actualiza automáticamente. |
| **Mockup** | N/A |

---

| **ID** | **HU033 - Indicadores de completitud por sección** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** ver el estado de cada sección del documento **para** identificar cuáles están completas o pendientes. |
| **Criterios de aceptación** | - Cada sección debe mostrar un estado (completa, en progreso, incompleta). <br> - Los indicadores deben ser visibles dentro del panel de seguimiento. <br> - El estado se actualiza automáticamente según el contenido. |
| **Mockup** | N/A |

---

| **ID** | **HU034 - Alertas de secciones incompletas** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** recibir alertas sobre secciones incompletas **para** asegurar que mi documento cumple con todos los requisitos. |
| **Criterios de aceptación** | - El sistema detecta secciones vacías o incompletas. <br> - Se generan alertas visuales claras. <br> - El usuario puede acceder directamente a la sección desde la alerta. <br> - Las alertas se actualizan en tiempo real. |
| **Mockup** | N/A |

---

| **ID** | **HU035 - Historial de cambios del documento** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** visualizar el historial de cambios del documento **para** hacer seguimiento a las modificaciones realizadas. |
| **Criterios de aceptación** | - El sistema registra cambios realizados en el documento. <br> - El historial muestra fecha y tipo de cambio. <br> - El usuario puede visualizar versiones anteriores. <br> - El usuario puede restaurar versiones previas si lo desea. |
| **Mockup** | N/A |

---

| **ID** | **HU036 - Panel de seguimiento del proyecto** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** un panel de seguimiento centralizado **para** visualizar el estado general de mi proyecto de forma clara. |
| **Criterios de aceptación** | - El sistema muestra progreso global del documento. <br> - Se listan las secciones con su estado. <br> - Se visualizan alertas activas. <br> - El panel permite acceso rápido a cada sección. |
| **Mockup** | N/A |

---
# Historias de Usuario - Asistencia con Inteligencia Artificial

---

| **ID** | **HU037 - Análisis estructural del documento** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** que el sistema analice la estructura de mi documento **para** verificar que cumple con la organización definida en la plantilla. |
| **Criterios de aceptación** | - El sistema analiza la estructura del documento según la plantilla seleccionada. <br> - Se identifican secciones faltantes o mal estructuradas. <br> - Se muestran resultados del análisis de forma clara. <br> - El análisis no modifica automáticamente el contenido del usuario. |
| **Mockup** | N/A |

---

| **ID** | **HU038 - Sugerencias de coherencia** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** recibir sugerencias de mejora en la coherencia del contenido **para** mejorar la calidad de mi documento. |
| **Criterios de aceptación** | - El sistema analiza el contenido textual de las secciones. <br> - Se generan sugerencias sobre coherencia y redacción. <br> - Las sugerencias se presentan como recomendaciones, no como cambios automáticos. <br> - El usuario decide si aplicar o ignorar las sugerencias. |
| **Mockup** | N/A |

---

| **ID** | **HU039 - Validación de cumplimiento de lineamientos** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** que el sistema valide si mi documento cumple con los lineamientos definidos **para** asegurar que puedo presentarlo correctamente. |
| **Criterios de aceptación** | - El sistema verifica cumplimiento de requisitos definidos en la plantilla. <br> - Se identifican incumplimientos (secciones incompletas, faltantes, etc.). <br> - Se muestran alertas específicas por cada incumplimiento. <br> - El sistema no bloquea la edición, solo informa al usuario. |
| **Mockup** | N/A |

---

| **ID** | **HU040 - Recomendaciones de organización del contenido** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** recibir recomendaciones sobre la organización del contenido **para** mejorar la estructura de mi documento. |
| **Criterios de aceptación** | - El sistema analiza el orden y distribución de las secciones. <br> - Se sugieren mejoras en la organización del contenido. <br> - Las recomendaciones se presentan de forma clara y comprensible. <br> - El usuario mantiene el control total sobre los cambios. |
| **Mockup** | N/A |

---

| **ID** | **HU041 - Activación manual de asistencia IA** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** activar la asistencia de inteligencia artificial bajo demanda **para** analizar mi documento cuando lo considere necesario. |
| **Criterios de aceptación** | - El sistema ofrece un botón o acción para activar el análisis. <br> - El análisis no se ejecuta automáticamente sin intervención del usuario. <br> - El sistema muestra resultados tras la ejecución. |
| **Mockup** | N/A |

---

| **ID** | **HU042 - Visualización de resultados de IA** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** visualizar los resultados del análisis de IA de forma clara **para** entender qué debo mejorar. |
| **Criterios de aceptación** | - Los resultados se presentan en un panel estructurado. <br> - Se diferencian alertas, sugerencias y recomendaciones. <br> - El usuario puede navegar fácilmente entre resultados. <br> - Se puede acceder directamente a las secciones afectadas. |
| **Mockup** | N/A |

---
# Historias de Usuario - Exportación de Documentos

---

| **ID** | **HU043 - Exportación a PDF** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** exportar mi documento a formato PDF **para** presentarlo o compartirlo de manera formal. |
| **Criterios de aceptación** | - El sistema debe generar un archivo en formato PDF. <br> - El documento debe respetar la estructura definida en la plantilla. <br> - Se deben incluir todas las secciones completas. <br> - El archivo debe descargarse correctamente. <br> - El formato debe ser legible y organizado. |
| **Mockup** | N/A |

---

| **ID** | **HU044 - Exportación a DOCX** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** exportar mi documento a formato DOCX **para** poder editarlo externamente si es necesario. |
| **Criterios de aceptación** | - El sistema debe generar un archivo en formato DOCX. <br> - El documento debe conservar la estructura del proyecto. <br> - Se deben respetar títulos, secciones y contenido. <br> - El archivo debe descargarse correctamente. |
| **Mockup** | N/A |

---

| **ID** | **HU045 - Vista previa del documento** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** visualizar una vista previa del documento **para** revisar su formato antes de exportarlo. |
| **Criterios de aceptación** | - El sistema muestra una vista previa del documento completo. <br> - La vista previa refleja la estructura final del documento. <br> - El usuario puede navegar entre secciones. <br> - La vista previa se actualiza con los cambios recientes. |
| **Mockup** | N/A |

---

| **ID** | **HU046 - Generación de documento final estructurado** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** generar un documento final estructurado **para** asegurar que cumple con todos los requisitos antes de exportarlo. |
| **Criterios de aceptación** | - El sistema valida la estructura antes de generar el documento. <br> - Se verifica que las secciones obligatorias estén completas. <br> - Se integran todas las secciones en un solo documento coherente. <br> - Se muestra confirmación de generación exitosa. |
| **Mockup** | N/A |

---

| **ID** | **HU047 - Bloqueo de exportación por incumplimiento** |
|------|--------------------------------|
| **Descripción** | **Yo como** sistema, **quiero** restringir la exportación si el documento no cumple requisitos mínimos **para** garantizar la calidad del resultado final. |
| **Criterios de aceptación** | - El sistema detecta incumplimientos estructurales. <br> - Se impide la exportación si existen errores críticos. <br> - Se muestran mensajes indicando qué debe corregirse. |
| **Mockup** | N/A |

---

| **ID** | **HU048 - Configuración básica de exportación** |
|------|--------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** configurar opciones básicas de exportación **para** personalizar el documento final. |
| **Criterios de aceptación** | - El usuario puede seleccionar formato de exportación (PDF o DOCX). <br> - El usuario puede definir opciones básicas (títulos, orden, inclusión de secciones). <br> - El sistema aplica la configuración al documento generado. |
| **Mockup** | N/A |

---
# Historias de Usuario - Gestión Administrativa

---

| **ID** | **HU049 - Visualización de usuarios del sistema** |
|------|--------------------------------|
| **Descripción** | **Yo como** administrador, **quiero** visualizar la lista de usuarios registrados **para** gestionar el acceso al sistema. |
| **Criterios de aceptación** | - El sistema muestra una lista de usuarios registrados. <br> - Cada usuario incluye información básica (correo, estado, fecha de registro). <br> - El administrador puede buscar usuarios. <br> - La lista se actualiza en tiempo real. |
| **Mockup** | N/A |

---

| **ID** | **HU050 - Gestión de usuarios** |
|------|--------------------------------|
| **Descripción** | **Yo como** administrador, **quiero** gestionar los usuarios del sistema **para** controlar su acceso y estado dentro de la plataforma. |
| **Criterios de aceptación** | - El administrador puede activar o desactivar usuarios. <br> - El administrador puede eliminar usuarios. <br> - Se debe solicitar confirmación antes de acciones críticas. <br> - Los cambios se reflejan inmediatamente en el sistema. |
| **Mockup** | N/A |

---

| **ID** | **HU051 - Visualización de plantillas globales** |
|------|--------------------------------|
| **Descripción** | **Yo como** administrador, **quiero** visualizar las plantillas globales del sistema **para** supervisar su uso y disponibilidad. |
| **Criterios de aceptación** | - El sistema muestra una lista de plantillas globales. <br> - Cada plantilla incluye nombre y estructura básica. <br> - El administrador puede visualizar su contenido. |
| **Mockup** | N/A |

---

| **ID** | **HU052 - Creación de plantillas globales** |
|------|--------------------------------|
| **Descripción** | **Yo como** administrador, **quiero** crear plantillas globales **para** estandarizar la estructura de documentos en el sistema. |
| **Criterios de aceptación** | - El administrador puede definir nombre y estructura de la plantilla. <br> - Puede agregar y organizar secciones. <br> - La plantilla queda disponible para todos los usuarios. |
| **Mockup** | N/A |

---

| **ID** | **HU053 - Edición de plantillas globales** |
|------|--------------------------------|
| **Descripción** | **Yo como** administrador, **quiero** editar plantillas globales **para** ajustarlas a nuevos requerimientos institucionales. |
| **Criterios de aceptación** | - El administrador puede modificar estructura y contenido de la plantilla. <br> - Los cambios se guardan correctamente. <br> - Las modificaciones aplican a nuevos proyectos. |
| **Mockup** | N/A |

---

| **ID** | **HU054 - Eliminación de plantillas globales** |
|------|--------------------------------|
| **Descripción** | **Yo como** administrador, **quiero** eliminar plantillas globales **para** mantener organizado el sistema. |
| **Criterios de aceptación** | - El sistema permite seleccionar plantillas para eliminar. <br> - Se solicita confirmación antes de eliminar. <br> - No se eliminan plantillas en uso activo sin advertencia. |
| **Mockup** | N/A |

---

| **ID** | **HU055 - Visualización de estadísticas del sistema** |
|------|--------------------------------|
| **Descripción** | **Yo como** administrador, **quiero** visualizar estadísticas básicas del sistema **para** conocer el uso de la plataforma. |
| **Criterios de aceptación** | - El sistema muestra número de usuarios registrados. <br> - Se muestran proyectos creados. <br> - Se muestran plantillas utilizadas. <br> - La información se presenta de forma clara (panel o dashboard). |
| **Mockup** | N/A |

---

| **ID** | **HU056 - Panel administrativo** |
|------|--------------------------------|
| **Descripción** | **Yo como** administrador, **quiero** acceder a un panel centralizado **para** gestionar todas las funciones administrativas del sistema. |
| **Criterios de aceptación** | - El sistema proporciona acceso exclusivo al administrador. <br> - El panel integra gestión de usuarios, plantillas y estadísticas. <br> - La navegación es clara y organizada. |
| **Mockup** | N/A |

---