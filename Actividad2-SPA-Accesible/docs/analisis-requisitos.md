# Actividad 2 - Diseño de Interfaz y Modelo de Navegación para SPA Accesible

## 1. Caso de Estudio

### Sistema de Gestión Académica Accesible (SGAA)

El Sistema de Gestión Académica Accesible (SGAA) es una aplicación web SPA diseñada para permitir a estudiantes, profesores y administradores gestionar información académica de manera eficiente y accesible.

La plataforma permitirá consultar cursos, visualizar calificaciones, administrar actividades académicas y gestionar usuarios, garantizando el cumplimiento de los criterios de accesibilidad WCAG 2.2 nivel AA.

## 2. Roles de Usuario

### Estudiante con discapacidad visual

**Descripción:** Utiliza lector de pantalla para navegar.

**Necesidades:**

* Compatibilidad con lectores de pantalla.
* Navegación mediante teclado.
* Alto contraste visual.

### Profesor con limitación motriz

**Descripción:** Presenta dificultades para utilizar el mouse.

**Necesidades:**

* Navegación por teclado.
* Botones de gran tamaño.
* Formularios accesibles.

### Administrador con conexión lenta

**Descripción:** Accede desde lugares con baja velocidad de internet.

**Necesidades:**

* Carga rápida de contenido.
* Optimización de recursos.
* Información priorizada.

### Estudiante móvil

**Descripción:** Accede desde dispositivos móviles.

**Necesidades:**

* Diseño responsive.
* Formularios adaptables.
* Navegación simplificada.

## 3. Historias de Usuario

### HU1 - Consulta de Cursos

**Como** estudiante con discapacidad visual

**Quiero** consultar mis cursos matriculados

**Para** acceder fácilmente a mi información académica.

**Criterios de accesibilidad (WCAG 2.2 AA):**

* Compatible con lectores de pantalla.
* Navegación completa mediante teclado.
* Contraste mínimo de 4.5:1.

---

### HU2 - Consulta de Calificaciones

**Como** estudiante

**Quiero** visualizar mis calificaciones

**Para** conocer mi rendimiento académico.

**Criterios de accesibilidad (WCAG 2.2 AA):**

* Tablas accesibles.
* Encabezados semánticos.
* Lectura correcta mediante tecnologías asistivas.

---

### HU3 - Registro de Notas

**Como** profesor con limitación motriz

**Quiero** registrar calificaciones mediante teclado

**Para** no depender del uso del mouse.

**Criterios de accesibilidad (WCAG 2.2 AA):**

* Orden lógico de tabulación.
* Indicadores visibles de foco.
* Campos accesibles.

---

### HU4 - Creación de Actividades

**Como** profesor

**Quiero** crear actividades académicas

**Para** asignar trabajos a mis estudiantes.

**Criterios de accesibilidad (WCAG 2.2 AA):**

* Formularios correctamente etiquetados.
* Mensajes de error descriptivos.
* Compatibilidad con lectores de pantalla.

---

### HU5 - Administración de Usuarios

**Como** administrador

**Quiero** gestionar usuarios y permisos

**Para** controlar el acceso al sistema.

**Criterios de accesibilidad (WCAG 2.2 AA):**

* Botones identificables.
* Navegación mediante teclado.
* Compatibilidad con lectores de pantalla.

---

### HU6 - Consulta de Estadísticas

**Como** administrador

**Quiero** visualizar estadísticas del sistema

**Para** supervisar su funcionamiento.

**Criterios de accesibilidad (WCAG 2.2 AA):**

* Gráficos con texto alternativo.
* Información disponible en formato textual.

---

### HU7 - Acceso desde Dispositivos Móviles

**Como** estudiante móvil

**Quiero** acceder desde cualquier dispositivo

**Para** consultar mi información académica.

**Criterios de accesibilidad (WCAG 2.2 AA):**

* Diseño responsive.
* Zoom de hasta 200%.
* Contenido adaptable.

---

### HU8 - Gestión de Errores

**Como** usuario

**Quiero** recibir mensajes claros cuando ocurra un error

**Para** saber cómo solucionarlo.

**Criterios de accesibilidad (WCAG 2.2 AA):**

* Mensajes descriptivos.
* Identificación visual y textual.
* Sugerencias de corrección.

## 4. Priorización de Funcionalidades (MoSCoW)

| Funcionalidad | Prioridad |
|---------------|------------|
| Inicio de sesión | Must Have |
| Dashboard académico | Must Have |
| Consulta de cursos | Must Have |
| Consulta de notas | Must Have |
| Navegación accesible por teclado | Must Have |
| Gestión de actividades | Should Have |
| Perfil de usuario | Should Have |
| Diseño responsive | Should Have |
| Estadísticas del sistema | Could Have |
| Modo oscuro | Could Have |
| Chat interno | Won't Have |
| Videollamadas | Won't Have |