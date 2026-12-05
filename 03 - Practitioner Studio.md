# Guía práctica de Practitioner Studio en HCL Digital Experience

Esta guía presenta de forma estructurada qué es **Practitioner Studio** en **HCL Digital Experience (DX)**, cómo se organiza su interfaz, cómo opera el control de acceso según el rol del usuario y qué herramientas principales centraliza para la gestión de contenidos, activos digitales y administración de la plataforma.

---

## Índice

1. [¿Qué es Practitioner Studio?](#1-qué-es-practitioner-studio)
2. [Estructura de la interfaz](#2-estructura-de-la-interfaz)
3. [Extensibilidad y control de acceso por rol](#3-extensibilidad-y-control-de-acceso-por-rol)
4. [Herramientas principales desde Practitioner Studio](#4-herramientas-principales-desde-practitioner-studio)
5. [Resumen comparativo de vistas](#5-resumen-comparativo-de-vistas)

---

## 1. ¿Qué es Practitioner Studio?

**Practitioner Studio** es la página de inicio (*landing page*) y el entorno de **back-office** unificado de **HCL Digital Experience (DX)**. Proporciona una interfaz moderna y centralizada para gestionar todo el contenido, administrar sitios y ejecutar las distintas tareas operativas y técnicas de la plataforma.

Sus características clave son:

- **Enfoque multiperfil**: sirve como punto de trabajo tanto para **usuarios de negocio** como para **desarrolladores** y **administradores**.
- **Acceso rápido por objetivos**: agrupa las funciones y tareas en secciones individuales y tarjetas de acceso directo para facilitar la operativa diaria.
- **Extensible y con acceso controlado**: permite ampliar sus opciones y restringir el acceso tanto a **Practitioner Studio** en su conjunto como a cada una de sus tarjetas de forma individual, adaptándose al rol de cada usuario.

---

## 2. Estructura de la interfaz

En una vista completa (como la de un administrador, por ejemplo *Harry Pappus*), la interfaz se divide en cuatro zonas principales:

### Barra superior
- Indicador del entorno/sitio (*Published Site*).
- Accesos rápidos superiores, selector de idioma (ej. *English*) e información de la plataforma.

### Panel de navegación lateral izquierdo
- Cabecera con el usuario autenticado, búsqueda y controles de menú.
- Enlaces principales de navegación:
  - **Home**
  - **Sites**
  - **Web Content**
  - **Digital Assets**
  - **Site Templates**
  - **Themes**
  - **Personalization**
  - **Administration**
- Enlaces de soporte en la parte inferior: **Help Center** y **Support**.

### Cabecera de bienvenida y sección *What's New*
- Banner superior de bienvenida con accesos introductorios (*Watch the Demo*, *Get Started*).
- En la zona inferior, la sección **What's New** muestra novedades y recursos recientes de la plataforma.

### Cuadrícula de tarjetas (*Practitioner Studio*)
Reúne las tarjetas de acceso rápido a las herramientas de DX. Para un perfil administrador completo incluye:

| Categoría funcional | Tarjetas disponibles |
| :--- | :--- |
| **Contenido y activos** | *Web Content*, *Digital Assets* |
| **Sitios y experiencia** | *Site Templates*, *Themes*, *Personalization* |
| **Aplicaciones y búsqueda** | *Applications*, *Search* |
| **Seguridad y sistema** | *Security*, *Tracing*, *Settings* |

---

## 3. Extensibilidad y control de acceso por rol

Uno de los pilares de **Practitioner Studio** es que cada usuario visualiza únicamente las herramientas que necesita y para las que tiene permisos.

### Ejemplo: Perfil Administrador vs. Usuario de Negocio (Marketing)

- **Administrador** (ej. *Harry Pappus*): dispone de todas las herramientas para administrar integralmente la experiencia digital, incluyendo configuración técnica y administración (*Site Templates*, *Themes*, *Applications*, *Security*, *Tracing*, *Settings*, etc.).
- **Usuario de Negocio / Representante de Marketing** (ej. *Sara Botello*): la interfaz se simplifica automáticamente y restringe los menús administrativos:
  - En el **menú lateral** conserva únicamente: *Home*, *Sites*, *Web Content*, *Digital Assets*, *Personalization*, junto con *Help Center* y *Support*.
  - En las **tarjetas de Practitioner Studio** solo tiene acceso a: **Web Content**, **Digital Assets**, **Personalization** y **Search**.

De esta manera se evita la sobrecarga visual para perfiles no técnicos y se garantiza la gobernanza y seguridad de la plataforma.

---

## 4. Herramientas principales desde Practitioner Studio

Como puerta de entrada al ecosistema de gestión de DX, **Practitioner Studio** conecta directamente con herramientas especializadas. Para los usuarios de negocio destacan especialmente las dos primeras:

### Web Content / Content Composer
Al acceder a la tarjeta **Web Content**, se abre **Content Composer** para crear, editar y publicar contenido estructurado (por ejemplo, elementos promocionales como *DX Promotion*):

- **Modo de edición (*Edit Mode*)**: edición de los campos definidos en la plantilla (*Elements*), tales como:
  - Campos de texto corto (ej. *Product ID (Short Text)*).
  - Imágenes integradas con **HCL DAM** (ej. *Promotion Banner (Image)*) y sus distintas adaptaciones (*Renditions*: *Source*, *Desktop*, *Tablet*, *Smartphone*).
  - Archivos adjuntos (ej. *Brochure (File)* en formato PDF).
  - Texto enriquecido (*Body (Rich Text)*).
- **Panel de gestión lateral**: acceso a **Properties** (propiedades), **Workflow** (flujo de trabajo, estado de publicación, etapa actual/siguiente, fecha de publicación y expiración), **Versions** (versionado) y **Comments** (comentarios).

### Digital Assets
Al acceder a la tarjeta **Digital Assets**, se entra al gestor de activos digitales (**HCL Digital Asset Management**):

- Organización mediante colecciones (ej. *Collections / DX Promotions*) con opción **Create Collection**.
- Carga directa de nuevos archivos (**Upload**) y herramientas de búsqueda y filtrado por tipo o fecha.
- Visualización y gestión centralizada de activos multimedia (*Media assets*) como imágenes (`.png`), vídeos y documentos (`.pdf`), listos para reutilizarse en *Content Composer* y en las páginas del sitio.

### Otras herramientas integradas
Según los permisos asignados al perfil, desde **Practitioner Studio** también se accede a:
- **Site Templates**: gestión de plantillas de sitios y secciones.
- **Personalization**: definición de reglas y experiencias personalizadas para distintas audiencias.
- **Themes**: gestión de temas visuales.
- **Applications**, **Security**, **Search**, **Tracing** y **Settings**: administración de aplicaciones, seguridad, motor de búsqueda, trazas de diagnóstico y configuración general.

---

## 5. Resumen comparativo de vistas

| Aspecto | Vista Administrador | Vista Usuario de Negocio (Marketing) |
| :--- | :--- | :--- |
| **Propósito** | Administración integral y configuración técnica/funcional de DX | Creación, edición y búsqueda de contenido, activos y personalización |
| **Menú lateral** | Completo (*Home*, *Sites*, *Web Content*, *Digital Assets*, *Site Templates*, *Themes*, *Personalization*, *Administration*, *Help Center*, *Support*) | Acotado (*Home*, *Sites*, *Web Content*, *Digital Assets*, *Personalization*, *Help Center*, *Support*) |
| **Tarjetas visibles** | *Web Content*, *Digital Assets*, *Site Templates*, *Themes*, *Personalization*, *Applications*, *Security*, *Search*, *Tracing*, *Settings* | *Web Content*, *Digital Assets*, *Personalization*, *Search* |
| **Acceso a herramientas** | Todas las capacidades de gestión, seguridad, temas y diagnóstico | Enfoque en *Content Composer* (*Web Content*), *Digital Assets*, *Personalization* y *Search* |

> **Nota operativa:** **Practitioner Studio** funciona exclusivamente como punto de entrada y portal de navegación hacia las herramientas de back-office de DX; el trabajo práctico detallado se realiza dentro de cada módulo al que da acceso (comenzando por *Digital Assets* y *Web Content / Content Composer*).
