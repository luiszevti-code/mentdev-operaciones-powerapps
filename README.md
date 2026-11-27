# MentDev Power Platform

Suite de dos aplicaciones de lienzo (**Power Apps**) con **listas de SharePoint** como base de datos, creadas para operar el día a día de [MentDev](https://github.com/luiszevti-code): una para la gestión comercial y otra para la gestión de contenido.

![Listas de SharePoint de MentDev](capturas/listas-sharepoint.png)

## Aplicaciones

| App | Para qué sirve | Listas que usa |
|---|---|---|
| [Gestor de Servicios y Cotizaciones](gestor-cotizaciones/) | Catálogo de servicios con precios y formulario para solicitar cotizaciones | `MentDev_Servicios`, `MentDev_Cotizaciones` |
| [Content Hub](content-hub/) | Gestión de episodios y piezas de contenido de MentDev (Lore, MentDev Explica y Datasheet) | `MentDev_Lore`, `MentDev_Explica`, `MentDev_Datasheet` |

## Herramientas

Power Apps (lienzo) · Power Fx · SharePoint Lists

## Qué demuestra este proyecto

- Modelado de datos en listas de SharePoint, con relaciones entre listas (columnas de búsqueda) en el Content Hub.
- Formularios con validación de datos antes de guardar.
- Navegación entre pantallas y paso de datos entre ellas mediante variables.
- Galerías con búsqueda, y gestión de imágenes asociadas a cada registro.
- Diseño de interfaz con identidad de marca propia.

## Sobre este repositorio

Las aplicaciones se ejecutan en mi entorno de Microsoft 365, por lo que este repositorio contiene **documentación y capturas de pantalla**, no los archivos de la app. Los datos de las listas son de ejemplo.

Este proyecto complementa a [`mentdev-comercial-excel`](https://github.com/luiszevti-code), donde se analizan cotizaciones con indicadores comerciales.
