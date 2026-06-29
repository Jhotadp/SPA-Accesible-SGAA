# Decisiones de Diseño

## Proyecto

Sistema de Gestión Académica Accesible (SGAA)

---

## 1. Barra de Navegación (Navbar)

**Principio aplicado:**

* Modularidad.

**Patrón utilizado:**

* Componente reutilizable.

**Cualidades de software:**

* Usabilidad.
* Modificabilidad.
* Consistencia.

**Justificación:**

La barra de navegación se implementó como un componente reutilizable para mantener una interfaz uniforme en todas las pantallas. Esto facilita futuras modificaciones y reduce la duplicación de elementos.

---

## 2. Menú Lateral

**Principio aplicado:**

* Separación de responsabilidades.

**Patrón utilizado:**

* Navegación persistente.

**Cualidades:**

* Usabilidad.
* Accesibilidad.

**Justificación:**

El menú lateral permite acceder rápidamente a las diferentes funcionalidades del sistema mediante una estructura de navegación constante y organizada.

---

## 3. Botón Primario

**Principio aplicado:**

* Alta cohesión.

**Patrón utilizado:**

* Componente reutilizable.

**Cualidades:**

* Consistencia.
* Modificabilidad.

**Justificación:**

Todos los botones principales utilizan el mismo diseño, color y comportamiento, garantizando una experiencia uniforme para el usuario.

---

## 4. Campos de Entrada

**Principio aplicado:**

* Abstracción.

**Patrón utilizado:**

* Componente reutilizable.

**Cualidades:**

* Accesibilidad.
* Usabilidad.

**Justificación:**

Los campos fueron diseñados con etiquetas visibles, bordes claros y tamaños adecuados para facilitar su utilización por cualquier usuario.

---

## 5. Tarjetas (Cards)

**Principio aplicado:**

* Bajo acoplamiento.

**Patrón utilizado:**

* Contenedor reutilizable.

**Cualidades:**

* Escalabilidad.
* Mantenibilidad.

**Justificación:**

Las tarjetas permiten mostrar información independiente, facilitando agregar nuevos módulos sin modificar la estructura general del sistema.

---

## Accesibilidad

Durante el diseño se aplicaron recomendaciones de WCAG 2.2 AA:

* Contraste mínimo de 4.5:1.
* Navegación mediante teclado.
* Breadcrumbs.
* Skip Links.
* Landmarks ARIA.
* Tipografía mínima de 16 px.
* Diseño responsive.
