# 📌 Requisitos del Sistema

## 📖 4.1 Requisitos Funcionales

### 🔐 1. Gestión de usuarios
- **RF001**: Registro de usuario mediante correo electrónico  
- **RF002**: Inicio de sesión mediante correo electrónico  
- **RF003**: Recuperación de contraseña  
- **RF004**: Cierre de sesión  
- **RF005**: Eliminación de cuenta de usuario  
- **RF006**: Edición de perfil de usuario  

---

### 📁 2. Gestión de proyectos/documentos
- **RF007**: Creación de nuevo proyecto  
- **RF008**: Edición de proyecto existente  
- **RF009**: Eliminación de proyecto  
- **RF010**: Visualización de proyectos del usuario  
- **RF011**: Organización de proyectos por categorías o etiquetas  

---

### 🧩 3. Sistema de plantillas dinámicas
- **RF012**: Selección de plantilla para el proyecto  
- **RF013**: Creación de plantillas personalizadas  
- **RF014**: Edición de plantillas existentes  
- **RF015**: Adaptación automática de estructura según plantilla  
- **RF016**: Parametrización de secciones según requisitos  

---

### 📝 4. Editor estructurado de documentos
- **RF017**: Creación de apartados dentro del documento  
- **RF018**: Edición de contenido por secciones  
- **RF019**: Reordenamiento de secciones  
- **RF020**: Validación de estructura del documento  
- **RF021**: Guardado automático del progreso  

---

### 📊 5. Seguimiento del progreso
- **RF022**: Visualización del progreso de redacción  
- **RF023**: Indicadores de completitud por sección  
- **RF024**: Alertas de secciones incompletas  
- **RF025**: Historial de cambios del documento  

---

### 🤖 6. Asistencia con inteligencia artificial
- **RF026**: Análisis estructural del documento  
- **RF027**: Sugerencias de mejora en coherencia  
- **RF028**: Validación del cumplimiento de lineamientos  
- **RF029**: Recomendaciones de organización del contenido  

> ⚠️ Nota: El sistema de IA no genera contenido automáticamente, solo asiste en la revisión estructural.

---

### 📤 7. Exportación de documentos
- **RF030**: Exportación a formato PDF  
- **RF031**: Exportación a formato DOCX  
- **RF032**: Vista previa del documento  
- **RF033**: Generación de documento estructurado final  

---

### ⚙️ 8. Gestión administrativa (opcional)
- **RF034**: Gestión de usuarios  
- **RF035**: Gestión de plantillas globales  
- **RF036**: Visualización de estadísticas básicas del sistema  

---

## ⚙️ 4.2 Requisitos No Funcionales

### ⚡ Rendimiento
- **RNF001**: El sistema debe responder en menos de 2 segundos en operaciones comunes  
- **RNF002**: El guardado automático no debe interrumpir la experiencia del usuario  

---

### 🔒 Seguridad
- **RNF003**: Las contraseñas deben almacenarse cifradas  
- **RNF004**: El sistema debe implementar autenticación segura  
- **RNF005**: Los datos del usuario deben ser protegidos y privados  

---

### 💻 Usabilidad
- **RNF006**: La interfaz debe ser intuitiva y fácil de usar  
- **RNF007**: El sistema debe ser accesible desde navegadores modernos  
- **RNF008**: No debe requerir conocimientos técnicos avanzados  

---

### 📱 Compatibilidad
- **RNF009**: El sistema debe ser responsive (adaptable a diferentes dispositivos)  
- **RNF010**: Compatible con navegadores como Chrome, Edge y Firefox  

---

### 🧱 Mantenibilidad
- **RNF011**: El código debe estar estructurado por capas (presentación, lógica, datos)  
- **RNF012**: El sistema debe permitir futuras ampliaciones  

---

### 📦 Portabilidad
- **RNF013**: El sistema debe ejecutarse en entorno local para pruebas académicas  

---

### 🤖 Restricciones del sistema de IA
- **RNF014**: La IA no debe generar documentos completos automáticamente  
- **RNF015**: La IA debe operar bajo parámetros definidos por el usuario  

---

## 📏 4.3 Reglas de Negocio

- **RN001**: Un usuario solo puede acceder a sus propios proyectos  
- **RN002**: Todo proyecto debe estar asociado a una plantilla  
- **RN003**: No se puede exportar un documento sin cumplir la estructura mínima  
- **RN004**: Las plantillas definen los apartados obligatorios del documento  
- **RN005**: El sistema está orientado a asistencia, no a automatización total  

---

## 🧩 4.4 Notas del Sistema

- La aplicación será desarrollada como una herramienta web  
- No se implementará colaboración en tiempo real  
- No se integrará con plataformas externas  
- No se desplegará en producción (uso académico)  