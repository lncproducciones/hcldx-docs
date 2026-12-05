# Guía práctica de Digital Assets (DAM) en HCL Digital Experience

Esta guía detalla el funcionamiento de **Digital Asset Management (DAM)** en **HCL Digital Experience (DX)**, cubriendo la organización por colecciones, el control de acceso, la gestión y edición de imágenes, la sincronización de vídeos, el versionado, las opciones avanzadas de búsqueda y el uso del selector de contenido (*Content Picker*).

---

## Índice

1. [¿Qué es Digital Asset Management (DAM)?](#1-qué-es-digital-asset-management-dam)
2. [Colecciones y control de acceso](#2-colecciones-y-control-de-acceso)
3. [Gestión y edición de activos e imágenes](#3-gestión-y-edición-de-activos-e-imágenes)
4. [Vídeos e integración con Kaltura](#4-vídeos-e-integración-con-kaltura)
5. [Control de versiones (Versioning)](#5-control-de-versiones-versioning)
6. [Búsqueda, filtrado y ordenación](#6-búsqueda-filtrado-y-ordenación)
7. [Selector de activos (Content Picker)](#7-selector-de-activos-content-picker)
8. [Caso práctico paso a paso (Escenario Sara Botello)](#8-caso-práctico-paso-a-paso-escenario-sara-botello)

---

## 1. ¿Qué es Digital Asset Management (DAM)?

**Digital Asset Management (DAM)** es el sistema centralizado de **HCL Digital Experience** que permite a usuarios de negocio y profesionales de contenido almacenar, organizar, editar y reutilizar todos los activos digitales de la organización (imágenes, documentos, archivos PDF y vídeos), tanto dentro de DX como en aplicaciones externas.

### Capacidades e integraciones clave

- **Gestión centralizada para maximizar el ROI**: un único repositorio gobernado y accesible desde cualquier punto de contacto.
- **Soporte a escala de producción**: administración de imágenes, documentos y vídeos con control sobre límites de tamaño y tipos de archivo permitidos para carga.
- **Integración nativa con Web Content**: uso directo de los activos dentro de contenidos web y páginas.
- **Adaptaciones y edición integradas (*Renditions* y editor visual)**: optimización automática por dispositivo y edición sin salir de la plataforma.
- **REST API completa**: permite que cualquier aplicación interna o externa consuma los activos de forma multicanal (*multi-touchpoint*).
- **Integraciones clave**:
  - **Google Vision**: etiquetado automático de imágenes mediante generación inteligente de palabras clave.
  - **Kaltura**: delegación y sincronización de la gestión de archivos de vídeo con el CMS de vídeo Kaltura.
  - **HCL Unica COM y Deliver**: integración lista para usar (*out-of-the-box*) con campañas y entregas multicanal.

---

## 2. Colecciones y control de acceso

Las **Collections** permiten categorizar los activos digitales mediante estructuras jerárquicas multinivel (colecciones y subcolecciones), facilitando su gobierno y reutilización.

### Operaciones sobre colecciones
Desde el menú contextual (`...`) de una colección es posible:
- **Properties**: consultar o editar el nombre y la descripción de la colección.
- **Move**: reubicar la colección dentro de la jerarquía cuando sea necesario.
- **Delete**: eliminar la colección.

### Control de acceso granular (*Access control*)
Cada colección puede tener su propia configuración de permisos, permitiendo por ejemplo que una agencia externa administre ciertos activos de forma remota o que usuarios anónimos visualicen materiales públicos:

- **Enable anonymous access to this collection**: habilita el acceso de lectura a usuarios anónimos del portal (`anonymous portal user`).
- **Roles configurables**:
  - **Administrator**: control completo sobre la colección y sus permisos.
  - **Editor**: puede ver y editar los activos de la colección (es posible asignar usuarios/grupos concretos o a *All authenticated DX users*).
  - **User**: acceso de consumo/lectura (incluyendo usuarios anónimos si se activa la casilla correspondiente).

---

## 3. Gestión y edición de activos e imágenes

Al subir activos a una colección (documentos como `.docx`, `.pdf`, imágenes o vídeos), cada elemento dispone de un menú de acciones rápidas (*Edit*, *Properties*, *Copy link*, *Download*, *Rename*, *Move*, *Copy*, *Delete*) y de un icono de estrella para marcarlo como **favorito**.

### Adaptaciones automáticas (*Renditions*)
Cuando se incorpora una imagen al DAM, la plataforma genera automáticamente versiones optimizadas (*renditions*) para distintos dispositivos:
- **Source** (archivo original)
- **Desktop**
- **Smartphone**
- **Tablet**
- Adaptaciones adicionales si han sido configuradas por el equipo de TI.

Cada *rendition* puede inspeccionarse y editarse de forma independiente (por ejemplo, recortando específicamente la vista *Smartphone* para reducir su peso y adaptar su encuadre).

### Editor visual integrado
Sin necesidad de herramientas externas, el editor permite aplicar cambios directamente sobre la imagen o sus *renditions*:
- **Crop**: recorte libre (*Freeform*) o con relación de aspecto/dimensiones específicas (*Width*, *Height*) y botón **Apply**.
- **Rotate left / Rotate right**: rotación del activo.
- **Replace**: sustitución del archivo manteniendo su registro.
- **Undo / Redo**: deshacer y rehacer cambios antes de guardar (**Save**).

### Metadatos y palabras clave automáticas
El panel lateral de **Information / Properties** gestiona tanto los metadatos extraídos automáticamente como los editables:

- **Campos editables**: *Title* / *Name*, *Description*, *Alternate text*, *Custom URL* (genera una ruta personalizada para acceder remotamente al activo) y *Keywords*.
- **Metadatos del sistema**: *File size*, *MIME type*, *Dimensions*, *Location*, fechas y usuarios de carga y última modificación.
- **Auto-etiquetado con Google Vision**: mediante la opción **Generate** en *Keywords*, se generan palabras clave automáticamente. En **Keyword details** se puede consultar cada etiqueta generada junto con su porcentaje de relevancia/confianza (por ejemplo, *Graphic design*, *Screenshot*, *Software*, *Technology*, *Web page*, *Website*); estos plugins pueden configurarse en el *config map*.

---

## 4. Vídeos e integración con Kaltura

El DAM también centraliza la gestión de archivos de vídeo (ej. `.mp4`):

- La gestión avanzada y el procesamiento de los archivos de vídeo pueden delegarse al sistema **Kaltura Video CMS**.
- Al subir un vídeo nuevo, la tarjeta del activo muestra el estado de sincronización con Kaltura hasta quedar completamente sincronizado, mostrando en su panel de **Properties** los detalles del archivo (*Name*, *File size*, *MIME type*, *Last modified*, *Uploaded* y *URLs*).

---

## 5. Control de versiones (*Versioning*)

Todos los activos digitales admiten **control de versiones**, tanto manual como automatizado (por ejemplo, al guardar un recorte o edición sobre una imagen).

Desde la pestaña **Versions** del panel lateral se visualiza:
- **Current version**: versión activa actual con fecha, autor de la modificación, acción realizada (ej. *Cropped*) y tamaño resultante.
- **Previous versions**: historial de versiones anteriores (ej. *Initial asset uploaded*).

### Acciones sobre versiones anteriores
- **Make current** (*Set as current*): restaura una versión anterior como la versión vigente.
- **Compare with current version**: abre la vista **Version comparison**, donde se muestran ambas versiones lado a lado con controles de zoom, botón de descarga (**Download**), opción de activar diferencias (**Show only differences**) y comparativa de **Meta details** (*Resolution*, *Size*, *Actions*, *Modified by*, *Date modified*).
- **Download**: descarga una versión histórica concreta.

---

## 6. Búsqueda, filtrado y ordenación

Para localizar rápidamente cualquier activo incluso en repositorios con miles de elementos, **Digital Assets** ofrece búsqueda de texto completo y filtros combinables:

### Búsqueda de texto completo
En la barra de búsqueda superior se introduce el término deseado y se elige el alcance en el desplegable:
- **All** (todos los campos)
- **Name**
- **Description**
- **Keywords**

### Panel de filtros (*Filter by*)
Permite acotar los resultados según:
- **Favorites**: muestra únicamente los activos marcados con estrella.
- **Asset types**:
  - *Documents*
  - *Images* (con selección granular por formato: *GIF*, *TIF*, *TIFF*, *JPG*, *JPEG*, *PNG*, *SVG*)
  - *Videos*
- **Asset size**:
  - *Any*
  - *Tiny (0 - 10 KB)*
  - *Small (10 KB - 1 MB)*
  - *Medium (1 MB - 128 MB)*
  - *Large (128 MB - 500 MB)*

### Opciones de vista y ordenación
- **View as**: vista en cuadrícula (**Grid**) o en lista (**List**).
- **Sort by**: ordenar por *Date*, *Name*, *Type* o *Size*.
- **Order**: *Older to newer* o *Newer to older*.

---

## 7. Selector de activos (*Content Picker*)

El **Content Picker** (*Select asset*) proporciona la misma interfaz de navegación, búsqueda, carga (**Upload**), creación de colecciones (**Create collection**) e inspección de propiedades directamente dentro de cualquier aplicación (como *Content Composer*), permitiendo seleccionar e insertar activos de forma uniforme sin cambiar de flujo de trabajo.

---

## 8. Caso práctico paso a paso (Escenario Sara Botello)

El flujo completo de trabajo en **Digital Assets** para un usuario de negocio (como *Sara Botello*, representante de marketing) sigue dos fases:

### Parte 1: Creación de colección y configuración de permisos
1. Acceder a **Practitioner Studio** y entrar en **Digital Assets**.
2. Pulsar **Create Collection**, asignar el nombre `DX Promotions` y una descripción (ej. *A collection to store content for promoting DX Solutions*).
3. Abrir la pestaña **Access** (*Access Control*) del panel lateral:
   - Verificar que *Sara Botello* figura como **Administrator**.
   - Marcar **Enable anonymous access to this collection** para añadir a `anonymous portal user` bajo el rol **User**.
   - Pulsar **Add Editor**, elegir **Editor** y seleccionar **All authenticated DX users** para permitir que cualquier usuario autenticado vea y edite los activos.

### Parte 2: Carga, edición, versionado y búsqueda de activos
1. Pulsar **Upload** y seleccionar múltiples tipos de archivo locales: documento Word (`DX Promotion.docx`), imágenes (`DX Banner.png`, `DX Multi-Channel Delivery.jpg`, `DX.png`), PDF (`HCL DX Brochure.pdf`) y vídeo (`HCL DX Digital Experience Transformation.mp4`).
2. Abrir en modo edición la imagen `DX Banner.png`:
   - En **Information**, definir *Title* (`DX Banner`), *Description* (`The best Digital Experience Platform`), *Custom URL* (`dxbanner`, generando la ruta pública correspondiente) y *Keywords* (`dx`, `digital experience`).
   - Cambiar a la *rendition* **Smartphone**, observar su tamaño inicial (ej. `123.6 KB`), aplicar **Crop** y guardar (**Save**), comprobando la reducción de tamaño (ej. `38.1 KB`).
3. Abrir la pestaña **Versions**, expandir la versión anterior y seleccionar **Compare with current version** para revisar lado a lado resolución, peso y acciones entre `v1` y `v2`.
4. Marcar la imagen como favorita mediante el icono de estrella.
5. Volver al listado y probar la búsqueda (`dx`), combinándola con filtros (*Favorites*, *Images*, *Medium (1 MB - 128 MB)*) y opciones de vista/ordenación (*Grid/List*, *Date/Name/Type/Size*).
