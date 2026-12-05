# Guía práctica de Site Manager en HCL Digital Experience

Esta guía recoge de forma estructurada los conceptos, herramientas y flujos de trabajo esenciales para administrar sitios y páginas en **HCL Digital Experience (DX)** mediante **Site Manager**, enfocándose en las actividades habituales de los usuarios de negocio.

---

## Índice

1. [Sitios y páginas en HCL Digital Experience](#1-sitios-y-páginas-en-hcl-digital-experience)
2. [Interfaz y elementos de Site Manager](#2-interfaz-y-elementos-de-site-manager)
3. [Plantillas de sitio y plantillas de página](#3-plantillas-de-sitio-y-plantillas-de-página)
4. [Creación y edición de páginas con plantillas](#4-creación-y-edición-de-páginas-con-plantillas)
5. [Diseño de página (Page Layout)](#5-diseño-de-página-page-layout)
6. [Componentes de página y aplicaciones](#6-componentes-de-página-y-aplicaciones)
7. [Estilo del sitio y de la página (Style)](#7-estilo-del-sitio-y-de-la-página-style)
8. [URLs amigables y cortas (Page Vanity URLs)](#8-urls-amigables-y-cortas-page-vanity-urls)
9. [Caso práctico de laboratorio: Escenario Woodburn Studio](#9-caso-práctico-de-laboratorio-escenario-woodburn-studio)

---

## 1. Sitios y páginas en HCL Digital Experience

La plataforma **HCL Digital Experience (DX)** permite alojar y gestionar múltiples sitios web dentro de una misma instancia. Cada sitio opera de manera independiente y cuenta con sus propias características adaptadas a su propósito:

- **Seguridad y control de acceso** propios.
- **Apariencia visual (*look and feel*)** diferenciada.
- **Contenido y estructura de páginas** específicos.

En un mismo entorno DX pueden coexistir sitios como *Demo Home*, *Woodburn Studio*, *Practitioner Studio*, *Woodburn Bank*, *Woodburn Healthcare*, *Woodburn Stores* o *Rainbow*. Dentro de cada sitio se organiza un conjunto de páginas (por ejemplo, la página principal *Home* de *Woodburn Studio* junto con sus secciones de exposiciones, productos, proyectos, blog, contacto, etc.), a las cuales es posible acceder desde distintas vistas o mediante el selector de sitios de la barra superior.

**Site Manager** es la herramienta central que facilita administrar tanto los distintos sitios alojados en DX como la jerarquía completa de páginas dentro de cada sitio.

---

## 2. Interfaz y elementos de Site Manager

Al activar el modo de edición desde la barra superior del sitio, **Site Manager** permite gestionar la estructura y propiedades de cada página en modo **WYSIWYG (*What You See Is What You Get*)**, viendo directamente sobre la página los cambios que se realizan.

### Componentes principales de la interfaz

| Elemento | Descripción |
| :--- | :--- |
| **Site Toolbar** | Barra superior del sitio desde la cual se abre o contrae el panel lateral, se visualiza el estado (*Published Site*) y se accede a controles generales. |
| **Edit Mode Switch** | Interruptor (`Edit Mode: ON / OFF`) que habilita la edición directa de las páginas y despliega las opciones de gestión. |
| **Site Manager** | Panel izquierdo de navegación y administración del sitio actual. |
| **Site** | Indicador y selector del sitio activo (por ejemplo, *Woodburn Studio*). |
| **Page Hierarchy** | Árbol jerárquico que muestra todas las páginas del sitio (ej. *Home*, *Exhibitions*, *Products*, *Projects*, *Blog*, *Contact*, *About Us*) y permite seleccionar aquella en la que se desea trabajar. |
| **Secondary Toolbar** | Barra secundaria con pestañas de configuración para la página seleccionada: **General**, **Layout**, **Style** y **Vanity URLs**. |
| **Page** | Área principal de previsualización y edición directa de la página seleccionada. |

### Opciones de la pestaña *General*

Al seleccionar una página en la jerarquía y abrir la pestaña **General**, se muestran sus metadatos y propiedades básicas (*Basic*, *Details*, *Drafts*):

- **Status / Updated**: Estado de publicación (*Published*) y fecha de última actualización.
- **Location**: Ubicación en la jerarquía de contenido (ej. `Content Root > Woodburn Studio`).
- **Page URL**: Ruta completa de la página (ej. `/wps/myportal/woodburnstudio/home`).
- **Vanity URL**: URL corta asociada (si existe).
- **Associated content**: Contenido vinculado a la página.
- **Edit Page Properties**: Acceso directo a la edición de las propiedades de la página.

---

## 3. Plantillas de sitio y plantillas de página

Para acelerar la creación de nuevas páginas y sitios manteniendo la coherencia visual y funcional, DX distingue entre plantillas de página y plantillas de sitio.

### Plantillas de página (*Page Templates*)

Una **Page Template** ayuda al usuario de negocio a construir páginas nuevas con mayor rapidez. Define de antemano cómo se verá la página en el momento de su creación, incluyendo ajustes predeterminados para:

- Diseño (*layout*).
- Estilo (*style*).
- Componentes de página ya desplegados.

Entre las plantillas base disponibles se encuentran opciones como *Basic (Portal 8.5 theme)*, *Basic (inherit theme)*, *Label*, *Articles*, *Content* o *Landing Page*, además de plantillas corporativas personalizadas (como *Feature Story*).

### Plantillas de sitio y *Site Builder*

Cuando se necesita crear múltiples sitios o secciones con una estructura muy similar, se utiliza **Site Builder**, que permite gestionar **Site Templates** (plantillas de sitio completo) y **Section Templates** (plantillas de sección).

El flujo en *Site Builder* incluye:

1. Seleccionar una plantilla de sitio (o crear/importar una nueva mediante *Create Site Template*, *Create Section Template* o *Import Template*) y pulsar **Launch Site Wizard**.
2. Especificar el nombre del sitio y su URL.
3. Indicar qué páginas se incluirán y, si es necesario, reconfigurarlas.
4. Definir permisos de acceso y estilo visual.
5. Supervisar el progreso en el panel **Creation Status** (*Failed*, *In Progress*, *Completed*), tras lo cual el sitio queda listo para personalizarse.

---

## 4. Creación y edición de páginas con plantillas

Al crear una página nueva a partir de una plantilla predefinida, **los componentes de página asociados se copian y vinculan automáticamente** a la nueva página.

### Pasos para crear una página

1. En el árbol de **Site Manager**, abrir el menú contextual de la página de referencia y elegir si se creará al mismo nivel (**Create Sibling Page...**) o como subpágina (**Create Child Page...**).
   > *Nota:* Desde este menú contextual también es posible realizar otras acciones como *Copy Page*, *Paste Reference to Page*, *Paste as Child*, *Open Content Explorer...*, *Rename Page...* o *Open Page Settings*.
2. En el panel **Create Page**, completar:
   - **Page title**: Título visible de la página (ej. `Stretching Out`).
   - **Friendly URL name**: Segmento de URL amigable (ej. `stretching-out`, generando `/woodburnstudio/stretching-out`).
3. En la sección **Templates**, buscar y elegir la plantilla deseada (por ejemplo, *Feature Story*, con opciones de *Preview* y *Show Details*) y confirmar la creación.

### Edición WYSIWYG asistida y control de TI

Una vez creada la página, se edita directamente en modo **WYSIWYG**:

- Es posible modificar todos los contenidos y aplicaciones incluidos en ella.
- Para simplificar el trabajo del usuario de negocio, las plantillas pueden incluir **contenido o configuración por defecto acompañada de instrucciones integradas** (marcadores de título, dimensiones recomendadas de imagen como `700x300`, indicaciones de plantilla de autoría, botones de acción como *Create a Product*, etc.).
- Mientras los usuarios de negocio actualizan el contenido con agilidad, el equipo de **TI mantiene el control total** sobre quién puede hacer qué, dónde y cuándo mediante permisos.

---

## 5. Diseño de página (*Page Layout*)

El diseño estructural de la página se define inicialmente al crearla, pero puede modificarse en cualquier momento desde la pestaña **Layout** de la barra secundaria.

### Diseños predefinidos y diseño *responsive*

- Se puede elegir entre una lista de diseños preparados por los diseñadores (por ejemplo: *1 Column*, *2 Column Left*, *2 Column Right*, *Top Column 2 Column Unequal*, etc.).
- Cada diseño incluye una **previsualización por dispositivo** (escritorio, tableta y teléfono móvil).
- Los diseños son **web responsive**: por ejemplo, en un diseño *2 Column Left*, el contenido situado en la columna izquierda en escritorio se reorganiza automáticamente en la parte superior al visualizarse en un *smartphone*.

### Diseño personalizable (*Customizable Layout*)

Si ninguno de los diseños fijos cubre las necesidades concretas de la página, se puede seleccionar **Customizable Layout**, que abre el editor visual de diseño (*Custom Layout*) para:

- Añadir o eliminar filas y columnas dentro de los contenedores (`Container 1.1`, etc.).
- Adaptar la disposición a los diferentes dispositivos.
- Guardar los cambios en la página (**Save Page**), restablecer (**Reset**), finalizar (**Done**) o almacenar la nueva estructura como plantilla reutilizable (**Save As Layout Template**).

---

## 6. Componentes de página y aplicaciones

Sobre los contenedores de una página se pueden incorporar uno o varios **Page Components** y **Applications** desde sus respectivas pestañas en el panel de edición.

### Page Components

- Son *portlets* basados en **Web Content** que encapsulan contenido, aplicaciones o combinaciones de ambos.
- Se construyen utilizando tecnologías web estándar (**HTML**, **JavaScript** y **CSS**) y se apoyan en la configuración del *portlet* **Web Content Viewer**.
- Pueden incluir contenido gestionado directamente en DX o proveniente de aplicaciones externas, y admiten **seguridad y personalización** por componente.
- En el catálogo se organizan en categorías como *Business Applications*, *Content*, *List*, *System Applications*, *Web Content*, *Designer Cards*, *Script Applications*, *Sametime*, *Domino Applications*, *Leap Applications*, *Social Content*, *Volt MX Applications*, *Blogs and Wikis* y *Commerce*.

### Applications

- Son *portlets* basados en **Java** (en el contexto de DX, un *portlet* es una aplicación dentro de una página web que ejecuta una función específica, como mostrar información o solicitar entrada de datos).
- Se pueden añadir, configurar, segmentar (*target*), eliminar o mover libremente por la página.
- Soportan **comunicación entre componentes**: por ejemplo, un componente permite seleccionar un producto de un listado y otro componente recibe esa selección para recuperar y mostrar los detalles de dicho producto.

### Cómo añadir y organizar componentes

1. Seleccionar el elemento deseado en la pestaña **Page Components** (ej. *Web Content > Rich Text*, *Article*, *List of Articles*, *Image*) o **Applications** (ej. *Analytics Tag Portlet*, *Breadcrumb Trail Navigation*, *Directory Search*, *Image*, etc.).
2. **Arrastrar y soltar (*Drag & Drop*)** el componente sobre uno de los marcadores de posición (*placeholders*) de la página, que se resaltan en color **verde** al pasar sobre ellos.
3. Moverlos de ubicación dentro de la página, actualizarlos o reconfigurarlos según sea necesario.

---

## 7. Estilo del sitio y de la página (*Style*)

Desde la pestaña **Style** de la barra secundaria es posible cambiar de forma inmediata el aspecto visual (*look and feel*) tanto del sitio completo como de una página individual.

- Los estilos disponibles (como *Default*, *Red*, *Orange*, *Gold*, *Green*, *Blue*, *Purple*, *Black* o *White*) son preparados previamente por el equipo de TI para garantizar la coherencia de marca y facilitar su selección con un clic por parte del usuario de negocio.

---

## 8. URLs amigables y cortas (*Page Vanity URLs*)

La pestaña **Vanity URLs** permite crear y administrar URLs cortas y multilingües para cualquier página, lo cual resulta especialmente útil en campañas de marketing, materiales impresos o boletines (*newsletters*).

Por ejemplo, en lugar de compartir una ruta larga como:
`hcl.com/woodburnstudio/products/product 04`

se pueden definir URLs cortas adaptadas a cada idioma:
- `hcl.com/product04` (inglés / idioma por defecto)
- `hcl.com/produit04` (francés)
- `hcl.com/producto04` (español)

### Parámetros de configuración (*Add Vanity URL*)

Al añadir una nueva Vanity URL para una página (por ejemplo, *Products*):

- **Vanity URL Name**: Nombre corto de la ruta (ej. `producto04`, accesible bajo `/wps/vanityurl/...`).
- **Content Language**: Idioma de contenido asociado (ej. `Spanish [ es ]`, `French`, *Site Visitor Language*).
- **Web Content**: Destino al que apuntará la URL corta:
  - *Use default content*: Usa el contenido predeterminado de la página (ej. `"Products"`).
  - *Use current content*: Usa el contenido mostrado actualmente (ej. `"Product 04"`).
  - *Use specified content*: Permite especificar otro contenido distinto.
- **Enforce authentication**: Casilla para exigir autenticación al usuario antes de mostrar el contenido.

---

## 9. Caso práctico de laboratorio: Escenario Woodburn Studio

Como cierre práctico, las capacidades de **Site Manager** se aplican en un escenario de laboratorio completo dividido en cuatro partes, con dos perfiles distintos:

### Parte 1 y 2: Perspectiva del consumidor (*Mandy Zhang*, Boston, EE. UU.)

1. **Parte 1 — Experiencias atractivas**:
   - Accediendo de forma anónima a *Woodburn Studio*, se exploran las distintas páginas gestionadas por *Site Manager* y se instala el sitio como aplicación web independiente en el navegador.
2. **Parte 2 — Experiencias personalizadas**:
   - Al iniciar sesión como Mandy, aparece la página personalizada **My Woodburn**, adaptada dinámicamente según su **perfil, rol, geolocalización e historial de navegación**.
   - Al revisar un producto en el bloque *Still Interested?* (por ejemplo, *WB Villa Executive Chair*) y detectar un error en el nombre, la usuaria envía un comentario mediante el botón **Feedback**.
   - Al ser una valoración negativa, la plataforma dispara automáticamente una alerta hacia la responsable de marketing con la página visitada y el comentario recibido.

### Parte 3 y 4: Perspectiva del usuario de negocio (*Sara Botello*, Marketing Rep, Madrid, España)

3. **Parte 3 — Gestión de contenido por usuario de negocio**:
   - Al iniciar sesión como Sara, se observa que la página *My Woodburn* muestra información diferente adaptada a su propio perfil.
   - Se investiga qué estaba viendo Mandy, se navega en *Site Manager* hacia la página pública correspondiente (*Products*) y se corrige el nombre del producto directamente sobre el contenido.
4. **Parte 4 — Creación de páginas por usuario de negocio**:
   - Para promocionar un nuevo sofá, se crea una nueva página llamada **Stretching Out** a partir de una plantilla.
   - Se actualizan los textos e imágenes del producto y se añade la información de su diseñadora (*Amanda Smithsen*), configurando la visibilidad de ese contenido para que **no se muestre a empleados** (quienes ya conocen al equipo interno) y sí al resto de visitantes.
