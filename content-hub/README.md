# MentDev Content Hub

Aplicación de lienzo en Power Apps para gestionar el contenido de MentDev. Reúne en un solo lugar las tres líneas de contenido de la marca y permite crear, consultar y editar cada pieza, con su imagen, su estado y su enlace de publicación.

## Secciones

| Sección | Lista de SharePoint | Contenido |
|---|---|---|
| **Lore Principal** | `MentDev_Lore` | Episodios de la historia de MentDev, organizados por temporada y número de episodio |
| **MentDev Explica** | `MentDev_Explica` | Infografías educativas, asociadas a su serie y al episodio de origen |
| **MentDev Datasheet** | `MentDev_Datasheet` | Hojas de referencia, vinculadas a su pieza de Explica y a su episodio |

La barra lateral permite cambiar de sección. Cada una muestra su lista con miniatura, título, estado y fecha o referencia, y un botón para crear un nuevo elemento.

## Capturas

### Lore Principal
![Lore Principal](capturas/01-lore-principal.png)

### Nuevo episodio
Al pulsar **+ Nuevo Episodio**, la pantalla se divide en dos columnas: la lista a la izquierda y el formulario a la derecha.

![Formulario de nuevo episodio, parte 1](capturas/02-nuevo-episodio-formulario-parte1.png)

![Formulario de nuevo episodio, parte 2](capturas/03-nuevo-episodio-formulario-parte2.png)

### MentDev Explica
![MentDev Explica](capturas/04-mentdev-explica.png)

### MentDev Datasheet
![MentDev Datasheet](capturas/05-mentdev-datasheet.png)

## Estructura de pantallas

Cada pantalla repite un mismo esquema de contenedores (encabezado, menú lateral y cuerpo principal) para mantener una interfaz consistente.

![Vista de árbol de la app](capturas/09-vista-de-arbol.png)

| Pantalla | Función |
|---|---|
| `scr_LoreManager` | Gestión de episodios del Lore |
| `scr_ExplicaManager` | Gestión de piezas de MentDev Explica |
| `scr_DatasheetForm` | Gestión de datasheets |

## Modelo de datos

Las listas se relacionan entre sí mediante columnas de búsqueda: un Explica apunta a su episodio de origen, y un Datasheet apunta a su Explica y a su episodio.

![Lista MentDev_Lore](capturas/06-lista-lore.png)

![Lista MentDev_Explica](capturas/07-lista-explica.png)

![Lista MentDev_Datasheet](capturas/08-lista-datasheet.png)

**`MentDev_Lore`**

| Columna | Tipo | Descripción |
|---|---|---|
| Title | Texto | Título del episodio |
| Temporada | Elección | Por ejemplo, "Temporada 0" |
| NumeroEpisodio | Número | Orden dentro de la temporada |
| Estado | Elección | Por ejemplo, Publicado |
| FechaPublicacion | Fecha | Fecha de publicación |
| Enlace | Hipervínculo | Enlace a la publicación |
| ImagenPost | Imagen | Infografía del post |

**`MentDev_Explica`**

| Columna | Tipo | Descripción |
|---|---|---|
| Title | Texto | Pregunta o tema de la pieza |
| Serie | Elección | Por ejemplo, Computación |
| EpisodioOrigen | Búsqueda (→ Lore) | Episodio del que nace la pieza |
| EpisodioQueAbre | Búsqueda (→ Lore) | Episodio al que da pie |
| Origen | Elección | Duda de la comunidad o idea complementaria |
| Estado | Elección | Por ejemplo, Publicado |
| FechaPublicacion | Fecha | Fecha de publicación |
| ImagenPost | Imagen | Infografía del post |

**`MentDev_Datasheet`**

| Columna | Tipo | Descripción |
|---|---|---|
| Title | Texto | Nombre de la hoja de referencia |
| Referencia | Texto | Código, por ejemplo "REF. 001" |
| ExplicaRelacionado | Búsqueda (→ Explica) | Pieza de Explica asociada |
| EpisodioRelacionado | Búsqueda (→ Lore) | Episodio asociado |
| TipoContenido | Elección | Por ejemplo, Tabla |
| Estado | Elección | Por ejemplo, Idea |
| EnlaceDocumento | Hipervínculo | Enlace al documento o publicación |
| ImagenInfografia | Imagen | Infografía de la hoja |
